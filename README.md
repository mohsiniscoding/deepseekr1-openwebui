# DeepSeek R1 on Modal with Open WebUI

Run a private DeepSeek R1 chat on a cloud GPU with one command. A single Modal function starts [Ollama](https://ollama.com/), pulls the DeepSeek R1 model you picked, and serves [Open WebUI](https://github.com/open-webui/open-webui) in front of it on a public Modal URL.

Written in January 2025, shortly after DeepSeek R1 was released.

## How it works

Everything lives in [`handler.py`](handler.py), about 100 lines:

```
modal serve handler.py
        │
        ▼
Modal container (Debian slim, Python 3.11, GPU attached)
  1. ollama serve              background process
  2. ollama pull <MODEL>       saved to a persistent Modal Volume
  3. open-webui serve          exposed on port 8080 as a Modal web server
```

- **Model cache on a Modal Volume.** Ollama's model directory is mounted on a named volume, so the multi-gigabyte download happens once and later cold starts reuse it.
- **GPU chosen per model.** A `DEEPSEEK_R1_MODELS` mapping pairs each model tag with a Modal GPU config. Changing the `MODEL` constant changes both the model and the hardware.
- **One warm container.** The function keeps one container warm and caps concurrency at one container, so the chat UI and its state stay on a single machine.
- **Long startup allowance.** The web server waits up to 20 minutes for the first model pull before Modal considers the start failed.

## Models and GPUs

| Model tag | Download size | GPU in the mapping | Status |
|---|---|---|---|
| `deepseek-r1:1.5b` | ~1.1 GB | T4 | Fits |
| `deepseek-r1:7b` | ~4.7 GB | T4 | Fits |
| `deepseek-r1:8b` | ~4.9 GB | T4 | Fits |
| `deepseek-r1:14b` (default) | ~9 GB | T4 | Fits |
| `deepseek-r1:32b` | ~20 GB | T4 | Larger than a T4's 16 GB of VRAM. Pick a bigger GPU. |
| `deepseek-r1:70b` | ~43 GB | 2x A100 80 GB | Fits |
| `deepseek-r1:671b` | ~404 GB | T4 (placeholder) | Not configured. Needs a multi-GPU setup. |

The 32b and 671b rows are placeholders in the mapping. Set a suitable GPU for them before deploying.

## Deploy

You need a [Modal](https://modal.com/) account.

1. Clone the repository.

   ```bash
   git clone https://github.com/mohsiniscoding/deepseekr1-openwebui.git
   cd deepseekr1-openwebui
   ```

2. Install the Modal client and log in. The script was written against Modal `0.72`, so pin that version. Newer clients have renamed some of the options it uses.

   ```bash
   pip install modal==0.72.53
   modal token new
   ```

3. Create the secret the app expects. It is passed to Open WebUI as environment variables, so put any Open WebUI settings you want in it.

   ```bash
   modal secret create open-webui-secrets WEBUI_NAME="DeepSeek R1"
   ```

4. Pick a model by editing the `MODEL` constant in `handler.py`. It must be a key of `DEEPSEEK_R1_MODELS`.

5. Start it.

   ```bash
   modal serve handler.py    # temporary, stops when you exit
   modal deploy handler.py   # stays up
   ```

Modal prints a public URL. The page becomes reachable once the model pull has finished and Open WebUI has started. The first account you create in Open WebUI becomes its admin.

## Cost warning

The function keeps one GPU container warm, which means you are billed for that GPU for as long as the app is deployed. Stop it when you are done:

```bash
modal app stop deepseekr1-openwebui-app
```

## Troubleshooting

- **Ollama is not ready when the pull starts.** The script waits 5 seconds after `ollama serve`. Increase the `time.sleep()` in `handler.py` if the pull fails immediately.
- **Out-of-memory errors or very slow answers.** The model does not fit the GPU. Use a smaller model or a larger GPU in the mapping.
- **`Secret not found`.** Create `open-webui-secrets` as shown in step 3.

## Limitations

- Open WebUI's own data (accounts, chat history) is stored inside the container and is lost when the container is replaced. Only the model files are on the persistent volume.
- No GPU config has been worked out for the 32b and 671b models.
- `requirements.txt` is a full pinned environment for Open WebUI `0.5.7`, which makes the first image build slow.

## License

[MIT](LICENSE)
