## タスクを開始する時
1. Projectsのタスクカードを「進行中」に移動
1. `git checkout develop` (既にdevelopブランチにいる場合は不要）
1. `git pull origin develop` (`git pull`も可)
1. `git checkout -b feature/[作業する内容 or #<作業するissueの番号>`
1. コードを書く
1. `git add .`
1. `git commit -m "[今回の作業内容]"`
1. `git pull origin develop`
1. `git push origin HEAD` (もしくは`git push origin [作業しているブランチ名]`)
1. GitHub上でPullRequestを行う
1. PullRequest内で作業したissueを`close #<作業したissueの番号>`という形で記述する
1. 作業した内容を記述する
1. PullRequest完了

## マージ済みブランチの処理
プルリク→マージした後は、定期的にブランチを削除して下さい。
### リモートリポジトリ 
ブランチ一覧から削除していく
### ローカルリポジトリ
ターミナル

#### 1つずつ削除する場合
```
git checkout develop
git branch -d [ブランチ名]
```
#### 一括削除したい場合
```
git checkout develop
git branch | xargs git branch -d
```
-dをつけることで、マージ済みのブランチのみ削除できます。

## パッケージマネージャー
本プロジェクトでは`yarn`で統一をお願いします。

## ワイヤーフレーム
[XDワイヤーフレーム](https://xd.adobe.com/view/9db2957c-6550-4f47-9779-45924b55168f-c8e1/)

## デザインカンプ
[デザインカンプ](https://xd.adobe.com/view/7c6b87e3-303e-4a2d-a45c-dd1c25517587-2938/)