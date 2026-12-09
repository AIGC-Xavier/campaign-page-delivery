# 活动页设计与交付 Skill

给 Codex 用的活动页工作流。适用于首屏 KV、楼层底图、优惠券、排行榜、邀请好友、投放资源位，以及改稿、切图和上线验收。以当期确认文案、品牌素材和后台模板为依据。

仓库采用 `skills/campaign-page-delivery/` 的嵌套结构是有意的：技能就放在 `skills/` 目录下，安装时直接把这个子目录复制到 Codex 的 skills 目录即可。

## 安装

有 Git 的话，直接复制下面的命令。也可以在仓库首页选 **Code → Download ZIP**，解压后在终端进入解压目录，再跳过命令里的前两行。

### macOS / Linux

```bash
git clone https://github.com/AIGC-Xavier/campaign-page-delivery.git
cd campaign-page-delivery
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
cp -R skills/campaign-page-delivery "${CODEX_HOME:-$HOME/.codex}/skills/"
```

### Windows PowerShell

```powershell
git clone https://github.com/AIGC-Xavier/campaign-page-delivery.git
Set-Location campaign-page-delivery
$skillRoot = if ($env:CODEX_HOME) { Join-Path $env:CODEX_HOME 'skills' } else { Join-Path $HOME '.codex/skills' }
New-Item -ItemType Directory -Force -Path $skillRoot | Out-Null
Copy-Item -Recurse -Force -Path 'skills/campaign-page-delivery' -Destination $skillRoot
```

### Claude Code

```bash
mkdir -p "$HOME/.claude/skills"
git clone https://github.com/AIGC-Xavier/campaign-page-delivery.git /tmp/campaign-page-delivery
cp -R /tmp/campaign-page-delivery/skills/campaign-page-delivery "$HOME/.claude/skills/campaign-page-delivery"
```

安装后输入 `/campaign-page-delivery` 即可调用，技能会在本机的各个项目中可用，详见 [Claude Code 技能文档](https://code.claude.com/docs/en/skills)。下方示例采用 Codex 的 `$campaign-page-delivery` 写法，在 Claude Code 中改用 `/campaign-page-delivery` 即可。

打开 Codex，在对话里输入 `$campaign-page-delivery`。如果技能列表尚未刷新，重启 Codex。

## 调用示例

根据任务附上运营确认稿、后台模板、KV 或设计稿。下面的提示词可以直接复制。

```text
用 $campaign-page-delivery 按这份运营确认稿和后台模板，检查 PC 和移动端活动页的中英文文案、切图和系统按钮留位。
```

```text
用 $campaign-page-delivery 根据这个 KV 试做一个优惠券楼层。只做标题区和券面，金额先占位。
```

[技能说明](skills/campaign-page-delivery/SKILL.md) · [交付与联调清单](skills/campaign-page-delivery/references/delivery-checklist.md)

---

# English

# Campaign page design & delivery skill

A campaign-page workflow for Codex. It covers first-screen KV (key visuals), floor banners, coupons, leaderboards, invite-a-friend, ad placements, as well as revisions, image slicing and launch acceptance. It works from the confirmed copy, brand assets and backend templates for the current campaign.

The repository intentionally keeps the skill nested under `skills/campaign-page-delivery/`, so it can be copied as-is into the Codex skills directory during installation.

## Installation

If you have Git, copy the commands below. You can also go to the repository homepage and choose **Code → Download ZIP**, unzip it, open a terminal in the unzipped directory, and skip the first two lines of the commands.

### macOS / Linux

```bash
git clone https://github.com/AIGC-Xavier/campaign-page-delivery.git
cd campaign-page-delivery
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
cp -R skills/campaign-page-delivery "${CODEX_HOME:-$HOME/.codex}/skills/"
```

### Windows PowerShell

```powershell
git clone https://github.com/AIGC-Xavier/campaign-page-delivery.git
Set-Location campaign-page-delivery
$skillRoot = if ($env:CODEX_HOME) { Join-Path $env:CODEX_HOME 'skills' } else { Join-Path $HOME '.codex/skills' }
New-Item -ItemType Directory -Force -Path $skillRoot | Out-Null
Copy-Item -Recurse -Force -Path 'skills/campaign-page-delivery' -Destination $skillRoot
```

### Claude Code

```bash
mkdir -p "$HOME/.claude/skills"
git clone https://github.com/AIGC-Xavier/campaign-page-delivery.git /tmp/campaign-page-delivery
cp -R /tmp/campaign-page-delivery/skills/campaign-page-delivery "$HOME/.claude/skills/campaign-page-delivery"
```

After installation, type `/campaign-page-delivery` to invoke it. The skill is available across projects on this machine; see the [Claude Code skills documentation](https://code.claude.com/docs/en/skills). The examples below use Codex's `$campaign-page-delivery` form; in Claude Code, use `/campaign-page-delivery` instead.

Open Codex and type `$campaign-page-delivery` in a conversation. If the skill list has not refreshed yet, restart Codex.

## Example requests

Attach the operations-confirmed draft, backend template, KV or design mockup for the task. The prompts below can be copied directly.

```text
Use $campaign-page-delivery with this operations-confirmed draft and backend template to check the Chinese and English copy, sliced images and system-button spacing on the PC and mobile campaign pages.
```

```text
Use $campaign-page-delivery to try a coupon floor from this KV. Title area and coupon face only; amounts are placeholders for now.
```

[Skill guide](skills/campaign-page-delivery/SKILL.md) · [Delivery & integration checklist](skills/campaign-page-delivery/references/delivery-checklist.md)
