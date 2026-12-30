# Running CardioScreen AI in a cloud sandbox

CodeSandbox has two kinds of environments. Only one can run this project:

| Kind | URL looks like | Runs Python? |
|---|---|---|
| Browser "Sandbox" (Nodebox) | `codesandbox.io/p/sandbox/github/...` | **No** (JavaScript only) |
| **Devbox** (Linux container) | `codesandbox.io/p/github/Gethubsathvik/CardioScreen_AI` or *Import repository* | **Yes** |

## Steps
1. CodeSandbox dashboard -> **Create** -> **Import repository** -> `Gethubsathvik/CardioScreen_AI` (branch `main`).
2. `.codesandbox/tasks.json` installs the dependencies and starts the server on port 8000.
3. Open the **CardioScreen AI** preview. The first start trains the model (about 15 s), so wait for the page to load.

## Any other devcontainer host (GitHub Codespaces, VS Code Dev Containers)
`.devcontainer/devcontainer.json` uses Python 3.11 and forwards port 8000. Then run:
```
pip install -r requirements.txt
python -m cardioscreen serve --host 0.0.0.0 --port 8000
```
