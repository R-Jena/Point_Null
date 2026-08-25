# Contributing to Point_Null

Contributions, bug fixes, and gameplay improvements are welcome.

## Setup

```bash
git clone [https://github.com/](https://github.com/)<your-username>/Point_Null.git
cd Point_Null
pip install -r requirements.txt
python main.py
```

For WebAssembly testing via Pygbag:

```bash
pip install pygbag
pygbag .
```

## Guidelines

- Follow **PEP 8** and keep changes scoped to `entities/`, `systems/`, or `settings.py`.
- Keep the game loop Pygbag/WebAssembly-safe (no blocking calls like `time.sleep()`; preserve `asyncio`).
- Avoid adding unnecessary dependencies to `requirements.txt`.
- Use conventional commit messages (`feat:`, `fix:`, `refactor:`, `docs:`, `chore:`).

## Pull Requests

1. Branch off `main` (`git checkout -b feat/your-change`).
2. Verify the build runs cleanly both locally and in Pygbag.
3. Open a Pull Request with a concise summary of the change.

## License

Contributions are submitted under the terms of the [LICENSE](LICENSE) file.
