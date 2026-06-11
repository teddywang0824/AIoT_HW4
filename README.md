# RSP_demo

以 **Raspberry Pi 4** 為部署目標的剪刀、石頭、布手勢辨識專案。  
本專案包含傳統機器學習、CNN、transfer learning、多模型統一測試，以及即時攝影機 Demo 流程。

---

## 1. 專案簡介

本專案是為了完成電腦視覺課程作業而建立，核心任務如下：

- 在 Raspberry Pi 4 上成功執行模型測試與即時辨識
- 比較不同模型架構的辨識效果
- 呈現 `Accuracy`、`Precision`、`Recall`、`F1-score`
- 選出可實際用於 Demo 的模型

目前專案已完成：

- 多種傳統模型訓練與測試
- 多種深度學習模型訓練與測試
- 統一模型評估腳本 `demo/test.py`
- 即時攝影機推論腳本 `demo/carema.py`
- Raspberry Pi 4 實機截圖
- HW4 報告初稿 `hw4_report.md`
- AI 協作紀錄 `chatlog.md`

---

## 2. 專案結構

```text
RSP_demo/
├─ dataset/
│  ├─ train/
│  │  ├─ rock/
│  │  ├─ paper/
│  │  └─ scissors/
│  └─ test/
│     ├─ rock/
│     ├─ paper/
│     └─ scissors/
│
├─ demo/
│  ├─ carema.py
│  ├─ test.py
│  ├─ requirements.txt
│  ├─ rps_svm_model.pkl
│  ├─ rps_hog_svm_model.pkl
│  ├─ rps_pca_svm_model.pkl
│  ├─ rps_pca_rf_model.pkl
│  ├─ rps_rf_model.pkl
│  ├─ rps_small_cnn.keras
│  ├─ rps_mobilenetv2.keras
│  └─ rps_efficientnetb0.keras
│
├─ train/
│  ├─ requirements.txt
│  ├─ train_svm.py
│  ├─ train_hog_svm.py
│  ├─ train_pca_svm.py
│  ├─ train_pca_rf.py
│  ├─ train_rf.py
│  ├─ train_small_cnn.py
│  ├─ train_mobilenetv2.py
│  └─ train_efficientnetb0.py
│
├─ part_1/
│  ├─ test.jpg
│  └─ carema.jpg
│
├─ model_utils.py
├─ hw4_report.md
├─ chatlog.md
└─ README.md
```

---

## 3. 各資料夾與檔案用途

### `dataset/`

資料集依類別分成：

- `rock`
- `paper`
- `scissors`

資料切分如下：

| Split | Rock | Paper | Scissors | Total |
|---|---:|---:|---:|---:|
| Train | 840 | 840 | 840 | 2520 |
| Test | 124 | 124 | 124 | 372 |

### `model_utils.py`

共用工具模組，負責：

- 類別名稱與標籤管理
- 影像讀取
- 不同模型的前處理
- HOG 特徵擷取
- 測試輸出格式

重要輸入尺寸：

- `IMAGE_SIZE = (64, 64)`：傳統模型
- `CNN_IMAGE_SIZE = (64, 64)`：Small CNN
- `MOBILENET_IMAGE_SIZE = (96, 96)`：MobileNetV2
- `EFFICIENTNET_IMAGE_SIZE = (224, 224)`：EfficientNetB0

### `train/`

各模型的訓練腳本：

- `train_svm.py`：Baseline SVM
- `train_hog_svm.py`：HOG + SVM
- `train_pca_svm.py`：PCA + Linear SVM
- `train_pca_rf.py`：PCA + Random Forest
- `train_rf.py`：Random Forest
- `train_small_cnn.py`：自建 Small CNN
- `train_mobilenetv2.py`：MobileNetV2 transfer learning
- `train_efficientnetb0.py`：EfficientNetB0 transfer learning

### `demo/`

- `test.py`：統一模型測試入口
- `carema.py`：即時攝影機推論
- `*.pkl` / `*.keras`：已訓練完成的模型

### `part_1/`

Raspberry Pi 4 實機執行截圖：

