# てくぶ

はてなブックマークの非公式 iOS クライアント「てくぶ」のサポートページです。

- サポート: https://technuma.github.io/tekubu/
- プライバシーポリシー: https://technuma.github.io/tekubu/privacy/
- 不具合の報告・ご要望: [Issues](https://github.com/technuma/tekubu/issues)

## アプリに出すお知らせと広告(`config.json`)

`config.json` を書き換えると、アプリをアップデートしなくても、人気・新着の一覧に出す「お知らせ」と「広告」を変えられます。
push すると GitHub Pages に反映され、アプリには最大で1時間ほどで届きます(起動時と前面に戻ったときに読み直すため)。

```json
{
  "notice": {
    "id": "2027-01-maintenance",
    "title": "はてなのメンテナンスのお知らせ",
    "message": "1月10日 2:00〜4:00 は、ブックマークの追加ができません。",
    "url": "https://example.com/details"
  },
  "ads": {
    "enabled": true,
    "position": 5,
    "items": [
      {
        "id": "sample-2027-01",
        "title": "広告の見出し(3行まで)",
        "advertiser": "広告主の名前",
        "url": "https://example.com/",
        "image": "https://technuma.github.io/tekubu/ads/sample.png"
      }
    ]
  }
}
```

- `notice`: 一覧の一番上に出すお知らせ。出さないときは `null`。`id` と `title` は必須、`message` と `url` は省略できる。
  利用者が閉じたお知らせは、同じ `id` の間は出ない(出し直すときは `id` を変える)。
- `ads.enabled`: `true` のときだけ広告を出す。止めるときは `false` にする(`items` は残しておける)。
- `ads.position`: 一覧の何件目の後に出すか(1〜50、省略すると 5)。広告は一覧ごとに1つだけ。
- `ads.items`: 広告。`id`・`title`・`advertiser`・`url` は必須。`advertiser` は「広告」の横に出す広告主の名前。
  複数あると、一覧(人気の総合、新着のテクノロジーなど)ごとに違うものが出る。
- `image`(省略できる): このリポジトリに置いた画像(`https://technuma.github.io/tekubu/` の下)だけ使える。
  `ads/` フォルダに置く。横長 4:3(例: 480×360)。ほかのサイトの画像は表示しない。
- リンクは `https://` のものだけ使える。
- JSON を書き間違えると、お知らせも広告も出なくなる(push 前に `python3 -m json.tool config.json` などで確認する)。
  ファイルを消したときも何も出ない。
- 広告を出し始める前に、はてなの許諾を得ること(はてな API 利用規約で、宣伝・商用目的の利用には許諾が必要)。
