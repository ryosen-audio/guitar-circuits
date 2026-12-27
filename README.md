# guitar-circuits

吉他效果器、电子管前/后级与音调网络的 **KiCad 10 原理图（`.kicad_sch`）** 与 **ngspice SPICE 网表（`.cir`）** 纯电路资产仓库。

本仓库仅存放原理图、导出网表、仿真测试台控制脚本与器件模型库，**不配套额外工具脚本**。

---

## 目录结构

```text
guitar-circuits/
├── lib/
│   ├── helion_spice.kicad_sym   # KiCad 10 自定义 SPICE 符号库（电子管、输出变压器、反并联二极管等）
│   └── helion_spice.lib         # ngspice Koren 三/五极管、输出变压器与常用二极管/晶体管模型
├── schematics/                  # 107 套 KiCad 10 原生原理图（自包含符号缓存）
│   ├── helion/                  # 37 套白盒母版电路（23 套单块 + 14 套箱头/音调/调制）
│   ├── boost_overdrive_buffer/  # 10 套 Boost / Overdrive / Buffer 参考电路
│   ├── fuzz_distortion/         # 16 套 Fuzz / Distortion 参考电路
│   ├── wah_filter_tonestack/    # 13 套 Wah / Tone Stack / EQ 参考电路
│   ├── tube_preamp/             # 24 套电子管前级 / 分压 / 阴极跟随参考电路
│   └── tube_poweramp/           #  7 套电子管功率级与输出变压器参考电路
├── tb/                          # 37 套与 schematics/helion/ 一一对应的 .ctrl 仿真测试台脚本
└── cir/                         # 107 套可直接供 ngspice 仿真的完整 SPICE 网表
    ├── helion/                  # 37 套白盒母版网表（含内联 .model / .param / .control）
    ├── boost_overdrive_buffer/  # 10 套参考网表
    ├── fuzz_distortion/         # 16 套参考网表
    ├── wah_filter_tonestack/    # 13 套参考网表
    ├── tube_preamp/             # 24 套参考网表
    └── tube_poweramp/           #  7 套参考网表
```

---

## 白盒母版清单（`schematics/helion/` & `cir/helion/`）

### 单链效果器单块（23 套）

全部单链单块统一遵循标准端口契约：**顶层激励电压源 `Vin` 驱动输入节点 `in`（对地 `0`），顶层输出节点为 `nout`**。

| 类别 | 电路 | 文件名 | 主要可调 `.param` |
|---|---|---|---|
| Boost | EHX LPB-1 | `lpb1` | `vol` |
| Boost | MXR Micro Amp | `micro_amp` | `gain` |
| Boost | Dallas Rangemaster | `rangemaster` | `vol` |
| Boost | Z.Vex Super Hard On | `sho` | `crackle` |
| Boost | Xotic RC Booster | `rc_booster` | `gain`, `vol`, `bass`, `treb` |
| Boost | Xotic EP Booster V2 | `ep_booster` | `gain`, `bright`, `boost` |
| Overdrive | Ibanez TS808 | `ts808` | `drv`, `tone`, `lvl` |
| Overdrive | Ibanez TS9 | `ts9` | `drv`, `tone`, `lvl` |
| Overdrive | BOSS SD-1 (1981) | `sd1` | `drv`, `tone`, `lvl` |
| Overdrive | BOSS BD-2 | `bd2` | `gain`, `tone`, `lvl` |
| Overdrive | Klon Centaur (Clipping) | `klon_clip` | `gain`, `treb`, `out` |
| Overdrive | Fulltone OCD (v1.4 / v1.7) | `ocd` | `drv`, `tone`, `lvl`, `hp`, `ge`, `rvol` |
| Overdrive | Horizon Precision Drive (OD) | `precision_drive` | `drv`, `bright`, `vol`, `c_atk` |
| Overdrive | EarthQuaker Plumes | `plumes` | `gain`, `tone`, `lvl`, `mode` |
| Distortion | ProCo RAT (LM308) | `rat_lm308` | `dist`, `filt`, `vol` |
| Distortion | ProCo RAT 2 | `rat2` | `dist`, `filt`, `vol` |
| Distortion | ProCo Turbo RAT | `turborat` | `dist`, `filt`, `vol` |
| Distortion | ProCo You Dirty RAT | `dirtyrat` | `dist`, `filt`, `vol` |
| Distortion | BOSS DS-1A | `ds1` | `dist`, `tone`, `lvl` |
| Fuzz | EHX Big Muff Pi | `bigmuff_pi` | `sust`, `tone`, `vol` |
| Fuzz | 1966 Fuzz Face (Germanium PNP) | `fuzzface_ge` | `fuzz`, `vol`, `rsrc` |
| Fuzz | 1969 Fuzz Face (Silicon NPN) | `fuzzface_si` | `fuzz`, `vol`, `rsrc` |
| Wah | Dunlop Cry Baby Wah | `crybaby_wah` | `pos` |

### 电子管前/后级、音调与调制（14 套）

- 电子管前级与倒相：`triode_12ax7`、`triode_stages`、`phase_inverter`
- 电子管功率级：`poweramp_6l6`、`poweramp_6l6_nfb`、`poweramp_6l6_mesa`、`poweramp_6l6_mesa_nfb`、`poweramp_el34`、`poweramp_el34_nfb`、`poweramp_el84`、`poweramp_pushpull`
- 音调网络与移相：`tonestack_rlc`、`tonestack_mesa`、`phase90_jfet`

---

## 快速使用

### KiCad 10 查看与仿真

直接用 KiCad 10 `eeschema` 打开任意 `schematics/<category>/*.kicad_sch`：
- 所有原理图均内嵌符号缓存，并通过相对路径 `../../lib/helion_spice.lib` 引用仿真模型库，无需配置全局符号表。
- 参考类原理图可直接通过 **Inspect → Simulator** 运行 `.op` / `.ac` 仿真。

### ngspice 命令行仿真

```bash
# 运行白盒母版测试台（部分 .ctrl 会写出波形至 out/，请先创建 out/）
mkdir -p out
ngspice -b cir/helion/ocd.cir

# 运行参考电路网表（需在对应子目录内运行以解析 ../../lib/helion_spice.lib；批处理模式需指定 -r 输出 raw 文件）
(cd cir/fuzz_distortion && ngspice -b -r /dev/null BigMuffPi.cir)
```

---

## 许可证

本仓库采用 **Mozilla Public License 2.0（MPL-2.0）**，详见 [LICENSE](LICENSE)。
参考电路拓扑来源于开源吉他电路社区公开资料，本仓库中的 KiCad 原理图、符号库与 `lib/helion_spice.lib` 均从头重写整理。
