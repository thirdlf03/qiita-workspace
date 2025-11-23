# VS Code拡張機能の使い方

このリポジトリでは、以下のVS Code拡張機能が推奨されています。これらの拡張機能の使い方を説明します。

## 推奨拡張機能一覧

- **Textlint** (`3w36zj6.textlint`): 文章校正をリアルタイムで実行
- **Markdown All in One** (`yzhang.markdown-all-in-one`): Markdown執筆を支援
- **Japanese Language Pack** (`ms-ceintl.vscode-language-pack-ja`): VS Codeの日本語化

## Textlint

### 機能

保存時に自動で文章校正を実行し、技術用語のスペルチェックとAI生成文章の検出を行います。

### 使い方

1. Markdownファイルを開いて編集します
2. ファイルを保存（`Cmd+S` / `Ctrl+S`）すると、自動的にLintが実行されます
3. エラーがある場合は、エディタ上に波線で表示されます
4. 自動修正可能なエラーは、保存時に自動で修正されます

### 設定

- 保存時に自動実行: 有効（`textlint.run: "onSave"`）
- 自動修正: 有効（`textlint.autoFixOnSave: true`）
- 設定ファイル: `.textlintrc.json`

### Lintエラーの例

このリポジトリでは次のルールが設定されています。

- `spellcheck-tech-word`: 技術用語のスペルチェック
- `@textlint-ja/preset-ai-writing`: AI生成文章の検出

以下は、よくあるエラーの例です：

#### 技術用語のスペルチェック

エラーになる例：

```
Javascript
nodejs
```

正しい例：

```
JavaScript
Node.js
```

技術用語のスペルは正確に記述します。


## Markdown All in One

### 機能

Markdownの執筆を支援する拡張機能です。プレビュー、ショートカット、自動フォーマットなどの機能を提供します。

### 主な機能

- **プレビュー** - `Cmd+Shift+V` / `Ctrl+Shift+V` でプレビューを表示。プレビューを閉じるには、プレビューを開いたタブを閉じる（`Cmd+W` / `Ctrl+W`）
- **自動フォーマット** - 保存時に自動でMarkdownをフォーマット
- **ショートカット**
  - `Cmd+B` / `Ctrl+B` - 太字
  - `Cmd+I` / `Ctrl+I` - 斜体
  - `Cmd+Shift+]` / `Ctrl+Shift+]` - 見出しレベルを上げる
  - `Cmd+Shift+[` / `Ctrl+Shift+[` - 見出しレベルを下げる
- **目次生成** - コマンドパレット（`Cmd+Shift+P` / `Ctrl+Shift+P`）から "Create Table of Contents" を実行。目次は保存時に自動更新されます

### 使い方

1. Markdownファイルを編集します
2. ショートカットキーで簡単にフォーマットできます
3. 保存時に自動でフォーマットされます（設定済み）

## Japanese Language Pack

### 機能

VS Codeのインタフェースを日本語化します。

### 使い方

1. 拡張機能をインストールすると、自動的に日本語化されます
2. 既にVS Codeを開いている場合は、再起動が必要な場合があります

## 拡張機能のインストール

VS Codeでこのリポジトリを開くと、推奨拡張機能のインストールを促す通知が表示されます。「インストール」をクリックして、すべての拡張機能をインストールしてください。

手動でインストールする場合は、VS Codeの拡張機能パネル（`Cmd+Shift+X` / `Ctrl+Shift+X`）から各拡張機能を検索してインストールしてください。

