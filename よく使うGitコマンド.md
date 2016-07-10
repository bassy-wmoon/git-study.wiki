#ブランチの確認

* ローカルのブランチ確認

```
git branch
```

* リモートのブランチ確認

```
git branch -r
```

* 追跡中のブランチ確認

```
git branch -vv
```

#ブランチの作成

* カレントブランチからブランチを作成

```
git checkout -b branch_name
```

* リモートからクローンしてブランチを作成

```
git checkout -b branch_name origin/branch_name
```

#ブランチの切り替え

```
git checkout branch_name
```

#指定したファイルのチェックアウト

```
git checkout コミット file_path
```