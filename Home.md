Welcome to the test wiki!

```mermaid
graph LR;
  subgraph クライアント
    usr[fa:fa-user ユーザー]
  end
  subgraph MAMANSOFT
    sup[fa:fa-user サポートチーム]
      click sup "http://blog.mamansoft.net/"
    dev[fa:fa-user 開発チーム]
    usr --> |1. サポート願い| sup;
    sup --> |2. 情報共有| dev
    dev --> c1{3. 修正可否検討}
      c1 --> |4. 可能なら対応予定| sup
      c1 --> |4. 不可能なら理由| sup
    sup --> |5. 返答| usr
  end
```