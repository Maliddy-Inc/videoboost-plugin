# Videoboost plugin for Claude（動画ブースト）

Videoboost（動画ブースト）の AI 編集を、自分の Claude（claude.ai・Claude Desktop・Claude Code・Cowork）から動かすプラグインです。
Claude が「どこを切るか・どう直すか」を決め、動画ブーストが文字起こし・画の確認・テロップ・効果音・BGM・書き出しを行います。

This plugin lets Claude edit videos with Videoboost, an AI video editor for Japanese creators and businesses.
Claude decides what to cut and how; Videoboost does the transcription, the captions, the sound and the rendering.

## できること / What it does

- **素材から動画をつくる**（`videoboost-edit`）: 撮ったトーク・画面収録・複数アングルの素材を 1 本の動画にする。編集スタイルはアプリと同じく、おまかせ・リールから（お手本のリール・TikTok・YouTube ショートのリンクか動画ファイルから、テロップとカットの付け方を読み取ってスタイルにする。アプリの「自分のスタイル」にも残る）・スタイルを選ぶ（ワークスペースに保存したスタイル）から選べる。
- **長い動画から切り抜く**（`videoboost-clip`）: セミナー・配信の録画から、見どころのショート動画を複数本つくる。
- **完成した動画の別の版をつくる**（`videoboost-recreate`）: 自分の広告・リール（4〜30 秒）の、言葉・商品・人など変えたいところだけを替えた版をつくる（AI再編集。ライト以上）。元の動画を使う権利の確認が要ります。
- **撮影せずに AI で動画をつくる**（`videoboost-generate`）: 紹介したいもの（ページの URL・写真）から、AI が台本・出演者・映像・音楽・テロップをつくる（AI生成。ライト以上）。ナレーション・文字と音楽だけは、台本を会話の中で確かめてから映像にします。
- **できた動画を直す・書き出す**（`videoboost-revise`）: アプリでつくった動画も含めて、テロップ・カット・BGM を直し、mp4 を受け取る。

SNS への予約・AI生成でつくった動画の直し・キャストや効果音の登録は、動画ブーストのアプリで行います。

## 使い方 / How to use

1. 動画ブーストの申し込みが要ります（https://video-boost.com）。ワークスペースのメンバーであれば使えます。
2. プラグインを入れると、動画ブーストのコネクタ（`https://api.snsboost-ai.com/videoboost/mcp`）がつながります。初回に動画ブーストのログインと同意画面が開くので、「許可する」を押します。
3. Claude に頼みます。例:
   - 「この 2 本の動画（talk_front.mov と talk_side.mov）で、60 秒のショートを作って」
   - 「このリール（https://www.instagram.com/reel/…/）みたいなスタイルで、この素材を編集して」
   - 「『サロンのリール』のスタイルで、この素材を編集して」
   - 「この Google Drive のセミナー動画から、30〜60 秒の切り抜きを 3 本」
   - 「最初の挨拶を切って、テロップを英語にして、書き出して」
   - 「この広告動画の価格だけ 980 円に変えた版をつくって」
   - 「このページのお店を紹介する 30 秒の動画を、ナレーションで AI につくってもらって」

Claude Code からは、自前のマーケットプレイスでも入れられます:

```bash
claude plugin marketplace add Maliddy-Inc/videoboost-plugin
claude plugin install videoboost@videoboost-plugins
```

## データの扱い / Data handling

- このプラグインは、スキル（手順書）と、動画ブーストの MCP サーバーへの接続設定だけを含みます。コードは実行しません。
- Claude が呼ぶ道具は、すべて動画ブーストのサーバー（`api.snsboost-ai.com`、株式会社 Maliddy が運営）にだけ送られます。ほかの送り先はありません。
- サーバーへ送られるのは、道具の引数（依頼の文・編集の操作・お手本の動画のリンク）と、アップロードする素材の動画ファイル・お手本の動画ファイル・AI生成に使う写真です。Claude との会話そのものは送られません。
- 素材と完成した動画は、動画ブーストのワークスペースに保存されます（アプリで見られるもの・消せるものと同じ）。
- 認証は OAuth 2.1（PKCE・動的クライアント登録）で、トークンは動画ブーストのアカウントに結びつきます。接続を切るのは Claude の設定から、ログインの無効化は動画ブーストのアプリから行えます。
- プライバシーポリシー: https://app.video-boost.com/ja/privacy-policy ／ 利用規約: https://app.video-boost.com/ja/terms

## 料金 / Pricing

動画ブーストのプランとクレジットがそのまま適用されます。Claude の推論は利用者の Claude 側で行うので、プラグインの追加料金はありません。
最初の編集案の前の下ごしらえ（言い直しの検出・章分け）は、終わった時点で課金されます。お手本の動画からスタイルを読み取るのは、アプリと同じく無料です（クレジットの残高が無いワークスペースでは使えません）。

## サポート / Support

https://video-boost.com の問い合わせフォームから。
使い方ガイド: https://help.video-boost.com/videoboost-claude/guide

## License

MIT. See [LICENSE](./LICENSE).
