[![AUK - Audio Editing](https://getgoingfast.pro/assets/images/auk.png)](https://getgoingfast.pro/tools/auk/)

# AUK - Audio Editing

Generate speech and edit audio locally with [Tencent AuK](https://github.com/Tencent-Hunyuan/AuK). The GUI adapts the upstream Gradio demo. See LICENSE-AuK. The engine and examples come from the upstream release. The weights and Qwen processor are subject to their publishers’ terms.

## Manual Windows installation

Install Python 3.10 and an NVIDIA driver compatible with CUDA 12.8. Download and extract the source. In Command Prompt, enter the project directory and run each line separately.

    py -3.10 -m venv .venv
    .venv\Scripts\python.exe -m pip install torch==2.7.1 torchvision==0.22.1 torchaudio==2.7.1 --index-url https://download.pytorch.org/whl/cu128
    .venv\Scripts\python.exe -m pip install -r requirements.txt
    .venv\Scripts\python.exe app.py

Select Flash or Base and download the model in Settings. Flash uses four steps. Base exposes step and guidance controls. For local speech generation, enter the words to speak as part of the instruction and choose a duration. Use Ctrl+Enter or Generate. Optional Prompt Enhancer sends data to external providers. Only enable it for content you have permission to share. Leave it off to keep the workflow local. For lower memory use, enable CPU offload. Use only voices and audio you are authorized to use.
