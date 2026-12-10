## 專案開發須知

現行行為的權威來源是 [`docs/behavior.md`](docs/behavior.md)。本檔只保留開發導覽；安裝與使用方式見 [`README.md`](README.md)，安裝後設定見 [`plugin/after-install.md`](plugin/after-install.md)。

### 文件分工

- [`CONTEXT.md`](CONTEXT.md)：領域詞彙表，不存放設定、實作流程或行為規格。
- [`docs/behavior.md`](docs/behavior.md)：provider／footer、設定與失敗處理、auto reset、憑證與 home、歷史、安裝及發版契約，並明列既有實作限制與未驗證事項。
- `docs/adr/`：由既有設計回溯整理的重要取捨，不代表新增功能：
  - [0001：Standalone plugin 與開發／發行版本分離](docs/adr/0001-standalone-plugin.md)
  - [0002：明確授權的持久 auto-reset 交易](docs/adr/0002-durable-auto-reset.md)
  - [0003：Host 管理 OAuth lifecycle 與耗盡憑證降級](docs/adr/0003-host-owned-oauth.md)
  - [0004：Best-effort 永久歷史與 profile-safe home](docs/adr/0004-best-effort-history.md)

修改行為時同步維護 behavior；更改詞義時更新 CONTEXT。只有重要且具有真實取捨的架構決策才新增 ADR，不為每次檔案搬移或設定調整建單獨紀錄。

### Repo layout

| 檔案 | 職責 |
| --- | --- |
| `plugin/plugin.yaml` | Manifest：`kind: standalone`，宣告 `transform_llm_output` 與 `pre_llm_call` 兩個 hook；不放 runtime 設定或 `requires_env`。 |
| `plugin/__init__.py` | 使用 package-relative import，重新匯出 `register(ctx)`。 |
| `plugin/usage.py` | 有序 provider 偵測／dispatch、normalized usage 與 summary。 |
| `plugin/providers/codex_usage.py` | 唯讀憑證解析、usage／credit list 與單次 consume transport，不 refresh 或自動重試 POST。 |
| `plugin/providers/minimax_usage.py` | MiniMax API key 解析與 usage 正規化。 |
| `plugin/hooks/footer_hook.py` | 同步註冊兩個 hook、可用時註冊 `/usagehook`，附加 footer 與 notice。 |
| `plugin/footer_config.py` | 每次可處理的回覆重讀可選 model 行設定，型別錯誤 fail closed。 |
| `plugin/autoreset.py` | 授權／weekly threshold、credit 選擇、lock、持久冪等狀態、cooldown 與一次性 notice。 |
| `plugin/autoreset_audit.py` | 隱私最小化的 best-effort history append、hash 去重與寬鬆讀取。 |
| `plugin/hermes_home.py` | Plugin-owned 檔案的 profile-safe home resolver，不包含 provider 憑證檔或 installer 的路徑解析。 |
| `plugin/after-install.md` | 隨 plugin 出貨的安裝後提示；Hermes CLI 會顯示，installer 與 dashboard 不會。 |
| `install.py` | 單檔安裝／移除 CLI，只複製 `plugin/`，不安裝整個 repo。 |
| `tests/` | 合成憑證與暫存 home 的本機測試，不應使用真實 reset credit。 |

### 開發指令

Repo root 的 `pyproject.toml` 是開發用的，不隨 plugin 出貨。Python 下限為 3.10，uv 使用 non-package mode；runtime 依賴 pin 在專案既有的 host baseline，並非宣稱已對所有新版 Hermes 重新測試。

```bash
uv sync
uv run pytest
uv run ruff check .
uv run ty check
uv lock --check
```

Provider standalone 腳本會讀真實憑證並發出網路查詢，不要當作離線驗證執行。開發 metadata 的固定 `0.0.0` 不代表 plugin 發行版本；發行以 release manifest 與 `plugin/plugin.yaml` 為準。

### 重要維護邊界

- Auto reset 預設關閉；啟用是不可逆消耗的明確授權。不可為文件驗證啟用或消耗 credit。
- 目前 provider 仍直接讀憑證檔／環境來源，尚未遷移至 Hermes public secret/request API。OAuth refresh lifecycle 屬於 Hermes；不要在 plugin 加入獨立 refresh。
- 持久化 request／credit ID 不等於跨請求帳號綁定；不得將鎖、cooldown 或 notice 寫成超出現行實作的保證。完整限制見 behavior。
- 只出貨 `plugin/` 目錄，且需明確 enable。安裝旗標順序、版本 guard、dashboard 的版本化觀察與 streaming caveat 均見 behavior／README，不在本檔維護第二份操作契約。
