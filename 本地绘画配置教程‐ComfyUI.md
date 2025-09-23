# 本地绘画配置教程-ComfyUI

本教程旨在指导用户如何在本地计算机上快速配置一套可用于 API 调用的 ComfyUI 环境。我们将使用B站UP主“秋叶aaaki”制作的整合包，以简化安装和环境配置的流程。

## 先决条件
- 一台拥有NVIDIA显卡（建议 8GB VRAM 或以上）的 Windows 电脑。
- 充足的硬盘空间（整合包本身 + 模型文件，建议预留 50GB 以上）。

---

## 第一步：下载并解压 ComfyUI 整合包

为了避免繁琐的环境配置（如Python、PyTorch、git等），我们直接使用社区中广受好评的整合包。

1.  **整合包介绍**:
    此整合包由B站UP主 **秋叶aaaki** 制作，集成了 ComfyUI 运行所需的所有依赖。强烈建议初次使用的用户观看原视频教程以了解更多细节。
    *   **原视频教程地址**: [https://www.bilibili.com/video/BV1Ew411776J/](https://www.bilibili.com/video/BV1Ew411776J/)

2.  **下载整合包**:
    通过以下链接下载整合包文件。文件较大，请耐心等待。
    *   **整合包下载地址 (夸克网盘)**: [https://pan.quark.cn/s/64b808baa960](https://pan.quark.cn/s/64b808baa960)

3.  **解压文件**:
    下载完成后，将压缩包解压到一个空间充裕的磁盘位置，例如 `D:\ComfyUI`。
    > **⚠️ 重要提示**: 请确保解压路径**不包含中文、空格或特殊字符**，以避免可能出现的未知错误。

---

## 第二步：下载并放置本地模型

ComfyUI 需要依赖基础模型（Checkpoints）来生成图像。本教程推荐使用由 **WAI** 作者制作的高质量模型。

1.  **模型作者**:
    你可以在他的主页找到更多优秀的作品。
    *   **原作者 LibLib 空间地址**: [https://www.liblib.art/userpage/07b938deb03043649319c0db9316f0f8/publish](https://www.liblib.art/userpage/07b938deb03043649319c0db9316f0f8/publish)

2.  **下载指定模型**:
    点击以下链接，下载教程所需的两个模型文件（通常为 `.safetensors` 格式）。
    *   **模型1: WAI-SHUFFLE-NOOB**
        *   **下载地址**: [https://www.liblib.art/modelinfo/8dae415e41a0439fb4d94e5b4ffa79d2](https://www.liblib.art/modelinfo/8dae415e41a0439fb4d94e5b4ffa79d2?from=personal_page&versionUuid=08aeeecade8944ca8e0fa49d3efd95b6)
    *   **模型2: WAI_NSFW-illustrious-SDXL**
        *   **下载地址**: [https://www.liblib.art/modelinfo/0f204323a06f40e18f8ffc5b1813df5a](https://www.liblib.art/modelinfo/0f204323a06f40e18f8ffc5b1813df5a?from=search&versionUuid=7d9ff382e6d14f83ad19e71787eb52e)

3.  **放置模型文件**:
    将下载好的模型文件（`.safetensors`）移动到 ComfyUI 的指定模型文件夹中。路径如下：
    ```
    [你的ComfyUI根目录]\models\checkpoints\
    ```
    例如，如果你将整合包解压在 `D:\ComfyUI`，那么路径就是 `D:\ComfyUI\ComfyUI-aki\models\checkpoints\`。

---

## 第三步：启动 ComfyUI 

1.  **找到启动器**:
    进入你解压后的 ComfyUI 根目录。你会看到一个名为 **`A绘世启动器.exe`** 

2.  **启动comfyUI**:

---

## 第四步：测试 API 接口

最后一步是验证 ComfyUI 的 API 接口是否可以正常访问。

1.  **确认 ComfyUI 正在运行**:
    请确保上一步中的命令行窗口仍在运行，并且浏览器可以访问 ComfyUI 界面。

2.新建绘画接口并选择comfy接口，进行测试