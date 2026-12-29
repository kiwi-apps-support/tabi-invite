# tabi-invite — 旅々の招待ページ

iPhoneアプリ「旅々」(`projects/tabi-app`)の招待リンクから開くページ。GitHub Pages で公開: https://kiwi-apps-support.github.io/tabi-invite/

## できること
- LINEなどに招待リンクを送ると、切符の絵と「旅々のしおりに招待されました」が出る
- 「しおりを開く」を押すと、iCloudの共有を通して「旅々」が開く
- LINEから開いても、LINEの中ではなくSafariで開く
- リンクが途中で切れていれば、送り直してもらう案内を出す

## 決まり
- リンクの形: `https://kiwi-apps-support.github.io/tabi-invite/?openExternalBrowser=1#<鍵>`
- 鍵(iCloudの共有リンクの最後の部分)は `#` の後ろに置く。ブラウザはここをサーバーに送らない。`?` の側に移さない
- 開く先は `https://www.icloud.com/share/` だけ。リンクから別の行き先を受け取らない
- 公開リポジトリなので、旅の名前や個人情報を置かない。アクセス解析や外部の読み込みも足さない
- リンクの形を変えるときは、`tabi-app` の `InviteLink.swift` と一緒に直す。送ったリンクが使えなくなるので、古い形も残す
- 2.0 (8) までの旅々が作った招待リンクは、以前の公開先のページを通る。そのページは消さない
