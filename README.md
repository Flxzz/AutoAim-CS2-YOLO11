# AutoAim-CS2-YOLO11

[English](#english) | [简体中文](#简体中文)

## English

🎯 Real-time enemy detection and automatic aiming for CS2, powered by YOLOv11

### 📌 Overview

This project uses YOLOv11 to detect enemies in CS2 in real time. It combines detection with control logic that automatically moves the crosshair toward detected enemies to assist aiming, with the aim of improving accuracy and response speed.

### 🚀 Features

- Real-time enemy detection in gameplay footage using a trained YOLOv11 model
- Automatic mouse movement to aim at detected enemies
- Prediction visualization for debugging and demonstrations
- Configurable detection region and sensitivity

### 🧩 Usage

#### ✅ Installation

Python 3.10+ is recommended. All required dependencies are listed in `requirements.txt` and can be installed with pip.

```bash
pip install -r requirements.txt
```

#### ✅ Configuration

- Edit `screen_region` in `config.yaml` to set the screen area to detect
- Set the system mouse speed to 10 and disable "Enhance pointer precision" (these settings are currently hard-coded assumptions and may be made configurable in the future)

#### ✅ Run

```bash
python main.py
```

To run the version with a visualization window (recommended for debugging):

```bash
python visual.py
```

### 📷 Demo

![AWP demo](media/AWP.gif)

More demonstrations are available in the [media folder](media), including the [M4 demo](media/M4.gif).

### 📊 Training Data

- Around 300 images were extracted from recorded gameplay
- Annotation and augmentation on Roboflow produced around 1,000 images
- The dataset is publicly available: [Roboflow dataset](https://app.roboflow.com/my-yolo-label/yolo11-cs2-test/4)

### 📄 License

This project is intended for learning and research only. Use that violates the game's terms of service is prohibited.

---

## 简体中文

🎯 基于 YOLOv11 的 CS2 实时敌人检测与自动瞄准项目

### 📌 项目简介

本项目基于 YOLOv11 实现了对 CS2 游戏中敌人的实时检测，并结合控制逻辑实现自动将准心移动到敌人位置，从而辅助瞄准，提升游戏精准度与反应速度。

### 🚀 项目功能

- 使用训练后的 YOLOv11 模型对游戏画面中的敌人进行实时检测
- 自动将鼠标瞄准到检测到的敌人位置
- 支持可视化预测结果，便于调试与演示
- 支持自定义检测区域与灵敏度配置

### 🧩 使用说明

#### ✅ 环境安装

建议使用 Python 3.10+，所有用到的依赖在requirements.txt中，用pip安装即可。

```bash
pip install -r requirements.txt
```

#### ✅ 配置

- 修改 `config.yaml` 文件中的 `screen_region`，设定你希望检测的屏幕区域
- 设置系统鼠标速度为 10，关闭指针精确度选项（暂时为硬编码，未来可优化）

#### ✅ 运行

```bash
python main.py
```

如需运行带可视化窗口的版本（推荐调试时使用）：

```bash
python visual.py
```

### 📷 项目演示

![AWP](media/AWP.gif)

更多的演示在media文件夹中，可自行查阅。

[查看 M4 演示](media/M4.gif)

### 📊 训练数据说明

- 本项目训练数据来自游戏实战录屏，抽帧提取约 300 张图片
- 在 Roboflow 平台进行标注、扩增后生成约 1000 张数据
- 数据已开源，地址如下：https://app.roboflow.com/my-yolo-label/yolo11-cs2-test/4

### 📄 License

本项目仅供学习与研究使用，禁止用于任何违反游戏条款的行为。
