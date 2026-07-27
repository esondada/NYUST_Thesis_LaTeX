# NYUST_Thesis_LaTeX
本專案提供國立雲林科技大學（NYUST）智慧數據科學研究所碩士論文之 LaTeX 模組化規範範本，由碩士生林奕廷維護與釋出。本範本嚴格符合教務處最新公佈之論文格式規範，整合校徽浮水印、中文/英文摘要、目錄自動生成、BibLaTeX APA 7th 參考文獻格式及附錄支援。

---

## 🎓 碩士論文資訊 / Thesis Details

* **論文題目**：基於遷移學習之帕金森氏症診斷微調模型研究 (*Fine-tuned Transfer Learning Models for Parkinson's Disease Diagnosis*)
* **作者**：林奕廷 (Yi-Ting Lin)
* **指導教授**：喬納維 博士 (Advisor: Chaudhary Naveed Ishtiaq, Ph.D.)
* **畢業學校/系所**：國立雲林科技大學 智慧數據科學研究所
* **論文永久網址 (HDL)**：[https://hdl.handle.net/11296/u269k4](https://hdl.handle.net/11296/u269k4)

---

```text
NYUST_Thesis_LaTeX/
├── main.tex                    # 碩論 LaTeX 主檔 (含封面、中文/英文摘要、致謝、內文與頁面格式設定)
├── references.bib              # BibLaTeX 參考文獻資料庫 (APA 7th 格式)
├── README.md                   # GitHub 專案首頁說明檔 (中英雙語對照)
├── .gitignore                  # Git 忽略檔 (過濾 .aux, .bcf, .log 等 LaTeX 編譯中間檔)
├── LICENSE                     # MIT 開源授權條款
└── figures/                    # 論文圖資料夾
    ├── YUNTECH_Watermark.png   # 雲科大官方校徽浮水印
    ├── Flowchart.png           # 研究流程圖 (Methodology Roadmap)
    ├── healthy.png             # 健康對照組螺旋圖範例
    ├── parkinson.png           # 帕金森氏症患者螺旋圖範例
    ├── batch8_grid/            # Batch Size = 8 之 Grid Search 損失函數圖
    └── batch32_grid/           # Batch Size = 32 之 Grid Search 損失函數圖
```

---

## 🛠️ LaTeX 環境需求與字型設定 / Requirements & Font Configurations

本範本需使用 **XeLaTeX** 編譯器以支援中文字型渲染及 UTF-8 編碼。

### 1. 系統需求 (System Requirements)
* **TeX 發行版**: TeX Live 2022/2023/2024, MacTeX, 或 MiKTeX
* **編譯引擎 (TeX Engine)**: `XeLaTeX`
* **文獻處理器 (Bibliography Processor)**: `Biber` (搭配 `biblatex` 套件)

### 2. 字型設定 (Font Settings)
預設針對 macOS 系統設定內建字型，若使用 Windows 或 Linux，請調整 `main.tex` 導言區之字型設定：

| 語言/類型 | 預設設定 (macOS) | Windows 建議替換 | Linux 建議替換 |
| :--- | :--- | :--- | :--- |
| **英文內文** | Times New Roman | Times New Roman | Liberation Serif |
| **中文內文** | BiauKaiTC Regular (標楷體) | DFKai-SB (標楷體) | AR PL UKai TW |
| **中文等寬** | BiauKaiTC Regular | DFKai-SB | AR PL UKai TW |

---

## 📄 編譯步驟 / Compilation Guide

### 方法一：使用 CLI 命令列 (Recommended)

使用 `latexmk` 可自動處理交叉引用與參考文獻編譯：

```bash
# 使用 latexmk 一鍵自動編譯
latexmk -xelatex main.tex

# 清除編譯產生的中間檔
latexmk -c
```

### 方法二：手動分步編譯 (Manual Steps)
```bash
xelatex main.tex      # 第一編譯：生成 auxiliary 檔案
biber main            # 解析 references.bib 參考文獻
xelatex main.tex      # 第二編譯：嵌入文獻與引註
xelatex main.tex      # 第三編譯：修正目錄與頁碼交叉引用
```
