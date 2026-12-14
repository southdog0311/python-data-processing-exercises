# python-data-processing-exercises

以 Python 練習文字計數、Map／Reduce、MongoDB 與資料視覺化的課程專案。

## 專案導覽與使用方式

- `counting-map.ipynb` 示範文字處理、計數與 multiprocessing。
- `reduce.ipynb` 練習 reduce 與文字統計。
- `holoview.ipynb` 使用 HoloViews、hvPlot、Datashader 與 Pandas。
- `simple_mongoDB.py` 示範 PyMongo 操作。

先建立 Python 虛擬環境，依範例安裝 `jupyter pandas numpy pymongo holoviews hvplot datashader colorcet`，執行 `jupyter notebook` 後開啟對應筆記本。

計數範例讀取 `bible.txt`，需將現有 `bible (2).txt` 複製為該名稱或調整程式路徑。多程序範例使用 `from check import checks`，需將 `check .py` 複製為 `check.py`。MongoDB 範例執行前需設定自己的資料庫連線。

## 既有專案說明

# big_data

## 文件依據

本文件依公開主分支的目錄、既有文件與可讀取原始碼整理。上述指令與操作流程尚待實際環境驗證。

[GitHub 專案](https://github.com/southdog0311/python-data-processing-exercises)
