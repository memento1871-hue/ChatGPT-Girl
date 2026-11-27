# ChatGPT Girl

[中文](#中文) · [English](#english)

## 中文

**ChatGPT Girl** 是一款非官方的 ChatGPT 动画桌宠。我们把社区里的白龙 GPT 娘做成了 Q 版，保留白发、龙角、龙翼和六环发饰，并为她制作了待机、跑步、挥手等动作。

### 免费领养

1. 打开 [ChatGPT Girl 领养页](https://chatgpt.com/s/sharepet_6b09bf6b177481919543cf62cfaf1da5)。
2. 如果页面显示 **Log in to adopt**，先登录 ChatGPT，再按页面提示领养。
3. 在网页版 ChatGPT 打开 **设置 → 个性化 → 宠物 → 选择宠物**，选中 **ChatGPT Girl**。

领养免费，无需克隆仓库或安装依赖。宠物功能须在你的账号和工作区可用；以上是网页版的步骤，并不保证同步到桌面客户端。不同客户端的用法见 [ChatGPT 宠物指南](https://learn.chatgpt.com/docs/pets)。

### 从安装包安装

1. 解压 `ChatGPT-Girl.zip`。支持 v2 的客户端选 [`install/v2/chatgpt-girl/`](install/v2/chatgpt-girl/)，如不识别 v2，改用 [`install/v1/chatgpt-girl/`](install/v1/chatgpt-girl/)。
2. 整个 `chatgpt-girl` 文件夹放进本地 Codex 的宠物目录，不要只复制图片。Windows 默认是 `%USERPROFILE%\.codex\pets\`，macOS / Linux 默认是 `~/.codex/pets/`。如果设置了 `CODEX_HOME`，以其下的 `pets` 目录为准。只装一个版本，不要把两套文件混放。
3. 在桌面应用打开 **设置 → 宠物 → Refresh（刷新）**，选择 **ChatGPT Girl**，输入 `/pet` 显示。兼容的 Codex CLI 可用 `/pets` 选择。

网页版若提供 **Upload pet（上传宠物）**，可解压后单独上传 v1 目录中的 `spritesheet.webp`，不用上传整个 ZIP。v1 有 57 张动作帧；v2 另有 16 张视线方向帧，客户端未必会播放方向动作。参见 [Codex 本地宠物包格式](https://github.com/openai/skills/blob/main/skills/.curated/hatch-pet/references/codex-pet-contract.md)。

### 逐帧图片

- [`frames/native/`](frames/native/)：当前发布版拆出的全部 **73 张**透明 PNG，原生 **192 × 208**，包括 **9 种动作的 57 帧**和 **16 张视线方向帧**。
- [`frames/large/`](frames/large/)：同一批帧的 **960 × 1040** 大图，按原帧放大 5 倍，便于查看。它们不是高清原稿，也不参与安装。
- [`frames/index.json`](frames/index.json)：帧序、方向角度与精灵图坐标。[动图预览](preview/motion.gif) · [文件校验值](SHA256SUMS.txt)

### 署名与使用

- **角色原设：ZipZipPipe**，见 [Pixiv《AI娘化》第 4 张](https://www.pixiv.net/artworks/148186519)和 [B 站《大AI和小AI们》约 00:23](https://www.bilibili.com/video/BV1tE9XBbErS/?t=23)。
- 本项目是基于该形象制作的 Q 版动画二创，并非 OpenAI 官方作品，也不代表 OpenAI 背书。
- 免费领养，限非商业用途。分享时请保留原设署名和作品链接。本 README 不授予原角色、美术素材或商标的额外权利。

## English

**ChatGPT Girl** is an unofficial animated pet for ChatGPT. It adapts the community’s white dragon girl into a chibi companion, keeping her white hair, horns, wings, and six-loop hair ornament. She can idle, run, and wave, among other animations.

### Adopt for free

1. Open the [ChatGPT Girl adoption page](https://chatgpt.com/s/sharepet_6b09bf6b177481919543cf62cfaf1da5).
2. If you see **Log in to adopt**, sign in to ChatGPT, then follow the on-page prompt to adopt the pet.
3. On ChatGPT web, go to **Settings → Personalization → Pet → Select pet** and choose **ChatGPT Girl**.

Adoption is free. You do not need to clone this repository or install any dependencies. Pets must be available for your account and workspace. These are web instructions and do not guarantee desktop sync. See the [ChatGPT Pets guide](https://learn.chatgpt.com/docs/pets) for client-specific instructions.

### Install from the ZIP

1. Unzip `ChatGPT-Girl.zip`. Pick [`install/v2/chatgpt-girl/`](install/v2/chatgpt-girl/) for a v2-capable client, or [`install/v1/chatgpt-girl/`](install/v1/chatgpt-girl/) if the client does not recognize v2.
2. Copy the entire `chatgpt-girl` folder to your local Codex pets folder, not just the image. The default is `%USERPROFILE%\.codex\pets\` on Windows or `~/.codex/pets/` on macOS / Linux. If you set `CODEX_HOME`, use its `pets` subfolder. Install only one version and keep its files together.
3. In the desktop app, open **Settings → Pets → Refresh**, select **ChatGPT Girl**, then enter `/pet` to show her. In compatible versions of the Codex CLI, use `/pets` to select her.

If **Upload pet** is available on ChatGPT web, upload only the v1 `spritesheet.webp` from the extracted ZIP. The v1 sheet has 57 animation frames. V2 adds 16 look-direction frames; not every client plays the direction frames. See the [Codex local pet package format](https://github.com/openai/skills/blob/main/skills/.curated/hatch-pet/references/codex-pet-contract.md).

### Frame images

- [`frames/native/`](frames/native/): all **73** transparent PNGs from the installed release at **192 × 208**: **57 frames across nine animation states**, plus **16 look-direction frames**.
- [`frames/large/`](frames/large/): the same frames at **960 × 1040**, enlarged 5× for inspection. These are not original high-resolution production art and are not used for installation.
- [`frames/index.json`](frames/index.json): frame order, look angles, and atlas coordinates. [Animated preview](preview/motion.gif) · [File checksums](SHA256SUMS.txt)

### Credits and use

- **Original character design: ZipZipPipe.** See [*AI Gijinka* on Pixiv, image 4](https://www.pixiv.net/artworks/148186519) and [*大AI和小AI们* on Bilibili, around 00:23](https://www.bilibili.com/video/BV1tE9XBbErS/?t=23).
- This chibi animation is a fan adaptation. It is not an official OpenAI release and is not endorsed by OpenAI.
- Free to adopt for noncommercial use. If you share it, please preserve the original design credit and source links. This README grants no additional rights to the original character, artwork, or trademarks.
