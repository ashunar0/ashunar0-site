---
title: Hono v5 がリリースされたぞーー！！
description: 2026 年 12 月 8 日にリリースされた Hono v5 の変更点から、パッケージサイズの削減、Hono CLI 1.0、Hono JSX の Signals、defineHandler、Agent DX を紹介します。
pubDate: 2026-12-16
tags: [Hono, TypeScript]
draft: false
---

この記事は [Hono Advent Calendar 2026](https://qiita.com/advent-calendar/2026/hono) の記事です。

## はじめに

12 月 8 日、ついに Hono v5 がリリースされました！うぉぉぉぉぉ！

https://x.com/honojs/status/2130138379635560496

リリースノートの 1 行目には「Smaller, and the first agent-first Hono.」と書かれています。軽量化と、エージェントファーストを掲げる初の Hono です。

リリース翌日の Ginza.js #13 で、主要なアップデートをまとめた LT をしてきました。今回はその内容を記事にしたものです。

全部の変更点は載せていないので、v4 から上げる人は[移行ガイド](https://github.com/honojs/hono/blob/main/docs/MIGRATION.md)も見てください。

## パッケージサイズの削減

`hono` パッケージのインストールサイズが、1.32MB から 0.71MB になりました。**46% 減**です。すごい！！

削られたのは次の 3 つです。

- CJS ビルド（ESM のみの配布に）
- ランタイムアダプタ（`hono/bun` → `@hono/bun` のように別パッケージに）
- `.js` の中の JSDoc（`.d.ts` には残っているので、エディタの表示は変わりません）

ちなみにこれは `node_modules` に入るサイズの話です。JSON を返すだけのアプリを esbuild でバンドルして minify すると、v4.13.23 で 20.4KB、v5.0.3 で 19.2KB でした。

## Hono CLI 1.0

Hono CLI は、dev サーバーを起動せずに Hono アプリを直接動かして確認できる CLI です。v5 と同じ日に 1.0 になりました。

```sh
$ npx hono request /
{
  "ok": true,
  "data": {
    "status": 200,
    "headers": { "content-type": "application/json" },
    "body": { "message": "Hello World" }
  }
}
```

Cloudflare Workers のプロジェクトなら、KV や D1 などのローカルのバインディングも `c.env` からそのまま使えます。API の確認だけなら、`wrangler dev` とか要らんくなりました。

## Hono JSX の Signals

Hono JSX に Signals が入りました！きたーーー！

```tsx
import { signal, computed } from 'hono/jsx/signal'

const Counter = () => {
  const count = signal(0)
  const double = computed(() => count.value * 2)

  return (
    <div>
      <p>{count} * 2 = {double}</p>
      <button onClick={() => count.value++}>+1</button>
    </div>
  )
}
```

シンプル！

ボタンを押すと `{count}` と `{double}` のテキストだけが更新されて、`Counter` は再レンダリングされません。

関数は 5 つだけです。少なくていいですね。


| 関数 | 役割 | React でいうと |
| --- | --- | --- |
| `signal` | 値を持つ | `useState` |
| `computed` | ほかの signal から値を計算する | `useMemo` |
| `effect` | 中で読んだ signal が変わると再実行される | `useEffect` |
| `batch` | 複数の更新をまとめて、すぐ反映する | - |
| `untracked` | 依存に入れずに signal を読む | - |


これは今後もより進化していく予定！楽しみです！

## `defineHandler()`

これまでは、ハンドラを `app.post()` の外に出すと型がつきませんでした。

```ts
const createUser = (c: Context) => {
  const id = c.req.param('id')     // string | undefined
  const body = c.req.valid('json') // 型エラー
}

app.post('/users/:id', zValidator('json', schema), createUser)
```

だから「Controller を作るな」って言われてたんですよね。

v5 の `defineHandler()` では、スキーマをハンドラに直接渡します。

```ts
import { defineHandler } from 'hono/handler'

const createUser = defineHandler({
  param: z.object({ id: z.string() }),
  json: z.object({ name: z.string() }),
})((c, { param, json }) => {
  return { id: param.id, name: json.name } // どちらも string
})

app.post('/users/:id', createUser)
```

外で定義しても型がつきます。これ普通に革命じゃね？？

`response` にスキーマを渡すと、返却値も検証できます。このあたりは、カレンダー 3 日目の[defineHandler() と Zod Codec の記事](https://qiita.com/RyutaroYako/items/7485037ce00700440e42)で詳しく紹介されています。

自分もまたちゃんと書きたいと思ってます！

### `respondWith()`

これまた便利なのが `respondWith()` です。同じハンドラを使って、返し方だけ変えられます。

ここでは json を返したいけど、こっちでは HTML を返したい！そんな時に！

```tsx
const getPosts = defineHandler(async () => {
  return await db.posts.findMany()
})

// API：JSON で返す
app.get('/api/posts', getPosts)

// ページ：同じデータを HTML で返す
app.get('/posts', getPosts.respondWith((c, posts) =>
  c.html(<PostList posts={posts} />)
))
```

なお、`defineHandler()` と Signals はどちらもまだ experimental です。API は今後変更される可能性があります。

## Agent DX

Hono では、エージェントが Hono をどれだけうまく使えるかを「Agent DX」と呼んで、計測結果を公開しています。

https://agent-dx.hono.dev/

その中に、同じ API をフレームワークなしと Hono ありで作らせた比較があります。claude-haiku-4-5 で各 10 回、数値は中央値です。


| 課題 | | フレームワークなし | Hono あり |
| --- | --- | --- | --- |
| Shop API | コード | 254 行 | 156 行 |
| | トークン | 103k | 87k |
| Notes API（認証つき） | コード | 195 行 | 129 行 |
| | トークン | 134k | 93k |


Hono を使うと、コードもトークンも減っています。なんと。

（ただし、計測されたのは v5 のリリース前の 9 月 6 日です。v4 と v5 の比較ではありません。）

## おわりに

ということで、久々のメジャーアップデートのお話でした！ハンドラと Signals、めちゃよくない！？

全人類 Hono を使いましょう！

v6 も楽しみですね！！

## 参考

- [Hono v5.0.0 のリリースノート](https://github.com/honojs/hono/releases/tag/v5.0.0)
- [移行ガイド](https://github.com/honojs/hono/blob/main/docs/MIGRATION.md)
- [Hono CLI](https://hono.dev/docs/agents/cli)
- [Agent DX](https://agent-dx.hono.dev/)
