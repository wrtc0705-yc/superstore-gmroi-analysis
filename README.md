# Superstore 產品組合診斷：多品類營運預警系統


以 Superstore 銷售資料為基礎，將 17 個子類別拆解為 83 個中類別，並用「四齒輪」鑒於杜邦財務分析乘法 歸因動態四齒輪模型對GMROI 分解，判斷每個中類別的獲利效率與處置方向。此為電商高周轉模式下，兼顧降低資金風險與極大化利潤之預測模型。


> 本 repo **僅供參閱**，未經同意請勿複製、改作或商用。詳見 [LICENSE](LICENSE)。

---

## 分析重點

- **中類別分類：** 以關鍵字／正則表達式擷取，再以 LLM 協助修正，將 17 個子類別整理為 83 個中類別。
- **四齒輪 GMROI 分解：** `GM_Margin × GM_STR × GM_Markup × MinQ_Adj = GMROI_Direct`，可追溯是哪一個齒輪拖累整體效率。
- **四象限分類：** 以 `X_Final_Profit_Index`（獲利指數）與 `Y_Final_Qty_Index`（銷量指數）搭配公司平均 1.0 為門檻，分為 明星／金牛／帶路雞／落水狗。
- **Power BI 儀表板：** 共 4 個主要頁面，包含產品組合診斷（散佈圖、箱型圖）與杜邦深挖決策站。

## 儀表板截圖

<!-- 把截圖放進 docs/screenshots/ 後，移除下方註解符號 -->
<!--
![第 1 頁](docs/screenshots/page1.png)
![第 2 頁：產品組合診斷](docs/screenshots/page2.png)
![第 3 頁：杜邦深挖與決策站](docs/screenshots/page3.png)
-->

> 原始 `.pbix` 檔案不公開，僅提供截圖。

## 簡報

[簡報（僅供檢視）](<請貼上簡報檢視網址>)

## 資料說明（請務必閱讀）

| 檔案 | 說明 |
|---|---|
| `SampleSepart-superstore-data.xlsx` | 依 Kaggle 上的 Superstore 資料集整理、分表後的衍生版本（訂單、客戶、產品、庫存） |
| `AccurateStore.xlsx` | **模擬資料。** 依 Kaggle 資料集內容，由 Gemini（LLM）生成的文本資料，並非真實企業資料 |
| `GMROI_input_BI.xlsx` | 由 notebook 產出、提供給 Power BI 使用的彙總表 |

**重要聲明：**
1. `AccurateStore.xlsx` 為 LLM 生成之模擬資料，**庫存相關數值（例如期初存貨）非真實庫存**。GMROI 等庫存相關指標僅用於展示分析方法，結論不應直接視為真實營運建議。
2. 原始資料來源：<請貼上 Kaggle 資料集連結>，授權條款：<請填入該資料集頁面上的 License>。
3. 客戶姓名等欄位均為該公開範例資料集中的虛構資料。

## 專案結構

```
.
├─ README.md
├─ LICENSE
├─ requirements.txt
├─ notebook/
│  └─ 09Mprogram.ipynb      # 資料處理、分類、GMROI 計算
├─ data/                    # 放置上述三個 xlsx
└─ docs/screenshots/        # 儀表板截圖
```

## 如何重現

1. 安裝 Python 3.12 與套件：`pip install -r requirements.txt`
2. 將三個 xlsx 放入 `data/`。
3. 開啟 `notebook/09Mprogram.ipynb`，從專案根目錄啟動 Jupyter，使程式中的 `data/...` 相對路徑正確：
   ```bash
   jupyter notebook
   ```
4. **注意：** notebook 中有一個步驟會將結果寫回 `data/SampleSepart-superstore-data.xlsx` 的 `storage` 工作表（覆寫），執行前請先備份該檔案。

## 作者

<你的名字或 GitHub 帳號>
