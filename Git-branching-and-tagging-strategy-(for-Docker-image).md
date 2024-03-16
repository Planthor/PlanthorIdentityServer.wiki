```mermaid
gitGraph
    commit
    commit tag: "v1.0.0" type: HIGHLIGHT
    commit
    branch "feat/"
    checkout main
    commit tag: "v1.1.0" type: HIGHLIGHT
    checkout "feat/"
    commit
    commit
    checkout main
    merge "feat/"
    commit
    branch "fix/"
    commit
    commit
    checkout main
    merge "fix/"
    commit tag: "v1.1.1" type: HIGHLIGHT
    commit
    commit id: "HEAD" tag: "latest" type: HIGHLIGHT
```