# Isaac Sim 5.1 + ROS 2 Jazzy + Humble Docker 部署指南

> 在 Ubuntu 24.04 宿主机中通过 Conda/Python 3.11 安装 NVIDIA Isaac Sim 5.1，并使用内置 ROS 2 Jazzy 与 Ubuntu 22.04 / ROS 2 Humble Docker 容器进行 DDS 通信。

[![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04-E95420?logo=ubuntu&logoColor=white)](https://ubuntu.com/)
[![Isaac Sim](https://img.shields.io/badge/Isaac%20Sim-5.1.0-76B900?logo=nvidia&logoColor=white)](https://docs.isaacsim.omniverse.nvidia.com/5.1.0/)
[![ROS 2](https://img.shields.io/badge/ROS%202-Jazzy%20%7C%20Humble-22314E?logo=ros&logoColor=white)](https://docs.ros.org/)
[![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)](https://www.python.org/)

## 1. 项目说明

本指南记录一套已经实际验证通过的部署方案：

- 宿主机运行 Isaac Sim 图形界面、RTX 渲染、物理仿真和 ROS 2 Bridge。
- Isaac Sim 使用独立 Conda 环境、Python 3.11 和内置 ROS 2 Jazzy。
- RViz2、Nav2、SLAM Toolbox、机器人控制节点等可运行在 Ubuntu 22.04 / ROS 2 Humble Docker 容器中。
- 两侧通过 Fast DDS、统一的 `ROS_DOMAIN_ID` 和宿主机网络进行通信。

> [!WARNING]
> Isaac Sim 5.1.0 已被 NVIDIA 标记为停止支持版本。本文用于复现已经验证成功的固定环境。新版本建议新建 Conda 环境测试，不要直接覆盖可用环境。

> [!IMPORTANT]
> 不要在启动 Isaac Sim 的终端中提前执行 `source /opt/ros/.../setup.bash` 或 `source ~/ros2_ws/install/setup.bash`。系统 ROS 与用户工作空间可能污染 `LD_LIBRARY_PATH`，导致 ROS 2 Bridge 加载失败。

## 2. 已验证环境

| 项目 | 配置 |
|---|---|
| 宿主系统 | Ubuntu 24.04.4 LTS |
| GPU | NVIDIA RTX 3090 Ti |
| Isaac Sim | 5.1.0 |
| 安装方式 | Miniconda + Python 3.11 + `uv`/`pip` |
| 内置 ROS 2 | Jazzy |
| RMW | `rmw_fastrtps_cpp` |
| DDS | Fast DDS |
| 算法容器 | Ubuntu 22.04 + ROS 2 Humble |

成功启动时，终端会出现类似日志：

```text
[ext: isaacsim.ros2.bridge-4.12.4] startup
Attempting to load internal rclpy for ROS Distro: jazzy
rclpy loaded
app ready
Isaac Sim Full App is loaded.
```

其中：

```text
Could not import system rclpy: No module named 'rclpy'
```

后面只要紧接着出现内部 Jazzy 的 `rclpy loaded`，就是正常回退，不是故障。

## 3. 最终架构

```mermaid
flowchart LR
    A[Ubuntu 24.04 宿主机] --> B[Conda Python 3.11]
    B --> C[Isaac Sim 5.1]
    C --> D[内置 ROS 2 Jazzy]
    D --> E[Fast DDS / UDP]
    E <--> F[Docker --network host]
    F --> G[Ubuntu 22.04]
    G --> H[ROS 2 Humble]
    H --> I[RViz2 / Nav2 / SLAM / 自定义节点]
```

## 4. 安装前检查

### 4.1 检查系统、GLIBC、GPU、内存和磁盘

```bash
lsb_release -a
uname -m
ldd --version | head -n 1
nvidia-smi
free -h
df -h "$HOME"
```

重点确认：

- 系统架构为 `x86_64`。
- GLIBC 不低于 2.35。
- `nvidia-smi` 能正确识别 NVIDIA GPU。
- 安装磁盘保留足够空间。完整组件、扩展缓存和用户缓存可能占用数十 GB。

### 4.2 安装基础工具

```bash
sudo apt update
sudo apt install -y \
  git curl wget build-essential \
  vulkan-tools mesa-utils \
  libgl1-mesa-dev
```

验证 Vulkan 和 OpenGL：

```bash
vulkaninfo --summary
glxinfo -B
```

只要 Vulkan/OpenGL 能正常列出 NVIDIA GPU，通常无需因 PCIe、IOMMU、CPU powersave 等普通警告重装驱动。

### 4.3 可选：增加交换空间

物理内存为 32 GB 且 swap 较小时，可以增加 32 GB swap，降低大场景加载时被 OOM 杀死的概率。

```bash
sudo fallocate -l 32G /swapfile_isaac
sudo chmod 600 /swapfile_isaac
sudo mkswap /swapfile_isaac
sudo swapon /swapfile_isaac

grep -q '^/swapfile_isaac ' /etc/fstab || \
  echo '/swapfile_isaac none swap sw 0 0' | sudo tee -a /etc/fstab

swapon --show
free -h
```

Swap 不能替代物理内存，场景进入 swap 后性能会明显下降。

## 5. 安装 Miniconda

```bash
cd ~/Downloads
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
bash Miniconda3-latest-Linux-x86_64.sh
```

安装时建议：

- 使用默认目录 `~/miniconda3`。
- 允许安装程序执行 `conda init`。

安装完成后执行：

```bash
source "$HOME/miniconda3/etc/profile.d/conda.sh"
conda init bash
source ~/.bashrc
conda --version
```

## 6. 创建 Isaac Sim 专用环境

```bash
conda create -n isaacsim-5.1 python=3.11 -y
conda activate isaacsim-5.1

python --version
python -m pip install --upgrade pip setuptools wheel
```

不要把 Isaac Sim 安装到：

- Conda `base` 环境；
- 日常 ROS 环境；
- PyTorch/YOLO 训练环境；
- 其他项目共用环境。

## 7. 安装 Isaac Sim 5.1

### 7.1 推荐：使用 `uv`

```bash
conda activate isaacsim-5.1
python -m pip install -U uv

uv pip install "isaacsim[all,extscache]==5.1.0" \
  --extra-index-url https://pypi.nvidia.com
```

`all` 会安装主要组件，`extscache` 会安装 Omniverse 扩展缓存。首次安装体积较大，网络中断后可在同一环境中重试，不要同时在多个终端重复安装。

### 7.2 备用：使用 `pip`

```bash
conda activate isaacsim-5.1

python -m pip install "isaacsim[all,extscache]==5.1.0" \
  --extra-index-url https://pypi.nvidia.com
```

### 7.3 安装后检查

```bash
conda activate isaacsim-5.1

python --version
python -m pip show isaacsim
which isaacsim
which isaacsim-gui
python -c "import isaacsim; print('isaacsim import ok')"
```

正常情况下：

- Python 为 `3.11.x`；
- 包位于 `$CONDA_PREFIX/lib/python3.11/site-packages`；
- `isaacsim` 命令可以被找到。

## 8. 首次启动

### 8.1 接受 EULA

```bash
export OMNI_KIT_ACCEPT_EULA=YES
```

### 8.2 兼容性检查

```bash
conda activate isaacsim-5.1
export OMNI_KIT_ACCEPT_EULA=YES

isaacsim isaacsim.exp.compatibility_check
```

### 8.3 快速测试 GUI

```bash
conda activate isaacsim-5.1
export OMNI_KIT_ACCEPT_EULA=YES

isaacsim-gui
```

此命令适合快速确认界面、驱动和渲染是否正常。正式使用 ROS 2 Bridge 时，使用后文的固定启动脚本。

### 8.4 完整应用入口

```bash
conda activate isaacsim-5.1
export OMNI_KIT_ACCEPT_EULA=YES

isaacsim isaacsim.exp.full
```

如果 GUI 可以打开，但完整应用出现：

```text
libament_index_cpp.so: cannot open shared object file
ROS2 Bridge startup failed
```

通常不是 Isaac Sim 主程序损坏，而是外部 ROS 环境污染。

## 9. 清理 ROS 环境污染

### 9.1 检查 `~/.bashrc`

```bash
grep -nE 'source .*/opt/ros|setup\.bash|local_setup\.bash' ~/.bashrc

env | grep -E 'ROS|AMENT|COLCON|CMAKE_PREFIX|PYTHONPATH|LD_LIBRARY'
```

例如下面的自动加载会污染 Isaac Sim：

```bash
source ~/ros2_ws/install/setup.bash
```

将其注释：

```bash
sed -i \
  's|^source ~/ros2_ws/install/setup\.bash|# source ~/ros2_ws/install/setup.bash|' \
  ~/.bashrc
```

也建议注释自动加载的系统 ROS：

```bash
# source /opt/ros/jazzy/setup.bash
# source /opt/ros/humble/setup.bash
# source ~/ros2_ws/install/setup.bash
```

需要运行外部 ROS 节点时，在独立终端中手动 `source`。

### 9.2 清理当前终端

```bash
unset ROS_DISTRO ROS_VERSION ROS_PYTHON_VERSION
unset ROS_AUTOMATIC_DISCOVERY_RANGE ROS_DOMAIN_ID RMW_IMPLEMENTATION
unset AMENT_PREFIX_PATH COLCON_PREFIX_PATH CMAKE_PREFIX_PATH
unset PYTHONPATH LD_LIBRARY_PATH

conda deactivate 2>/dev/null || true
conda activate isaacsim-5.1
```

### 9.3 检查内置 Jazzy 动态库

```bash
BRIDGE_LIB="$CONDA_PREFIX/lib/python3.11/site-packages/isaacsim/exts/isaacsim.ros2.bridge/jazzy/lib"

ls -lh "$BRIDGE_LIB/libament_index_cpp.so"
ls -lh "$BRIDGE_LIB/librmw_implementation.so"
ls -lh "$BRIDGE_LIB/librmw_fastrtps_cpp.so"

ldd "$BRIDGE_LIB/librmw_implementation.so" | grep "not found" || \
  echo "ROS 2 Bridge 动态库依赖完整"
```

## 10. 创建稳定启动脚本

该脚本会：

- 自动进入 Conda 环境；
- 清除系统 ROS 和用户工作空间残留；
- 使用 Isaac Sim 内置 ROS 2 Jazzy；
- 使用 Fast DDS；
- 固定 `ROS_DOMAIN_ID=0`；
- 检查关键动态库；
- 启动完整 GUI。

```bash
mkdir -p ~/bin

cat > ~/bin/start-isaacsim <<'EOF'
#!/usr/bin/env bash
set -euo pipefail

source "$HOME/miniconda3/etc/profile.d/conda.sh"
conda activate isaacsim-5.1

# 清除宿主机系统 ROS 2 和用户工作空间残留
unset ROS_DISTRO ROS_VERSION ROS_PYTHON_VERSION
unset ROS_AUTOMATIC_DISCOVERY_RANGE ROS_DOMAIN_ID RMW_IMPLEMENTATION
unset AMENT_PREFIX_PATH COLCON_PREFIX_PATH CMAKE_PREFIX_PATH
unset PYTHONPATH LD_LIBRARY_PATH

# 使用 Isaac Sim 5.1 内置 ROS 2 Jazzy
export OMNI_KIT_ACCEPT_EULA=YES
export ROS_DISTRO=jazzy
export RMW_IMPLEMENTATION=rmw_fastrtps_cpp
export ROS_DOMAIN_ID=0

BRIDGE_LIB="$CONDA_PREFIX/lib/python3.11/site-packages/isaacsim/exts/isaacsim.ros2.bridge/jazzy/lib"
export LD_LIBRARY_PATH="$BRIDGE_LIB"

# Docker 或多机通信时自动使用 Fast DDS UDP 配置
if [ -f "$HOME/.ros/fastdds.xml" ]; then
    export FASTRTPS_DEFAULT_PROFILES_FILE="$HOME/.ros/fastdds.xml"
fi

if [ ! -f "$BRIDGE_LIB/libament_index_cpp.so" ]; then
    echo "错误：找不到 $BRIDGE_LIB/libament_index_cpp.so"
    exit 1
fi

MISSING="$(ldd "$BRIDGE_LIB/librmw_implementation.so" | grep 'not found' || true)"
if [ -n "$MISSING" ]; then
    echo "存在缺失动态库："
    echo "$MISSING"
    exit 1
fi

echo "Conda: $CONDA_PREFIX"
echo "ROS_DISTRO: $ROS_DISTRO"
echo "RMW_IMPLEMENTATION: $RMW_IMPLEMENTATION"
echo "ROS_DOMAIN_ID: $ROS_DOMAIN_ID"
echo "Bridge libraries: $BRIDGE_LIB"

exec isaacsim isaacsim.exp.full "$@"
EOF

chmod +x ~/bin/start-isaacsim
```

日常启动：

```bash
~/bin/start-isaacsim
```

## 11. 判断 ROS 2 Bridge 是否成功

成功日志：

```text
[ext: isaacsim.ros2.bridge-4.12.4] startup
Attempting to load system rclpy
Could not import system rclpy: No module named 'rclpy'
Attempting to load internal rclpy for ROS Distro: jazzy
rclpy loaded
app ready
Isaac Sim Full App is loaded.
```

失败日志：

```text
ROS2 Bridge startup failed
[ext: isaacsim.ros2.bridge-4.12.4] shutdown
```

出现失败时优先检查：

```bash
env | grep -E 'ROS|AMENT|COLCON|CMAKE_PREFIX|PYTHONPATH|LD_LIBRARY'
grep -nE 'source .*/opt/ros|setup\.bash|local_setup\.bash' ~/.bashrc
```

不要先重装驱动、Conda 或整个 Isaac Sim。

## 12. Fast DDS UDP 配置

同一宿主机、非容器节点通常可以使用默认传输。Docker 或多机通信建议明确使用 UDPv4，并保证两侧 `ROS_DOMAIN_ID` 一致。

```bash
mkdir -p ~/.ros

cat > ~/.ros/fastdds.xml <<'EOF'
<?xml version="1.0" encoding="UTF-8" ?>
<profiles xmlns="http://www.eprosima.com/XMLSchemas/fastRTPS_Profiles">
  <transport_descriptors>
    <transport_descriptor>
      <transport_id>UdpTransport</transport_id>
      <type>UDPv4</type>
    </transport_descriptor>
  </transport_descriptors>

  <participant profile_name="udp_transport_profile" is_default_profile="true">
    <rtps>
      <userTransports>
        <transport_id>UdpTransport</transport_id>
      </userTransports>
      <useBuiltinTransports>false</useBuiltinTransports>
    </rtps>
  </participant>
</profiles>
EOF

cat ~/.ros/fastdds.xml
```

`start-isaacsim` 脚本检测到该文件后，会自动设置：

```bash
FASTRTPS_DEFAULT_PROFILES_FILE="$HOME/.ros/fastdds.xml"
```

## 13. 启动 Ubuntu 22.04 / ROS 2 Humble Docker

### 13.1 检查 Docker

```bash
docker --version
docker run --rm hello-world
```

这里只在容器中运行 ROS 2、RViz2、SLAM、Nav2 等算法，不在容器内渲染 Isaac Sim，因此基础通信测试不要求 NVIDIA Container Toolkit。

### 13.2 拉取镜像

```bash
docker pull osrf/ros:humble-desktop
```

### 13.3 启动容器

```bash
docker run -it --rm \
  --name ros2-humble \
  --network host \
  -e ROS_DOMAIN_ID=0 \
  -e RMW_IMPLEMENTATION=rmw_fastrtps_cpp \
  -e FASTRTPS_DEFAULT_PROFILES_FILE=/root/.ros/fastdds.xml \
  -v "$HOME/.ros/fastdds.xml:/root/.ros/fastdds.xml:ro" \
  -v "$HOME/ros2_ws:/root/ros2_ws" \
  osrf/ros:humble-desktop \
  bash
```

### 13.4 容器内初始化

```bash
source /opt/ros/humble/setup.bash

export ROS_DOMAIN_ID=0
export RMW_IMPLEMENTATION=rmw_fastrtps_cpp
export FASTRTPS_DEFAULT_PROFILES_FILE=/root/.ros/fastdds.xml

if [ -f /root/ros2_ws/install/setup.bash ]; then
  source /root/ros2_ws/install/setup.bash
fi

ros2 daemon stop
ros2 daemon start
ros2 topic list
```

## 14. Jazzy 与 Humble 通信说明

本架构中：

- Isaac Sim 内部使用 ROS 2 Jazzy；
- Docker 使用 ROS 2 Humble；
- 两侧使用 Fast DDS 进行数据传输。

常见标准接口通常可以互通，例如：

- `std_msgs`
- `geometry_msgs`
- `sensor_msgs`
- `nav_msgs`
- `tf2_msgs`
- `visualization_msgs`

但跨 ROS 2 发行版通信不应被视为对所有消息、DDS 版本和 QoS 组合的无条件保证。实际项目中需要逐项验证。

自定义 `msg`、`srv`、`action` 必须满足：

1. 两侧接口定义完全一致；
2. 包名、类型名和字段顺序一致；
3. 两侧都已正确构建类型支持；
4. Publisher 与 Subscriber 的 QoS 兼容。

如果自定义 Python 包需要在 Isaac Sim 内部直接被 `rclpy` 导入，还需要额外构建 Python 3.11 版本的 ROS 2 工作空间。仅通过 DDS 与外部容器通信时，外部工作空间可以使用其默认 Python 版本。

## 15. 验证 `/clock` 通信

### 15.1 在 Isaac Sim 中创建 Clock Publisher

1. 启动 Isaac Sim：

   ```bash
   ~/bin/start-isaacsim
   ```

2. 打开：

   ```text
   Window > Graph Editors > Action Graph
   ```

3. 添加以下节点：

   - `On Playback Tick`
   - `ROS2 Context`
   - `Isaac Read Simulation Time`
   - `ROS2 Publish Clock`

4. 连接：

   - `On Playback Tick.Tick` → `ROS2 Publish Clock.Exec In`
   - `Isaac Read Simulation Time.Simulation Time` → `ROS2 Publish Clock.Time Stamp`
   - `ROS2 Context.Context` → `ROS2 Publish Clock.Context`

5. 点击顶部 **Play**。

也可以使用菜单快捷创建：

```text
Tools > Robotics > ROS 2 OmniGraphs > Clock
```

### 15.2 在 Humble 容器中验证

```bash
ros2 topic list
ros2 topic echo /clock
```

如果 `/clock` 持续输出仿真时间，说明以下链路已经打通：

```text
Isaac Sim Jazzy Bridge
        ↓
Fast DDS / UDP
        ↓
Ubuntu 22.04 Humble Docker
```

## 16. 常用 ROS 2 检查命令

```bash
ros2 node list
ros2 topic list
ros2 topic info /tf -v
ros2 topic echo /tf --once
ros2 topic echo /odom --once
ros2 topic hz /scan
ros2 topic hz /camera/color/image_raw
ros2 topic hz /points
```

如果 RViz2、Nav2 或 SLAM 使用仿真时间，应设置：

```bash
ros2 param set /rviz use_sim_time true
```

Launch 文件或参数文件中也应为相关节点设置：

```yaml
use_sim_time: true
```

## 17. 多机器人命名空间建议

建议每台机器人拥有独立命名空间：

```text
/robot1/cmd_vel
/robot1/odom
/robot1/scan
/robot1/camera/...

/robot2/cmd_vel
/robot2/odom
/robot2/scan
/robot2/camera/...
```

TF 树建议采用独立前缀或独立 frame 名：

```text
map
├── robot1/odom
│   └── robot1/base_link
└── robot2/odom
    └── robot2/base_link
```

不要让两台机器人同时发布同名的 `odom`、`base_link`、`laser` 等 frame，否则 TF 会互相覆盖或产生多父节点冲突。

## 18. 日常使用规范

| 终端 | 运行内容 | 注意事项 |
|---|---|---|
| 终端 1 | `~/bin/start-isaacsim` | 不要 source 系统 ROS 或用户工作空间 |
| 终端 2 | Humble Docker、RViz2、Nav2、SLAM | 不要激活 Isaac Sim Conda 环境 |
| 终端 3 | `ros2 topic`、日志、rosbag | 使用相同 Domain ID 和 DDS 配置 |

正常关闭顺序：

1. 停止 Isaac Sim 的 **Play**；
2. 保存 USD 场景；
3. 关闭 Isaac Sim；
4. 容器中输入 `exit`。

使用 `--rm` 创建的临时容器退出后会被删除，但挂载到宿主机的 `~/ros2_ws` 不会被删除。

## 19. 常见问题

| 现象 | 常见原因 | 处理方法 |
|---|---|---|
| `ROS2 Bridge startup failed`、`libament_index_cpp.so not found` | 外部 ROS 工作空间污染 `LD_LIBRARY_PATH` | 注释 `~/.bashrc` 自动 source，使用固定启动脚本，运行 `ldd` 检查 |
| `isaacsim-gui` 能开，完整启动报 ROS 错误 | GUI/渲染正常，只有 Bridge 环境失败 | 不要重装驱动，先清理 ROS 环境 |
| `Could not import system rclpy` 后出现 `rclpy loaded` | 成功回退到内置 Python 3.11 rclpy | 正常现象，无需处理 |
| 大量 `omni.isaac.* deprecated` | 加载旧兼容扩展 | 不影响启动；新代码使用 `isaacsim.*` API |
| `Unable to detect Omniverse Cache Server` | 未安装旧式 Cache Server | 通常可忽略，只影响部分资源 I/O |
| `community registry.gz` 同步失败 | 网络、代理或 CloudFront 访问失败 | 不影响本地核心启动；检查网络和代理 |
| Docker 看不到话题 | Domain ID、RMW、UDP 配置、host 网络或 Play 状态不一致 | 统一环境变量，使用 `--network host`，点击 Play |
| 看得到话题但没有数据 | QoS 不兼容或 Action Graph 未执行 | 使用 `ros2 topic info -v`，检查 QoS 和执行连接 |
| 画面卡顿或内存不足 | 场景太大、传感器过多、分辨率过高 | 降低频率/分辨率，简化场景，关闭无用扩展，增加 RAM |

## 20. 快速命令

### 启动 Isaac Sim

```bash
~/bin/start-isaacsim
```

### 启动 Humble Docker

```bash
docker run -it --rm \
  --network host \
  --name ros2-humble \
  -e ROS_DOMAIN_ID=0 \
  -e RMW_IMPLEMENTATION=rmw_fastrtps_cpp \
  -e FASTRTPS_DEFAULT_PROFILES_FILE=/root/.ros/fastdds.xml \
  -v "$HOME/.ros/fastdds.xml:/root/.ros/fastdds.xml:ro" \
  -v "$HOME/ros2_ws:/root/ros2_ws" \
  osrf/ros:humble-desktop bash
```

### 检查 Bridge 动态库

```bash
BRIDGE_LIB="$HOME/miniconda3/envs/isaacsim-5.1/lib/python3.11/site-packages/isaacsim/exts/isaacsim.ros2.bridge/jazzy/lib"
ldd "$BRIDGE_LIB/librmw_implementation.so" | grep 'not found' || echo OK
```

### 检查环境污染

```bash
env | grep -E 'ROS|AMENT|COLCON|CMAKE_PREFIX|PYTHONPATH|LD_LIBRARY'
grep -nE 'source .*/opt/ros|setup\.bash|local_setup\.bash' ~/.bashrc
```

## 21. 卸载或重建

只删除 Isaac Sim Conda 环境：

```bash
conda deactivate
conda env remove -n isaacsim-5.1 -y
```

该操作不会删除：

- `~/ros2_ws`
- USD 场景文件
- Docker 镜像
- 其他 Conda 环境

升级到新版本时建议创建新环境，不要直接覆盖当前可用环境。Python 版本应以目标 Isaac Sim 版本的官方文档为准。

## 22. 上传 GitHub 前检查

公开仓库前请确认没有提交：

- Token、密码和 SSH 私钥；
- 代理账号或代理认证信息；
- 私有镜像仓库凭据；
- 真实内网地址；
- 手机号、个人邮箱等隐私信息；
- 大型缓存目录和 Conda 环境本体。

建议的 `.gitignore`：

```gitignore
# Python
__pycache__/
*.py[cod]
.venv/

# Isaac Sim / Omniverse cache
.cache/
.nvidia-omniverse/
ov/

# ROS 2 workspace build products
build/
install/
log/

# Editors
.vscode/
.idea/

# Large simulation assets
*.bag
*.db3
*.mcap
```

## 23. 建议仓库结构

```text
isaac-sim-5.1-ros2-docker-guide/
├── README.md
├── scripts/
│   └── start-isaacsim
├── fastdds/
│   └── fastdds.xml
├── docs/
│   └── Isaac_Sim_5.1_完整安装指南.docx
├── .gitignore
└── LICENSE
```

文档可使用 CC BY 4.0，脚本可使用 MIT License；也可以为整个仓库统一使用 MIT License。

## 24. 参考资料

- [NVIDIA Isaac Sim 5.1 — Python Environment Installation](https://docs.isaacsim.omniverse.nvidia.com/5.1.0/installation/install_python.html)
- [NVIDIA Isaac Sim 5.1 — ROS 2 Installation](https://docs.isaacsim.omniverse.nvidia.com/5.1.0/installation/install_ros.html)
- [NVIDIA Isaac Sim 5.1 — System Requirements](https://docs.isaacsim.omniverse.nvidia.com/5.1.0/installation/requirements.html)
- [NVIDIA Isaac Sim 5.1 — ROS 2 Clock](https://docs.isaacsim.omniverse.nvidia.com/5.1.0/ros2_tutorials/tutorial_ros2_clock.html)
- [NVIDIA Isaac Sim 5.1 — Release Notes](https://docs.isaacsim.omniverse.nvidia.com/5.1.0/overview/release_notes.html)
- [ROS 2 Humble Documentation](https://docs.ros.org/en/humble/)
- [ROS 2 Jazzy Documentation](https://docs.ros.org/en/jazzy/)

## 25. 免责声明

本文是个人部署与故障排查记录，不是 NVIDIA、Open Robotics 或 eProsima 官方文档。命令执行前请根据自己的系统、驱动、目录和项目需求进行检查。
