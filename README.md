# Selenium Twitch Mobile E2E Test

這是一個使用 Selenium 與 Pytest 撰寫的 Twitch 行動版網站端對端測試專案。
測試會以 Chrome 的行動裝置視窗尺寸與 iPhone User-Agent 開啟
`https://m.twitch.tv/`，模擬使用者搜尋遊戲、瀏覽直播內容並進入直播主頁面。

## 測試流程

- 開啟 Twitch mobile 網站
- 搜尋 **StarCraft II**
- 向下捲動並選取直播主
- 確認搜尋結果與直播主頁面已載入
- 等待影片元素出現，並儲存 `streamer_page.png` 截圖

測試操作示意：

![Twitch Automation Demo](docs/output.gif)

## 環境需求

- Linux
- Python 3.9
- Google Chrome 或 Chromium
- ChromeDriver
- Pipenv

ChromeDriver 的版本需要與本機 Chrome/Chromium 版本相容。預設測試使用的執行檔路徑是
`/usr/bin/chromedriver`。

## 安裝

### 使用安裝腳本

在專案根目錄執行：

```bash
bash scripts/install.sh
```

腳本會執行以下工作：

- 安裝 Pipenv
- 根據 `Pipfile` 建立虛擬環境並安裝 Selenium、Pytest
- 安裝 Chromium 與 ChromeDriver
- 設定目前 shell 的 `PYTHONPATH`

腳本需要 `sudo` 權限來安裝系統套件。

### 手動安裝

若不使用安裝腳本，可以分別執行：

```bash
pip install pipenv
pipenv install
sudo apt update
sudo apt install -y chromium chromium-driver
```

## Pipenv 使用方式

`Pipfile` 定義了專案使用的 Python 版本與套件：

- `selenium`：操作瀏覽器
- `pytest`：執行測試

常用指令如下：

```bash
# 建立或更新虛擬環境與套件
pipenv install

# 查看虛擬環境資訊
pipenv --venv

# 進入 Pipenv shell
pipenv shell

# 在虛擬環境中直接執行指令
pipenv run python --version
pipenv run pytest -s

# 離開 Pipenv shell
exit
```

## 執行測試

在專案根目錄執行：

```bash
pipenv run pytest -s
```

`pytest.ini` 已設定測試目錄為 `src/tests`，因此不需要另外指定測試檔案。
測試預設會開啟可視化瀏覽器；若要在無頭模式執行，請在
`src/tests/test_twitch_mobile_site.py` 啟用：

```python
chrome_options.add_argument("--headless")
```

測試完成後，截圖會輸出到專案根目錄的 `streamer_page.png`。

## 專案結構

```text
.
├── Pipfile                         # Pipenv 套件與 Python 版本設定
├── pytest.ini                      # Pytest 測試設定
├── scripts/install.sh              # 環境安裝腳本
├── src/pages/twitch_home_page.py   # Twitch Page Object 與操作方法
└── src/tests/test_twitch_mobile_site.py
									# Twitch mobile E2E 測試案例
```

## 注意事項

- 測試需要網路連線，並依賴 Twitch 當前的頁面結構與元素選擇器。
- Twitch 的內容、載入時間或頁面結構變更時，測試可能需要更新。
- 若出現 `chromedriver` 找不到的錯誤，請確認 `/usr/bin/chromedriver` 存在，或更新測試中的 Service 路徑。