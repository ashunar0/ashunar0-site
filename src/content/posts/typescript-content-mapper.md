---
title: TypeScript 7.1 の content mapper で、.vue も .astro も tsc だけで型チェックできる！
description: TypeScript 7.1 で入った content mapper の仕組みと使い方を、このブログ（Astro）で試しながら紹介します。tsc だけで済む型チェック、TypeScript の中身に手を入れない作り、Go でも Rust でも同じ content mapper が使える話をします。
pubDate: 2026-12-19
tags: [TypeScript]
draft: false
---

## はじめに

TypeScript 7.1 が正式にリリースされました！

https://devblogs.microsoft.com/typescript/announcing-typescript-7-1/

今回のリリースで、`.vue` や `.astro` のような TypeScript じゃないファイルを `tsc` がそのまま型チェックできるようになる、content mapper という仕組みが入りました。

この記事では、content mapper があることで何が変わるのかを、このブログ（Astro で作っています）で実際に試しながらまとめます。

## content mapper の仕組み

content mapper は、TypeScript じゃないファイルを TypeScript に変換するプログラムで、`.astro` 用、`.vue` 用など、フレームワークごとに npm パッケージになっています。

記事へのリンクを出すだけの `.astro` コンポーネントで試してみます。

```astro
---
import type { Post } from '@/features/posts/query';

interface Props {
  post: Post;
}

const { post } = Astro.props;
---

<a href={`/posts/${post.id}`}>
  {post.data.title}
</a>
```

Astro の content mapper に通すと、TSX に変換されます（空行とコメントは省いています）。

```tsx
/* @jsxImportSource astro */
import type { Post } from '@/features/posts/query';

interface Props {
  post: Post;
}

const { post } = Astro.props;

;{};<Fragment>
<a href={`/posts/${post.id}`}>
  {post.data.title}
</a>
</Fragment>
export default function PostLink(_props: Props): any {}
declare const Astro: Readonly<import('astro').AstroGlobal<Props, typeof PostLink>>;
```

frontmatter（`---` の間）はそのまま、テンプレートは `<Fragment>` で囲んだ JSX になっていて、最後の 2 行で、コンポーネント本体と `Astro` の型が足されています。

「TSX のこの範囲は、元の `.astro` のこの範囲」という対応表も一緒に返ってきます。

`tsc` で型チェックするときの流れは、4 段階です。

1. `.astro` のファイルが content mapper に渡される
2. TSX と対応表が返ってくる
3. TSX が型チェックされる
4. エラーは、対応表を使って `.astro` の行と列に戻して表示される

content mapper を使うには、パッケージを入れて、`tsconfig.json` の `contentMappers` に書きます。

```sh
pnpm add -D typescript @astrojs/ts-content-mapper
```

```jsonc
// tsconfig.json
{
  "contentMappers": [
    {
      "package": "@astrojs/ts-content-mapper",
      "extensions": [".astro"]
    }
  ],
  "compilerOptions": {
    // ...
  }
}
```

実行するときは、`--runExternalCode` を付けてあげるだけです。

```sh
tsc --noEmit --runExternalCode
```

content mapper は `tsc` から起動される `node_modules` の中のプログラムで、型チェックのついでに外のコードが動くので、明示的に許可しないと動かない作りになっています。

## `tsc` だけで済む型チェック

これまで `tsc` が読めるのは `.ts` や `.js` だけだったので、`.vue` や `.astro` を型チェックするには、フレームワークごとの専用のコマンドを使う必要がありました。

| フレームワーク | 型チェックのコマンド |
| --- | --- |
| Vue | `vue-tsc` |
| Svelte | `svelte-check` |
| Astro | `astro check` |

このブログも、`astro check` で型チェックしていました。

content mapper を設定すると、`tsc` だけで `.ts` も `.astro` もまとめて型チェックできます。このブログで試すと、自分の `.astro` 37 ファイルが全部読み込まれました。

わざと型エラーを 2 つ入れてみます。frontmatter の中で `string` を `number` の変数に入れて、テンプレートの `{}` の中では `title` を `titl` に打ち間違えました。

```
src/screens/home/recent-post-item.astro:10:7 - error TS2322: Type 'string' is not assignable to type 'number'.

10 const date: number = post.data.pubDate.toLocaleDateString('ja-JP', {
         ~~~~

src/screens/home/recent-post-item.astro:30:16 - error TS2551: Property 'titl' does not exist on type '{ title: string; description: string; pubDate: Date; updatedDate?: Date | undefined; tags: string[]; draft: boolean; }'. Did you mean 'title'?

30     {post.data.titl}
                  ~~~~
```

どちらも、`.astro` の行と列でちゃんと表示されました！

`--watch` や `--build`、`--incremental` も、content mapper を使ったファイルでそのまま動きます。

時間も測ってみました。

| コマンド | 時間 |
| --- | --- |
| `astro check`（TypeScript 6） | 5.5 秒 |
| `tsc --noEmit --runExternalCode`（TypeScript 7.1） | 0.34 秒 |


かなり短くなりますね！

（ただし `astro check` は、コンテンツの型を作るところから走るので、まったく同じ仕事の比較ではありません。）

## TypeScript の中身に手を入れない作り

content mapper は TypeScript の中身に手を入れないので、TypeScript 本体が Go で書き直されても、そのまま使えます。

