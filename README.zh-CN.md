# 圆头猫爹 Codex 宠物

[English](README.md) | [简体中文](README.zh-CN.md)

一个受网络猫咪形象 **圆头猫爹** 启发、为 Codex Desktop 制作的原创二创宠物。它保留了眯眼、飞机耳、狐疑审视和标志性哈气等视觉语言，但没有直接复制现有表情包图片。

> 这是社区自制的自定义宠物，并非 OpenAI 官方素材，也不代表 OpenAI 或原猫咪发布者。

## 动画展示

<table>
  <tr>
    <td align="center"><img src="previews/idle.gif" width="160" alt="待机动画"><br><b>待机</b><br>安静眯眼和呼吸</td>
    <td align="center"><img src="previews/running-right.gif" width="160" alt="向右跑动动画"><br><b>向右跑动</b><br>向右移动</td>
    <td align="center"><img src="previews/running-left.gif" width="160" alt="向左跑动动画"><br><b>向左跑动</b><br>向左移动</td>
  </tr>
  <tr>
    <td align="center"><img src="previews/waving.gif" width="160" alt="挥手动画"><br><b>挥手</b><br>不太情愿地抬爪打招呼</td>
    <td align="center"><img src="previews/jumping.gif" width="160" alt="跳跃动画"><br><b>跳跃</b><br>紧凑的纵向弹跳</td>
    <td align="center"><img src="previews/failed.gif" width="160" alt="报错动画"><br><b>报错</b><br>连贯的单次哈气反应</td>
  </tr>
  <tr>
    <td align="center"><img src="previews/waiting.gif" width="160" alt="等待动画"><br><b>等待输入</b><br>不耐烦地催你回应</td>
    <td align="center"><img src="previews/running.gif" width="160" alt="任务执行动画"><br><b>执行任务</b><br>平稳的抬爪工作循环</td>
    <td align="center"><img src="previews/review.gif" width="160" alt="审查动画"><br><b>审查</b><br>狐疑地检查结果</td>
  </tr>
</table>

以上 GIF 均从 [Codex Pets 上已发布的圆头猫爹](https://codex-pets.net/#/pets/yuantou-maodie) 导出，使用的正是本仓库中经过校验的同一份精灵图。

`running` 和 `failed` 两行采用幅度较小、前后连贯的动作，因为播放时序由 Codex 客户端控制，目前无法通过自定义 `pet.json` 修改各状态的帧时长。

## 完整图集预览

![完整 8 × 11 图集预览](previews/contact-sheet.png)

最后两行是顺时针排列的 16 个视线方向：

<table>
  <tr>
    <td align="center"><img src="previews/look-right-side.gif" width="160" alt="右半圈视线动画"><br><b>右半圈</b><br>顺时针八个方向</td>
    <td align="center"><img src="previews/look-left-side.gif" width="160" alt="左半圈视线动画"><br><b>左半圈</b><br>顺时针八个方向</td>
  </tr>
</table>

![16 个视线方向](previews/look-directions.png)

## 安装

### macOS 和 Linux

克隆或下载本仓库，然后复制两个宠物文件：

```bash
mkdir -p ~/.codex/pets/yuantou-maodie
cp pet.json spritesheet.webp ~/.codex/pets/yuantou-maodie/
```

### Windows PowerShell

```powershell
$dest = "$HOME\.codex\pets\yuantou-maodie"
New-Item -ItemType Directory -Force -Path $dest | Out-Null
Copy-Item pet.json, spritesheet.webp -Destination $dest
```

打开 Codex Desktop，在宠物选择器中选择 **圆头猫爹**。如果仍显示旧版本，请重新选择一次宠物或重启 Codex。

安装目录应为：

```text
~/.codex/pets/yuantou-maodie/
├── pet.json
└── spritesheet.webp
```

## Codex 宠物格式

本仓库使用 Codex 宠物精灵图协议 v2：

| 属性 | 数值 |
| --- | --- |
| 图集 | `spritesheet.webp` |
| 尺寸 | `1536 × 2288` |
| 网格 | `8 × 11` |
| 单元格 | `192 × 208` |
| 色彩模式 | 带透明通道的 RGBA |
| 清单版本 | `spriteVersionNumber: 2` |

| 行 | 状态 | 帧数 |
| ---: | --- | ---: |
| 0 | 待机 | 6 |
| 1 | 向右跑动 | 8 |
| 2 | 向左跑动 | 8 |
| 3 | 挥手 | 4 |
| 4 | 跳跃 | 5 |
| 5 | 报错 | 8 |
| 6 | 等待用户输入 | 6 |
| 7 | 执行任务（`running`） | 6 |
| 8 | 审查结果 | 6 |
| 9–10 | 顺时针 16 个视线方向 | 16 |

清单内容：

```json
{
  "id": "yuantou-maodie",
  "displayName": "圆头猫爹",
  "description": "一只眯眼、飞机耳、白脸橘斑、脾气暴躁却极具喜感的圆头橘猫 Codex 伙伴。",
  "spriteVersionNumber": 2,
  "spritesheetPath": "spritesheet.webp"
}
```

## 仓库结构

```text
.
├── README.md
├── README.zh-CN.md
├── SHA256SUMS
├── pet.json
├── spritesheet.webp
└── previews/
    ├── contact-sheet.png
    ├── look-directions.png
    └── *.gif
```

## 校验结果

- v2 图集尺寸与网格：通过
- 透明通道与色键清理：通过
- 标准动画行检查：0 错误、0 警告
- 四个基准方向与 16 方向视觉检查：通过
- SHA-256：`df763d0fab920dc8ef0ae439ebc84d9144e46af80c23f0faf6cdbb0c9f8c5753`

## 灵感来源与制作说明

角色灵感来自[圆头猫爹](https://zh.wikipedia.org/wiki/%E5%9C%86%E5%A4%B4%E7%8C%AB%E7%88%B9)。本仓库中的精灵图是原创二创形象，通过 OpenAI 图像生成进行创作和修整，再使用确定性的精灵图流程完成组装与质量检查。仓库不包含任何原始表情包图片。

## 许可协议

当前尚未指定许可协议。请勿默认这些素材可以转载或用于商业用途；公开发布仓库前，请选择并添加合适的许可协议。
