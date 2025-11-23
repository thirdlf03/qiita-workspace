# Qiita CLI & Markdown ガイド

このドキュメントでは、Qiita CLIの使い方と、Qiita特有のMarkdown記法について解説します。

## 🛠 Qiita CLI の使い方

Qiita CLI (`@qiita/qiita-cli`) を使用して、ローカル環境で記事の執筆・プレビュー・投稿を行うことができます。

### 基本コマンド

このプロジェクトでは `npm` スクリプトまたは `npx` 経由で実行します。

| コマンド                   | 説明                                                                                                                                |
| -------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| `npx qiita init`           | プロジェクトの初期化を行います。`.gitignore`、GitHub Actions設定、`qiita.config.json`などが生成されます。                           |
| `npx qiita login`          | Qiitaアカウントと連携し、アクセストークンを設定します（初回のみ）。                                                                 |
| `npx qiita new <basename>` | 新しい記事を作成します。`public/<basename>.md` が生成されます。                                                                     |
| `npx qiita preview`        | ブラウザでプレビューサーバーを起動します。起動時にQiita上の記事を自動的にダウンロードします。画像のアップロードもここから行います。 |
| `npx qiita publish <path>` | 記事をQiitaに公開（または更新）します。`<path>`未指定時は対話モードになります。`--all`で全件公開、`--force`で強制上書きが可能です。 |
| `npx qiita pull`           | Qiita上の既存の記事をローカルにダウンロード・同期します。                                                                           |

### 執筆フロー

1. **記事作成**: `npx qiita new my-new-article`
2. **執筆**: VS Code等で `public/my-new-article.md` を編集（記事ファイルは必ず `public/` 配下に置く必要があります）
3. **プレビュー**: `npm run preview` (または `npx qiita preview`) を実行し、http://localhost:8888 で確認
4. **画像挿入**: プレビュー画面の画像アップロード機能を使用し、生成されたURLをMarkdownに貼り付け
5. **校正**: `npm run lint` で文章チェック
6. **公開**: `npm run publish` (または `npx qiita publish`)

---

## 📝 Qiita Markdown 記法

Qiitaは [GitHub Flavored Markdown (GFM)](https://github.github.com/gfm/) に準拠していますが、いくつか独自の拡張機能があります。

### 1. コードブロックとファイル名

バッククォート3つ (```) の後に言語名を指定するとシンタックスハイライトが効きます。
さらに、コロン (`:`) で区切ってファイル名を記述すると、コードブロックの上部にファイル名が表示されます。

````markdown
```python:hello.py
print("Hello, Qiita!")
```
````

**Diffの表示**
`diff` 言語を指定すると、差分表示が可能です。

````markdown
```diff
- old_function()
+ new_function()
```
````

### 2. リンクカード（ブログカード）

URLを空行で挟んで記述するだけで、自動的にリッチなリンクカード（OGP情報を含むカード）として展開されます。

```markdown
（前の段落）

https://qiita.com/

（後の段落）
```

※ 文中にリンクを埋め込みたい場合は通常通り `[リンクテキスト](URL)` を使用します。

### 3. コンテンツの埋め込み

以下のサービスのURLを空行で挟んで記述すると、自動的に埋め込みプレイヤーやスライドが表示されます。

- X (Twitter)
- YouTube
- SlideShare
- Speaker Deck
- Google Slide

```markdown
https://twitter.com/Qiita/status/1234567890
```

### 4. 数式 (MathJax)

コードブロックの言語に `math` を指定すると、LaTeX形式で数式を記述できます。
Qiitaでは、エスケープの問題を避けるため、`$$` ではなく **code block with `math` language** の使用が推奨されています。

````markdown
```math
E = mc^2
```
````

インラインで記述する場合は、`$` ではなく ``$`...`$`` の形式（バッククォートで囲む）が推奨されます。

````markdown
これはインライン数式 $`x^2 + y^2 = 1`$ です。
````

従来の `$$` や `$` も使用可能ですが、Markdownのエスケープ文字と競合する場合があるため注意が必要です。

### 5. 脚注

本文中に `[^1]` のようにラベルを付け、記事の末尾などでその内容を定義します。

```markdown
これは脚注の例です[^1]。

[^1]: 脚注の説明文がここに表示されます。
```

### 6. アコーディオン (折りたたみ)

HTMLの `<details>` と `<summary>` タグを使用して、内容を折りたたむことができます。長すぎるコードや補足情報に便利です。

```html
<details>
<summary>クリックして詳細を表示</summary>

ここ詳細な内容を書きます。
Markdown記法も **有効** です。

</details>
```

### 7. 補足情報の強調 (Note)

引用記法 (`>`) を応用して補足情報を書くのが一般的ですが、独自の `:::note` 記法もサポートされています（警告 `:::note warn` やアラート `:::note alert` も利用可能です）。

**Note内で使用可能な記法:**
リスト、強調（太字など）、打ち消し線、コードスパン、リンク、画像、コードブロック。
（※見出しや引用などは正しく表示されない可能性があります）

```markdown
:::note info
これは補足情報です。
**太字**や[リンク](https://qiita.com)も使えます。
:::

:::note warn
これは警告です。
:::

:::note alert
これは重要な注意点です。
:::
```

### 8. 画像のサイズ調整

HTMLの `<img>` タグを使用することで、画像のサイズ（幅・高さ）を指定できます。Markdown記法だけではサイズ指定はできません。

```html
<img src="https://example.com/image.png" width="50%">
```

---

詳細な仕様については、Qiita公式ヘルプ [Markdown記法 チートシート](https://qiita.com/Qiita/items/c686397e4a0f4f11683d) も参照してください。

