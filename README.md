# IR Converter

![C++17](https://img.shields.io/badge/C%2B%2B-17-blue.svg)
![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)
![Platform](https://img.shields.io/badge/Platform-Windows%20(GUI%20%2F%20CLI)%20%7C%20Linux%20(CLI)-lightgrey.svg)

スイープIR（ESS / リニアスイープ）のデコンボリューションと、バルーンIR / ピストルIRなどのインパルス録音の抽出・整形を行い、DAW やゲームエンジンに組み込める WAV（`PCM 16-bit` / `PCM 24-bit` / `IEEE Float 32-bit`）へ変換する **外部依存ゼロ** の C++17 ツールです。

Windows ネイティブ GUI（Win32 API）とクロスプラットフォーム CLI の両方を同梱しています。

## 主な特徴

- **スイープIR デコンボリューション**
  - **ESS（対数サインスイープ / Farina 法）**: 解析的な逆フィルタとの畳み込みで、高調波歪み成分を線形IRから時間軸上で分離
  - **参照スイープWAV指定**: 正則化ウィーナーフィルタ（周波数ドメイン除算）によるデコンボリューションに対応
  - **測定用スイープ生成**: ESS / リニアスイープ WAV（末尾無音付き）を直接書き出し可能
- **バルーンIR / ピストルIR 整形**
  - ピーク位置自動検出＆先頭トリム（プリディレイ保護マージン指定可）
  - 末尾ノイズフロア自動トリム＆最大長カット
  - DCオフセット除去、2次 Butterworth HPF / LPF、コサインフェードイン/アウト
- **組み込み向け出力**
  - `PCM 16-bit` / `PCM 24-bit` / `IEEE Float 32-bit`
  - モノラルダウンミックス、リサンプリング（Catmull-Rom 補間＋アンチエイリアシング LPF）
  - `Peak` / `RMS` / `None` 正規化
- **解析・品質確認**
  - Peak / RMS dBFS 表示、クリッピング警告、RT60 概算（Schroeder 後方積分 / T30 外挿）
  - GUI 上での波形プレビュー表示

## 動作環境・ビルド方法

### 必要なツール
- CMake 3.16 以上
- C++17 対応コンパイラ（MSVC / MinGW-w64 / GCC / Clang）
- Ninja（または任意の CMake ジェネレータ）

### クローン・ビルド・テスト

```bash
git clone https://github.com/<your-username>/ir-converter.git
cd ir-converter

cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release
ctest --test-dir build -C Release --output-on-failure
```

ビルドすると `build/`（MSVC の場合は `build/Release/`）配下に以下が生成されます。
- `ir_converter_gui.exe` — Windows GUI 版（Windows のみ）
- `ir_converter` / `ir_converter.exe` — CLI 版
- `ir_tests` / `ir_tests.exe` — 単体テスト

## GUI の使い方（Windows）

`ir_converter_gui.exe` をダブルクリック、またはターミナルから起動します。

```powershell
.\build\ir_converter_gui.exe
```

1. **動作モード**を選択（スイープIR / インパルスIR / 測定用スイープWAV生成）
2. 入力 WAV を **「参照...」** または **ドラッグ＆ドロップ** で指定（出力先 `*_ir.wav` が自動提案されます）
3. 必要に応じて **スイープ設定**・**整形／出力設定** を調整
4. 実行ボタンで変換し、波形プレビューとログ（Peak / RMS / 推定 RT60 / 警告）を確認

> 参照スイープ WAV を空欄にすると、`f0` / `f1` / `長さ` / `種別` から解析的にスイープを復元してデコンボリューションします。実録音した参照スイープを使う場合は「参照スイープ」欄に指定してください。

## CLI の使い方

### 1. 測定用スイープ信号を生成

```bash
./build/ir_converter gen-sweep -o sweep.wav --type ess --sr 48000 --f0 20 --f1 20000 --duration 5.0 --tail 2.0 --amp 0.8 --format pcm24
```

### 2. スイープ録音から IR をデコンボリューション

**解析的 ESS（Farina 逆フィルタ畳み込み・歪み分離）:**
```bash
./build/ir_converter sweep -i recorded_sweep.wav -o room_ir.wav --type ess --f0 20 --f1 20000 --duration 5.0 --hpf 25 --format float32
```

**参照スイープ WAV 指定（正則化ウィーナーデコンボリューション）:**
```bash
./build/ir_converter sweep -i recorded_sweep.wav --ref sweep.wav -o room_ir.wav --reg 1e-4 --format pcm24
```

### 3. バルーンIR / ピストルIR を抽出・整形

```bash
./build/ir_converter impulse -i balloon.wav -o balloon_ir.wav --pre-ms 2.0 --tail-db -65 --fade-out-ms 40 --hpf 30 --normalize peak --target-db -1.0 --format pcm24
```

### 4. WAV 情報の確認

```bash
./build/ir_converter info balloon_ir.wav
```

## CLI オプション一覧

### スイープ / 生成オプション（`gen-sweep` / `sweep`）

| オプション | 説明 | デフォルト |
| --- | --- | --- |
| `--ref <sweep.wav>` | 参照スイープ WAV（指定時は正則化デコンボリューション） | なし |
| `--type <ess\|linear>` | スイープ種別 | `ess` |
| `--f0 <hz>` | 開始周波数 (Hz) | `20` |
| `--f1 <hz>` | 終了周波数 (Hz) | `20000` |
| `--duration <sec>` | スイープ本体の長さ (秒) | `5.0` |
| `--tail <sec>` | `gen-sweep` 時の末尾無音 (秒) | `2.0` |
| `--amp <0..1>` | `gen-sweep` 時の振幅 | `0.8` |
| `--sweep-sr <hz>` | `gen-sweep` 時のサンプリングレート | `48000` |
| `--method <farina\|reg>` | 解析的 ESS の手法切替 | `farina` |
| `--reg <ratio>` | 正則化係数（大きいほどノイズ耐性↑・鋭さ↓） | `1e-4` |

### 整形・出力オプション（`sweep` / `impulse`）

| オプション | 説明 | デフォルト |
| --- | --- | --- |
| `--format <fmt>` | 出力形式: `pcm16` / `pcm24` / `float32` | `pcm24` |
| `--sr <hz>` | 出力サンプリングレート変換（`0` = 変更なし） | `0` |
| `--mono` | モノラルへダウンミックス | オフ |
| `--normalize <mode>` | 正規化モード: `peak` / `rms` / `none` | `peak` |
| `--target-db <db>` | 正規化ターゲットレベル (dBFS) | `-1.0` |
| `--hpf <hz>` | ハイパスフィルタ遮断周波数（`0` = オフ） | `0` |
| `--lpf <hz>` | ローパスフィルタ遮断周波数（`0` = オフ） | `0` |
| `--no-dc-remove` | DC オフセット除去を無効化 | 有効 |
| `--no-trim-start` | ピーク手前の無音トリムを無効化 | 有効 |
| `--pre-ms <ms>` | 先頭トリム時にピーク手前に残すマージン (ms) | `2.0` |
| `--no-trim-tail` | 末尾ノイズフロアの自動トリムを無効化 | 有効 |
| `--tail-db <db>` | 末尾トリムの閾値（ピーク比 dB） | `-70.0` |
| `--max-sec <sec>` | IR の最大長制限（`0` = 無制限） | `0` |
| `--fade-in-ms <ms>` | 先頭コサインフェード (ms) | `0.5` |
| `--fade-out-ms <ms>` | 末尾コサインフェード (ms) | `30.0` |

## プロジェクト構成

```text
ir-converter/
├── .github/workflows/ci.yml   # GitHub Actions (Windows / Ubuntu)
├── CMakeLists.txt
├── LICENSE                    # MIT License
├── README.md
├── include/ir/
│   ├── audio_buffer.hpp       # 内部倍精度オーディオバッファ
│   ├── dsp.hpp                # スイープ生成・デコンボリューション・後処理・RT60推定
│   ├── fft.hpp                # Radix-2 FFT・畳み込み・正則化デコンボリューション
│   └── wav_io.hpp             # 自前 WAV 読み書き
├── src/
│   ├── audio_buffer.cpp
│   ├── dsp.cpp
│   ├── fft.cpp
│   ├── wav_io.cpp
│   ├── main.cpp               # CLI
│   └── gui_main.cpp           # Win32 GUI
└── tests/
    └── test_ir.cpp            # 単体テスト
```

## 対応 WAV フォーマット

- **入力**: PCM `8 / 16 / 24 / 32-bit`、IEEE Float `32 / 64-bit`、`WAVE_FORMAT_EXTENSIBLE`
- **出力**: `pcm16` / `pcm24` / `float32`

## 調整のコツ

- **ノイズが多い環境でのスイープデコンボリューション**: `--reg` を `1e-3` 〜 `1e-2` 程度に上げ、必要に応じて `--hpf 30` をかけると低域の暴れを抑えられます。
- **バルーン / ピストル録音**: ピーク直前の立ち上がりが切れないよう `--pre-ms 2.0` 程度を残し、環境音が残る場合は `--tail-db -55` 〜 `-65` や `--fade-out-ms 50` で自然に落とします。
- **ゲームエンジン組み込み向け**: 負荷軽減のため `--sr 48000`（または `44100`）、`--max-sec 2.0`、`--format pcm16` または `float32` を指定するのが定番です。

## アルゴリズム概要

- **ESS（Exponential Sine Sweep）**: $f(t) = f_0 (f_1/f_0)^{t/T}$ で掃引し、時間反転＋指数減衰包絡 $e^{-t/L}$ を掛けた逆フィルタと畳み込むことで高調波歪みを分離します。
- **正則化デコンボリューション**: 周波数領域で $H(f) = \dfrac{Y(f) X^*(f)}{|X(f)|^2 + \lambda}$ を計算し、ゼロ割り・ノイズ増幅を抑えて逆変換します（$\lambda = \text{reg} \cdot \max |X(f)|^2$）。
- **RT60 概算**: Schroeder 後方積分によるエネルギー減衰曲線（EDC）から `-5 dB` 〜 `-35 dB` の区間長（T30）を求め、2倍して RT60 を推定します。

## License

[MIT](LICENSE)
