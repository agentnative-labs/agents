---
name: codex-image
description: "Use when the user asks to generate an image with the Codex CLI on their ChatGPT plan, or names codex-image."
---

# Codex Image

Generate an image file with the Codex CLI's built-in image generation. It runs on the user's ChatGPT plan, so no API key is involved.

Every run spends plan allowance: run it only when the user asked for an image, and once per image.

Run from the project directory, with PROMPT and OUT replaced:

```sh
codex exec --sandbox workspace-write --skip-git-repo-check -C "$PWD" \
  "Generate one image with your image generation tool: PROMPT. Save it as OUT in the current directory. Do not run any other commands beyond what is needed to save the file. Reply with the path of the saved file."
```

Rules:
- PROMPT and OUT go inside a double quoted shell argument. Escape every backslash, double quote, dollar sign and backtick in them with a backslash, so the shell passes them through unchanged.
- If `codex` is not on PATH, use the binary bundled with the ChatGPT desktop app: `/Applications/ChatGPT.app/Contents/Resources/codex-cli/bin/codex`.
- Codex must be signed in with ChatGPT. `codex login status` prints `Logged in using ChatGPT` when it is. If it is not, stop and tell the user to run `codex login`.
- OUT is a file name or a path relative to the current directory, ending in `.png`. Do not overwrite an existing file unless the user asked for that.
- There is no size parameter. Put the shape into PROMPT in words (square, portrait, landscape). The default output is 1536x1024.
- A run takes about 20 seconds. Set the shell tool's timeout for this command to 300 seconds; a shorter default would kill a slow run after its allowance is spent.
- Afterwards check that OUT exists and report its path. When OUT existed before the run, also check that its modification time changed. If the check fails, report what Codex printed and do not retry on your own.
- Codex keeps a second copy of every image under `~/.codex/generated_images/`. Leave it there.

Measured with codex-cli 0.179.0-alpha.5.1.
