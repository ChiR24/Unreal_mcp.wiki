Temporary page to check what the wiki renders. It will be removed shortly.

> [!NOTE]
> Alert note.

> [!TIP]
> Alert tip.

> [!WARNING]
> Alert warning.

<p align="center"><img id="raw" src="https://raw.githubusercontent.com/wiki/ChiR24/Unreal_mcp/assets/banner.svg" alt="raw url" width="100%"></p>

![relative](assets/banner.svg)

<img alt="wiki url" src="https://github.com/ChiR24/Unreal_mcp/wiki/assets/banner.svg" width="320">

```mermaid
sequenceDiagram
    autonumber
    participant M as AI model
    participant G as unreal tool
    participant E as Unreal Editor
    M->>G: search
    G-->>M: rows + nextCall
    M->>G: execute
    G->>E: validated request
    E-->>G: result
    G-->>M: data + receipt
```

```mermaid
mindmap
  root((unreal))
    Core
      manage_asset
    World
      build_environment
```

```mermaid
flowchart LR
    A[Request]:::step --> B{Token?}:::check
    B -- no --> X[401]:::bad
    B -- yes --> C[Editor queue]:::ok
    classDef step fill:#1f6feb,stroke:#1f6feb,color:#fff
    classDef check fill:#6e7681,stroke:#6e7681,color:#fff
    classDef bad fill:#da3633,stroke:#da3633,color:#fff
    classDef ok fill:#238636,stroke:#238636,color:#fff
```

- [ ] task open
- [x] task done

<details><summary><b>Question?</b></summary>

Answer with **markdown** and `code`.

```json
{ "a": 1 }
```

</details>

<table>
<tr>
<td width="50%" valign="top">

### 🚀 Card one
Text in a card.

</td>
<td width="50%" valign="top">

### 📦 Card two
More text.

</td>
</tr>
</table>

<div align="center">

⬅️ [Home](Home) &nbsp;·&nbsp; [FAQ](FAQ) ➡️

</div>

Press <kbd>Ctrl</kbd>+<kbd>Z</kbd>.
