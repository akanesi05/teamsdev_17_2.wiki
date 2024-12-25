# BlogView画面詳細設計 MORE POST

## 画面概要
BLOG詳細画面表示画面 MORE POST
カレント記事を除いた最新3件を表示するものとする

## コンポーネント一覧
| ID | コンポーネント名 | 種別 | 値:ラベル |
| :-- | :-- | :-- | :-- |
| C-01 | MOREPOST TITLE | タイトル | テキスト |
| C-02 | MOREPOST IMAGE | 画像 | 画像URL |
| C-03 | MOREPOST LINK | リンク | URL |

## アクション一覧
| ID | トリガー | イベント |
| :-- | :-- | :-- |
| A-01 | C-03 | onClick |

### A-01
1. MOREPOSTの記事idを取得し、blog/[記事ID] のURLに遷移させる


