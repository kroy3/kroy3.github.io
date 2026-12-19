# kroy3.github.io

Personal site of Kushal Raj Roy: single-nucleus genomics of the inner ear, machine learning, deep learning and agentic AI.

Live at **https://kroy3.github.io**

## Deploy

1. On GitHub, create a new public repository named exactly `kroy3.github.io` (it must match the username).
2. Upload `index.html` and this `README.md` to the root of the `main` branch.
3. Go to Settings, then Pages. Under "Build and deployment", set Source to "Deploy from a branch", branch `main`, folder `/ (root)`.
4. Wait about a minute, then open https://kroy3.github.io

From a terminal instead:

```bash
git clone https://github.com/kroy3/kroy3.github.io.git
cd kroy3.github.io
cp /path/to/index.html /path/to/README.md .
git add index.html README.md
git commit -m "Add personal site"
git push origin main
```

## Editing

Everything lives in one file, `index.html`: styles in the `<style>` block, content in plain HTML sections, and the animated header in the `<script>` block at the bottom.

| Section | Find it by searching for |
|---|---|
| Hero intro and badges | `class="lede"` |
| Story chapters | `id="story"` (each chapter is one `class="chapter"` block) |
| Featured and full publications | `id="research"` |
| Skill tree | `id="skills"` (each skill is one `class="node"` line) |
| Open-source contributions | `id="open-source"` |
| Education timeline | `id="path"` |
| Contact links | `id="contact"` |

The profile photo is pulled from your GitHub avatar (`https://github.com/kroy3.png`). To use a different photo, add `avatar.jpg` to the repo and change the `src` of the `<img class="avatar">` tag.

Skill levels follow one rule: `●●●` means shipped, merged or published; `●●○` used in research; `●○○` learning now. Keep every node tied to evidence.
