# Halfduplex servo hub

![PCB 3D top](images/pcb-top.png)

Feetech 系バスサーボ（SCS/STS、A2505 / Molex 5267 互換）向けに、**電源分配**と**半二重 UART バッファ**を 1 枚にまとめた基板です。
USB-C（5 V）または KF301 ターミナルからの外部電源をサーボとMCUへ供給します。
ESP32 などの MCU とは 5 ピンヘッダでつなぎます。

基板サイズは **48 × 38 mm**（2 層、板厚 1.6 mm）。四隅に M2 取付穴（φ 2.2 mm）があります。

## 機能概要

| ブロック | 内容 |
|---|---|
| 電源入力 | USB-C 6P（CC 5.1 kΩ）／KF301-5.0-2P ターミナル |
| サーボ電源 | USB 経路は AO3401A 理想ダイオード相当、外部は SS54。TVS（SMAJ9.0A）＋ 220 µF バルク |
| 5 V 降圧 | SY8113BADC（FB = 75 k / 10 k → 約 5.1 V）→ MCU 側 5 V 系 |
| 半二重 | SN74LVC1G126（TX）＋ SN74LVC1G125（RX）＋ SS8550 自動方向切替 |
| サーボ I/F | A2505WV-3P × 2（GND / VSERVO / SDATA） |
| MCU I/F | 2.54 mm 1×5（5V / GND / 3V3 / MCU_RX / MCU_TX） |

電源経路のイメージ:

```
USB-C VBUS ── Q_USB1/Q_USB2 (AO3401A) ──┐
                                        ├─ VSERVO ── J_SRV1 / J_SRV2
J_TERM VIN ── D_EXT (SS54) ─────────────┘
                  │
                  └─ D_VIN → VIN_BUCK → SY8113 → 5V_BUCK ─┬─ D_BUCK ─┐
USB VBUS ── D_USB ────────────────────────────────────────┴─ 5V_ESP ─┤→ J_ESP
MCU 3V3 ─────────────────────────────────────────────────────────────┘
```

## コネクタピン配置

### J_ESP（MCU、ピン 1 = 角パッド側）

| Pin | シルク | ネット | 接続先 |
|---|---|---|---|
| 1 | 5V | `5V_ESP` | MCU の 5 V 入力（あれば） |
| 2 | GND | `GND` | GND |
| 3 | 3V3 | `3V3_ESP` | **MCU の I/O 電圧（必須）**。バッファ電源 |
| 4 | MCU RX | `MCU_RX` | MCU の UART RX |
| 5 | MCU TX | `MCU_TX` | MCU の UART TX |

- `3V3` には必ず MCU 側の 3.3 V を入れてください。ここに 5 V を入れると SDATA / MCU_RX が 5 V 駆動になります。
- シルクの `MCU TX` / `MCU RX` は、ESP の TX / RX をそのまま挿す向きです。

### J_SRV1 / J_SRV2（サーボ、A2505WV-3P）

| Pin | ネット | 備考 |
|---|---|---|
| 1 | `GND` | |
| 2 | `VSERVO` | サーボ電源 |
| 3 | `SDATA` | 半二重データ |

### J_TERM / J_USBC（電源入力）

| コネクタ | 用途 |
|---|---|
| `J_USBC` | USB-C 5 V（PD なし）。CC1/CC2 に 5.1 kΩ |
| `J_TERM` | 外部 DC（シルク `DC IN 5V`）。ピン 1 = +、ピン 2 = GND |

**USB-C とターミナルは同時に使わないでください。** どちらか一方のみ接続してください。

## 仕様

| 項目 | 内容 |
|---|---|
| 外形 | 48.0 × 38.0 mm、2 層、1.6 mm |
| 取付穴 | M2 × 4（四隅、穴径 2.2 mm） |
| サーボ出力 | A2505WV-3P × 2 |
| MCU | 2.54 mm 1×5 ピンヘッダ |
| 保護 | SMAJ9.0A（VSERVO）、SDATA 用 ESD（H5VSD3B） |
| バルク | 220 µF THT（`C_BULK`、手実装想定） |

## リポジトリ構成

```
kicad/          KiCad プロジェクト（.kicad_pro / .kicad_sch / .kicad_pcb）
libs/           LCSC 由来のシンボル・フットプリント・3D
fab/            JLCPCB 発注用一式
images/         PCB 画像（3D / レイヤー）
```

KiCad 10 で `kicad/halfduplex-servo-hub.kicad_pro` を開いてください。

## JLCPCB 発注

`fab/` に必要なファイルがあります。

| ファイル | 用途 |
|---|---|
| `halfduplex-servo-hub-JLCPCB.zip` | Gerber + drill |
| `halfduplex-servo-hub-BOM-JLCPCB.csv` | 部品表（LCSC） |
| `halfduplex-servo-hub-CPL-JLCPCB.csv` | 座標・回転 |

1. [jlcpcb.com/quote](https://jlcpcb.com/quote) に zip をアップロード
2. PCB Assembly を有効化し、BOM / CPL をアップロード
3. 配置プレビューで向きを確認してから注文

実装対象は SMD 36 点（BOM 19 行）です。次は **手ハンダ**（BOM / CPL 対象外）です。

- 取付穴 `H1`–`H4`
- `J_USBC` 以外のコネクタ: `J_TERM` / `J_SRV1` / `J_SRV2` / `J_ESP`
- 電解 `C_BULK`（220 µF）

Extended 部品が 6 点あるため、JLCPCB の Extended フィーダ料金が別途かかります。

## 画像

| ファイル | 内容 |
|---|---|
| [`images/pcb-iso.png`](images/pcb-iso.png) | 3D 斜め |
| [`images/pcb-top.png`](images/pcb-top.png) | 3D 上面 |
| [`images/pcb-bottom.png`](images/pcb-bottom.png) | 3D 下面 |
| [`images/pcb-layers-top.png`](images/pcb-layers-top.png) | 2D レイヤー上面 |
| [`images/pcb-layers-bottom.png`](images/pcb-layers-bottom.png) | 2D レイヤー下面 |
