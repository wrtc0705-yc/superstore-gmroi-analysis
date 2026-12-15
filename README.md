# Superstore 產品組合診斷：多品類營運預警系統
 基於結構化歸因動態四齒輪模型


以 Superstore 銷售資料為基礎，將 17 個子類別拆解為 83 個中類別，並借鑑杜邦財務分析的乘法歸因，以「動態四齒輪模型」分解 GMROI，判斷每個中類別的獲利效率與處置方向。此為電商高周轉模式下，兼顧降低資金風險與極大化利潤的預測模型。
本專案以商品獲利效率與資金運用為核心，建立商品組合診斷與決策輔助模型，透過歷史營運數據及理論庫存估算，辨識各中類別的獲利效率與潛在改善方向。

> 本 repo **僅供參閱**，未經同意請勿複製、改作或商用。詳見 [LICENSE](LICENSE)。

---

## 分析重點

- **中類別分類：** 以關鍵字／正則表達式擷取，再以 Gemini（LLM）語意對齊，將 17 個子類別整理為 83 個中類別。
- **四齒輪 GMROI 分解：** `GM_Margin × GM_STR × GM_Markup × MinQ_Adj = GMROI_Direct`，可追溯哪一個責任環節拖累整體效率。
- **四象限分類：** 以 `X_Final_Profit_Index`（獲利指數）與 `Y_Final_Qty_Index`（銷量指數）搭配公司平均 1.0 為門檻，分為 明星／金牛／帶路雞／落水狗。
- **Power BI 儀表板：** 共 4 個主要頁面，包含產品組合診斷（散佈圖、箱型圖）與杜邦分析決策站。原始 `.pbix` 檔案不公開，儀表板畫面請見簡報以及power bi儀表板使用的錄製影像可參見履歷專案展示。

## 簡報

[簡報副本（僅供檢視）](https://docs.google.com/presentation/d/1Yxei2WE_Z0r6sJMQZ-cDfR3M62X10gna/edit?usp=sharing&ouid=105493356178685238131&rtpof=true&sd=true)

## 資料說明（請務必閱讀）

| 檔案 | 說明 |
|---|---|
| `SampleSepart-superstore-data.xlsx` | 依 Tableau 官方示範資料集 Superstore 整理、分表後的衍生版本（訂單事實表、客戶維度、產品維度），另含各品類訂購量統計與安全庫存估算表（`storage`） |
| `AccurateStore.xlsx` | 產品維度表，內含經規則加 Gemini（LLM）協助分類產出的中類別標籤 `core_category` |
| `GMROI_input_BI.xlsx` | 由 notebook 產出、提供給 Power BI 使用的 83 個中類別彙總表 |

**重要聲明：**
1. **資料來源：Sample Superstore Data ，為kaggle資料集裡沿用** Tableau 官方示範資料集 Superstore（下載頁：  https://public.tableau.com/app/learn/sample-data ） ，為虛構零售公司的示範資料，客戶姓名等欄位皆為虛構。本專案資料經分表與整理，授權與使用規範請以原發佈頁面為準。
原kaggle資料集-作者:Sandipani Tribedi (下載:  https://www.kaggle.com/datasets/sanutribedi/sample-superstore-data/data  )
2. **無真實庫存帳：** Superstore 不含庫存資料。本專案的期初存貨（Isi／Ici）為依訂購量統計、EOQ 逆推，並以歷史最小訂購量 `Min_Q` 作為最小起訂量（MOQ）的代理變數所推估的理論值，資金成本以固定 15%／年為假設，**並非真實庫存或真實企業資料**。結論用於展示分析方法，不宜直接視為真實營運建議。
3. 中類別標籤由規則與 LLM 協助產生，可能有少量誤分類。
## Data Source & Attribution

本專案以 Tableau Sample Superstore 虛構零售示範資料作為分析基礎，使用透過 Kaggle 取得的資料版本。

- **Original Dataset:** [Sample Superstore Data](https://www.kaggle.com/datasets/sanutribedi/sample-superstore-data)
- **Kaggle Contributor:** Sandipani Tribedi (@Sandipanitribedi)
- **Original Sample Data Provider:** [Tableau Public Sample Data](https://public.tableau.com/app/learn/sample-data)

本專案自行進行資料整理、資料表拆分、中類別分類、衍生指標計算及分析模型建構。`AccurateStore.xlsx` 與 `GMROI_input_BI.xlsx` 為本專案自行建立的分析結果表。

**License Notice:** The Kaggle dataset currently displays its license as "Unknown". The original dataset is therefore not redistributed in this repository. Users should refer to the original source and verify applicable usage permissions before obtaining or redistributing the data.

本專案原創程式碼、分析方法及文件之使用規範，請參閱根目錄中的 LICENSE。

第三方資料及其衍生內容仍須遵守各自適用的權利與授權條款。

## 專案結構

```
├── data/
│   ├── AccurateStore.xlsx
│   ├── GMROI_input_BI.xlsx
│   └── SampleSepart-superstore-data.xlsx(kaggle下載)
├── notebook/
│   └── 09Mprogram.ipynb
├── presentation/
│   └── NNN新大數據副本專題_Data前18頁_v9.2_修正定稿版.pptx
├── LICENSE
├── README.md
└── requirements.txt```

## 如何重現

1. 安裝 Python 3.12 與套件：`pip install -r requirements.txt`
2. 下載本專案，保持 `data/` 與 `notebook/` 資料夾的相對位置不變。
3. 從專案根目錄啟動 Jupyter，使程式中的 `data/...` 相對路徑正確：
   ```bash
   jupyter notebook
   ```
4. 本 notebook 直接讀取已完成分類的 `AccurateStore.xlsx`，**不需要任何 API 金鑰**。
5. **注意：** notebook 中有一個步驟會將結果寫回 `data/SampleSepart-superstore-data.xlsx` 的 `storage` 工作表（覆寫），執行前請先備份該檔案。

## 作者

wrtc0705-yc
