# Pacenote

[English](README.md)

Pacenote 透過結構化 Markdown 紀錄維護專案歷史與目前狀態，支援 agent 交接、跨 session 的工作延續，以及復原。

目前以 agent skill 的形式提供。

## 目的

你可以透過紀錄了解專案目前的狀態與下一步。繼續工作或換 agent 接手時，再查閱先前的嘗試、證據與決策理由。

Pacenote 適合跨 session 或多個 agent 參與的專案。它的規則針對以下常見問題：

- 根據過期的聊天摘要繼續工作。
- 沒有保存失敗結果，導致重複嘗試同一條路。
- 把寫進狀態檔的假設當成已驗證事實。
- 用最新一次動作摘要覆蓋整個專案狀態。
- 換 agent 接手後，遺失原本做決策的理由。
- 驗證仍待完成，卻回報整個工作已經完成。

你可以在沒有 Git 的情況下使用，也能用於程式開發以外的專案。能在聊天室一次解決的小任務通常不需要狀態檔。

## 工作流程與功能

### 專案狀態檔

Pacenote 在專案內使用三個 Markdown 檔案：

```text
.pacenote/
├── state.md
├── journal.md
└── decisions.md
```

- `state.md`：整體目標（含設計意圖與使用者要求）、目前工作段落、進度、已知事實、不確定事項、驗證狀態、下一步，以及最後更新時間與更新人。
- `journal.md`：工作節點、證據、結果、失敗嘗試與部分進展。
- `decisions.md`：影響後續工作的選擇、決定者、理由、取捨，以及對先前決策的替代。

這三個檔案合稱專案的 **Project Control Block**，名稱借自作業系統。Agent 保存足夠的狀態，讓下一個 session 能接續工作；紀錄摘要整理操作與結果，不照抄整段聊天或命令輸出。

額外工作紀錄沿用專案既有安排。State 說明它們的位置、分工與更新時機，讓 agent 配合專案慣例找到並維護相關紀錄。若既有慣例與使用者要求都未確定新的紀錄安排，先討論再採用。

### 預設流程

1. 讀取目前狀態、相關 journal 紀錄與適用的決策；依據已改變或看起來不合理的地方，重新評估並說明影響。
2. 查看本次任務需要的實際專案證據。
3. 開始工作前，說明 mode、預計動作與範圍。
4. 在授權範圍內執行有明確終點的工作。
5. 確認修改確實落地，並驗證結果；若驗證待完成或交由他人執行，就明確回報。
6. journal、state、decisions 一起更新，回報新結果前也要更新，並保存值得延續的決策。

工作期間要保持狀態最新，失敗或中斷時也要記錄。紀錄需要更新與精簡時使用 tidy（整理）；需要檢查一致性、完整性及與實際專案證據的差異時使用 align（對齊）。不必每輪或每次交接都執行。換階段或換目標時，agent 會提議 tidy 和 align；交接或預計壓縮上下文前提議 tidy。這兩種時機都會檢查目標是否漂移。同一主題出現多個版本或矛盾時提議 tidy，矛盾範圍較廣則提議 align。換階段或換目標時，另外列出目前限制工作的條件供使用者回顧；某個限制擋掉有證據支持的選項時，也會提出。

接手時，agent 會比對 state 的最後更新時間與較新的紀錄。若 state 沒有反映新證據，會先回報它可能過期，再決定是否依賴。

### 操作入口

Pacenote 是同一套套件，提供主入口與三個操作入口，共用協定、流程與模板。

| 入口 | 用途 |
|---|---|
| `pacenote` | 查看或接續工作，並在已授權任務期間維護既有紀錄。 |
| [`pacenote-init`](skills/pacenote-init/SKILL.md) | 建立專案紀錄，不覆蓋既有內容。 |
| [`pacenote-tidy`](skills/pacenote-tidy/SKILL.md) | 依已知進展與現有證據更新、精簡紀錄，不啟動全面核實。 |
| [`pacenote-align`](skills/pacenote-align/SKILL.md) | 在指定範圍內，讓紀錄彼此對齊，並與實際專案證據對齊，修正不一致之處。 |

