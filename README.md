# 尼康自定义优化校准 · 物理胶片模拟预设集（Flexible Color `.NP3`）

> 本仓库提供 **29 款（v5.1）**适用于尼康 **Flexible Color（灵活色彩）** 的机内自定义优化校准 `.NP3` 预设，基于 81 波长物理胶片与暗房相纸模拟引擎（[SpektraLab-Windows V2](https://github.com/zhao-hang-yu/SpektraLab-Windows) / [JamesQiu2005/SpektraLab](https://github.com/JamesQiu2005/SpektraLab) / [spektrafilm](https://github.com/andreavolpato/spektrafilm)），结合 **Nikon Z5 II 棚拍色卡实测校准**在 CIE Lab / LCh 空间拟合优化生成。
>
> **v5.1 核心升级（相比 v2.0.0）**：
> - **Z5 II 实测色彩校准与纸白适应**：基于 Nikon Z5 II 棚拍 ColorChecker 实测建立机身 Standard → 场景线性逆模型，启用物理眩光（`glare`）与成色剂扩散（`dir_couplers`），并将纸白柔和映射至 `253.5`（不再发灰闷白）；
> - **CIELCh 极坐标风格增强与肤色保护**：沿每款胶片真实色相偏移方向增强辨识度（肤色独立限制在 `1.15×`），同时**严格禁止放大“降饱和”方向**，彻底解决反转片（Provia / Velvia / Ektachrome / Kodachrome）与电影卷（Vision3 500T / CineStill 800T）发淡褪色的问题；
> - **柔和黑点补偿与暗部去灰**：黑点收敛至 `0—3`，29/29 款全部通过 `0—128` 暗部严格单调且无死黑压平校验（最低斜率 `0.051`）；
> - **红通道防裁切与品类精校**：全部 25 款彩色预设饱和红暗通道零裁切（`0/25` 触底 `0.000`），收敛蓝天偏紫；修复 2383 电影卷暗部黄绿溢出回归经典冷青蓝；为 Kodak Gold 200 补回克制温暖的中亮部金黄氛围；理顺 4 款黑白胶片的反差阶梯（HP5 柔和宽容 → Acros / T-Max 细腻均衡 → Tri-X 硬朗深沉）；
> - **分品类“去数码味”微反差参数**：取代机内偏硬的默认锐度（`+2.0 / +1.0 / 0.0`），按 6 大胶片品类写入差异化的四分之一档**锐化 / 中等锐化 / 清晰度**滑块（负片与电影卷低锐化 + 负清晰度，反转片细腻克制，黑白保留银盐质感），导入机身由 EXPEED 7 原生生效。
>
> **系列配套仓库**：
> - Windows 引擎修改版：[Film-Simulation](https://github.com/baigeili341-dev/Film-Simulation)
> - R3D / 尼康 ZR `Log3G10 → Rec.709 (-1.7 EV)` 3D LUT：[Log3g10_to_rec.709_filmlike_3DLut](https://github.com/baigeili341-dev/Log3g10_to_rec.709_filmlike_3DLut)
> - 尼康 N-Log `BT.2020 → Rec.709 (-1.7 EV)` 3D LUT：[N-log_to_Rec.709_FilmLike_3DLut](https://github.com/baigeili341-dev/N-log_to_Rec.709_FilmLike_3DLut)

---

## v5.1 全部 29 款实拍总览预览

> 以下四张 29 宫格由 Nikon Z5 II 实拍 NEF 经校准模型渲染（`00` 为 Neutral 基准，`01—29` 对应 `PICCON01—PICCON29`）。图谱展示色彩与影调映射；每款内置的**锐化 / 中等锐化 / 清晰度**微反差滑块将在导入相机后由 EXPEED 7 机内应用。

### 1. 阳光水杉林与蓝水倒影（`DSC_0720`）
![DSC_0720 29款预设总览](Previews/DSC_0720-All29-v5.1.jpg)

### 2. 红墙琉璃瓦与蓝天大场景（`DSC_0307`）
![DSC_0307 29款预设总览](Previews/DSC_0307-All29-v5.1.jpg)

### 3. 海面浪花与清冷色调（`DSC_0392`）
![DSC_0392 29款预设总览](Previews/DSC_0392-All29-v5.1.jpg)

### 4. 肤色与背景散景过渡（`DSC_0125`）
![DSC_0125 29款预设总览](Previews/DSC_0125-All29-v5.1.jpg)

---

## 目录结构

```text
.
├── NIKON/CUSTOMPC/          # 相机 SD 卡直拷目录（PICCON01.NP3 ~ PICCON29.NP3）
├── Named/                   # 电脑 / NX Studio 易读命名版（与卡槽版逐字节一致）
├── Previews/                # v5.1 实拍 29 款总览预览图（sRGB 4:4:4 JPEG）
├── SPEKTRAFILM_LICENSE.txt  # 上游胶片配置原始许可证（CC BY-SA 4.0）
├── CHANGELOG.txt            # 衍生物变更记录
└── README.md
```

---

## 适用机型与兼容性说明（必读）

全部 29 个 `.NP3` 文件均为尼康最新一代 **Flexible Color（灵活色彩，Picture Control v0310，基座 `0x0020`）** 完整 978 字节格式（含自定义 257 点亮度曲线 + 8 色相 Color Blender + 阴影/中间调/高光 Color Grading + 分品类微反差滑块），机内显示名为**无前缀纯胶片名称**（≤19 ASCII 字符）。

### 1. 机身兼容清单（支持机内导入直出）

仅搭载 **EXPEED 7 及更新处理器**、且固件已支持「灵活色彩（Flexible Color）」的尼康机身可将本仓库 `.NP3` 导入相机直出：

| 机身型号 | 处理器 | 机内导入支持 | 固件要求 |
|---|---|---|---|
| **Nikon Z6 III** | EXPEED 7 | **支持** | 出厂原生支持（建议保持最新固件） |
| **Nikon Z5 II** | EXPEED 7 | **支持** | 出厂原生支持（建议保持最新固件） |
| **Nikon Z50 II** | EXPEED 7 | **支持** | 出厂原生支持（建议保持最新固件） |
| **Nikon ZR** | EXPEED 7 | **支持** | 出厂原生支持（建议保持最新固件） |
| **Nikon Zf** | EXPEED 7 | **支持** | 需升级至 **Firmware Ver. 2.00** 及以上 |
| **Nikon Z8** | EXPEED 7 | **支持** | 需升级至 **Firmware Ver. 3.00** 及以上 |
| **Nikon Z9** | EXPEED 7 | **支持** | 需升级至 **Firmware Ver. 5.30** 及以上 |

### 2. 不兼容机身清单及原因说明

以下老机型**无法在机身内导入**本套 `.NP3` 预设（插卡后机身不会显示或提示文件不兼容）：

| 不兼容机身类别 | 代表机型 | 原生支持的自定义文件格式 | 为什么不能用本套 `.NP3`？ |
|---|---|---|---|
| **EXPEED 6 无反与晚期单反** | Z6、Z7、Z6 II、Z7 II、Z5、Z50、Zfc、Z30、D780、D6 | 传统 `.NP3` | 虽然文件后缀同样叫 `.NP3`，但这类机身**没有 Flexible Color（灵活色彩）引擎**，无法解析 8 色相 Color Blender（`0x1f00`）与三段 Color Grading（`0x2000`）调色模块。 |
| **中后期单反** | D810、D750、D850、D500、D5、D7500 等 | `.NP2` | 仅支持第二代优化校准格式，不识别 `.NP3` 容器，且不支持灵活色彩调色模块。 |
| **早期单反** | D3、D700、D800、D610、D7000 等 | `.NCP` | 仅支持第一代基础格式（无清晰度、无灵活色彩调色模块），完全不识别 `.NP3`。 |

> **为什么不强行转成 `.NP2` / `.NCP`？**  
> 老格式缺少 8 色相 HSL 色彩混合器和阴影/中间调/高光三色轮，强行降级后只能保留一条灰度反差曲线和全局饱和度，胶片最具辨识度的色相偏移与色调分离会全部丢失。

### 3. 老机型变通方案（电脑端 Nikon NX Studio）

- 即使使用上述不兼容机内导入的老机身，也可以把拍好的 **NEF 原片**导入最新版电脑软件 **[Nikon NX Studio](https://downloadcenter.nikonimglib.com/)**，在右侧「优化校准」中启用「灵活色彩（Flexible Color）」后直接导入 `Named/` 中的 `.NP3` 进行后期调色出图（仅无法写回老机身直出）。

---

## 全部 29 款胶片预设清单（v5.1）

> **微反差列**格式为 `锐化 / 中等锐化 / 清晰度`（四分之一档步进，直接写入 `.NP3`）。

### 一、彩色静照负片（16 款，含差异化相纸搭配与 Portra NC/VC）

| 卡槽文件 | 机内显示名（`Named/`） | 胶片 + 对应相纸 | 微反差（锐/中锐/清） | 风格特点 |
|---|---|---|---|---|
| `PICCON01.NP3` | `CineStill 800T SE` | CineStill 800T + Kodak Supra Endura | `+0.50 / -0.25 / -1.00` | C-41 静照印相钨丝灯夜景卷，色度自然克制，与 Vision3 500T 明显区隔 |
| `PICCON02.NP3` | `Fuji C200` | Fujifilm C200 + Crystal Archive Type II | `+0.75 / -0.25 / -0.75` | 经典日系民用卷，明快青绿与鲜活暖色，蓝天与红通道防溢出 |
| `PICCON03.NP3` | `Fuji Pro 400H` | Fujifilm Pro 400H + Crystal Archive Type II | `+0.50 / -0.25 / -0.75` | 柔和清透的轻青绿底色与干净自然的日系人像肤色 |
| `PICCON04.NP3` | `Fuji X-Tra 400` | Fujifilm X-Tra 400 + Crystal Archive Type II | `+0.75 / -0.25 / -0.75` | 略带浓郁反差的日常街头富士色彩，红通道不死平 |
| `PICCON05.NP3` | `Kodak Ektar 100 EP` | Kodak Ektar 100 + Kodak Endura Premier | `+1.00 / 0.00 / -0.50` | 高饱和风光负片，深蓝与金暖爆发力强，红墙/红花保留纹理不裁切 |
| `PICCON06.NP3` | `Kodak Gold 200 EE` | Kodak Gold 200 + Kodak Ektacolor Edge | `+0.75 / -0.25 / -0.75` | 经典柯达金黄日常卷，中亮部自带克制暖金阳光感且肤色不蜡黄 |
| `PICCON07.NP3` | `Kodak Portra 160` | Kodak Portra 160 + Kodak Portra Endura | `+0.50 / -0.25 / -0.75` | 细腻柔和的浅调人像卷，暗部通透、肤色干净温和 |
| `PICCON08.NP3` | `Portra 160NC` | Kodak Portra 160NC + Kodak Portra Endura | `+0.50 / -0.25 / -0.75` | 经典 Natural Color 160，淡雅低反差婚纱/人像首选 |
| `PICCON09.NP3` | `Portra 160VC SE` | Kodak Portra 160VC + Kodak Supra Endura | `+0.75 / -0.25 / -0.75` | Vivid Color 160 配中反差相纸，饱和与立体感更扎实 |
| `PICCON10.NP3` | `Kodak Portra 400` | Kodak Portra 400 + Kodak Portra Endura | `+0.50 / -0.25 / -0.75` | Minilab 65³ 校准黄金组合，均衡自然的暖调全能人像卷 |
| `PICCON11.NP3` | `Portra 400NC` | Kodak Portra 400NC + Kodak Portra Endura | `+0.50 / -0.25 / -0.75` | 经典 Natural Color 400，高宽容柔和肤色 |
| `PICCON12.NP3` | `Portra 400VC SE` | Kodak Portra 400VC + Kodak Supra Endura | `+0.75 / -0.25 / -0.75` | Vivid Color 400 配 Supra Endura，色彩更鲜活立体 |
| `PICCON13.NP3` | `Kodak Portra 800` | Kodak Portra 800 + Kodak Portra Endura | `+0.50 / -0.25 / -0.75` | 饱满温暖的高感人像卷，暗光/傍晚过渡平顺 |
| `PICCON14.NP3` | `Portra 800 Push 1` | Portra 800（迫冲 +1 档）+ Kodak Portra Endura | `+0.50 / -0.25 / -0.75` | 反差与色度增强的迫冲质感，红通道防溢出 |
| `PICCON15.NP3` | `Portra 800 Push 2` | Portra 800（迫冲 +2 档）+ Kodak Portra Endura | `+0.50 / -0.25 / -0.75` | 高反差、浓郁深沉的重度迫冲风格 |
| `PICCON16.NP3` | `Ultramax 400 EE` | Kodak Ultramax 400 + Kodak Ektacolor Edge | `+0.75 / -0.25 / -0.75` | 400 度全能消费卷，比 Gold 200 更清爽明快，自然怀旧扫街味 |

### 二、电影负片（5 款，统一配 Kodak Vision 2383）

| 卡槽文件 | 机内显示名（`Named/`） | 胶片 + 对应拷贝片 | 微反差（锐/中锐/清） | 风格特点 |
|---|---|---|---|---|
| `PICCON17.NP3` | `Kodak Verita 200D` | Kodak Verita 200D + Kodak Vision 2383 | `+0.50 / -0.25 / -1.00` | 日光电影负片，柔和耐看的影院层次与冷青暗部 |
| `PICCON18.NP3` | `Vision3 50D 2383` | Kodak Vision3 50D + Kodak Vision 2383 | `+0.50 / -0.25 / -1.00` | 细腻低感光日光电影卷（5203），中调干净通透 |
| `PICCON19.NP3` | `Vision3 200T 2383` | Kodak Vision3 200T + Kodak Vision 2383 | `+0.50 / -0.25 / -1.00` | 钨丝灯电影卷（5213），冷青暗部与院线分离色调 |
| `PICCON20.NP3` | `Vision3 250D 2383` | Kodak Vision3 250D + Kodak Vision 2383 | `+0.50 / -0.25 / -1.00` | 万能日光电影卷（5207），中高调温润、青橙均衡 |
| `PICCON21.NP3` | `Vision3 500T 2383` | Kodak Vision3 500T + Kodak Vision 2383 | `+0.50 / -0.25 / -1.00` | 经典 5219 夜景/室内主力电影卷，冷青暗部不泛黄绿（配 3800—4500K WB 冷蓝电影味更浓） |

### 三、彩色反转片 / 正片（4 款，正片直扫）

| 卡槽文件 | 机内显示名（`Named/`） | 胶片 | 微反差（锐/中锐/清） | 风格特点 |
|---|---|---|---|---|
| `PICCON22.NP3` | `Fuji Provia 100F` | Fujifilm Provia 100F | `+1.00 / 0.00 / -0.50` | 中性通透、干净克制且色度自然的全能标准反转片 |
| `PICCON23.NP3` | `Fuji Velvia 100` | Fujifilm Velvia 100 | `+1.00 / 0.00 / -0.50` | 高反差、高饱和风光反转片，蓝水翠绿与暖色张力十足 |
| `PICCON24.NP3` | `Ektachrome 100` | Kodak Ektachrome 100 | `+1.00 / 0.00 / -0.50` | 清冷利落、蓝天纯净通透、阴影微冷青的现代反转片 |
| `PICCON25.NP3` | `Kodak Kodachrome 64` | Kodak Kodachrome 64 | `+1.00 / 0.00 / -0.50` | 经典复古纪实正片，浓郁暗红与独特年代暖调高光 |

### 四、黑白负片（4 款，配 Ilford Multigrade IV RC 2 号纸）

> 采用 8 色相 Chroma 全降为 `-100`、利用 Color Blender 8 色相 **Brightness（明度）** 还原各胶片的光谱灰阶灵敏度，并在 v5.1 中理顺了 4 款胶片由柔到硬的经典暗部反差阶梯。

| 卡槽文件 | 机内显示名（`Named/`） | 胶片 + 相纸 | 微反差（锐/中锐/清） | 风格特点 |
|---|---|---|---|---|
| `PICCON26.NP3` | `Fuji Acros 100 II` | Fujifilm Neopan 100 Acros II + Ilford RC | `+1.25 / +0.25 / 0.00` | 细腻正色性黑白，暗调沉稳、建筑与肤色过渡细润 |
| `PICCON27.NP3` | `Ilford HP5 Plus 400` | Ilford HP5 Plus 400 + Ilford RC | `+1.00 / 0.00 / +0.25` | 最柔和宽容、暗部开放平顺的街头纪实黑白 |
| `PICCON28.NP3` | `Kodak T-Max 100` | Kodak T-Max 100 + Ilford RC | `+1.25 / +0.25 / 0.00` | 现代细颗粒清晰反差，中高调明澈、蓝天压暗明显 |
| `PICCON29.NP3` | `Kodak Tri-X 400` | Kodak Tri-X 400 + Ilford RC | `+1.00 / 0.00 / +0.25` | 经典新闻纪实黑白，暗部最深沉硬朗、高光明亮有力 |

---

## 安装与去数码味直出建议

### 方式一：导入尼康 Z5 II 等支持 Flexible Color 的机身（SD 卡）

1. 将本仓库中的 `NIKON` 文件夹复制到相机存储卡根目录（确保路径为 `SD卡:\NIKON\CUSTOMPC\PICCON01.NP3` 等；如卡中已有其他 `PICCONxx.NP3`，请先备份或顺延编号）。
2. 将存储卡插入相机插槽 1，开机进入菜单：  
   **照片拍摄菜单 → 管理优化校准 → 载入/保存 → 复制到照相机**。
3. 选中所需胶片存入机身自定义槽位 **`C-1` 至 `C-9`**（机身可同时保存 **9 款**，SD 卡可存全部 29 款随时切换）。
4. **去数码味机内配合设置建议**：
   - **白平衡**：避免用「自动 0（保持白色）」把环境色温纠死；日常建议「自动 2（保留暖色调）」或直接锁定**日光（5200K—5600K）/ 阴天**；拍 `Vision3 500T 2383` 夜景时可将色温拉至 `3800K—4500K` 获得更浓的 5219 冷蓝电影味；
   - **高 ISO 降噪**：设为 **低** 或 **关闭**，保留原生细微噪点质感，避免机内强降噪把暗部涂抹成塑料感；
   - **动态 D-Lighting（ADL）**：设为 **关闭** 或 **低**，避免过度提暗压亮拍出扁平 HDR 感；
   - **测光**：大光比或逆光场景可用**亮部重点测光**，把高光留在曲线柔肩内过渡；
   - **可选物理外挂**：镜头前加一片 **1/8 黑柔滤镜（Black Mist 1/8）**，即可补齐 `.NP3` 无法机内生成的点光源辉光与晕染。

### 方式二：电脑端 Nikon NX Studio 使用

1. 下载本仓库后，打开 **Nikon NX Studio**。
2. 在右侧「优化校准」面板启用「灵活色彩（Flexible Color）」→ 管理/导入自定义优化校准，直接加载 **`Named/`** 文件夹中带清晰胶片名的 `.NP3` 文件即可套用到 NEF 原片上预览或微调。

---

## 技术验证摘要（v5.1）

- **二进制与格式合规**：全部 29 对 `Named/` 与 `NIKON/CUSTOMPC/PICCON01–29.NP3` 均为标准 978 字节 `NCP v0310` TLV 结构，逐字节一致、29 个唯一 SHA-256，全部 87 项微反差滑块回读精确匹配。
- **暗部单调与黑点**：全部 29 款输出黑点为 `0—3`，在 `0—128`（步长 `0.25`）区间内 `29/29` 严格单调且无压平死黑（最低斜率 `0.0513`）。
- **胶片辨识度与红通道保护**：11 组代表胶片对在 322 个实拍色样上保持鲜明色差区分，同时 25 款彩色预设在饱和红测试块上零裁切（最低暗通道 `0.0155`，无 `0.000` 死平）。
- **机内 `.NP3` 边界**：`.NP3` 表达全局影调、色彩与机内微反差滑块，无法在机内模拟物理胶片颗粒（Grain）与光学红晕（Halation）；需要完整暗房物理效果时可结合 [SpektraLab-Windows](https://github.com/zhao-hang-yu/SpektraLab-Windows) 或 [Film-Simulation](https://github.com/baigeili341-dev/Film-Simulation) 后期处理 NEF 原片。

---

## 致谢与开源许可

本仓库 `.NP3` 预设为基于以下开源项目与胶片配置数据生成的直接衍生物，遵循 **CC BY-SA 4.0** 协议发布（完整许可文本见 [SPEKTRAFILM_LICENSE.txt](SPEKTRAFILM_LICENSE.txt)）：

- **原始胶片物理模型与 28 款实测配置**：**Andrea Volpato** — [andreavolpato/spektrafilm](https://github.com/andreavolpato/spektrafilm)（**CC BY-SA 4.0**）
- **原生渲染引擎、Portra NC/VC 与 V2 校准管线上游**：[JamesQiu2005/SpektraLab](https://github.com/JamesQiu2005/SpektraLab)（GPL-3.0）→ [zhao-hang-yu/SpektraLab-Windows](https://github.com/zhao-hang-yu/SpektraLab-Windows)（GPL-3.0）
- **历史 v1 基线参考**：[trouble123456/Film-Simulation](https://github.com/trouble123456/Film-Simulation)（GPL-3.0）→ [baigeili341-dev/Film-Simulation](https://github.com/baigeili341-dev/Film-Simulation)（GPL-3.0）
- **Nikon Flexible Color 格式与标定参考**：[ssssota/nikon-flexible-color-picture-control](https://github.com/ssssota/nikon-flexible-color-picture-control)、[YCX81/lut-to-np3](https://github.com/YCX81/lut-to-np3)

---

## English Summary

**29 Nikon Flexible Color Picture Control (`.NP3`, 978 B, v5.1)** film-simulation recipes for EXPEED 7 Nikon cameras supporting Flexible Color (Z6 III, Z5 II, Z50 II, ZR; Zf v2.00+, Z8 v3.00+, Z9 v5.30+; also usable in Nikon NX Studio for older cameras), calibrated empirically against Nikon Z5 II studio ColorChecker captures and refined through **v5.1**:

- **Polar CIELCh film stylization with skin protection**: Preserves authentic film-to-film hue separation without amplifying desaturation, restoring crisp slide vibrancy (`Provia 100F`, `Velvia 100`, `Ektachrome 100`, `Kodachrome 64`) and rich cinema tones (`Vision3 500T/200T/50D/250D`, `CineStill 800T`).
- **Clean shadow roll-off & anti-clipping**: Gentle black-point compensation (`0–3` black anchor, `29/29` strictly monotonic and crush-free over `0–128`), zero red-channel clipping across all 25 color presets, cool-cyan 2383 cinema shadows, warm sunlit Kodak Gold 200 highlights, and properly ordered B&W contrast hierarchy (`HP5` → `Acros` → `T-Max` → `Tri-X`).
- **Category-tuned anti-digital micro-contrast**: Quarter-step `Sharpening / Mid-range Sharpening / Clarity` values tailored per film family (softer sharpening and negative clarity for negatives and cinema stocks) applied natively in-camera by EXPEED 7.
- Copy `NIKON/CUSTOMPC/PICCON01.NP3`–`PICCON29.NP3` to your SD card root for in-camera import (up to 9 slots `C-1`–`C-9` simultaneously), or load readable files from `Named/` in NX Studio.
- Licensed under **CC BY-SA 4.0** (full attribution to Andrea Volpato / `andreavolpato/spektrafilm` and upstream SpektraLab contributors; see [SPEKTRAFILM_LICENSE.txt](SPEKTRAFILM_LICENSE.txt)).
