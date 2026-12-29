---
title: "PuppeteerなしでChrome拡張（MV3・権限・ユーザー数）をNode.js純粋HTTPで解析する"
emoji: "🔍"
type: "tech"
topics: ["nodejs", "javascript", "chromeextension", "mcp", "scraping"]
published: true
---

## はじめに

Chrome ウェブストアの拡張機能を対象に、セキュリティ監査（Manifest V3 対応状況や要求権限のチェック）、競合調査、あるいは市場規模（インストール数・評価推移）の分析を行いたいケースはよくあります。

Chrome ウェブストアのページは一見するとクライアントサイドレンダリング（SPA）のように見えるため、多くの実装では Puppeteer や Playwright を使ってヘッドレスブラウザを起動しています。しかし、数百〜数千件の拡張機能を調査しようとすると、メモリ消費（1〜2GB/ワーカー）と処理時間が大きなボトルネックになります。

実は、Chrome ウェブストアの HTML レスポンス内には、ページ描画用の初期データが `AF_initDataCallback` として静的に埋め込まれています。本記事では、**ヘッドレスブラウザを使わずに Node.js 標準の `fetch()` のみで拡張機能のメタデータ・インストール数・開発者情報を高速抽出する実装パターン**と、Claude Desktop / Cursor から呼び出す **MCP 連携構成**をまとめます。

---

## 1. Chrome ウェブストアのHTMLに埋め込まれているデータ構造

拡張機能の詳細ページ（`https://chromewebstore.google.com/detail/{extensionId}`）へ通常の HTTP GET リクエストを送ると、`<script>` タグ内に以下のような形式の初期ペイロードが含まれています。

```html
<script nonce="...">
  AF_initDataCallback({
    key: 'ds:0',
    hash: '1',
    data: [ ... ],
    sideChannel: {}
  });
</script>
```

この `ds:0` の `data` 配列（ネストされた JSON 配列）に、拡張機能名、インストール数、評価、レビュー数、最新バージョン、開発者サイト、サポートメールなどの主要フィールドがそのまま格納されています。

---

## 2. Node.js 純粋 `fetch()` で `AF_initDataCallback` を抽出する

外部ライブラリを使わず、Node.js 18+ の標準 `fetch()` と軽量なパース処理だけで `ds:0` ペイロードを取り出すサンプルコードです。

```js
const DEFAULT_HEADERS = {
  'User-Agent':
    'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Safari/537.36',
  'Accept-Language': 'en-US,en;q=0.9,ja;q=0.8',
};

/**
 * HTML内の AF_initDataCallback({ key: 'ds:0', ..., data: [...] }) から
 * data 配列のJSON文字列を安全に切り出す
 */
function extractDs0Json(html) {
  const marker = "AF_initDataCallback({key: 'ds:0'";
  const startIdx = html.indexOf(marker);
  if (startIdx === -1) return null;

  const dataKeyIdx = html.indexOf('data:', startIdx);
  if (dataKeyIdx === -1) return null;

  const arrStart = html.indexOf('[', dataKeyIdx);
  if (arrStart === -1) return null;

  // 文字列リテラル内の括弧を無視しつつ対応する ']' を探索
  let depth = 0;
  let inStr = false;
  let escaped = false;

  for (let i = arrStart; i < html.length; i++) {
    const ch = html[i];
    if (escaped) {
      escaped = false;
      continue;
    }
    if (ch === '\\' && inStr) {
      escaped = true;
      continue;
    }
    if (ch === '"') {
      inStr = !inStr;
      continue;
    }
    if (inStr) continue;

    if (ch === '[') depth++;
    else if (ch === ']') {
      depth--;
      if (depth === 0) {
        return JSON.parse(html.slice(arrStart, i + 1));
      }
    }
  }
  return null;
}

export async function fetchExtensionMetadata(extensionId) {
  const url = `https://chromewebstore.google.com/detail/${extensionId}`;
  const res = await fetch(url, {
    headers: DEFAULT_HEADERS,
    signal: AbortSignal.timeout(12000),
  });

  if (!res.ok) {
    throw new Error(`HTTP ${res.status} for ${extensionId}`);
  }

  const html = await res.text();
  const ds0 = extractDs0Json(html);
  if (!ds0) return null;

  return {
    extensionId,
    url,
    rawPreview: Array.isArray(ds0) ? ds0.slice(0, 6) : null,
  };
}
```

---

## 3. 実運用で気をつけるべき3つのポイント

### ① 正規表現だけで `data: [...]` を抜かない
`html.match(/data:(\[.*?\])/s)` のような正規表現は、拡張機能の説明文に `]` やエスケープ文字が含まれていると途中で途切れて `JSON.parse()` が失敗します。上記のように**括弧のネスト深度（`depth`）と文字列リテラル状態（`inStr`）を追跡するスキャナ**を書くことで、パース失敗率をほぼゼロにできます。

### ② インデックスのズレ対策（防御的抽出）
Google 側のマイナー更新で配列インデックスが1つずれることがあるため、本番パイプラインでは固定インデックス参照だけでなく、正規表現によるバリデーション（例：メールアドレス形式、バージョン番号 `\d+\.\d+`、ユーザー数表記のフォールバック）を併用するのが安全です。

### ③ 同時リクエスト数の制御（429回避）
`Promise.all()` で100件同時に叩くと即座にレート制限にかかります。同時実行数を **4〜6並列** に抑え、HTTP 429 が返った際は指数バックオフ（例：1秒 → 2秒 → 4秒）でリトライすると、メモリ 256〜512MB の軽量コンテナでも安定して動作します。

---

## 4. Claude Desktop / Cursor から MCP 経由で調査する

上記の純粋 HTTP 解析ロジックを組み込んだ MIT ライセンスの MCP サーバーも公開しています。`claude_desktop_config.json` や Cursor の MCP 設定に追加するだけで、自然言語から Chrome 拡張機能の監査・市場調査を実行できます。

```json
{
  "mcpServers": {
    "mirtung-b2b-intel": {
      "command": "npx",
      "args": ["-y", "mirtung-b2b-intel-mcp"],
      "env": {
        "APIFY_TOKEN": "your_apify_token"
      }
    }
  }
}
```

---

## まとめ・参考リンク

Chrome ウェブストアの調査は、ヘッドレスブラウザを使わなくても `AF_initDataCallback(ds:0)` を安全にパースするだけで、メモリ消費を 1/4 以下・処理速度を数倍に改善できます。

- **MIT オープンソース MCP サーバー:** https://github.com/miltung/mirtung-b2b-intel-mcp
- **ホスティング版 Actor（Chrome Web Store Scraper）:** https://apify.com/mirtung/chrome-web-store-scraper-leads
