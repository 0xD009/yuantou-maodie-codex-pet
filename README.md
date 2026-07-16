# Yuantou Maodie — Codex Pet

[English](README.md) | [简体中文](README.zh-CN.md)

An original, transformative Codex Desktop pet inspired by the round-headed orange-and-white meme cat known as **圆头猫爹**. It keeps the signature squint, airplane ears, suspicious stare, and one carefully paced hiss—without copying an existing meme image.

> This is a community-made custom pet. It is not an official OpenAI asset and is not affiliated with OpenAI or the original cat's uploader.

## Animation gallery

<table>
  <tr>
    <td align="center"><img src="previews/idle.gif" width="160" alt="Idle animation"><br><b>Idle</b><br>Quiet squint and breathing</td>
    <td align="center"><img src="previews/running-right.gif" width="160" alt="Running right animation"><br><b>Run right</b><br>Directional movement</td>
    <td align="center"><img src="previews/running-left.gif" width="160" alt="Running left animation"><br><b>Run left</b><br>Directional movement</td>
  </tr>
  <tr>
    <td align="center"><img src="previews/waving.gif" width="160" alt="Waving animation"><br><b>Wave</b><br>Reluctant paw greeting</td>
    <td align="center"><img src="previews/jumping.gif" width="160" alt="Jumping animation"><br><b>Jump</b><br>Compact vertical bounce</td>
    <td align="center"><img src="previews/failed.gif" width="160" alt="Failed animation"><br><b>Failed</b><br>Smooth, single hiss reaction</td>
  </tr>
  <tr>
    <td align="center"><img src="previews/waiting.gif" width="160" alt="Waiting animation"><br><b>Waiting</b><br>Impatient request for input</td>
    <td align="center"><img src="previews/running.gif" width="160" alt="Active task animation"><br><b>Active task</b><br>Calm paw-lift work loop</td>
    <td align="center"><img src="previews/review.gif" width="160" alt="Review animation"><br><b>Review</b><br>Suspicious inspection</td>
  </tr>
</table>

The GIFs above are exported from the published pet on [Codex Pets](https://codex-pets.net/#/pets/yuantou-maodie), using the same verified spritesheet included in this repository.

The `running` and `failed` rows use restrained, connected motion because Codex controls their playback timing. Custom `pet.json` files currently cannot override per-state frame durations.

## Full sprite preview

![Complete 8 by 11 contact sheet](previews/contact-sheet.png)

The last two rows contain the 16 clockwise look directions:

<table>
  <tr>
    <td align="center"><img src="previews/look-right-side.gif" width="160" alt="Right-side look directions"><br><b>Right side</b><br>Eight clockwise directions</td>
    <td align="center"><img src="previews/look-left-side.gif" width="160" alt="Left-side look directions"><br><b>Left side</b><br>Eight clockwise directions</td>
  </tr>
</table>

![Sixteen look directions](previews/look-directions.png)

## Install

### macOS and Linux

Clone or download this repository, then copy the two pet files:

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

Open Codex Desktop and select **圆头猫爹** from the pet picker. If an older version is cached, select the pet again or restart Codex.

The installed folder must look like this:

```text
~/.codex/pets/yuantou-maodie/
├── pet.json
└── spritesheet.webp
```

## Codex pet format

This repository uses the Codex pet sprite contract v2:

| Property | Value |
| --- | --- |
| Atlas | `spritesheet.webp` |
| Dimensions | `1536 × 2288` |
| Grid | `8 × 11` |
| Cell size | `192 × 208` |
| Color mode | RGBA with transparency |
| Manifest version | `spriteVersionNumber: 2` |

| Row | State | Frames |
| ---: | --- | ---: |
| 0 | Idle | 6 |
| 1 | Running right | 8 |
| 2 | Running left | 8 |
| 3 | Waving | 4 |
| 4 | Jumping | 5 |
| 5 | Failed | 8 |
| 6 | Waiting for input | 6 |
| 7 | Active task (`running`) | 6 |
| 8 | Review | 6 |
| 9–10 | 16 clockwise look directions | 16 |

Manifest:

```json
{
  "id": "yuantou-maodie",
  "displayName": "圆头猫爹",
  "description": "一只眯眼、飞机耳、白脸橘斑、脾气暴躁却极具喜感的圆头橘猫 Codex 伙伴。",
  "spriteVersionNumber": 2,
  "spritesheetPath": "spritesheet.webp"
}
```

## Repository layout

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

## Validation

- V2 atlas geometry: passed
- Transparency and chroma cleanup: passed
- Standard animation row checks: passed with no errors or warnings
- Cardinal and 16-direction visual QA: passed
- SHA-256: `df763d0fab920dc8ef0ae439ebc84d9144e46af80c23f0faf6cdbb0c9f8c5753`

## Inspiration and production note

The character is inspired by [圆头猫爹](https://zh.wikipedia.org/wiki/%E5%9C%86%E5%A4%B4%E7%8C%AB%E7%88%B9). The sprite artwork is an original fan interpretation generated and refined with OpenAI image generation, then assembled and checked with a deterministic sprite QA workflow. No original meme image is distributed in this repository.

## License

No license has been selected yet. Do not assume permission to redistribute or commercially use these assets. Choose and add an appropriate license before publishing the repository publicly.
