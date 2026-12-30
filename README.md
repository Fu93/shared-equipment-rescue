# Shared Equipment Rescue / 共享儀器搶救

[English](#shared-equipment-rescue) · [繁體中文](#共享儀器搶救)

# Shared Equipment Rescue

When a microscope breaks down, Shared Equipment Rescue finds the affected bookings and proposes new slots. The lab manager can review each move and approve the revised schedule as a whole.

[Try the simulation](https://shared-equipment-rescue.onrender.com) · [Full bilingual guide](docs/REFERENCE.md#shared-equipment-rescue) · [Engineering decisions](docs/ENGINEERING_DECISIONS.md)

![The manager reviews a proposed schedule before confirming it](docs/screenshots/_shot_4_elicit.png)

## Reschedule two bookings

On a fresh board, enter **Confocal A is down until 4pm**. The system identifies bookings B2 and B4 and proposes plan P1. Select **Apply P1** to review both moves. Try **Cancel** first, then apply the plan again and select **Confirm**.

| Board | What changes |
|---|---|
| v1 | Chen and Wang have their original bookings. |
| v2 | The outage is recorded. Cancelling keeps both bookings in their original slots. |
| v3 | Chen moves to Confocal B at 11:15. Wang uses Confocal A at 16:00. |

```mermaid
flowchart LR
  Request --> MCP --> Rules --> Proposal --> Confirmation
  Confirmation -->|yes| VersionCheck --> Schedule
  Confirmation -->|cancel| Unchanged
```

## How approval works

The [scheduling engine](mcp_server/engine.py) checks equipment and time constraints. The server asks the manager to confirm through MCP, then checks the schedule version again before applying the plan. [Server tests](tests/test_server.py) cover what happens if someone edits the board during review.

A teammate led the product concept for the Amazon Developer Hackathon. I built and tested the scheduling workflow with AI coding tools.

## Try it locally

The hosted demo has a shared board, sample bookings and a simulated Alexa+ interface. For a private board or optional Amazon Bedrock integration, follow the [local setup guide](docs/REFERENCE.md#start-the-mcp-server-and-the-web-client). Run the core tests in a Python virtual environment.

```sh
python -m pip install -r requirements-dev.txt
python -m pytest -q tests/test_engine.py tests/test_server.py tests/test_readme_i18n.py
```

# 共享儀器搶救

共用顯微鏡故障時，系統會找出受影響的預約，建議可用的機台與時段。實驗室管理員可以逐筆檢查，再一次確認所有改期安排。

[開啟模擬看板](https://shared-equipment-rescue.onrender.com) · [完整雙語指南](docs/REFERENCE.md#共享儀器搶救) · [工程決策](docs/ENGINEERING_DECISIONS.md)

![管理員在確認前檢視新的排程](docs/screenshots/_shot_4_elicit.png)

## 試著為兩筆預約改期

在初始看板輸入 **Confocal A is down until 4pm**。系統會找出 B2 和 B4 兩筆預約，並提出 P1 方案。選擇 **Apply P1** 查看兩筆調整。先按 **Cancel**，再重新套用方案並按 **Confirm**。

| 看板 | 排程變化 |
|---|---|
| v1 | Chen 和 Wang 各自保有原始預約。 |
| v2 | 系統已記錄故障。取消方案後，兩筆預約仍在原時段。 |
| v3 | Chen 改到 11:15 使用 Confocal B，Wang 改到 16:00 使用 Confocal A。 |

```mermaid
flowchart LR
  Request --> MCP --> Rules --> Proposal --> Confirmation
  Confirmation -->|yes| VersionCheck --> Schedule
  Confirmation -->|cancel| Unchanged
```

## 管理員如何確認改期

[排程引擎](mcp_server/engine.py)先核對機台和時段限制。伺服器透過 MCP 請管理員確認，在套用方案前再次核對排程版本。[伺服器測試](tests/test_server.py)涵蓋管理員審閱期間有其他人修改排程的情境。

這是 Amazon Developer Hackathon 的團隊作品。隊友主導產品構想，我負責排程功能的實作與測試，開發時使用 AI 程式工具。

## 在本機試用

公開展示使用共用看板、範例預約和模擬的 Alexa+ 介面。若想使用獨立看板或串接 Amazon Bedrock，請參考[本機設定指南](docs/REFERENCE.md#啟動-mcp-伺服器與-web-client)。在 Python 虛擬環境中執行以下指令即可測試核心功能。

```sh
python -m pip install -r requirements-dev.txt
python -m pytest -q tests/test_engine.py tests/test_server.py tests/test_readme_i18n.py
```
