---
title: "APIキー不要で米国株SEC EDGAR（10-K・8-K・Form D）をClaude MCPで分析する"
emoji: "📊"
type: "tech"
topics: ["mcp", "claude", "python", "nodejs", "apify"]
published: true
---

米国株の決算分析や未上場スタートアップの資金調達リサーチを **Claude Code / Claude Desktop** で自動化しようとすると、多くの開発者が「金融APIの月額課金が高すぎる」「SECのHTML/XBRLが生のままではトークンを消費しすぎる」という壁にぶつかります。

実は、米国証券取引委員会（SEC）の公式 **EDGAR JSON API（`data.sec.gov` / `efts.sec.gov`）** は **APIキー不要・無料** で公開されており、適切な `User-Agent` ヘッダーとレート制限さえ守れば、ヘッドレスブラウザ（Puppeteer / Playwright）なしで **256MB RAMの純粋HTTP** だけで高速に取得できます。

本記事では、以下の3つを実践コード付きで解説します。

1. `data.sec.gov` / `efts.sec.gov` を使って **10-K / 10-Q / 8-K / Form 4 / 13F-HR / 未上場スタートアップのForm D** を取得する仕組み
2. Pythonでそのまま動く公式SEC APIクライアントの最小実装
3. Claude Desktop / Claude Code / Cursor から自然言語でSEC開示を直接叩ける **MITライセンスMCPサーバー** 連携方法

:::message
**60秒デモ動画（英語字幕付き）:**
実際の実行画面とJSON出力の雰囲気を先に確認したい場合は、以下のデモをご覧ください。
https://www.youtube.com/watch?v=R53APWLpXAY
:::

---

## 1. なぜSEC EDGAR公式JSON APIなのか？

日本の金融庁 **EDINET** に相当する米国の法定開示システムが **SEC EDGAR** です。一般的なスクレイピングや高額な商用APIと比較すると、公式JSONエンドポイントには明確なメリットがあります。

| 項目 | 商用金融API | ブラウザスクレイピング | SEC公式JSON API (`data.sec.gov`) |
| :--- | :--- | :--- | :--- |
| **APIキー / 月額費用** | 必要（月額数万円〜） | 不要だがプロキシ代が高額 | **完全不要・無料** |
| **対応ドキュメント** | 主に上場株財務のみ | レイアウト変更で壊れやすい | **10-K / 8-K / Form 4 / 13F / Form D全対応** |
| **実行メモリ** | 軽量 | 2GB〜4GB（Chromium） | **256MB RAM（純粋HTTP）** |
| **レート制限** | プラン依存 | Cloudflare等でブロック | **秒間10リクエスト（Fair Access規約）** |

:::message alert
**SEC Fair Access規約（必須ルール）**
SEC公式APIはAPIキー不要ですが、**`User-Agent: AppName/1.0 (contact@example.com)` のように連絡先を含む明示的なヘッダー** を付けないと `403 Forbidden` で即座に拒否されます。また、秒間4〜5リクエスト程度に抑えるのが安全です。
:::

---

## 2. 押さえておくべき3つの公式エンドポイント

SEC EDGARを扱う際に使うURLは、実質この3つだけです。

1. **ティッカー → 10桁CIK変換テーブル（約10,300社）**
   `https://www.sec.gov/files/company_tickers.json`
2. **企業ごとの最新提出書類一覧（10-K / 10-Q / 8-K / Form 4 / 13F-HR）**
   `https://data.sec.gov/submissions/CIK{10桁ゼロ埋めCIK}.json`
3. **全文検索 & 未上場スタートアップ資金調達（Form D）検索（EFTS）**
   `https://efts.sec.gov/LATEST/search-index?forms=D,D/A&dateRange=custom&startdt=2026-12-01`

特に見落とされがちなのが **3つ目の `Form D`** です。米国でVCや投資家から私募調達を行った未上場スタートアップは、TechCrunchやCrunchbaseに記事が出る数週間前にSECへ **Form D** を提出する義務があります。

---

## 3. Pythonで動かす最小実装（ティッカー指定で最新10-K/8-K取得）

まずは外部ライブラリほぼゼロ（`requests`のみ）で、`NVDA`（NVIDIA）の最新提出書類をJSONで取得するコードです。

