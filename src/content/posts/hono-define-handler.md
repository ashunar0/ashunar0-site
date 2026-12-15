---
title: Hono v5 の defineHandler で、Hono の使い方の幅がぐっと広がる！
description: Hono v5 で追加された defineHandler の良いところを、入力と出力の検証、ミドルウェアの型、respondWith() の順に紹介します。最後に、Void のようなフレームワークや自分で作ったルールと組み合わせやすくなる話もします。
pubDate: 2026-12-17
tags: [Hono, TypeScript]
draft: false
---

この記事は [Hono Advent Calendar 2026](https://qiita.com/advent-calendar/2026/hono) の 17 日目の記事です。

## はじめに

[v5 の記事](/posts/hono-v5/)でちょっとだけ触れた `defineHandler()` について、今回はもっと深く喋ります！

`defineHandler()` って、マジで素晴らしいんですよ。いやほんとに良いんですよ。Hono の使い方の幅をぐっと広げてくれる機能で、個人的に超激推ししてます。

ということで、どこがそんなに素晴らしいのか、ちょこっと説明させてください！

## アプリの外で定義できるハンドラ

まず、ハンドラを `app.post()` の外で定義しても、ちゃんと型がつきます。

これまでは、普通の関数として切り出すと型が繋がりませんでした。

```ts
const createUser = (c: Context) => {
  const id = c.req.param('id')     // string | undefined
  const body = c.req.valid('json') // 型エラー
  // ...
}

app.post('/users/:id', zValidator('json', schema), createUser)
```

`c` の型がただの `Context` なので、パスの `:id` も、`zValidator` で検証した `json` も、型に含まれていないんですよね。そのためドキュメントでも「Controller を作るな」と言われてました。

`defineHandler()` なら、スキーマもハンドラと一緒に定義できます。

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

検証した値は、2 つ目の引数で受け取れます。もちろん型つきです。あとは `app.post()` に渡すだけ！

しかも、検証とハンドラがセットになっているので、`app.post()` のほうで `zValidator` を付け忘れることもありません。AI に書かせても、うっかり書き忘れるのを防げます。

## 出力の検証

`defineHandler()` で検証できるのは、入力だけじゃありません。`response` にもスキーマを書いておけば、何を返すかまでチェックされます！

```ts
const getUser = defineHandler({
  param: z.object({ id: z.string() }),
  response: z.object({ id: z.string(), name: z.string() }),
})(async (c, { param }) => {
  return await findUser(param.id) // { id, name, passwordHash }
})

app.get('/users/:id', getUser)
```

DB から取ってきたユーザーを、`passwordHash` ごとそのまま返しちゃってます。危ない！

でも、実際のレスポンスはこれだけです。

```json
{ "id": "1", "name": "Alice" }
```

スキーマにない `passwordHash` は、レスポンスから落ちます。TypeScript の型だけだと、余計なプロパティが混ざっていてもエラーにならず、そのまま返ってしまうことがあるんですよね。

逆に、`name` が `null` になっているなど、スキーマに合わない値を返すと 500 になります。

```json
{ "error": "Response validation failed" }
```

おかしなデータがそのままクライアントに届くことはありません。

## ミドルウェアの型

ミドルウェアも、ハンドラと一緒に渡せます。たとえば、ログイン中のユーザーを `c` に入れる `auth` です。

```ts
import { defineMiddleware } from 'hono/handler'

type Env = { Variables: { user: User } }

const auth = defineMiddleware<Env>(async (c, next) => {
  c.set('user', await getUser(c))
  await next()
})
```

これまでは、ハンドラを外に切り出すと `c.get('user')` が `any` になっていました。

```ts
const me = (c: Context) => c.json(c.get('user')) // any

app.get('/me', auth, me)
```

`defineHandler()` だと、`auth` を渡すだけで型がつきます。

```ts
const me = defineHandler(auth, (c) => c.get('user')) // User

app.get('/me', me)
```

しかも、`auth` を渡し忘れると `c.get('user')` が型エラーになります。`any` のまま動いてしまうより、ずっと安心です。

もちろん、スキーマとも組み合わせられます。

```ts
const createPost = defineHandler({
  json: z.object({ title: z.string() }),
})(auth, (c, { json }) => {
  return { title: json.title, author: c.get('user').name }
})
```

認証も、入力の検証も、処理の中身も、全部 `createPost` にまとまっています。これもよき！

## `respondWith()`

記事一覧の API があって、同じ一覧を表示するページも作りたい。でも、記事を取ってくる処理を 2 回も書きたくないですよね。共通の関数を使いまわしたいところです。

そこで `respondWith()` です！ハンドラはそのまま使い回して、レスポンスの作り方だけを後から差し替えられます。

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

`posts` には、ハンドラが返した値が JSON になる前の状態で、型つきで入っています。`Date` も文字列にならず、`Date` のままです。

データが見つからなかったときの返し方も変えられます。

```tsx
const getPost = defineHandler({
  param: z.object({ id: z.string() }),
})(async (c, { param }) => {
  const post = await findPost(param.id)
  if (!post) return c.notFound()
  return post
})

app.get('/api/posts/:id', getPost)

app.get('/posts/:id', getPost.respondWith((c, post) => {
  if (post instanceof Response) return c.html(<NotFoundPage />, 404)
  return c.html(<PostPage post={post} />)
}))
```

API ならいつもの 404、ページなら 404 用の画面が返ります。

## まとめ

これまでの Hono は、TypeScript の言語仕様に縛られる部分が結構ありました。コントローラーみたいに関数を切り出すと型が繋がらないし、ミドルウェアの型を繋げるにはチェーンで書かないといけません。

でも `defineHandler()` なら、入力も、出力も、ミドルウェアも、全部ハンドラ 1 つにまとまっています。`app.get()` の中に書かなくても、型が繋がるんです！（`hc` に型を渡すときは、v5 でもチェーンが必要です。）

これがあれば、Hono を外のフレームワークからも使いやすくなります。たとえば、Hono の上で動く [Void](https://void.cloud/) です。なんと、Hono の `defineHandler()` をそのまま使えます！

```ts
// pages/posts/index.server.ts
import { defineHandler } from 'hono/handler'
import { z } from 'zod'

export const loader = defineHandler({
  query: z.object({ tag: z.string().optional() }),
})(async (c, { query }) => {
  return { posts: await findPosts(query.tag) }
})
```

これは、ページにデータを渡す loader です。`app.get()` はどこにも書いていません。ファイルから export するだけで、検証も型もついてきます。`routes/` に置く API でも同じように使えます。

Void にも自前の `defineHandler()` があって、実はそっちが先なんです。Hono のほうは、[それと形を揃えて](https://github.com/honojs/hono/pull/5531#issuecomment-6035146214)作られました。

（Void 1.15.1 と Hono 5.0.3 で試しました。今のところ、ページの loader では `Date` が文字列になり、ミドルウェアを渡すと 500 になります。）

もう 1 つ大きいのが、AI に書かせるときです。

`defineHandler()` はもともと、[検証の書き忘れを防ぐヘルパー関数](https://github.com/honojs/hono/pull/5531)として始まりました。入力と出力をどこに書くかが決まっているので、AI でも迷わず品質のいいコードを書けます。

さらに品質を保とうとすると、自分で規約やルールを作りたくなりますよね。どんなルールにするかは人それぞれです。ハンドラの呼び出し方に自由度があれば、自分のルールにも合わせやすくなります。自分が作っている [Hono Kit](/posts/hono-kit/) も、`defineHandler()` を土台にしています。

フレームワークに組み込んでもいいし、自分のルールに合わせて育ててもいい。Hono の使い方の幅がぐっと広がる。ここが `defineHandler()` の一番素晴らしいところだと思ってます！

まだ experimental ですが、ぜひ触ってみてください！まずはハンドラを 1 つ、`app.get()` の外に出すところから！
