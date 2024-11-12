# Frontend Wiki

## 概要

このページでは、SC-system-frontend リポジトリに関する情報を集約し、開発者間での知識共有を支援します。

- **プロジェクト名**: SC-system frontend
- **リポジトリ**: [SC-system-frontend](https://github.com/KTC-Security-Circle/SC-system-frontend)

## 開発環境
### 必要なツール

- メインフレームワーク：Next.js
- 推奨エディタ：VSCode
- 開発環境：Dockerが使用できる環境
  - 推奨：
    - Windows：WSL, Docker, DevContainer
    - Mac:Docker, DevContainer

### セットアップ手順

1. リポジトリをクローンします。
  ```bash
  git clone https://github.com/KTC-Security-Circle/SC-system-frontend
  ```
2. 拡張機能のインストールを行なう<br>
VScodeの拡張機能のDevContainerをインストールする
3. DevContainerでプロジェクトを開く
![devcontainerの画像](https://github.com/KTC-Security-Circle/SC-system/wiki/img/devcontainer.png)
  > 初回はビルドを挟むので、時間がかかります。
  自動で仮想環境が作成され、少し待てば作業環境の構築が完了します。
  開発をする際はProjectsからIssueを立てて作業に取り組んでください。
## ディレクトリ構造

```
SC-system-frontend/
  |- src/                # ソースコード
  |- README.md           # プロジェクト概要の説明
  |- .eslintrc.json      # 設定ファイル
  |- .gitignore          # 設定ファイル
  |- next.config.mjs     # 設定ファイル
  |- package-lock.json   # 設定ファイル
  |- package.json        # 設定ファイル
  |- postcss.config.mjs  # 設定ファイル
  |- tailwind.config.mjs # 設定ファイル
  |- tsconfig.json       # 設定ファイル


```

## 開発ガイドライン

大まかなルールについては[全体の開発ガイドライン](https://github.com/KTC-Security-Circle/SC-system/wiki/開発ガイドライン)に則ってください。

## よくある質問 (FAQ)

### Q: 
A: 

## 重要リンク

- **Wiki**: [Wiki](https://github.com/KTC-Security-Circle/SC-system/wiki)
- **Issues**: [GitHub Issues](https://github.com/KTC-Security-Circle/SC-system-frontend/issues)
- **プロジェクトボード**: [GitHub Projects](https://github.com/KTC-Security-Circle/SC-system/projects)

---

**Note**: このページはプロジェクトのFrontend開発に必要な情報をまとめたものであり、詳細は各セクションのリンク先をご参照ください。

