# Initial situation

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
    branch OA2-dev order: 3
    checkout OA2-dev
    commit id: "B1"
    commit id: "B2" tag: "4.11.1"
    checkout development
    commit id: "feat 1++ D3"
    commit id: "D4"
```

# Hotfix to feature 1

I now want to make a fix to feature 1.  I know that this bug is related to the changes introduced in commit D1.  The commit D3 has made modifications to the code of feature 1 to the point that git is unable to really differentiate between D1 and D3.

## Initial fix

Fix the bug as it relates to the last common commit between OA2-dev and the development branch (tag 4.11.1) by branching from there into a hotfix branch, then merging back into OA2-dev.  Maybe there is another change (B3) to OA2-dev unrelated to the hotfix, then we can release 4.11.2.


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
    branch hotfix-oa2-dev order: 2
    branch OA2-dev order: 3
    checkout OA2-dev
    commit id: "B1"
    commit id: "B2" tag: "4.11.1"
    checkout development
    commit id: "feat 1++ D3"
    commit id: "D4"
    checkout hotfix-oa2-dev
    commit id: "H1"
    checkout OA2-dev
    merge hotfix-oa2-dev
    commit id: "B3" tag: "4.11.2"
```

# Adapt fix to development

Now we need to merge the fix into development.  Let's say this is not a simple merge because of the changes introduced by D3.  We will make the adaptation directly in the hotfix branch.  Commit H2 has the additional work to make the fix compatible with the changes introduced with D3.  Along the way, additional changes have been made in development (D5).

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
    branch hotfix-oa2-dev order: 2
    branch OA2-dev order: 3
    checkout OA2-dev
    commit id: "B1"
    commit id: "B2" tag: "4.11.1"
    checkout hotfix-oa2-dev
    commit id: "H1"
    checkout OA2-dev
    merge hotfix-oa2-dev
    checkout development
    commit id: "feat 1++ D3"
    commit id: "D4"
    checkout OA2-dev
    commit id: "B3" tag: "4.11.2"
    checkout hotfix-oa2-dev
    commit id: "H2"
    checkout development
    commit id: "D5"
```

# Merge hotfix into development

Now we can merge the fix into the development branch.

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
    branch hotfix-oa2-dev order: 2
    branch OA2-dev order: 3
    checkout OA2-dev
    commit id: "B1"
    commit id: "B2" tag: "4.11.1"
    checkout hotfix-oa2-dev
    commit id: "H1"
    checkout OA2-dev
    merge hotfix-oa2-dev
    checkout development
    commit id: "feat 1++ D3"
    commit id: "D4"
    checkout OA2-dev
    commit id: "B3" tag: "4.11.2"
    checkout hotfix-oa2-dev
    commit id: "H2"
    checkout development
    commit id: "D5"
    checkout development
    merge hotfix-oa2-dev
    commit id: "D6" tag: "4.12.0"
```

