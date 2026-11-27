<div align="center">

<img src="assets/icon.png" alt="Aquarelle Studio Theme logo - five watercolour wash cards" width="160">

# Aquarelle Studio Theme

**Five watercolour washes — Rose, Sage, Sky, Ochre and Lilac — for a softer editor.**

[![Version](https://img.shields.io/badge/version-1.0.0-3A3450?style=flat-square)](https://github.com/vaxicy/aquarelle-studio-theme)
[![VS Code](https://img.shields.io/badge/VS%20Code-%5E1.80.0-FCD9E1?style=flat-square&logo=visualstudiocode&logoColor=white)](https://code.visualstudio.com/)
[![Variants](https://img.shields.io/badge/variants-5-AA718B?style=flat-square)](#five-washes)
[![License](https://img.shields.io/badge/license-Non--Commercial-EDF6D2?style=flat-square)](LICENSE)
[![GitHub](https://img.shields.io/badge/GitHub-vaxicy%2Faquarelle--studio--theme-3A3450?style=flat-square&logo=github)](https://github.com/vaxicy/aquarelle-studio-theme)

[English](#-english) - [简体中文](#-简体中文)

</div>

---

## English

**Aquarelle Studio Theme** is five washes of the same watercolour paper. Each cut is a
different pigment diluted to pastel strength, with its own matching accent in the status
bar, active tab and focus ring.

<a id="five-washes"></a>

### Five washes

| Wash | Paper | Accent |
|---|---|---|
| **Rose** | `#FCD9E1` | `#AA718B` |
| **Sage** | `#EDF6D2` | `#6D8F70` |
| **Sky** | `#D6F6FC` | `#65ABC8` |
| **Ochre** | `#F8E0D4` | `#A59445` |
| **Lilac** | `#F1E1FD` | `#8376B2` |

### Screenshots

#### Wash Rose
![Wash Rose](store-assets/screenshots/en/screenshot-wash-rose.png)

#### Wash Sage
![Wash Sage](store-assets/screenshots/en/screenshot-wash-sage.png)

#### Wash Sky
![Wash Sky](store-assets/screenshots/en/screenshot-wash-sky.png)

#### Wash Ochre
![Wash Ochre](store-assets/screenshots/en/screenshot-wash-ochre.png)

#### Wash Lilac
![Wash Lilac](store-assets/screenshots/en/screenshot-wash-lilac.png)

### Install

1. Open **Extensions** (`Ctrl+Shift+X`), search **Aquarelle Studio Theme**, click **Install**.
2. `Ctrl+K Ctrl+T` -> pick **Aquarelle Studio Wash Rose / Sage / Sky / Ochre / Lilac**.

```bash
code --install-extension aquarelle-studio-theme-1.0.0.vsix
```

### What's tuned

- **144 hand-placed UI colours** per wash, one shared syntax palette and semantic tokens.
- **De-collided pigments.** Every paper colour and accent was measured against the whole
  library; each wash's nearest neighbour is at least 0.04 away, with most above 0.05.
  Wash Lilac's chrome needed an extra pass because amethyst-hollow and purple-groove already
  occupy the soft violet zone.
- Five washes, one studio: different pigments, identical paper grain.

The full colour table lives in [`COLOR-SPEC.md`](COLOR-SPEC.md).

---

## 简体中文

**Aquarelle Studio Theme** 是同一张水彩纸上的五次水洗：每个切面都是一种颜料被稀释到 pastel
浓度，状态栏、活动标签和焦点框用对应强调色。

### 五个水洗

| 水洗 | 纸色 | 强调色 |
|---|---|---|
| **Rose 玫瑰** | `#FCD9E1` | `#AA718B` |
| **Sage 鼠尾草** | `#EDF6D2` | `#6D8F70` |
| **Sky 天蓝** | `#D6F6FC` | `#65ABC8` |
| **Ochre 赭黄** | `#F8E0D4` | `#A59445` |
| **Lilac 丁香** | `#F1E1FD` | `#8376B2` |

### 截图

#### Wash Rose
![Wash Rose](store-assets/screenshots/en/screenshot-wash-rose.png)

#### Wash Sage
![Wash Sage](store-assets/screenshots/en/screenshot-wash-sage.png)

#### Wash Sky
![Wash Sky](store-assets/screenshots/en/screenshot-wash-sky.png)

#### Wash Ochre
![Wash Ochre](store-assets/screenshots/en/screenshot-wash-ochre.png)

#### Wash Lilac
![Wash Lilac](store-assets/screenshots/en/screenshot-wash-lilac.png)

### 安装

1. 在 VS Code 中打开 **扩展**（`Ctrl+Shift+X`），搜索 **Aquarelle Studio Theme** 并点击 **安装**。
2. `Ctrl+K Ctrl+T` -> 选择 **Aquarelle Studio Wash Rose / Sage / Sky / Ochre / Lilac**。

```bash
code --install-extension aquarelle-studio-theme-1.0.0.vsix
```

### 调校细节

- 每个水洗 **144 个手工设定的 UI 颜色**，共用语法配色与语义 token。
- **颜料避撞**：每个纸色与强调色都与全库实测，最近邻至少 0.04，多数在 0.05 以上；
  Wash Lilac 的工具栏因 amethyst-hollow / purple-groove 已占紫区，额外压了一轮。
- 五次水洗、一间画室：颜料不同，纸纹相同。

完整配色表见 [`COLOR-SPEC.md`](COLOR-SPEC.md)。

---

## License

Non-Commercial License - see [LICENSE](LICENSE).
