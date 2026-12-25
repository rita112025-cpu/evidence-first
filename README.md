# evidence-first

把 SCADA BOQ PDF 表格解析成可溯源的工程實體（pdfplumber + SQLite）。不猜測、保留原文。

## 設計原則

- 原始檔是唯一證據，解析結果都是可以重建的衍生資料。
- 每一筆 BOQ 項目都能追溯到來源檔案的 SHA-256、版次、頁碼、表格與列號。
- 無法解析的欄位保留原始文字並記錄警告，不丟棄也不猜測。
- 尚未比對的項目標示為「未比對」，不會當成「沒問題」。

## 檔案

| 檔案 | 用途 |
|---|---|
| `scada_boq_analyzer.py` | 解析 BOQ PDF 表格，寫入工程實體 |
| `scada_ingestion_template.py` | 匯入 PDF 文字片段，並產生引用字串 |
| `scada_evidence_schema.sql` | SQLite 資料表與檢視 |
| `tests/test_boq_analyzer.py` | 單元測試（使用程式產生的假 BOQ） |

## 使用方式

```bash
pip install pdfplumber "markitdown[pdf]"

python scada_boq_analyzer.py BOQ.pdf RevC scada.db
python scada_ingestion_template.py document.pdf RevC scada.db
```

## 測試

```bash
pip install reportlab pdfplumber
python -m unittest discover tests
```

## 限制

- 表頭至少要有「說明」與「數量」欄才會被辨識為 BOQ 表格。
- PDF 分頁行為只在 markitdown 0.1.5 與文字型 PDF 測試過，掃描型 PDF 未驗證。
- 不支援把 v1 資料庫就地升級，請建立新的資料庫。
