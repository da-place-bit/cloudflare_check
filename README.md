[README.md](https://github.com/user-attachments/files/29655118/README.md)
# guard.sh

Cloudflare / GitHub の破壊的操作を、命名規則の物理分離で強制ゲートする単一ファイル。

`wrangler` / `git push` / `gh` を直接叩かず、必ず `./guard.sh -- <コマンド>` を経由する。これだけ。

---

## 前提：命名規則（強制力の土台）

```
GitHub repo名 = 案件名 = PREFIX
Pages   = <PREFIX>-web
Worker  = <PREFIX>-api
D1      = <PREFIX>-db
R2      = <PREFIX>-assets
```

例：repo `uranai` → `uranai-web` / `uranai-api` / `uranai-db` / `uranai-assets`

PREFIX は git remote から**自動導出**。人間もAIも入力しない。

> ⚠️ 案件名を互いに前方一致させない（`kaitori` と `kaitori-lab` はNG。startswith照合が誤通過する）。

---

## 何を止めるか

| チェック | 挙動 |
|---|---|
| 案件外リソース | コマンドが `*-db`/`*-web`/`*-api`/`*-assets` を名指しし、PREFIXで始まらなければブロック |
| wrangler.toml誤り | `name` がPREFIXで始まらなければブロック |
| 破壊的操作 | deploy / DNS / delete / DROP / `--remote` migration / WHERE無しUPDATE/DELETE / main push は、**端末で案件名の手入力**を要求。AIは `/dev/tty` に打てないので物理的に人間が必要 |
| 禁止ファイル | `.env` / `wrangler.toml` / `package.json` 等に変更がある状態のdeploy/pushをブロック（意図的なら末尾に `--allow-forbidden`） |
| D1操作 | 実行前に Time Travel 復旧コマンドを自動表示 |

---

## 導入

```bash
# 理想：案件repoの外に置く（AIの編集対象外にする）
cp guard.sh ~/bin/guard && chmod +x ~/bin/guard

# repo内に置くなら（手軽だがguard.sh自体はAIが書き換え可能）
cp guard.sh ./ && chmod +x guard.sh
```

AIには「`wrangler` / `git push` / `gh` は `guard.sh --` 経由」とだけ渡す。

---

## 使い方

```bash
# 通常操作（prefix照合のみ）
./guard.sh -- npx wrangler dev
./guard.sh -- npx wrangler d1 execute uranai-db --command "SELECT 1"

# 破壊的操作 → 端末で案件名の手入力を要求される
./guard.sh -- npx wrangler deploy
./guard.sh -- npx wrangler d1 execute uranai-db --file=migrations/0003.sql
./guard.sh -- git push origin main

# 禁止ファイル変更中に意図的にdeployする場合のみ
./guard.sh -- npx wrangler deploy --allow-forbidden
```

---

## 運用（人間の作業は実質ゼロ）

1. repoを案件名で作る（中身は命名規則に従う）
2. guard.sh を置く（理想は `~/bin`）
3. 日々：deploy / 削除の瞬間に端末で案件名をタイプするだけ

案件追加時に人間が触る設定ファイルは無い。

---

## 限界（正直に）

- **CloudflareのTokenはaccount単位でしか絞れない**。Workers/D1/R2/PagesのTokenを「このPREFIXだけ」に制限する標準手段は無い。guard.shは実行前チェックで事故を防ぐが、token自体が他案件リソースに技術的に触れられる状態は変わらない。決済絡み・他社本番など高リスク案件は、token scopeでなく **Cloudflareアカウント自体を分離**する。
- **AIがguard.sh自身を書き換えたらチェックごと消せる**。tamper耐性が欲しいなら、guard.shをrepo外(`~/bin`)に置くか、CI(GitHub Actions)側に同じ判定を入れて最終防壁にする。