日常維護不需要另外呼叫 update。Tidy 可以用於交接前整理；一般交接仍由主入口處理。Align 已包含必要的更新與精簡，不必完成後再呼叫一次 tidy。

Tidy 主要整理目前的 state 快照。必要時可以向 journal 補記尚未保存的歷史或有意義的整理節點，但不會壓縮、重寫、刪除或重新編號既有 journal 紀錄。不需要修改時，不硬加一筆紀錄。

操作說明要做什麼；`read`、`execute`、`fix` 說明目前如何進行。明確要求執行操作，包括直接呼叫其入口，會授權該操作在目標專案的紀錄修改。Agent 自動載入入口不代表取得這項授權；即使指定操作，預覽或僅檢查的要求仍維持唯讀。這些操作都不授權無關的專案修改或 Git commit。

### 使用模式與授權

| Mode | 用途 |
|---|---|
| `mode=read` | 檢查與回報，不修改專案檔案。 |
| `mode=execute` | 執行已明確授權、有明確終點的目標。 |
| `mode=fix` | 在明確授權範圍內，修復有證據的失敗、狀態偏移或中斷的工作。 |

發現問題不代表獲得修復授權。除非使用者限制相關編輯，維護既有 Pacenote 紀錄是已授權實作或修復的一部分。新建 `.pacenote/` 則需要明確同意。

工作即將超出既有授權範圍時，agent 先回到 read 模式詢問使用者；已授權範圍內的工作不重複索取同意。

### 驗證與復原

Agent 要確認修改是否落地，以及是否達到要求的結果。若某項檢查由使用者或外部驗證者執行，agent 在取得證據前應將它記為待驗證。

紀錄不能取代直接證據或具權威性的專案要求。如果紀錄與實際狀態不符，agent 應調查差異，並只在獲得寫入授權的範圍內修正紀錄。

要求與適用決策定義應達到什麼，當前證據說明實際發生什麼。兩者有落差時記錄差距，不為了符合結果而降低要求。

記錄決策時，說明適用範圍和依據。暫時安排只在約定範圍內適用。Agent 可以依新證據重新評估技術選擇，變更使用者已作出的決定前須先取得同意。

整理或交接時，分清楚哪些嘗試失敗、哪些結果還沒有定論、哪些想法尚未測試。對有潛力但暫緩的工作，保留已知發現、待確認的問題、暫停原因和值得重新評估的條件。

權威來源互相矛盾時，先確認其中一份是否已取代另一份。若仍有衝突，說明分歧，只暫停受影響的操作，其他已授權且不受影響的工作可以繼續。

### Git 參照

Git 追蹤檔案版本；Pacenote 追蹤專案的語意狀態。Pacenote 的維護不依賴 commit，使用 skill 也不代表授權提交 Git commit。

提交時，在 journal 記錄 Git commit SHA。當有助於交接或辨識測試過的版本時，也可以在 state 記錄參照用的 Git commit。測試結果與 Git commit 結果分開記錄。

使用 Pacenote 不需要把 `.pacenote/` 放進 Git。

## 安裝

將這個 repository 放進目前 agent client 設定的 skill 目錄，資料夾名稱使用 `pacenote`。保留 `SKILL.md`、`skills/`、`references/`、`templates/` 與 `agents/` 的相對結構；操作入口引用共用檔案，不各自複製規則。

不同 client 對巢狀入口的發現方式可能不同，直接呼叫前應確認三個操作名稱已出現在清單中。主入口也能依 init、tidy、align 的要求讀取對應入口；若要讓各操作出現在 client 的選單中，可能需要額外的發現設定。

Skill 目錄放可重複使用的規則。各專案的 `.pacenote/` 放自己的紀錄。

