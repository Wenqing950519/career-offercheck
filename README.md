# career-offercheck｜選 offer

拿到實習 offer，但不知道該去還是該逃。這個 skill 會背調公司、重建你實際會做的工作，然後**現在就給你一個決定**。

Career Tools 五階段的第 ⑤ 步：**「我拿到 offer 了，該去嗎，還是快逃。」**
→ [完整平台與其他階段](https://github.com/Wenqing950519/career-tools)

## 怎麼用

複製 [`SKILL.md`](SKILL.md) 的內容，貼進有連網搜尋與程式執行能力的 AI（Claude Code、或任何能跑 Python 的環境），然後給它公司名稱與職缺內容。

給得越多越準，但**給得少它也會給你決定**：

| 你有的資訊 | 效果 |
| --- | --- |
| 公司 + 職稱 | 用最保守的方式判斷，信心標低 |
| 加上 JD | 能重建你實際會做的工作 |
| 加上面試筆記 | 能評估主管、帶領方式與實際運作 |
| 加上薪資條件、你的背景、其他選項 | 能算機會成本 |

## 它回答的唯一問題

> 如果你現在把接下來 3–6 個月投進去，實際帶得走什麼，這個回報值不值得你的時間與真正的機會成本？

## 它的硬性立場

**一定給你一個現在就能用的決定**：去、有條件去、或不要去。

它不會說「資訊不足，再觀察看看」，也不會叫你回去問公司、列一堆面試問題清單、或建議你「再多面幾家看看」。證據少只會降低信心與壓低評分基準，**不會讓它拒絕決定**。

## 保守基準（Base Case）

它把資訊分成四類再評分：

- **已確認**——納入基準
- **可能但未證實**——只當作上檔空間，不能拉高正式評分
- **未知**——降低信心。需要那個資訊才能給高分的項目，一律用中低基準
- **負面證據**——直接計入風險

例如：沒有找到 mentor 的證據，不代表沒有 mentor，但也不能因此拿到高的帶領評分。

## 產出

三份檔案，`report.json` 是唯一真實來源：

| 檔案 | 用途 |
| --- | --- |
| `report.json` | 結構化評估、五項評分、最終判斷 |
| `report.md` | 給你讀的版本 |
| `report.html` | 排版好的繁體中文報告，可截圖可存檔 |

Markdown 與 HTML 裡不會出現 JSON 裡沒有的主張，三份都通過驗證器檢查。

## 它不做的事

- 不做求職搜尋、履歷編修、面試準備
- 不寫給雇主的問題清單
- 不做企業盡職調查或大規模 OSINT
- 不會為了讓報告看起來完整而編造事實

## 開發者

```bash
python scripts/validate_report.py report.json
python scripts/validate_report.py report.json --markdown report.md
python scripts/render_html.py report.json report.html
python scripts/validate_report.py report.json --markdown report.md --html report.html
```

方法論見 [`references/methodology.md`](references/methodology.md)，評分規則見 [`references/scoring.md`](references/scoring.md)，證據紀律見 [`references/evidence.md`](references/evidence.md)。

---

Made by [Li-Sheng](https://lisheng.cv)
