# APIを使ってみよう！Gemini APIで簡易チャットAIを開発する

[お品書きに戻る](../../../../README.md#お品書き)

大学生向け・約40分のAPI入門勉強会です。Google AI StudioでGemini APIのAPIキーを取得し、Google ColabとPythonからAPIを呼び出します。

## この勉強会のゴール

- APIが何か、プログラムから外部サービスを利用する仕組みを説明できる。
- APIキーを安全に扱いながら、Gemini APIを呼び出せる。
- 会話履歴をプログラム側で管理し、複数回のやり取りができる簡易チャットAIを動かせる。
- （発展・任意）AIの役割設定、履歴のリセット、JSON形式での回答取得を体験する。

## 進め方

1. [01_APIとは](docs/01_APIとは.md)
2. [02_APIの仕組み](docs/02_APIの仕組み.md)
3. [03_APIキーの取得と管理](docs/03_APIキーの取得と管理.md)
4. [04_API利用時の注意事項](docs/04_API利用時の注意事項.md)
5. [05_実践の進め方](docs/05_実践の進め方.md)
6. [Colab用Notebook](notebook/01_GeminiチャットAI.ipynb) をダウンロードしてGoogle Colabで開く

## 実践前に準備するもの

- Googleアカウント
- Google AI Studioにアクセスできる環境
- Google Colabにアクセスできる環境
- Gemini APIキー（無料枠の利用可否・モデル・上限はアカウントやプロジェクトによって異なります）

## Notebookの使い方

1. `notebook/01_GeminiチャットAI.ipynb` を開く。
2. GitHub上で **Download raw file** からNotebookをダウンロードする（またはColabでGitHubから直接開く）。
3. Google ColabでNotebookを開く。
4. 左側の鍵アイコン「シークレット」を開き、`GEMINI_API_KEY` という名前でAPIキーを登録する。
5. `ノートブックからのアクセス` を許可し、Notebookの上から順にセルを実行する。

## 重要：APIキーを公開しない

APIキーはパスワードと同じように扱います。NotebookやGitHubに直接書き込まないでください。Colabのシークレット機能を利用します。キーを誤って公開した場合は、AI Studioでそのキーを無効化・再発行し、利用状況を確認してください。

## 40分の進行例

| 時間 | 内容 |
|---|---|
| 0〜4分 | APIとは |
| 4〜8分 | APIの仕組み（リクエスト・レスポンス・APIキー） |
| 8〜14分 | APIキー取得・Colabへの登録 |
| 14〜20分 | 1回だけ質問するプログラム |
| 20〜31分 | 会話履歴を保持するチャットAI |
| 31〜36分 | API利用時の注意事項 |
| 36〜40分 | 振り返り・グループワーク |

## 使用技術

- Python
- Google Colab
- Gemini API
- Google Gen AI SDK（`google-genai`）

## 公式情報

- [Google AI Studio](https://aistudio.google.com/)
- [Gemini API スタートガイド](https://ai.google.dev/gemini-api/docs/get-started)
- [Gemini API 料金・無料枠](https://ai.google.dev/gemini-api/docs/pricing)
- [Gemini API レート制限](https://ai.google.dev/gemini-api/docs/rate-limits)
- [Google Gen AI Python SDK](https://googleapis.github.io/python-genai/)

> 注意：モデル名、無料枠、レート制限、SDKの仕様は変更されます。勉強会の直前に公式ページとAI Studioの利用可能モデル・Rate limitsを確認してください。