如果 client 沒有原生 skill 載入功能，可以要求它在使用協議前先讀取本 repository 的 [`SKILL.md`](SKILL.md)。

### 更新

如果是手動 Git clone 的安裝方式，可以執行：

```bash
git -C <pacenote-skill-directory> pull --ff-only
```

更新前先檢查本地對 skill 的修改。更新 skill 不會自動重寫既有專案紀錄。

## 使用範例

### 選擇操作

在 Codex 已發現操作入口時，可以直接選擇或提及：

```text
$pacenote-init
$pacenote-tidy
$pacenote-align
```

其他 client 的呼叫前綴可能不同。也可以在主入口以操作名稱或目的提出要求。請在要求中說明目標專案，以及編輯或驗證限制。

### 為新專案建立紀錄

```text
使用 Pacenote，幫這個專案建立 .pacenote/。
先讀既有專案檔案，不確定的地方要標註。
```

Agent 使用內附模板，不覆蓋既有紀錄。

### 唯讀接手

```text
讀取這個專案的 Pacenote 紀錄並查看目前狀態。
告訴我阻塞點與下一步，不要修改任何東西。
```

Agent 使用 `mode=read`，在聊天室回報差異，不直接修正檔案。

### 實作或修復指定範圍

```text
在既有報表頁面新增 CSV 匯出並測試。
維護既有 Pacenote 紀錄，不要 commit 或 push。
```

```text
修復這份測試輸出顯示的失敗。
保持修復範圍，並把結果記錄在既有 Pacenote 檔案。
```

Agent 使用 `mode=execute` 或 `mode=fix`，驗證相關修改，並在任務授權範圍內維護既有紀錄。

### 要求文件對齊

```text
檢查 Pacenote 紀錄是否符合目前專案。
更新矛盾或不完整的紀錄，並回報仍需要驗證的說法。
```

對齊是在檢查紀錄，本身不代表專案裡的每個說法都已經驗證正確。

### 更新與精簡紀錄

```text
依已知進展 tidy 這個專案的 Pacenote 紀錄。
合併 state 的重複內容，保留歷史與待驗證事項，不執行全面對齊。
```

Tidy 會在編輯後檢查受影響的紀錄，本身不授權新實驗、執行時測試或廣泛事實查核。

## 檔案介紹

| 路徑 | 用途 |
|---|---|
| [`SKILL.md`](SKILL.md) | 主入口、共通規則與操作路由。 |
| [`skills/`](skills/) | init、tidy、align 操作入口。 |
| [`references/state-files.md`](references/state-files.md) | 檔案分工、ID、條目指引與版本參照。 |
| [`references/workflow.md`](references/workflow.md) | read、execute、fix、建立、tidy、對齊與交接流程。 |
| [`references/verification.md`](references/verification.md) | Implementation checks、outcome verification 與證據邊界。 |
| [`references/recovery.md`](references/recovery.md) | 狀態偏移、中斷的工作、來源衝突、歷史修正與缺少的檔案。 |
| [`templates/`](templates/) | 經授權建立專案紀錄時使用的模板。 |
| [`agents/openai.yaml`](agents/openai.yaml) | Codex skill 的介面 metadata。 |

## 目前狀態與限制

目前標記版本：**0.4.0**。

Pacenote 沿用 [nasa-skill](https://github.com/ycyopen/nasa-skill)（網路與系統管理 NA/SA 課程用的 skill）的狀態紀錄機制，不保留其課程特化的系統操作規則。開發方向依據專案使用回饋調整。

- 協議不保證事實正確、執行成功或交接完整。
- Agent 的載入與遵循程度會因模型、client、context 與設定而異。
- 狀態檔可能過期，重要判斷仍需要當前證據。
- 目前沒有初始化 script、自動對齊排程或自動化 agent 評估套件。
- 不要把憑證或其他敏感資訊放進會分享給他人的紀錄。
