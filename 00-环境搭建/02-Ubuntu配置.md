# 02 - Ubuntu 基础配置

## 更换软件源 (加速下载)

```bash
# 备份原文件
sudo cp /etc/apt/sources.list /etc/apt/sources.list.bak

# 更换为清华源
sudo sed -i s@/archive.ubuntu.com/@/mirrors.tuna.tsinghua.edu.cn/@g /etc/apt/sources.list

# 更新
sudo apt update
```

## 安装基础工具

```bash
sudo apt install -y \
    git \
    curl \
    wget \
    vim \
    htop \
    tree \
    build-essential \
    python3-pip \
    python3-venv \
    software-properties-common
```

## 配置 Git

```bash
git config --global user.name "你的名字"
git config --global user.email "你的邮箱"
```

## 配置 Python

```bash
# 创建虚拟环境 (推荐)
python3 -m venv ~/ros2_venv
source ~/ros2_venv/bin/activate

# 安装常用包
pip install numpy matplotlib scipy opencv-python
```

## 设置中文支持 (可选)

```bash
sudo apt install -y language-pack-zh-hans
sudo locale-gen zh_CN.UTF-8
```

## 目录结构建议

```
~/
├── ros2_ws/           # ROS2 工作空间
│   └── src/           # ROS2 包源码
├── PX4-Autopilot/     # PX4 仿真 (后面安装)
├── ros2_venv/         # Python 虚拟环境
└── projects/          # 其他项目
```

创建这些目录：

```bash
mkdir -p ~/ros2_ws/src
mkdir -p ~/projects
```

## 下一步

→ [03-ROS2安装.md](03-ROS2安装.md)
