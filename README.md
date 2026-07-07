# Rain Blog

A static GitHub Pages blog for learning notes about Linux, embedded systems, and software engineering.

## Local preview

Open `index.html` directly in a browser, or run a simple local server from the repository root:

```sh
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Publish on GitHub Pages

1. Push this repository to GitHub.
2. Open the repository settings.
3. Go to **Pages**.
4. Set **Source** to **Deploy from a branch**.
5. Select branch `main` and folder `/root`.
6. Save.

The first rendered post is available at:

```text
posts/my-first-character-device-in-linux.html
```
