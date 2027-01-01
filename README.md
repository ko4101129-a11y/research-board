# Research Board

公開ニュース・YouTube・Instagramのリサーチ結果を1画面に自動合算して表示するボードです。
個人情報・社内情報・顧客情報は一切置かず、公開リサーチ専用で運用します。

## ファイル構成

- `index.html`：ボード本体（GitHub Pagesで配信）
- `data/YYYY-MM-DD-ai.json`：Claude Duet（AI係）が毎日書き込む最新AIリサーチ
- `data/YYYY-MM-DD-mkt.json`：Claude Duet（マーケ係）が毎日書き込むマーケティングリサーチ
- `data/YYYY-MM-DD-city.json`：Claude Duet（街・YouTube係）が毎日書き込む街・店舗・YouTubeリサーチ
- `data/YYYY-MM-DD-insta.json`：Muse（Instagram係）が毎日書き込むInstagramリサーチ
- `data/index.json`：GitHub Actions が push 時に自動再生成（手動編集不要）

## JSONフォーマット

```json
{
  "date": "2027-01-01",
  "source": "Claude Duet",
  "items": [
    {
      "id": "2027-01-01-ai-1",
      "cat": "ai",
      "catLabel": "AI",
      "date": "12/22",
      "source": "Claude Duet",
      "deepDive": true,
      "title": "見出し",
      "detail": "具体的な内容・数字・条件",
      "use": "活用案・切り口（任意）",
      "url": "https://example.com",
      "urlLabel": "参照元名"
    }
  ]
}
```

- `cat`: `"ai"` | `"mkt"` | `"city"` | `"media"`
- `deepDive`: `true` は上段「今日の深掘り」＋下段「網羅カタログ」の両方に表示、`false` は下段「網羅カタログ」のみに表示
