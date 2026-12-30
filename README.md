# Shared Equipment Rescue / 共享儀器搶救

[English](#shared-equipment-rescue) · [繁體中文](#共享儀器搶救)

# Shared Equipment Rescue

When a shared microscope fails, a facility manager needs to know which bookings can move, which constraints matter and who can approve the replacement plan.

[Try the simulation](https://shared-equipment-rescue.onrender.com) · [Full bilingual guide](docs/REFERENCE.md#shared-equipment-rescue) · [Engineering decisions](docs/ENGINEERING_DECISIONS.md)

![The proposed plan waits for the manager to confirm](docs/screenshots/_shot_4_elicit.png)

## Try cancelling a plan

Report **Confocal A is down until 4pm** on a fresh board. The outage affects bookings B2 and B4. Review plan P1, choose **Apply P1** and cancel. No booking should move. Apply again and confirm to see the two changes.

| Board | What the manager can verify |
|---|---|
| v1 | Original bookings |
| v2 | Outage recorded. Cancelling leaves both blocked bookings in place. |
| v3 | Chen moves to Confocal B at 11:15. Wang uses Confocal A at 16:00. |

```mermaid
flowchart LR
  Request --> MCP --> Rules --> Proposal --> Confirmation
  Confirmation -->|yes| VersionCheck --> Schedule
  Confirmation -->|cancel| Unchanged
```

## Team and evidence

A teammate led the product concept for the Amazon Developer Hackathon. Hao En Fu handled implementation and testing with AI coding assistance. The [engine](mcp_server/engine.py) checks scheduling constraints. The [server tests](tests/test_server.py) exercise confirmation and stale plans.

The hosted board uses synthetic bookings and a simulated Alexa+ interface. Visitors share its state. Bedrock is off on the hosted demo. For an isolated board, use the [two-terminal setup](docs/REFERENCE.md#start-the-mcp-server-and-the-web-client). Run the core tests in a Python virtual environment.

```sh
python -m pip install -r requirements-dev.txt
python -m pytest -q tests/test_engine.py tests/test_server.py tests/test_readme_i18n.py
```

# 共享儀器搶救

共用顯微鏡故障時，管理員得先找出受影響的預約，核對可替代的機台和時段，再決定是否同意改期。

[開啟模擬看板](https://shared-equipment-rescue.onrender.com) · [完整雙語指南](docs/REFERENCE.md#共享儀器搶救) · [工程決策](docs/ENGINEERING_DECISIONS.md)

![管理員確認前，重排方案保持待處理](docs/screenshots/_shot_4_elicit.png)

## 先試一次取消

在初始看板輸入 **Confocal A is down until 4pm**。系統會找出 B2 和 B4 兩筆預約。檢查 P1，按下 **Apply P1** 再取消。兩筆預約都應留在原位。重新套用並確認後，再核對兩項變更。

| 看板 | 管理員可以查核的結果 |
|---|---|
| v1 | 初始預約 |
| v2 | 系統已記錄故障。取消後，兩筆受影響的預約仍在原位。 |
| v3 | Chen 改到 11:15 使用 Confocal B，Wang 改到 16:00 使用 Confocal A。 |

```mermaid
flowchart LR
  Request --> MCP --> Rules --> Proposal --> Confirmation
  Confirmation -->|yes| VersionCheck --> Schedule
  Confirmation -->|cancel| Unchanged
```

## 團隊分工與驗證

這是 Amazon Developer Hackathon 的團隊作品。隊友主導產品構想，Hao En Fu 在 AI 程式工具協助下負責實作與測試。[排程引擎](mcp_server/engine.py)檢查排程限制，[伺服器測試](tests/test_server.py)驗證確認流程和過期方案的處理。

公開展示使用虛構預約和模擬的 Alexa+ 介面，所有訪客共用看板，Bedrock 預設關閉。若想使用獨立看板，請依[完整指南](docs/REFERENCE.md#共享儀器搶救)開啟兩個終端機。在 Python 虛擬環境可執行以下核心測試。

```sh
python -m pip install -r requirements-dev.txt
python -m pytest -q tests/test_engine.py tests/test_server.py tests/test_readme_i18n.py
```
