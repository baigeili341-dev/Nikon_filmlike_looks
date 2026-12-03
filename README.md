# 尼康自定义优化校准 · 物理胶片模拟预设集（Flexible Color `.NP3`）

> 本仓库提供 **29 款**适用于尼康 **Flexible Color（灵活色彩）** 的机内自定义优化校准 `.NP3` 预设，基于 81 波长物理胶片与暗房相纸模拟引擎（[Film-Simulation v3.0.0-mod1](https://github.com/baigeili341-dev/Film-Simulation) / [spektrafilm](https://github.com/andreavolpato/spektrafilm)）精确采样并在 CIE Lab（$\Delta E_{2000}$）空间拟合生成。
>
> **系列配套仓库**：
> - R3D / 尼康 ZR `Log3G10 → Rec.709 (-1.7 EV)` 3D LUT：[Log3g10_to_rec.709_filmlike_3DLut](https://github.com/baigeili341-dev/Log3g10_to_rec.709_filmlike_3DLut)
> - 尼康 N-Log `BT.2020 → Rec.709 (-1.7 EV)` 3D LUT：[N-log_to_Rec.709_FilmLike_3DLut](https://github.com/baigeili341-dev/N-log_to_Rec.709_FilmLike_3DLut)

*注：左列为尼康 Z5 II 原片中性解码，中列为物理胶片引擎原生渲染，右列为本仓库 `.NP3` 拟合模型预览。*

---

## 目录结构

```text
.
├── NIKON/CUSTOMPC/          # 相机 SD 卡直拷目录（PICCON01.NP3 ~ PICCON29.NP3）
├── Named/                   # 电脑 / NX Studio 易读命名版（与卡槽版逐字节一致）
├── SPEKTRAFILM_LICENSE.txt  # 上游胶片配置原始许可证（CC BY-SA 4.0）
├── CHANGELOG.txt            # 衍生物变更记录
└── README.md
```

---

## 适用机型与兼容性说明（必读）

全部 29 个 `.NP3` 文件均为尼康最新一代 **Flexible Color（灵活色彩，Picture Control v0310，基座 `0x0020`）** 完整 978 字节格式（含自定义 257 点亮度曲线 + 8 色相 Color Blender + 阴影/中间调/高光 Color Grading），机内显示名为**无前缀纯胶片名称**（≤19 ASCII 字符）。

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

## 全部 29 款胶片预设清单

### 一、彩色负片（17 款，配软件默认相纸）

| 卡槽文件 | 机内显示名（`Named/`） | 胶片 + 对应相纸 | 拟合平均 $\Delta E_{2000}$ | 风格特点 |
|---|---|---|---:|---|
| `PICCON01.NP3` | `CineStill 800T` | CineStill 800T + Kodak 2383 | 4.27 | 钨丝灯电影卷，清冷蓝青暗部与电影反差（注 1） |
| `PICCON02.NP3` | `Fuji C200` | Fujifilm C200 + Crystal Archive Type II | 4.17 | 经典日系民用卷，明亮青绿与鲜活暖色 |
| `PICCON03.NP3` | `Fuji Pro 400H` | Fujifilm Pro 400H + Crystal Archive Type II | 3.54 | 柔和清透的青绿高光与低反差肤色 |
| `PICCON04.NP3` | `Fuji X-Tra 400` | Fujifilm X-Tra 400 + Crystal Archive Type II | 4.63 | 略带浓郁反差的日常街头富士色彩 |
| `PICCON05.NP3` | `Kodak Ektar 100` | Kodak Ektar 100 + Portra Endura | 4.82 | 高饱和鲜艳风光卷，红黄突出、对比扎实 |
| `PICCON06.NP3` | `Kodak Gold 200` | Kodak Gold 200 + Portra Endura | 4.11 | 标志性温暖金黄氛围，晴天/人文百搭 |
| `PICCON07.NP3` | `Kodak Portra 160` | Kodak Portra 160 + Portra Endura | 4.64 | 细腻柔和的浅调人像卷，肤色干净温和 |
| `PICCON08.NP3` | `Kodak Portra 400` | Kodak Portra 400 + Portra Endura | 4.23 | 均衡自然的暖调人像与日常全能卷 |
| `PICCON09.NP3` | `Kodak Portra 800` | Kodak Portra 800 + Portra Endura | 3.64 | 比 Portra 400 略饱满温暖，暗光/傍晚极佳 |
| `PICCON10.NP3` | `Portra 800 Push 1` | Portra 800（迫冲 +1 档）+ Portra Endura | 4.61 | 反差与色度进一步增强的迫冲质感 |
| `PICCON11.NP3` | `Portra 800 Push 2` | Portra 800（迫冲 +2 档）+ Portra Endura | 5.39 | 高反差、浓郁深沉的重度迫冲风格 |
| `PICCON12.NP3` | `Kodak Ultramax 400` | Kodak Ultramax 400 + Portra Endura | 3.70 | 明快鲜艳的经典消费级柯达卷 |
| `PICCON13.NP3` | `Kodak Verita 200D` | Kodak Verita 200D + Kodak 2383 | 3.73 | 日光电影负片，柔和耐看的影院层次 |
| `PICCON14.NP3` | `Vision3 50D 2383` | Kodak Vision3 50D + Kodak 2383 | 3.31 | 细腻低感光日光电影卷配经典 2383 拷贝片 |
| `PICCON15.NP3` | `Vision3 200T 2383` | Kodak Vision3 200T + Kodak 2383 | 4.36 | 钨丝灯电影卷，青蓝氛围突出 |
| `PICCON16.NP3` | `Vision3 250D 2383` | Kodak Vision3 250D + Kodak 2383 | 3.41 | 万能日光电影卷，青橙影调经典均衡 |
| `PICCON17.NP3` | `Vision3 500T 2383` | Kodak Vision3 500T + Kodak 2383 | 4.27 | 夜景/室内钨丝灯主力电影卷（注 1） |

### 二、Kodak Vision3 × Kodak 2393 拷贝片变体（4 款，更高反差电影感）

| 卡槽文件 | 机内显示名（`Named/`） | 胶片 + 对应相纸 | 拟合平均 $\Delta E_{2000}$ | 风格特点 |
|---|---|---|---:|---|
| `PICCON18.NP3` | `Vision3 50D 2393` | Kodak Vision3 50D + Kodak Vision Premier 2393 | 3.23 | 比 2383 更深沉的黑位与更利落的反差 |
| `PICCON19.NP3` | `Vision3 200T 2393` | Kodak Vision3 200T + Kodak Vision Premier 2393 | 4.43 | 夜景冷调增强、暗部更紧实 |
| `PICCON20.NP3` | `Vision3 250D 2393` | Kodak Vision3 250D + Kodak Vision Premier 2393 | 3.34 | 浓郁厚重的院线高反差日光电影感 |
| `PICCON21.NP3` | `Vision3 500T 2393` | Kodak Vision3 500T + Kodak Vision Premier 2393 | 4.39 | 高反差深黑夜景电影卷 |

### 三、彩色反转片 / 正片（4 款，正片直扫）

| 卡槽文件 | 机内显示名（`Named/`） | 胶片 | 拟合平均 $\Delta E_{2000}$ | 风格特点 |
|---|---|---|---:|---|
| `PICCON22.NP3` | `Fuji Provia 100F` | Fujifilm Provia 100F | 3.72 | 中性通透、色彩准确且富有立体感的专业正片 |
| `PICCON23.NP3` | `Fuji Velvia 100` | Fujifilm Velvia 100 | 4.17 | 高反差、高饱和风光反转片，洋红/青绿极具张力 |
| `PICCON24.NP3` | `Ektachrome 100` | Kodak Ektachrome 100 | 3.61 | 清爽冷峻、高光利落的现代反转片 |
| `PICCON25.NP3` | `Kodak Kodachrome 64` | Kodak Kodachrome 64 | 3.87 | 经典复古纪实正片，浓郁暗红与独特年代影调 |

### 四、黑白负片（4 款，配 Ilford Multigrade IV RC）

> 采用 8 色相 Chroma 全降为 `-100`、利用 Color Blender 8 色相 **Brightness（明度）** 精确还原每款黑白胶片对红/橙/黄/绿/青/蓝/紫/品红的光谱灰阶灵敏度，再叠合各自特征反差曲线。

| 卡槽文件 | 机内显示名（`Named/`） | 胶片 + 相纸 | 拟合平均 $\Delta E_{2000}$ | 风格特点 |
|---|---|---|---:|---|
| `PICCON26.NP3` | `Fuji Acros 100 II` | Fujifilm Neopan 100 Acros II + Ilford RC | 1.26 | 著名正色性黑白，暗调沉稳、高光细腻、肤色柔润 |
| `PICCON27.NP3` | `Ilford HP5 Plus 400` | Ilford HP5 Plus 400 + Ilford RC | 1.29 | 宽容度优异、中灰过渡平顺的街头纪实黑白 |
| `PICCON28.NP3` | `Kodak T-Max 100` | Kodak T-Max 100 + Ilford RC | 1.84 | 现代扁平颗粒风格，高反差锐利、蓝天压暗明显 |
| `PICCON29.NP3` | `Kodak Tri-X 400` | Kodak Tri-X 400 + Ilford RC | 1.86 | 经典新闻纪实黑白，反差硬朗、明暗对比干脆 |

---

## 安装与使用方法

### 方式一：导入尼康 Z5 II 等支持 Flexible Color 的机身（SD 卡）

1. 将本仓库中的 `NIKON/CUSTOMPC/` 文件夹复制到相机存储卡根目录（确保路径为 `SD卡:\NIKON\CUSTOMPC\PICCON01.NP3` 等；如卡中已有其他 `PICCONxx.NP3`，请自行顺延编号避免覆盖）。
2. 将存储卡插回相机，开机进入菜单：  
   **照片拍摄菜单 → 管理优化校准 → 载入/保存 → 复制到照相机**。
3. 选中你想要的胶片名称，保存到机身自定义槽位 **`C-1` 至 `C-9`**（尼康机身通常最多同时在机内保存 **9 款**自定义优化校准，可按需挑常用款导入，SD 卡里可存放全部 29 款随时切换）。
4. 实拍建议：
   - 拍摄时建议**固定手动白平衡**（如日光 5200K—5600K），避免自动白平衡把胶片暖/冷调抵消掉；
   - 建议关闭或固定 **动态 D-Lighting**，确保暗部与高光曲线按预设预期工作。

### 方式二：电脑端 Nikon NX Studio 使用

1. 下载本仓库后，打开 **Nikon NX Studio**。
2. 打开右侧「优化校准」面板 → 管理/导入自定义优化校准，直接选用 **`Named/`** 文件夹中带清晰胶片名的 `.NP3` 文件即可套用到 NEF 原片上预览或微调。

---

## 技术原理与使用边界说明

1. **格式与合规校验**：全部 29 个 `.NP3` 均按尼康 `NCP v0310` TLV 结构编码，编解码器先对 5 份真机样本（含 3 份 978 B Flexible Color 样本）完成 **100% SHA-256 逐字节回环验证**，29 个成品全部通过字段合法性与 257 点曲线单调性校验。
2. **相机直出友好调校**：拟合过程以 CIE Lab $\Delta E_{2000}$ 为目标，对中性灰与常见肤色区域赋予更高权重，并对过度抬升的黑位与钨丝灯卷极端偏色做了温和收敛，兼顾胶片韵味与机内直出实用性。
3. **机内 `.NP3` 的物理边界**：
   - `.NP3` 只能表达全局影调曲线与色彩映射，**无法在机内模拟胶片颗粒（Grain）、红光晕（Halation）、成色剂边缘扩散与片边齿孔**。需要完整物理暗房效果时请使用后期软件 [Film-Simulation](https://github.com/baigeili341-dev/Film-Simulation)。
   - **注 1**：物理上 CineStill 800T 本质上是剥离了防光晕石墨层（remjet）的 Kodak Vision3 500T，在关闭光晕效应后二者在引擎中的纯色彩与灰阶响应一致，本仓库仍保留两个独立预设名以便整理。
   - **关于高光白点**：本套预设保留了物理相纸的纸基白度（$D_{\min}$）特征，曲线高光端呈柔和的暗房相纸白（并非刺眼纯白 255），适合追求纸质柔和感的用户。

---

## 致谢与开源许可

本仓库 `.NP3` 预设为基于以下开源项目与胶片配置数据生成的直接衍生物，遵循 **CC BY-SA 4.0** 协议发布（完整许可文本见 [SPEKTRAFILM_LICENSE.txt](SPEKTRAFILM_LICENSE.txt)）：

- **原始胶片物理模型与 28 款实测配置**：**Andrea Volpato** — [andreavolpato/spektrafilm](https://github.com/andreavolpato/spektrafilm)（**CC BY-SA 4.0**）
- **原生渲染引擎与 Windows 移植上游**：[JamesQiu2005/SpektraLab](https://github.com/JamesQiu2005/SpektraLab)（GPL-3.0）→ [trouble123456/Film-Simulation](https://github.com/trouble123456/Film-Simulation)（GPL-3.0）→ [baigeili341-dev/Film-Simulation](https://github.com/baigeili341-dev/Film-Simulation)（GPL-3.0）
- **Nikon Flexible Color 格式与标定参考**：[ssssota/nikon-flexible-color-picture-control](https://github.com/ssssota/nikon-flexible-color-picture-control)、[YCX81/lut-to-np3](https://github.com/YCX81/lut-to-np3)

---

## English Summary

**29 Nikon Flexible Color Picture Control (`.NP3`, 978 B)** film-simulation recipes for EXPEED 7 Nikon cameras supporting Flexible Color (Z6 III, Z5 II, Z50 II, ZR; Zf v2.00+, Z8 v3.00+, Z9 v5.30+; not compatible in-camera with EXPEED 6 bodies like Z6 II/Z7 II/Z5/Z50/Zfc/Z30 or older `.NP2`/`.NCP` DSLRs, though usable in Nikon NX Studio), fitted from the spectral film/paper engine [spektrafilm](https://github.com/andreavolpato/spektrafilm) / [Film-Simulation](https://github.com/baigeili341-dev/Film-Simulation) in CIE Lab ($\Delta E_{2000}$), tuned for out-of-camera usability:

- **17 color negative stocks** + **4 Kodak Vision3 × Kodak 2393 variants** + **4 slide films** + **4 B&W stocks** (with 8-band spectral luminance mapping).
- Copy `NIKON/CUSTOMPC/PICCON01.NP3`–`PICCON29.NP3` to your SD card root for in-camera import (up to 9 slots `C-1`–`C-9` simultaneously), or load readable files from `Named/` in NX Studio.
- Licensed under **CC BY-SA 4.0** (full attribution to Andrea Volpato / `andreavolpato/spektrafilm`, see [SPEKTRAFILM_LICENSE.txt](SPEKTRAFILM_LICENSE.txt)).