# kouun_web

農業アプリ「耕雲（こううん）」の紹介サイト（https://kouun.app ）です。アプリの紹介、お知らせ、使い方、更新履歴、利用規約と個人情報の取扱いを載せています。

## 中身

| 場所 | 内容 |
|---|---|
| `public/` | 公開するファイル一式（HTML・CSS・画像） |
| `tools/` | `kouun_docs` の原稿（Markdown）からページを作るスクリプト |
| `wrangler.jsonc` | Cloudflare Workers の設定（`public/` を静的サイトとして出す） |
| `AGENTS.md` | このリポジトリで作業するAI向けの決まりごと |
| `CLAUDE.md` | Claude Codeに、`AGENTS.md`と全フォルダに共通の決まりごと（`kouun_docs`の`master/AGENTS.md`）を読み込ませる |

## ページの作り方

使い方・更新履歴・規約のページは、`kouun_docs` の原稿から作ります。原稿が変わったら、該当するスクリプトを実行します。

```sh
.venv/bin/python tools/gen_howto.py    # 使い方（/howto/）
.venv/bin/python tools/gen_history.py  # 更新履歴（/history/）
.venv/bin/python tools/gen_legal.py    # 利用規約・個人情報の取扱い（/legal/）
```

## 公開

`main` に push すると、Cloudflare（Workers Builds）が自動で公開します（1分ほどかかります）。反映されないときは、ダッシュボードの Deployments でビルドの結果を見ます。
