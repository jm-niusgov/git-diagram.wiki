```mermaid
---
config:
  logLevel: 'debug'
  theme: 'base'
  gitGraph:
    showBranches: true
    showCommitLabel: true
    mainBranchName: "development"
---


gitGraph
    commit id: "feat 1 D1"
    commit id: "D2" tag: "4.11.0"
    branch OA2-dev
    checkout OA2-dev
    commit id: "B1"
    commit id: "B2" tag: "1.2.1"
    checkout development
    commit id: "feat 1++ D3"
    commit id: "D4"
```
