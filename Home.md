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
    branch OA2-dev
    checkout OA2-dev
    commit id: "B1"
    commit id: "B2" tag: "1.2.1"
    checkout development
    commit id: "feat 1++ D3"
    commit id: "D4"
```

# Hotfix to feature 1

I now want to make a fix to feature 1.  I know that this bug is related to the changes introduced in commit D1.  The commit D3 has made modifications to the code of feature 1 to the point that git is unable to really differentiate between D1 and D3.

## Initial fix

Fix the bug as it relates to the last common commit, D2 (tag 4.11.0) by branching from there into a hotfix branch, then merging into OA2-dev.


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
    branch hotfix-oa2-dev
    branch OA2-dev
    checkout OA2-dev
    commit id: "B1"
    commit id: "B2" tag: "1.2.1"
    checkout development
    commit id: "feat 1++ D3"
    commit id: "D4"
    checkout hotfix-oa2-dev
    commit id: "H1"
    checkout OA2-dev
    merge hotfix-oa2-dev
```

# Adapt fix to development

Now we need to merge the fix into development.  Let's say this is not a simple merge because of the changes introduced by D3.  There are a couple of ways to do this.  Let's make things a little simpler, and create a new branch for the change to development.  We create that branch, then merge the hotfix in.  After the merge, we may have to do some additional work to make the fix compatible with the changes introduced with D3.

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
    branch hotfix-oa2-dev
    branch OA2-dev
    checkout OA2-dev
    commit id: "B1"
    commit id: "B2" tag: "1.2.1"
    checkout development
    commit id: "feat 1++ D3"
    commit id: "D4"
    checkout hotfix-oa2-dev
    commit id: "H1"
    checkout OA2-dev
    merge hotfix-oa2-dev
    checkout development
    branch hotfix-development
    checkout hotfix-development
    merge hotfix-oa2-dev
    commit id: "adapt to D3"
```


