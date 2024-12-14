# BlogView画面詳細設計
|        <div align="left">PC画面</div>       |         <div align="left">SP画面</div>        |
|:-----------|:------------|
| ![Blog View](https://github.com/user-attachments/assets/77ad5519-5eb1-4d01-a4e5-bf79c40d94c1) | ![Blog View - Mobile](https://github.com/user-attachments/assets/35c5aaa2-73ba-45a6-8a60-9dff9dc92577) |
```
補足
上記デザインをもとに詳細設計に起こしたという前提とします。
```
## 画面概要
BLOG詳細画面表示画面
```
補足
大まかに下記3項目表示するページ
・CURRENT 詳細画面
・CURRENT BLOGを除いた3件表示
・COMMENTS 追加機能
```
## URL
/blog/[id]

## コンポーネント一覧
| ID | コンポーネント名 | 種別 | 値:ラベル |
| :-- | :-- | :-- | :-- |
| C-01 | ヘッダー | ヘッダー | - |
| C-02 | タイトル | タイトル | 記事タイトル |
| C-03 | アイコン | 画像 | 製作者アイコン画像 |
| C-04 | 画像 | 画像 | 記事画像 |
| C-05| テキスト | テキスト | 記事テキスト |
| C-06| More Posts タイトル | テキスト | More Posts 記事タイトル |
| C-07| More Posts 画像 | 画像 | More Posts 記事画像 |
| C-08| Comments 入力 | input | コメント入力内容 |
| C-09| Comments Addボタン | button | コメント入力追加ボタン |
| C-10| Comments 投稿リスト アイコン | 画像 | Comments投稿者のアイコン |
| C-11| Comments 投稿リスト テキスト | 画像 | Comments投稿者のテキスト |
| C-12| Comments 投稿リスト 投稿時間 | テキスト | Comments投稿者の投稿時間 |

## アクション一覧
| ID | トリガー | イベント |
| :-- | :-- | :-- |
| A-01 | C-08入力 | onChange |
| A-02 | C-09押下 | onClick |

### A-01
1. C-08にて入力された内容を投稿者の情報に紐付けする

### A-02
1. A-01にて記述している内容を実行し、Commentsリストの一番前に追加するボタン
    1. C-10 = 投稿者のアイコンを表示
    3. C-11 = C-08にて入力されたコメントを表示
    4. C-12 = C-09を押下した時間を表示


