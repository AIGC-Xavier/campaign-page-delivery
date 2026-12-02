# 活动页设计与交付 Skill

给 Codex 用的活动页工作流。适用于首屏 KV、楼层底图、优惠券、排行榜、邀请好友、投放资源位，以及改稿、切图和上线验收。以当期确认文案、品牌素材和后台模板为依据。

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
