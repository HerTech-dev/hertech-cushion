# HerTech クッションページ（IGタイアップ用）

IGストーリーのタイアップリンクから流入したユーザーに「興味分野」と「年代」を選んでもらい、該当する無料イベントLPへ遷移させるページ。

## 構成

公開URL：https://event.her-tech.jp/ （GitHub Pages ＋ カスタムドメイン）

- `igtieup/index.html` … IGタイアップ用クッションページ本体（HTML / CSS / JS を1ファイルに集約）→ https://event.her-tech.jp/igtieup/
- `igtieup/links.json` … 遷移先LPのURL一覧（ここを編集すればLPを差し替えられる）
- `igtieup/assets/` … アイコン・イラスト画像
- `igtieup/wd/index.html` … IGタイアップのWebデザイン専用ページ（分野の選択なし、年代だけ選ぶ）→ https://event.her-tech.jp/igtieup/wd/
- `igtieup/wd/links.json` … Webデザイン専用ページの遷移先LP（`20` / `30` / `40` の3本）
- `index.html` … ルートにアクセスされた場合は https://her-tech.jp/ へ転送
- `CNAME` … カスタムドメイン設定（event.her-tech.jp）。削除しないこと

ビルド不要の静的ファイルのみ。施策ごとにフォルダを切って追加できる。

## 遷移先LP

| 分野 | 20代 | 30代 | 40代以上 |
|---|---|---|---|
| Webデザイン | lp.her-tech.jp/20wdig-pm | lp.her-tech.jp/30wdig-pm | lp.her-tech.jp/40wdig-pm |
| 動画編集 | lp.her-tech.jp/20veig-pm | lp.her-tech.jp/30veig-pm | lp.her-tech.jp/40veyt-pm |

### 遷移先LPの変更方法（コードの編集は不要）

1. GitHubで `igtieup/links.json` を開き、右上の鉛筆マーク（Edit）を押す
2. 変更したいURLだけ書き換える（`wd`＝Webデザイン、`ve`＝動画編集、`20`/`30`/`40`＝年代。40は40代以上）
3. 「Commit changes」で保存 → 数分〜最大10分ほどで反映

注意
- URLは `https://` から始めること。`"` や `,` を消さないこと（JSONの形が崩れる）
- links.json が壊れていたり、URLが不正だったりした場合は、`igtieup/index.html` 内に書いてある予備のURLで遷移する（ページは止まらない）
- 予備のURLも最新にしておきたい場合は、`igtieup/index.html` の `var LP = { ... }` も合わせて更新する

## パラメータの引き継ぎ

このページのURLに付けた `?` 以降のパラメータは、遷移先LPにそのまま付与される。

例：`https://event.her-tech.jp/igtieup/?utm_source=ig&utm_campaign=xxx`
→ 動画編集 × 30代を選択 → `https://lp.her-tech.jp/30veig-pm?utm_source=ig&utm_campaign=xxx`

- 同名のキーがLP側URLにある場合は、このページ側の値を優先
- 分野の選択はURLのハッシュ（`#wd` / `#ve`）で保持しているため、ブラウザの「戻る」で1問目に戻れる
- 選択時に `dataLayer` へ `cushion_select` イベント（field / age / dest）をpushしている（GTM導入時の計測用）

## 更新方法

`main` ブランチにpushすると、1〜2分でGitHub Pagesに反映される。

## 計測（GTM / GA4）

- GTMコンテナ：`GTM-MLCN75B9`（event.her-tech.jp 専用）。`igtieup/` と `igtieup/wd/` に設置済み
- ページから送っている dataLayer イベント
  - `cushion_field_select`（igtieup で分野を選んだとき）… `cushion_page`, `cushion_field`
  - `cushion_select`（年代を選んでLPへ進むとき）… `cushion_page`, `cushion_field`, `cushion_age`, `cushion_dest`
- LPへ移る前に、GTMのタグ送信完了を最大1.2秒待つ（GTMが読み込めなくても必ず遷移する）
