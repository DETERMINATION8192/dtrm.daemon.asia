+++
date = "2026-12-01T09:04:59+09:00"
publishDate = "2026-12-10T00:00:00+09:00"
title = "Hugoでブログ作ってみた"
summary = "HugoでMarkdownからHTMLのブログを生成する"
categories = ["Web"]
tags = ["Hugo"]
+++
この記事は[UEC26アドベントカレンダー その2 Advent Calendar 2026](https://adventar.org/calendars/12755) 10日目の記事です。

9日目の記事はipepeさんの「[TCG大会参加のススメ](https://note.com/ipepe1san/n/na1ef99e2eab3)」でした。他の三人(二人)の記事は12/10 00:20の時点でまだ投稿されていませんでした。

## はじめに

UEC26 Advent Calendarなるものが生えたそうなので登録したが、特に記事の内容は考えていなかった。
ので、この記事では外部サービスを使わずに自分のサイトを作り、Advent Calendarの記事を作って公開する過程自体について話します。

## 技術選定

今回作ろうとしているサイトは、ブログを随時追加していくサイトであり、また、動的な要素も存在しない静的なサイトです。このようなサイトを作る場合は静的サイトジェネレータ(SSG)というものを使うのが便利です。

SSGとはMarkdownなどのテキストファイルを使ってテンプレートファイルから静的なHTMLを生成するソフトウェアです。[^1]

SSGにも種類があり、使えるテンプレートや機能性などが異なります。

私はデザインが非常に苦手で、デザインを一から作る気は無かったので、既存のテンプレートを楽に使えるようなSSGを調べました。

### Astro

AstroはサークルのWebサイトでも使っていて最初に候補にしたSSGです。JavaScriptベースで豊富な機能があります。

ですがデザインをする気がない私にAstroほどの高機能性は要らなかったので、別の候補を探しました。

### Hugo

Go製でGo Templateが使えるSSG。Hugoは他のSSGと比較して高速に動作するらしいです。

公式のQuick startに既存のテーマを使う例があったのでこれに決めました。[^2]

### Zola

おまけ枠

Hugoを採用したあとに他のもあるか調べたら見つけたRust製のSSG。Hugoと同じ感じで使えそう。Hugo使い始めてたから使わなかった。

## 環境構築

大体Quick startに書いてあったことと同じです。

### インストール

HugoはWindows版が提供されていたのでWindowsで構築しました。

<!-- PowerShellはSyntax Highlightがうまく効かなかったのでbashにする -->
```bash
winget install -e --id Hugo.Hugo
```

### プロジェクト作成

```bash
hugo new project プロジェクト名
```

Gitリポジトリとして管理するので、ここでリポジトリを作成しておきます。

```bash
cd プロジェクト名
git init
```

### テーマ

テーマをGit submoduleとして追加します。今回はhugo-PaperModを選びました。

```bash
git submodule add https://github.com/adityatelange/hugo-PaperMod.git themes/papermod
```

追加したら`hugo.toml`に以下の内容を追記しておいてください。

```toml
theme = "papermod"
```

### 記事作成

```bash
hugo new content content/posts/記事名/index.md
```

Quick startでは`content/posts/記事名.md`としていますが、私は画像ファイルも記事で置き場を分けたかったので記事ごとにディレクトリを分ける構成にしました。

### プレビュー

記事を確認するときは、以下のコマンドを実行します。

```bash
hugo server -D
```

`-D`オプションはdraft状態の記事もプレビューするためのオプションです。

### おわり

これでプレビュー見ながらMarkdownで記事を書けば完成です。簡単ですね。

## デザインをちょっといじる

ほとんどはRaperModの機能で満足していたのですが、微妙に気に入らない部分があったのでちょっとだけいじりました。

- 一覧画面にタグとカテゴリを付けたい。

![Hugoのプレビュー画面、記事のタイトルとサマリと公開日が書かれている](no_tag_and_category.png)

PaperModは記事につけたタグとカテゴリを認識してくれますが、これはホームの記事一覧には表示されないので、表示されるようにしました。

新しいテンプレートを作成するときは、layoutsフォルダにテンプレートファイルを配置します、同じ名前にするとテーマのファイルを上書きできます。

私は`/layouts/_partials`ディレクトリに`post_meta.html`をコピーし、`post_tags.html`, `post_categories.html`を作成しました。

```go-html-template
{{/* post_tags.html */}}
{{- $taxonomy := .Language.Params.Taxonomies.tag | default "tags" -}}

{{- with .GetTerms $taxonomy -}}
<span class="post-meta-tags">
    {{- range $index, $tag := . -}}
    {{- if $index }} {{ end -}}
    <a href="{{ $tag.RelPermalink }}">#{{ $tag.LinkTitle }}</a>
    {{- end -}}
</span>
{{- end -}}
```

```go-html-template
{{/* post_categories.html */}}
{{- with .GetTerms "categories" -}}
<span class="post-meta-categories">
    {{- range $index, $category := . -}}
        {{- if $index }} {{ end -}}
        <a href="{{ $category.RelPermalink }}">
            {{- $category.LinkTitle -}}
        </a>
    {{- end -}}
</span>
{{- end -}}
```

この内容のファイルを作成しました。

`post_meta.html`は`themes/papermod`からコピーし、途中に以下の内容を追記しました。

```go-html-template
{{- with (partial "post_categories.html" .) -}}
    {{- $meta = $meta | append . -}}
{{- end -}}

{{- with (partial "post_tags.html" .) -}}
    {{- $meta = $meta | append . -}}
{{- end -}}

{{/* ↓ この行の手前に書いた */}}
{{/* Combine all meta information into a single string with separators and render it as HTML.*/}}
```

これで一覧画面の記事にタグとカテゴリが付くようになりました。`post_meta.html`は記事のメタデータが含まれるところで使われていたらしく、記事本文のページでもタイトルと一緒にタグとカテゴリが付くようになりました。一石二鳥。

![Hugoのプレビュー画面、記事のタイトルとサマリと公開日とタグとカテゴリが書かれている](yes_tag_and_category.png)

- 最新の投稿だけデザインが違う。

![Hugoのプレビュー画面、最新の投稿が他と違うデザインで表示されている](special1stpost.jpeg)

paperModのデフォルトでは最新の投稿は特別なデザインで表示されるようです。私はこれは要らないかな～と思ったので設定で無効化しました。

```toml
# hugo.toml
[params]
disableSpecial1stPost = true
```

![Hugoのプレビュー画面、最新の記事も他と同じデザインになっている](disablespecial1stpost.jpeg)

ブログに特に最新を見たほうが良いみたいなことは無いのでこっちの方がいいと思います。

- コードブロックにコピーボタンを付ける。

![Hugoのプレビュー画面のコードブロック](notshowcodecopybuttons.png)

コードブロックにコピーボタンがあるとちょっと嬉しいですよね? 設定で付けられそうだったので付けました。

```toml
# hugo.toml
[params]
ShowCodeCopyButtons = true
```

![Hugoのプレビュー画面のコードブロック、copyボタンがある](showcodecopybuttons.png)

## 公開

ブログを書けたらあとはこれをビルドすれば`public`ディレクトリに静的HTMLが出力されます。

```bash
hugo build
```

出力したディレクトリを自宅サーバーのNginxなりCloudflare Pagesなりにデプロイすればそのまま公開できます。

## おわりに

最後まで読んでいただいてありがとうございました。ちなみに今回公開した私のWebサイトを生成できるHugoのリポジトリは自宅サーバーのForgejoとGitHubで公開しています。

<https://forgejo.dtrm.daemon.asia/DETERMINATION/dtrm.daemon.asia>

<https://github.com/DETERMINATION8192/dtrm.daemon.asia>

## 今日の他のUEC26アドベントカレンダー

しー: 「[ダーツを始めてみよう](https://note.com/c_chaaan/n/n35ed64888aec)」

ssha: 「\[MCJE] posteffectの"正しい"使い方(12/10 00:20現在未投稿)」

## 明日のUEC26アドベントカレンダー

りみっと: 「未定」

さひ: 「絶起の治し方」

佐藤: 「誰だ〜ドタキャンしたやつはよぉ……。ちっ…。仕方ねぇな。埋めてやるぜ。UTAUについて書こうと思います。」

[^1]: Wikipedia - [静的サイトジェネレータ](https://ja.wikipedia.org/wiki/%E9%9D%99%E7%9A%84%E3%82%B5%E3%82%A4%E3%83%88%E3%82%B8%E3%82%A7%E3%83%8D%E3%83%AC%E3%83%BC%E3%82%BF%E3%83%BC)

[^2]: Hugo - [Quick start](https://gohugo.io/getting-started/quick-start/)
