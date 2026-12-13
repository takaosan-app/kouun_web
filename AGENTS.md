# kouun_web（耕雲の紹介サイト）

このフォルダは、耕雲（kouun）の紹介サイト（`https://kouun.app`）のページを**作り**、**公開する**AIのためのものである。

- サイトに載せるのは、アプリの紹介、お知らせ、使い方、更新履歴、利用規約と個人情報の取扱い
- 文の中身の正本は、kouun_docsの原稿である。kouun_webは、原稿をページにして公開する
- 経緯：2026-10-04に公開した。Cloudflare Workersで、`public/`を静的サイトとして出している

## 1. このフォルダだけの約束

全フォルダに共通の約束は、`../docs/master/AGENTS.md`にある。CLAUDE.mdから読み込まれる。読み込まれていないと気づいたら、作業を始める前に必ず読む。ここには、kouun_webだけの約束を書く。

- サイトの文言、見た目、公開する時期は、利用者に見えることとして、開発者が最後に判断する（master/AGENTS.mdの5章）
- スレッドの切り替えを提案する「作業の区切り」には、公開したときを含む

## 2. 役目と受け持たないこと

役目：

1. **ページを作る**：kouun_docsの原稿（Markdown）から、`tools/`のスクリプトでHTMLを作る
2. **公開する**：`main`へpushして公開し、`kouun.app`で反映を確かめる
3. **サイトの形を保つ**：トップ、お知らせ、デザイン（`public/css/`）を手で直す

受け持たないこと：

- 原稿の中身（利用規約・個人情報の取扱いと使い方の文はkouun_docsとkouun_appが書く。更新履歴はkouun_appが書く）。原稿の誤りに気づいたら、メモで知らせる
- アプリ本体（kouun_app）、DBと認証（kouun_supabase）
- セキュリティの判断（kouun_security）
- ほかのフォルダのファイルは直さない。頼むときは`../docs/handover/`のメモを使う

## 3. 全体の構成

```
kouun_docs の原稿                    tools/ のスクリプト        public/
  ../docs/legal/terms.md, privacy.md → gen_legal.py   → legal/terms.html, privacy.html
  ../docs/howto/                     → gen_howto.py   → howto/（画像は .webp に縮める）
  ../docs/history/<版>+<ビルド番号>.md → gen_history.py → history/
手で書くもの                                            index.html、news/、css/

public/ → main へ push → Cloudflare（Workers Builds）が自動で公開（約1分）→ https://kouun.app
```

- スクリプトは`.venv/bin/python`で動かす
- 更新履歴は、`gen_history.py`の中の一覧に、更新の日と原稿を足してから動かす（日付の新しいものを上に書く）
- 設定は`wrangler.jsonc`（`public/`を静的サイトとして出す）

## 4. ほかのフォルダとの関係

- スクリプトは、`../docs`から原稿を読む。ページを作る前に`git -C ../docs pull --ff-only`で原稿を新しくする
- docsで書いてよい所と、コミットの決まりは、`../docs/master/AGENTS.md`の9章に従う
- 秘密の値は、このフォルダに置かない（今は無い）

## 5. 公開のきまり

- **`main`へのpushが、そのまま公開になる。**pushは「公開」として扱い、直前に開発者に確かめる
- 規約のように施行日があるものは、頼みのメモにある期限までに公開する
- 公開したら、1分ほど待ってから`kouun.app`の該当するページを開き、版や日付が変わったことを確かめる。反映されないときは、Cloudflareのダッシュボードの Deployments でビルドの結果を見る
- 公開を頼まれたものは、公開した日時と確かめた結果を、メモでkouun_docsへ返す

## 6. 今の作業（2026-12-13）

- 頼まれている作業は無い（テスト版3の規約は、2026-12-09に公開して返事を出した）
- 保留：`app.kouun.app`の案内のページ（大幅な見直しが要る。置き場所と扱いは、これから決める）

## 7. 変更履歴

| 日付 | 内容 |
|---|---|
| 2026-12-13 | master/AGENTS.mdへの整理。CLAUDE.mdを作り、共通の約束（言語、進め方、話し方、開発者が最後に判断するもの、用語、外部のサービス、スレッドの切り替え、docsの共有の決まり）を消して、kouun_webだけの約束を1章に残した |
| 2026-12-10 | ほかのフォルダなみの形に作り直した（冒頭、役目、全体の構成、ほかのフォルダとの関係、公開のきまり、今の作業を足した） |
