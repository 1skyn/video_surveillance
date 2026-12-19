# video_surveillance

基于正点原子（ALIENTEK）I.MX6ULL 开发板的嵌入式 Qt5 无线/局域网视频监控例程，包含开发板端采集广播服务端（`video_server`）与接收端客户端（`video_client`），通过 V4L2 采集摄像头画面并以 UDP 广播方式传输实时图像。

- 演示视频：[演示视频.mp4](./演示视频.mp4)

## 目录结构

```text
.
├── video_server/           # 开发板端：V4L2 摄像头采集、本地显示与 UDP 广播服务端
│   ├── video_server.pro
│   ├── main.cpp
│   ├── mainwindow.h / mainwindow.cpp
│   └── capture_thread.h / capture_thread.cpp
├── video_client/           # 接收端：UDP 监听与图像解码显示客户端
│   ├── video_client.pro
│   ├── main.cpp
│   └── mainwindow.h / mainwindow.cpp
├── 演示视频.mp4             # 实机运行演示视频
└── README.md
```

## 系统架构与原理

### 1. 服务端（`video_server`）
- **采集方式**：在工作线程 `CaptureThread` 中通过 Linux V4L2 接口打开 `/dev/video0`（需在 ARM Linux 环境 `__arm__` 下运行），配置像素格式为 `V4L2_PIX_FMT_RGB565`、分辨率 `640 × 480`、色彩空间 `V4L2_COLORSPACE_SRGB`，采用 3 帧 `MMAP` 内存映射缓冲区循环取帧并转换为 `QImage::Format_RGB16`。
- **界面交互**（窗口大小 `800 × 480`，图像区 `640 × 480`）：
  - **开始采集摄像头数据 / 停止采集摄像头数据**：控制采集线程 `CaptureThread` 启动与停止。
  - **本地显示**：勾选后通过 `imageReady(QImage)` 信号在开发板屏幕实时预览采集画面。
  - **开启广播**：勾选后将每帧 `QImage` 编码为 `JPEG`，再转为 `Base64` 字节流，通过 `QUdpSocket` 向 `QHostAddress::Broadcast` 的 **`8888`** 端口发送 UDP 广播数据报。

### 2. 客户端（`video_client`）
- 界面同样为 `800 × 480` 窗口（居中 `640 × 480` 显示区域），默认显示 `"未获取到图像数据"`。
- 启动后通过 `QUdpSocket` 绑定 `QHostAddress::Any` 的 **`8888`** 端口；收到数据报触发 `readyRead()` 后读取数据，经 `QByteArray::fromBase64()` 解码并通过 `QImage::loadFromData()` 加载显示到界面。

## 环境要求

- **Qt 模块**：`core`、`gui`、`network`、`widgets`（`CONFIG += c++11`，推荐 Qt 5.12.9）
- **服务端运行环境**：I.MX6ULL 等 ARM Linux 开发板（需提供 `/dev/video0` 摄像头设备节点，并使用交叉编译工具链与 ARM 版 Qt 编译）
- **客户端运行环境**：桌面端 Linux / Windows Qt 或其他 Qt 设备

## 编译与运行

### 1. 编译开发板服务端（`video_server`）
在 Ubuntu 下使用配置好的 ARM Qt 交叉编译环境（`arm-qt`）进入 `video_server/` 编译：

```bash
cd video_server
/path/to/arm-qt/bin/qmake video_server.pro
make -j$(nproc)
```

将生成的 `video_server` 可执行文件拷贝到开发板（或通过 NFS 目录运行）：

```bash
./video_server
```

> 说明：`capture_thread.cpp` 中使用了 `#ifdef linux` 和 `#ifndef __arm__` 保护，若在 x86 桌面端编译运行 `video_server`，采集线程会直接返回而不会采集摄像头。

### 2. 编译客户端（`video_client`）
在 PC 端（Ubuntu / Windows）使用 Qt Creator 打开 `video_client/video_client.pro`，或在终端使用桌面端 Qt 编译运行：

```bash
cd video_client
qmake video_client.pro
make -j$(nproc)
./video_client
```

### 3. 联调使用步骤
1. 确保开发板与运行 `video_client` 的主机处于**同一局域网网段**，并确认系统防火墙未拦截 UDP **`8888`** 端口。
2. 确认开发板已接入摄像头并存在 `/dev/video0` 设备节点。
3. 在开发板上启动 `./video_server`，点击 **“开始采集摄像头数据”**，勾选 **“开启广播”**（如需同时在本机屏幕预览可勾选 **“本地显示”**）。
4. 在 PC 或另一台设备上启动 `./video_client`，即可接收并显示实时视频流。

## 注意事项

- **本地显示与网络广播的性能制约**：代码注释中已注明，同时勾选“本地显示”和“开启广播”会相互影响导致画面有一定卡顿；若优先保证远端接收流畅度，可仅开启“开启广播”。
- **UDP 单包大小限制**：单帧 JPEG 经 Base64 编码后通过单次 `writeDatagram` 广播发送，若画面复杂度过高导致单帧体积接近或超过 UDP 数据报上限，可能会出现丢帧现象。
- **版权说明**：本工程源码基于正点原子（ALIENTEK / Deng Zhimao）嵌入式 Qt 教程例程整理。
