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
- **Linter, Formatter**: Ruff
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
2. 環境を構築します。
  ```bash
  # リポジトリをVSCodeで開く
  code .
  ```
  DevContainerでプロジェクトを開く
  > 初回はビルドを挟むので、時間がかかります。
  自動で仮想環境が作成され、少し待てば作業環境の構築が完了します。
  開発をする際はProjectsからIssueを立てて作業に取り組んでください。

## ディレクトリ構造

```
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