```python:sec_edgar_fetch.py
import time
import requests

HEADERS = {
    "User-Agent": "MyResearchBot/1.0 (your-email@example.com)",
    "Accept-Encoding": "gzip, deflate",
}

def resolve_cik(ticker: str) -> str:
    """米国株ティッカー（例: NVDA）をSEC 10桁CIKに変換"""
    url = "https://www.sec.gov/files/company_tickers.json"
    res = requests.get(url, headers=HEADERS, timeout=20)
    res.raise_for_status()
    target = ticker.upper().lstrip("$")
    for item in res.json().values():
        if item["ticker"].upper() == target:
            return str(item["cik_str"]).zfill(10)
    raise ValueError(f"Ticker not found: {ticker}")

def fetch_recent_filings(ticker: str, forms=("10-K", "10-Q", "8-K"), limit=5):
    cik = resolve_cik(ticker)
    time.sleep(0.25)  # SEC Fair Access対策

    sub_url = f"https://data.sec.gov/submissions/CIK{cik}.json"
    data = requests.get(sub_url, headers=HEADERS, timeout=20).json()
    recent = data["filings"]["recent"]

    results = []
    for i, form in enumerate(recent["form"]):
        if form in forms:
            acc_no = recent["accessionNumber"][i]
            acc_clean = acc_no.replace("-", "")
            doc = recent["primaryDocument"][i]
            results.append({
                "company": data.get("name"),
                "ticker": ticker.upper(),
                "form": form,
                "filingDate": recent["filingDate"][i],
                "documentUrl": f"https://www.sec.gov/Archives/edgar/data/{int(cik)}/{acc_clean}/{doc}",
            })
            if len(results) >= limit:
                break
    return results

if __name__ == "__main__":
    for row in fetch_recent_filings("NVDA", forms=("10-K", "10-Q", "8-K"), limit=5):
        print(f"[{row['filingDate']}] {row['form']} - {row['documentUrl']}")
```

### AI / RAGパイプラインでハマるポイント
上記で取得した `documentUrl` は巨大な **Inline XBRL / HTMLファイル（数MB）** であることが多く、そのままLLMのコンテキストに放り込むとトークン上限に一瞬で到達します。

実運用では以下の前処理パイプラインが必須になります。
- `<script>` / `<style>` / XBRLメタタグ（`<ix:header>` 等）の完全除去
- 空白・改行の正規化と文字数上限（例: `maxTextChars: 5000`）での安全なトリミング
- `429 Too Many Requests` を回避する指数バックオフとポーリング制御

---

## 4. Claude Desktop / Claude CodeからMCPで直接分析する

毎回PythonスクリプトやHTMLクレンジングを保守する代わりに、これらの処理（ティッカー解決・Form D州別フィルタ・インサイダー取引Form 4・13F-HR・RAG向けプレーンテキスト抽出）をすべて **256MB純粋HTTPのApify Actor + MITライセンスMCPサーバー** としてパッケージ化しました。

### Claude Desktop / Cursor への接続設定（30秒）

`claude_desktop_config.json`（または `.cursor/mcp.json`）に以下を追加するだけで、チャット画面から直接SEC EDGARを検索できます。

```json:claude_desktop_config.json
{
  "mcpServers": {
    "mirtung-b2b-intel": {
      "command": "npx",
      "args": ["-y", "mirtung-b2b-intel-mcp"],
      "env": {
        "APIFY_TOKEN": "YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

### Claudeへの実践プロンプト例

接続後は、以下のように自然言語で指示するだけで「AIアナリスト」として動きます。

> **プロンプト例1（米国上場株）:**
> 「NVDAとMSFTの直近1年間の10-Kと8-Kを取得して、AIインフラ投資と関税リスクに関する記述を日本語で比較表にまとめて」

> **プロンプト例2（未上場スタートアップForm D）:**
> 「直近7日間にカリフォルニア州（CA）で提出されたSEC Form D（私募調達）を20件取得して、投資ファンド（LP/LLC）を除いた事業会社スタートアップだけ一覧化して」

:::details 実際に返ってくるJSON出力フォーマット例
```json
{
  "mode": "company_filings",
  "form": "10-Q",
  "companyName": "NVIDIA CORP",
  "ticker": "NVDA",
  "exchanges": ["Nasdaq"],
  "cik": "0001045810",
  "sicDescription": "Semiconductors & Related Devices",
  "filingDate": "2026-11-20",
  "isInlineXBRL": true,
  "documentUrl": "https://www.sec.gov/Archives/edgar/data/1045810/000104581026000123/nvda-20261025.htm"
}
```
:::

---

## 5. 関連リソース（すべて無料枠・MITで試せます）

今回紹介したSEC EDGARパイプラインの実装・サンプルデータ・可視化ノートブックをすべて公開しています。

- **Apify Actor（256MB純粋HTTP・無料$5枠で約4,500〜5,000件取得可能）:**
  https://apify.com/mirtung/sec-edgar-filings-scraper
- **MITオープンソースMCPサーバー（GitHub・公式MCPレジストリ登録済み）:**
  https://github.com/miltung/mirtung-b2b-intel-mcp
- **Kaggle公開EDAノートブック（2026年Form D実データの可視化＆Python連携）:**
  https://www.kaggle.com/code/mirtung/sec-edgar-form-d-startup-fundraises-eda-live-api
- **ログイン不要のライブデータ確認ツール（Hugging Face Space）:**
  https://huggingface.co/spaces/mirtung/b2b-ai-data-explorer

米国株のファンダメンタル分析や、AIエージェントを使った自律リサーチ基盤を構築している方の参考になれば幸いです！
