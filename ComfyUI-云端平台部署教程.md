### 1. 准备工作：注册与充值

- **注册账号**: 访问 [AutoDL 官网](https://www.autodl.com) 并完成注册登录。
- **账户充值**: 为了顺利创建实例，请确保账户有少量余额（推荐充值 10 元）。

### 2. 创建 ComfyUI 实例

- **访问镜像**: 打开 [ComfyUI 社区镜像页面](https://www.codewithgpu.com/i/comfyanonymous/ComfyUI/ComfyUI_2024)。
- **一键创建**: 点击页面右侧的 **`AutoDL创建实例`** 按钮。
> <img src="https://raw.githubusercontent.com/NEKOparapa/ReaDreamAI/main/resource/comfyui云端教程/克隆实例.png">

- **启动实例**: 在跳转后的页面中，点击 **`立即创建`** 并 **`开机`**。系统会自动进入控制台页面，等待实例启动完成。

### 3. 配置 ComfyUI 环境

- **进入 JupyterLab**: 在控制台的“容器实例”区域，找到你创建的实例，点击快捷工具中的 **`JupyterLab`** 入口。
> <img src="https://raw.githubusercontent.com/NEKOparapa/ReaDreamAI/main/resource/comfyui云端教程/工具入口.png">

- **运行启动脚本**:
    1. 在新打开的 JupyterLab 页面中，系统会默认打开 `LaunchTool.ipynb`。
    2. 选中第一个代码单元格，点击页面上方的 **`运行`** (▶️) 按钮。
    3. 接着选中并运行第二个代码单元格（启动 ComfyUI 的代码）。
> <img src="https://raw.githubusercontent.com/NEKOparapa/ReaDreamAI/main/resource/comfyui云端教程/运行启动脚本.png">

- **确认启动**: 当日志中出现以下信息时，表示 ComfyUI 已成功启动：
  ```
  To see the GUI go to: http://127.0.0.1:6006
  ```

### 4. 下载 Wan 2.2 模型

- **打开工具箱**:
    1. 在 JupyterLab 页面上方，切换到 **`工具箱.ipynb`** 标签页。
    2. 选中并 **`运行`** (▶️) 以下代码来启动下载工具 UI：
       ```python
       import os
       os.chdir("/root/LaunchTool311")
       %run to_tool_box
       ```
> <img src="https://raw.githubusercontent.com/NEKOparapa/ReaDreamAI/main/resource/comfyui云端教程/工具箱.png">

- **使用下载器**:
    1. 在运行后出现的 UI 界面中，点击 **`下载器`**。
    2. 选择 **`Autodl-Force`** 社区模型下载。
    3. 根据下表，分次填入模型链接和对应的下载路径，并点击 **`下载`** 按钮。

| 模型类型       | 下载链接                                                                 | 下载到     | 文件数量 |
|----------------|--------------------------------------------------------------------------|--------------|----------|
| **检查点**     | `nahz202/Wan_2.2_Repackaged/wan2.2_i2v_high_noise_14B_fp8_scaled.safetensors`<br>`nahz202/Wan_2.2_Repackaged/wan2.2_i2v_low_noise_14B_fp8_scaled.safetensors` | `checkpoints模型` | 2 个     |
| **文本编码器** | `nahz202/Wan_2.2_Repackaged/umt5_xxl_fp8_e4m3fn_scaled.safetensors`      | `text_encoders模型` | 1 个     |
| **VAE**        | `nahz202/Wan_2.2_Repackaged/wan_2.1_vae.safetensors`                      | `vae模型`        | 1 个     |
| **LoRA**       | `nahz202/Wan_2.2_Repackaged/wan2.2_i2v_lightx2v_4steps_lora_v1_high_noise.safetensors`<br>`nahz202/Wan_2.2_Repackaged/wan2.2_i2v_lightx2v_4steps_lora_v1_low_noise.safetensors` | `LoRA`       | 2 个     |

> **注意**: Checkpoints 和 LoRA 模型包含多个文件，请确保将两个链接都填入下载框中（换行分隔）。

### 5. 访问 ComfyUI 界面

推荐使用 AutoDL 官方提供的 SSH 工具，此方法无需手动配置，最为便捷。

- **下载工具**:
    - **官方链接**: [点击下载 AutoDL-SSH-Tools.zip](https://autodl-public.ks3-cn-beijing.ksyuncs.com/tool/AutoDL-SSH-Tools.zip)
- **使用方法 (仅限 Windows)**:
    1. 下载后解压文件。
    2. 双击运行 `AutoDL.exe`。
    3. 工具会自动完成 SSH 隧道配置。
    4. 此时，在浏览器中访问 `http://127.0.0.1:6006` 即可打开 ComfyUI 界面。

🎉 恭喜！现在你可以开始使用 ComfyUI 和 Wan 2.2 模型进行创作了。