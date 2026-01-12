# Web Crawler (Batch & Excel Driven)

**Excel を軸に大量の企業サイトを一括クロールし、連絡先情報を抽出するためのプロダクション向けクローラー**です。  
大規模バッチ処理に最適化し、難しいサイトにはオプションで **AI 補助抽出**を使って精度を高めます。

**ステータス**: ✅ 安定稼働中（大規模バッチ・AI 拡張対応）

---

## 📋 特長

- ✅ **Excel からの一括クロール**  
  単一の Excel で数百～数千サイトを処理
- ✅ **メール抽出**  
  検出・正規化・バリデーション
- ✅ **問い合わせフォーム検出**  
  英日サイト対応／フォーム URL・埋め込みフォームを検出
- ✅ **企業名抽出**  
  メタデータ＋構造＋AI 強化
- ✅ **業種判定**  
  ルール + AI 補助
- ✅ **AI 補助（任意）**  
  解析が難しいサイトの精度向上
- ✅ **Robots.txt 準拠**  
  既定でクロール許可を尊重
- ✅ **リトライ & エラーハンドリング**  
  詳細なステータスを残しつつフェイルソフト
- ✅ **多様な出力**  
  Excel / Google Sheets / Google Apps Script
- ✅ **スケーラブルなバッチ**  
  大量データ対応（検証用に行数上限も指定可）

---

## 📁 プロジェクト構成

```text
crawler-main/
├── batch/                # バッチ & CLI 実行
│   ├── batch_crawler.py  # CLI エントリーポイント
│   ├── excel_export.py   # Excel 出力
├── config/
│   └── ai_config.py      # AI 設定
├── crawler/
│   ├── engine.py         # コアエンジン
│   ├── fetcher.py        # HTTP 取得とリトライ
│   ├── parser.py         # HTML パース
│   ├── robots.py         # Robots.txt 対応
│   ├── storage.py        # 結果保存と整形
│   ├── extractors/       # ルールベース抽出
│   └── ai/               # AI / ハイブリッド抽出
├── utils/
│   ├── logger.py         # ロギング
│   ├── groq_normalizer.py# AI 応答正規化
│   └── prompt_templates.py
├── load_env.py
├── requirements.txt
├── setup.py
├── test data.xlsx        # サンプル入力
└── README.md
```

---

## 🚀 クイックスタート

### 1. インストール

```bash
pip install -r requirements.txt
# Python 3.10+（3.11 で検証）
```

### 2. 基本バッチ（AI なし）

```bash
python batch/batch_crawler.py "excelfile.xlsx"
```
- Excel 内の各サイトをクロール  
- ルールベース抽出のみで高速・低コスト

### 3. AI 補助バッチ

```bash
python batch/batch_crawler.py "excelfile.xlsx" --use-ai --ai-always
```
AI が抽出する項目: 企業名 / 業種 / 問い合わせフォーム検出（フォールバック）  
推奨ケース: 日本語サイト・品質が低い HTML・JS 依存が強いページ

### 4. 小規模テスト

```bash
python batch/batch_crawler.py "excelfile.xlsx" --use-ai --ai-always --limit n
# 例: --limit 20
```

### 📊 入力フォーマット（Excel）
- 必須: Web サイト URL 列（企業ごとにルートドメイン）  
- その他の列はそのまま保持し、結果を追記

### 📤 出力例

```text
{
  "url": "https://example.com",
  "email": "info@example.com",
  "inquiryFormUrl": "https://example.com/contact",
  "companyName": "Example Co., Ltd.",
  "industry": "Manufacturing",
  "httpStatus": 200,
  "robotsAllowed": true,
  "crawlStatus": "success",
  "errorMessage": null
}
```

### 🧠 AI モード比較
| モード           | 説明                     | 想定シーン               |
| ---------------- | ------------------------ | ----------------------- |
| ルールのみ       | 決定的で高速             | HTML が素直な欧米サイト |
| ハイブリッド AI  | ルール + AI フォールバック| 品質が混在するサイト     |
| 常時 AI          | AI 優先抽出              | 日本語 / 複雑サイト     |

AI の挙動は `config/ai_config.py` で設定。

### ⚙️ コアコンポーネント
- クローラーエンジン: `crawler/engine.py`（取得・解析・抽出を統括）
- ルール／AI の切替とワークフロー制御

### 抽出器
- ディレクトリ: `crawler/extractors/`  
- モジュール化されたルールベース検出で拡張容易

## AI レイヤー
- ディレクトリ: `crawler/ai/`  
- プロンプトベース抽出とハイブリッド統合

### バッチランナー
- `batch/batch_crawler.py`  
- CLI エントリーポイント／Excel I/O／行数上限・AI フラグ対応

### 📝 ロギング
```python
from utils.logger import setup_logger
```
- 既定は INFO  
- 失敗してもバッチ全体は停止しない

### 🔒 クロール方針と安全性
- 既定で robots.txt を尊重  
- 企業ごとにルート URL を 1 回クロール  
- 深堀りしない設計（スケール優先）  
- 安全なリトライとタイムアウト制御

### ⚡ パフォーマンス
- 大規模 Excel バッチ向けに最適化  
- Robots.txt はドメイン単位でキャッシュ  
- ネットワーク環境と AI 利用次第で 1 万行以上も想定

### フォーム検出
- 問い合わせ関連キーワードを含む form タグ  
- ボタンラベル（英日対応）  
- リンクテキストのキーワード

対応キーワード例:  
- 英語: contact / inquiry / consultation / form など  
- 日本語: 問い合わせ / お問い合わせ / 相談 など

## エラーハンドリング
- ネットワーク: 指数バックオフ付き自動リトライ  
- タイムアウト: 設定可能なタイムアウトとリトライ  
- パース失敗: ログを残しつつフェイルソフト  
- Robots.txt 取得失敗: 取得不可の場合は許可とみなす

📄 ライセンス  
社内オートメーション・リサーチ・データ拡張用途として現状のまま提供
