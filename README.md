# Anima Notebook Template

Google Colab notebook template for installing and running ComfyUI with CircleStone Labs Anima.

## What This Notebook Does

- Checks the Colab Python, PyTorch, CUDA, and GPU environment.
- Optionally mounts Google Drive for persistent models and outputs.
- Installs ComfyUI, ComfyUI Manager, and optional custom nodes.
- Creates or links common ComfyUI model directories.
- Downloads the Anima model files from Hugging Face.
- Starts ComfyUI and prints access links for Colab Proxy and LocalTunnel.

## How To Use

1. Open `ComfyUI_Colab.ipynb` in Google Colab.
2. Choose a GPU runtime from `Runtime > Change runtime type`.
3. Run the cells from top to bottom.
4. If Hugging Face requires authentication, add `HF_TOKEN` in Colab Secrets before running the model download cell.
5. Open the printed Colab Proxy or LocalTunnel URL after the startup cell finishes.

## Notes

- The Anima model is distributed under a non-commercial license. Review and accept the Hugging Face license terms before downloading.
- Google Drive is optional, but recommended if you want models and outputs to survive Colab runtime resets.
- LocalTunnel may ask for a password. Use the `LocalTunnel password` printed by the startup cell.

## Privacy Before Sharing

Before publishing or sharing a modified notebook, clear all cell outputs and execution metadata. Runtime outputs can contain temporary access URLs, LocalTunnel passwords, Colab execution metadata, and account-related traces.