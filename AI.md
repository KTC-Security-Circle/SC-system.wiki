# AI Wiki

## 概要

このページでは、SC-system-ai リポジトリに関する情報を集約し、開発者間での知識共有を支援します。

- **プロジェクト名**: SC-system AI
- **リポジトリ**: [SC-system-ai](https://github.com/KTC-Security-Circle/SC-system-ai)

## 開発環境

### 必要なツール

- **Python**: バージョン Python 3.10.15(Docker image)
- **仮想環境ツール**: poetry(.venvをリポジトリ内に作成)
- **メインフレームワーク**: [LangChain](https://python.langchain.com/docs/introduction/)
- **Linter, Formatter**: Ruff, Mypy
- **推奨エディタ**: VSCode
- **開発環境**: Dockerが使用できる環境
  - **推奨**:
    - Windows: WSL2, Docker Desktop, DevContainer(VSCodeの拡張機能)
    - Mac: 不明

### セットアップ手順

1. リポジトリをクローンします。

```bash
git clone https://github.com/KTC-Security-Circle/SC-system-ai
```

1. 環境を構築します。

```bash
code .
```

  DevContainerでプロジェクトを開く
  > 初回はビルドを挟むので、時間がかかります。
  自動で仮想環境が作成され、少し待てば作業環境の構築が完了します。
  開発をする際はProjectsからIssueを立てて作業に取り組んでください。

1. プロジェクトに必要な環境変数を登録します。

  `.env.sample` ファイルから `.env` ファイルが作成されるので、必要な環境変数を追加してください。
  それぞれの環境変数の説明は以下の通りです。

  **環境変数の設定ファイル**
  AzureOpenAIにアクセスするための環境変数

```plaintext
AZURE_OPENAI_ENDPOINT='AzureOpenAIリソースのエンドポイント' 
AZURE_OPENAI_API_KEY='AzureOpenAIリソースのAPIキー' 
AZURE_DEPLOYMENT_NAME='AzureOpenAIリソースのチャットモデルのデプロイメント名' 
AZURE_EMBEDDINGS_DEPLOYMENT_NAME='AzureOpenAIリソースのエンベディングモデルのデプロイメント名'
OPENAI_API_VERSION='AzureOpenAIリソースのAPIバージョン (2024-06-01)'
```

  Azure Cosmos DBにアクセスするための環境変数(検索用途)
  > Azure Cosmos DBは、NoSQLデータベースサービス
  > 詳しくは[公式サイト](https://azure.microsoft.com/ja-jp/services/cosmos-db/)を参照してください

```plaintext
AZURE_COSMOS_DB_ENDPOINT='AzureCosmosDBリソースのエンドポイント'
AZURE_COSMOS_DB_CONTAINER='AzureCosmosDBリソースのコンテナ名'
AZURE_COSMOS_DB_KEY='AzureCosmosDBリソースのキー'
```

  AzureAISearchにアクセスするための環境変数(検索用途)
  > ※今後廃止予定のため、使用しないことを推奨

```plaintext
AZURE_AI_SEARCH_SERVICE_NAME='AzureAISerchリソースのサービス名'
AZURE_AI_SEARCH_INDEX_NAME='AzureAISerchリソースのインデックス名'
AZURE_AI_SEARCH_API_KEY='AzureAISerchリソースのAPIキー'
```

  Tavilyにアクセスするための環境変数(検索用途)
  > Tavilyは、AIエージェント専用に構築された検索エンジン
  > 詳しくは[公式サイト](https://tavily.com/)と[LangChainCommunity](https://python.langchain.com/docs/integrations/tools/tavily_search/)のドキュメントを参照してください

```plaintext
TAVILY_API_KEY='TavilyリソースのAPIキー'
```

  LangSmithにアクセスするための環境変数(デバッグ用途)
  > LangSmithは、LangChainで作成したエージェントを実行した際にデバッグ情報を取得するためのツール
  > 詳しくは[公式サイト](https://www.langchain.com/langsmith)を参照してください

```plaintext
LANGCHAIN_TRACING_V2='langsmithの使用有無を管理する環境変数 True'
LANGCHAIN_ENDPOINT='Langsmithのエンドポイント https://api.smith.langchain.com'
LANGCHAIN_PROJECT='Langsmithのプロジェクト名'
LANGSMITH_API_KEY='LangsmithのAPIキー'
```

  今後も追加される場合がありますので、必要に応じて追加して下さい。

## ディレクトリ構造

```plaintext
SC-system-ai/
  |- .devcontainer/     # 開発環境の構築用ディレクトリ
  |- .github/           # GitHubの設定用ディレクトリ
  |- .vscode/           # VSCodeの設定用ディレクトリ
  |- docs/              # ドキュメント用ディレクトリ
  |- src/               # ソースコード
  |- studies/           # 勉強用ディレクトリ
  |- tests/             # テストコード
  |- .env.sample        # 環境変数の設定ファイル
  |- .gitignore         # Gitの設定ファイル
  |- .Dockerfile        # 環境構築用ファイル
  |- README.md          # プロジェクト概要の説明
  |- docker-compose.yml # 環境構築用ファイル
  |- poetry.lock        # 仮想環境構築用ファイル
  |- pyproject.toml     # Poetry設定ファイル
  |- requirements.txt   # 依存関係のリスト
```

## 開発ガイドライン

大まかなルールについては[全体の開発ガイドライン](https://github.com/KTC-Security-Circle/SC-system/wiki/開発ガイドライン)に則ってください。

- **コードスタイル**: PEP8 ルールに従ってください。
- **ブランチ命名規則**: `feature/`、`experiment/`、`bugfix/` などを使用します。
- **プルリクエスト**: 新しい実験結果やモデルの更新を行う際は、プルリクエストを提出してレビューを受けてください。

## よくある質問 (FAQ)

### Q: 外部パッケージを追加する方法は？

A: 外部パッケージはPoetryが管理しています。次のコマンドを入力し追加した後、環境をリビルドしてください。

```bash
poetry add "外部パッケージ名"

# 開発時のみに使用するパッケージの場合
poetry add "外部パッケージ名" --group dev
```

そのほか詳しいコマンドなどは[Poetry公式サイト](https://python-poetry.org/docs/)を確認してください。

### Q: 開発に参加する前にするべきことは？

A: studiesディレクトリにあるいくつかの勉強用ファイルを活用してLangChainについて学んでください。
詳しい制つめ胃などは[LangChain公式サイト](https://python.langchain.com/docs/introduction/)を確認してください。

## 重要リンク

- **Wiki**: [Wiki](https://github.com/KTC-Security-Circle/SC-system/wiki)
- **Issues**: [GitHub Issues](https://github.com/KTC-Security-Circle/SC-system-ai/issues)
- **プロジェクトボード**: [GitHub Projects](https://github.com/KTC-Security-Circle/SC-system/projects)

---

**Note**: このページはプロジェクトのAI開発に必要な情報をまとめたものであり、詳細は各セクションのリンク先をご参照ください。