- `test.jpg`
- `carema.jpg`

### `hw4_report.md`

本次 HW4 的正式報告檔。

### `chatlog.md`

專案開發與 AI 協作紀錄。

---

## 4. 模型與目前結果

目前已完成的主要離線測試結果如下：

| 模型 | 類型 | Accuracy |
|---|---|---:|
| Baseline SVM | 傳統 ML | 68.28% |
| HOG + SVM | 傳統 ML | 63.44% |
| PCA + Linear SVM | 傳統 ML | 61.29% |
| PCA + Random Forest | 傳統 ML | 52.15% |
| Random Forest | 傳統 ML | 56.45% |
| Small CNN | 深度學習 | 83.33% |
| MobileNetV2 | 深度學習 | 93.82% |
| EfficientNetB0 | 深度學習 | 87.37% |

補充說明：

- `MobileNetV2` 是目前離線測試中最高準確率的模型
- `EfficientNetB0` 是本次 Raspberry Pi 實機 Demo 採用的模型
- `Small CNN` 與 `EfficientNetB0` 是本次正式報告主比較的兩個新模型架構

---

## 5. 環境需求

### Windows 本機

- Python 3
- `uv`

### Raspberry Pi

- Raspberry Pi 4
- Python 3
- `uv`
- USB 攝影機
- 可透過 VNC 使用 GUI

---

## 6. 安裝方式

本專案統一使用 `uv` 管理虛擬環境與套件。

在專案根目錄執行：

```bash
uv venv .venv
uv pip install -r train/requirements.txt
uv pip install -r demo/requirements.txt
```

若 Raspberry Pi 只做推論與 Demo，可只安裝：

```bash
uv venv .venv
uv pip install -r demo/requirements.txt
```

---

## 7. 訓練模型

以下指令皆在專案根目錄執行。

### Baseline SVM

```bash
uv run python train/train_svm.py
```

### HOG + SVM

```bash
uv run python train/train_hog_svm.py
```

### PCA + Linear SVM

```bash
uv run python train/train_pca_svm.py
```

### PCA + Random Forest

```bash
uv run python train/train_pca_rf.py
```

### Random Forest

```bash
uv run python train/train_rf.py
```

### Small CNN

```bash
uv run python train/train_small_cnn.py
```

### MobileNetV2

```bash
uv run python train/train_mobilenetv2.py
```

### EfficientNetB0

```bash
uv run python train/train_efficientnetb0.py
```

---

## 8. 測試模型

統一使用：

```bash
uv run python demo/test.py -m <模型檔>
```

範例：

```bash
uv run python demo/test.py -m rps_svm_model.pkl
uv run python demo/test.py -m rps_small_cnn.keras
uv run python demo/test.py -m rps_mobilenetv2.keras
uv run python demo/test.py -m rps_efficientnetb0.keras
```

此腳本會依模型類型自動套用對應前處理，並輸出：

- Accuracy
- Precision
- Recall
- F1-score

---

## 9. 即時攝影機 Demo

### Small CNN

```bash
uv run python demo/carema.py -m demo/rps_small_cnn.keras
```

### MobileNetV2

```bash
uv run python demo/carema.py -m demo/rps_mobilenetv2.keras
```

### EfficientNetB0

```bash
uv run python demo/carema.py -m demo/rps_efficientnetb0.keras
```

### Baseline SVM

```bash
uv run python demo/carema.py -m demo/rps_svm_model.pkl
```

`carema.py` 會顯示：

- ROI 區域
- 預測結果
- FPS
- 模型類型

---

## 10. Raspberry Pi / VNC 使用說明

本專案的即時 Demo 是在 Raspberry Pi 4 的 GUI 環境下執行，並透過 VNC 觀看畫面，因此：

- 可直接保留 OpenCV 視窗
- 不需要改成純 SSH 無畫面模式
- 適合做課堂展示與錄影

建議實測流程：

1. 先測 `Small CNN`
2. 再測 `MobileNetV2`
3. 再測 `EfficientNetB0`
4. 觀察啟動速度、FPS、穩定度與實際辨識表現


