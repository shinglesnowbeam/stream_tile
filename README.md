# stream tile

Twitch と YouTube の配信サムネイルを 1 枚の画面に並べるローカルツール。
`stream_tile.html` をブラウザで開くだけで動く。サーバーもインストールも不要。

動画は再生せず、静止画のサムネイルを並べる。設定とチャンネル一覧はブラウザの
localStorage に保存される。

## 使い方

テキスト欄にチャンネルを貼って「表示」を押す。区切りは空白・改行・カンマ。

- Twitch: `kenki521` / `twitch.tv/kenki521` / `multitwitch.tv/aaa/bbb/ccc`
- YouTube: `@ハンドル` / `UC…`（24 文字のチャンネル ID）/ 動画 URL

Twitch はキー不要。YouTube のチャンネル指定には YouTube Data API v3 のキーがいる
（Google Cloud コンソールで無料で発行）。詳細は HTML 冒頭のコメントに書いてある。

## YouTube API サービスについて

このツールは YouTube API サービスを利用している。利用することで、利用者は
[YouTube 利用規約](https://www.youtube.com/t/terms) に拘束されることに同意したものとする。
Google のデータの取り扱いについては
[Google プライバシーポリシー](https://policies.google.com/privacy) を参照。

## データの扱い

サーバーを持たない。入力された API キー、チャンネル一覧、設定は利用者のブラウザの
localStorage にのみ保存され、作成者を含む第三者には送信されない。通信先は
googleapis.com（YouTube Data API）、ytimg.com、jtvnw.net（いずれもサムネイル配信）に限られる。
閲覧履歴や個人情報の収集、解析、広告配信は行わない。保存内容はブラウザのサイトデータを
削除すれば消える。API キーは各利用者が自分で発行したものを使い、消費は各自の
Google Cloud プロジェクトの割り当てに計上される。

## ライセンス

MIT