専用のコマンドは、JavaScript で書かれた TypeScript の中身や API に頼って作られていました。たとえば `vue-tsc` は、TypeScript のコンパイラに手を加えて `.vue` を読ませる作りです。

ところが TypeScript 7 でコンパイラが Go で書き直されて、手を加える先の JavaScript のコンパイラがなくなったので、専用のコマンドは動かなくなりました。

このブログでも、TypeScript 7.1 を入れたら `astro check` が動きません。

```
The TypeScript module loaded (found 7.1.2) does not expose the programmatic API that `astro check` relies on. TypeScript's native compiler (7.0 and later) does not ship this API yet.
```

`vue-tsc` も、TypeScript 7.0 が出てすぐに「動かない」という報告が上がっていました。

content mapper は `tsc` とは別のプロセスとして起動され、標準入出力の JSON（JSON-RPC）でファイルの名前と中身を受け取って、TSX と対応表を返すだけです。

やりとりの形は、正式リリースのあとは今の書き方が使えなくなる変更はしない、とドキュメントに書かれています。

さっき測った 0.34 秒も Go で書き直された TypeScript 7.1 で出た数字なので、専用のコマンドのままだと、ここまで速くはならないでしょう。

## Go でも Rust でも同じ content mapper

content mapper は `tsc` とは別のプロセスなので、型チェックする側が何の言語で書かれていても、同じ content mapper を使えます。

型チェックする側には、Go で書かれた `tsc` のほかに、tsrs もあります。tsrs は Cloudflare と VoidZero が作っている、TypeScript 7 を Rust に移植したものです(まだ experimental です)。

tsrs の互換性のドキュメントには、content mapper（`.vue`、`.svelte`、`.astro`）に対応済みと書かれています（tsrs では、まだ試していません）。

<svg viewBox="0 0 480 152" role="img" aria-label="Go の tsc と Rust の tsrs が、どちらも標準入出力で同じ @astrojs/ts-content-mapper とやりとりする図" style="display:block;width:100%;max-width:480px;margin:1.5rem auto;font-size:14px;letter-spacing:0">
  <defs>
    <marker id="cm-mapper-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" style="fill:var(--color-fg-muted)"/></marker>
  </defs>
  <g style="fill:var(--color-surface);stroke:var(--color-fg-muted);stroke-opacity:0.5;stroke-width:1.25">
    <rect x="1" y="8" width="130" height="54" rx="8"/>
    <rect x="1" y="90" width="130" height="54" rx="8"/>
  </g>
  <rect x="270" y="49" width="209" height="54" rx="8" style="fill:var(--color-brand);fill-opacity:0.12;stroke:var(--color-brand);stroke-width:2"/>
  <g style="fill:none;stroke:var(--color-fg-muted);stroke-width:1.25">
    <path d="M134 37L266 68" marker-start="url(#cm-mapper-arrow)" marker-end="url(#cm-mapper-arrow)"/>
    <path d="M134 115L266 84" marker-start="url(#cm-mapper-arrow)" marker-end="url(#cm-mapper-arrow)"/>
  </g>
  <g style="fill:var(--color-fg);font-weight:700" text-anchor="middle">
    <text x="66" y="31">tsc</text>
    <text x="66" y="113">tsrs</text>
    <text x="374.5" y="72" style="font-size:12.5px">@astrojs/ts-content-mapper</text>
  </g>
  <g style="fill:var(--color-fg-muted);font-size:12px" text-anchor="middle">
    <text x="66" y="51">Go</text>
    <text x="66" y="133">Rust</text>
    <text x="374.5" y="92">Node</text>
    <text x="200" y="80">stdin / stdout</text>
  </g>
</svg>

逆に、content mapper のほうも、npm パッケージとして配って `package.json` に起動するコマンドを書いておけば、何の言語で書いても OK です。

実際、Astro の content mapper は Node で起動されますが、`.astro` を TSX に変換する部分（`@astrojs/astro2tsx`）は Rust で書かれていて、WebAssembly として読み込まれています。

## おわりに

content mapper はフレームワーク専用ではなく、TypeScript に変換できれば何でも OK です。CSS Modules（class 名に型がつく）や、SQL、GraphQL の content mapper を作っている人もいるそうです。

実は会社のプロダクトでは Vue を使っていて、`.vue` が 2,000 ファイルくらいあるので、Vue の content mapper（`@vue/content-mapper`）でどれくらい速くなるのか、試してみたいです。

## 参考

- [Announcing TypeScript 7.1](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1/)
- [Content Mappers: Introduction](https://www.typescriptlang.org/docs/handbook/content-mappers/introduction.html)
- [Content Mappers: Implementation](https://www.typescriptlang.org/docs/handbook/content-mappers/implementation.html)
- [@astrojs/ts-content-mapper](https://www.npmjs.com/package/@astrojs/ts-content-mapper)
- [Goodbye vue-tsc: TypeScript 7 content mappers](https://alexop.dev/posts/goodbye-vue-tsc-typescript-7-content-mappers/)
- [vue-tsc support for TypeScript 7 #6121](https://github.com/vuejs/language-tools/discussions/6121)
- [oxc-project/tsrs](https://github.com/oxc-project/tsrs)
- [tsrs COMPATIBILITY.md](https://github.com/oxc-project/tsrs/blob/main/docs/COMPATIBILITY.md)
