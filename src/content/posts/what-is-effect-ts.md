---
title: 失敗と依存を型で表現する Effect TS に入門してみよう
description: Effect TS が何のためのライブラリなのかを、天気 API から気温を取得する関数を例に調べました。失敗と依存を型で表現する Effect<A, E, R> から、Effect.gen の仕組み、リトライとタイムアウトまで、普通の TypeScript と比べながら見ていきます。
pubDate: 2026-11-30
tags: [Effect, TypeScript]
draft: false
---

## はじめに

Effect TS は、TypeScript でアプリを作るときによく出てくる問題を、1 つの仕組みでまとめて扱うためのライブラリです。解決したいのは、たとえばこんな問題です。

- 関数が失敗するかどうかが、型を見てもわからない
- テストのときに、本番の API や設定を偽物に差し替えにくい
- リトライやタイムアウトを、毎回自分で書かないといけない

普通の TypeScript だと、関数が throw するかどうかを型で表現できません。天気 API から気温を取得する関数で考えてみます。

```ts
// 型は (city: string) => Promise<number>。throw するかどうかは中を読まないとわからない
async function getTemperature(city: string): Promise<number> {
  const res = await fetch(`https://api.example.com/weather?city=${city}`)

  if (res.status === 404) throw new Error(`City not found: ${city}`)
  if (!res.ok) throw new Error(`API error: ${res.status}`)

  const data = await res.json()
  return data.temperature
}
```

Effect TS なら、失敗するかどうかも、動かすのに何が要るかも、全て型で表現されます。

バージョンは 4.1.7 です。

## 成功・失敗・依存を 1 つの型で表現する

Effect TS の中心にあるのが、`Effect<A, E, R>` という型です。3 つの型引数は、それぞれ成功・失敗・依存を表します。

| 型引数 | 意味 |
| --- | --- |
| `A` | 成功したときの値 |
| `E` | 失敗したときのエラー |
| `R` | 実行するのに必要なもの（依存） |

はじめにの `getTemperature` を、Effect で書き直してみます。

```ts
import { Effect } from "effect"

const getTemperature = (city: string): Effect.Effect<number, Error> =>
  Effect.gen(function* () {
    const res = yield* Effect.tryPromise({
      try: () => fetch(`https://api.example.com/weather?city=${city}`),
      catch: () => new Error("Network error"),
    })

    if (res.status === 404) return yield* Effect.fail(new Error(`City not found: ${city}`))
    if (!res.ok) return yield* Effect.fail(new Error(`API error: ${res.status}`))

    const data = yield* Effect.tryPromise({
      try: () => res.json(),
      catch: () => new Error("Invalid JSON"),
    })
    return data.temperature
  })
```

普通の TypeScript 版と、1 行ずつ対応しています。

- `await` の代わりに `yield*`
- `throw` の代わりに `Effect.fail`
- Promise を返す `fetch` や `res.json()` は、`Effect.tryPromise` で包む

`Effect.gen` の中の `yield*` は、ひとまず `await` と同じものだと思って読んでください。仕組みはあとで見ます。

戻り値の型は `Effect<number, Error>` で、成功したら `number`、失敗したら `Error` です。`R` は省略していて、そのときは `never`、つまり「何も要らない」という意味になります。

### 作っただけでは実行されない

もう 1 つ大事なのが、Effect は作っただけでは実行されないことです。Effect は「何をどの順番で実行するか」を書いた手順書で、`Effect.runPromise` に渡したときに初めて実行されます。

`fetch` が呼ばれたらログを出すようにして、試してみます。

```ts
const effect = getTemperature("Tokyo")

console.log("1. effect を作った")
console.log("2. 結果:", await Effect.runPromise(effect))
console.log("3. 結果:", await Effect.runPromise(effect))
```

```
1. effect を作った
(fetch が呼ばれた)
2. 結果: 20
(fetch が呼ばれた)
3. 結果: 20
```

`getTemperature("Tokyo")` を呼んだ時点では、まだ API は呼ばれていません。`runPromise` するたびに実行されるので、2 回渡せば 2 回 API を呼びます。

Promise はここが違って、作った瞬間に実行が始まり、結果は 1 回きりです。

## 失敗の種類を型で表現する

ここまでの `getTemperature` は、失敗がどれも `Error` でした。これだと、都市が見つからなかったのか、API が落ちているのかを、型では区別できません。

Effect TS では、`Data.TaggedError` で失敗の種類ごとにクラスを作ります。

```ts
import { Data, Effect } from "effect"

class CityNotFound extends Data.TaggedError("CityNotFound")<{ readonly city: string }> {}
class ApiError extends Data.TaggedError("ApiError")<{ readonly status: number }> {}
class RequestError extends Data.TaggedError("RequestError")<{ readonly cause: unknown }> {}
```

`"CityNotFound"` のような文字列が `_tag` になって、失敗の種類を区別する目印になります。クラスがそのまま型にもなります。

`getTemperature` の `new Error(...)` を、このクラスに置き換えます。

```ts
// Effect<number, CityNotFound | ApiError | RequestError>
const getTemperature = (city: string) =>
  Effect.gen(function* () {
    const res = yield* Effect.tryPromise({
      try: () => fetch(`https://api.example.com/weather?city=${city}`),
      catch: (cause) => new RequestError({ cause }),
    })

    if (res.status === 404) return yield* new CityNotFound({ city })
    if (!res.ok) return yield* new ApiError({ status: res.status })
    
    const data = yield* Effect.tryPromise({
      try: () => res.json() as Promise<{ temperature: number }>,
      catch: (cause) => new RequestError({ cause }),
    })
    return data.temperature
  })
```

戻り値の型を書かなくても、起こりうる失敗が `CityNotFound | ApiError | RequestError` のユニオンとして、`E` に自動で溜まっていきます。

### 処理した失敗は型から消える

失敗を処理するときは、`Effect.catchTag` に `_tag` を渡します。たとえば、都市が見つからないときだけ `null` を返すようにしてみます。

```ts
// Effect<number | null, ApiError | RequestError>
const getTemperatureOrNull = (city: string) =>
  getTemperature(city).pipe(
    Effect.catchTag("CityNotFound", () => Effect.succeed(null)),
  )
```

`CityNotFound` を処理したので、`E` から `CityNotFound` が消えました。残りの `ApiError` と `RequestError` は、まだ処理していないので残っています。

`Effect.catchTags` で全部処理すると、`E` は `never` になります。もう失敗しない、という意味です。

```ts
// Effect<string, never>
const report = (city: string) =>
  getTemperature(city).pipe(
    Effect.map((t) => `${t}℃`),
    Effect.catchTags({
      CityNotFound: (e) => Effect.succeed(`${e.city} は見つかりませんでした`),
      ApiError: (e) => Effect.succeed(`API エラー（${e.status}）`),
      RequestError: () => Effect.succeed("通信に失敗しました"),
    }),
  )
```

`catchTag` に存在しない `_tag` を書くと、型エラーになります。`"CityNotFund"` のようなタイポも、実行する前に気付けます。

## 依存を型で表現する

`getTemperature` は、中で `fetch` を直接呼んでいます。このままだと、テストのときも本物の API を呼んでしまいます。

Effect TS では、依存を `Context.Service` で定義します。ここで決めるのは「何ができるか」の型だけで、中身はまだ書きません。

```ts
import { Context, Effect, Layer } from "effect"

class WeatherApi extends Context.Service<
  WeatherApi,
  {
    readonly getTemperature: (
      city: string,
    ) => Effect.Effect<number, CityNotFound | ApiError | RequestError>
  }
>()("WeatherApi") {}
```

使う側は、`yield* WeatherApi` で中身を受け取ります。中身がどこから来るのかは知りません。

```ts
// Effect<string, CityNotFound | ApiError | RequestError, WeatherApi>
const report = (city: string) =>
  Effect.gen(function* () {
    const api = yield* WeatherApi
    const t = yield* api.getTemperature(city)
    return `${city}: ${t}℃`
  })
```

`yield* WeatherApi` と書いただけで、`R` に `WeatherApi` が足されました。引数で受け取っていなくても、何に依存しているかが型に含まれます。

### 中身は Layer で渡す

中身は `Layer` で用意します。本番用とテスト用で、別々の Layer を作れます。

```ts
// 本番用：さっきの fetch する getTemperature を使う
const WeatherApiLive = Layer.succeed(WeatherApi, { getTemperature })

// テスト用：API を呼ばずに、決め打ちの値を返す
const WeatherApiTest = Layer.succeed(WeatherApi, {
  getTemperature: (city) =>
    city === "Atlantis" ? Effect.fail(new CityNotFound({ city })) : Effect.succeed(20),
})
```

`Effect.provide` で Layer を渡すと、`R` から `WeatherApi` が消えます。

```ts
// Effect<string, CityNotFound | ApiError | RequestError, never>
const program = report("Tokyo").pipe(Effect.provide(WeatherApiLive))

await Effect.runPromise(program)
```

テストのときは、`WeatherApiLive` を `WeatherApiTest` に差し替えるだけです。`report` のコードには手を入れません。

`R` が `never` になっていないまま `Effect.runPromise` に渡すと、型エラーになります。Layer を渡し忘れても、実行する前に気付けます。

```ts
Effect.runPromise(report("Tokyo")) // 型エラー：WeatherApi が渡されていない
```

### E と R は同じ動きをする

ここまで見てくると、`E` と `R` は同じ動きをしています。使うとユニオンに足されて、処理する・渡すと引かれます。

|  | 使う・起こると | 処理する・渡すと |
| --- | --- | --- |
| `E`（失敗） | ユニオンに足される | `catchTag` で引かれる |
| `R`（依存） | ユニオンに足される | `provide` で引かれる |

どちらも `never` になったら、「もう失敗しない」「もう何も要らない」という意味です。

## `yield*` の正体

最初に `yield*` は `await` と同じものだと思って読んでもらいましたが、実際の中身は違います。

`Effect.gen` に渡しているのは、ジェネレータ関数です。ジェネレータは、`yield*` のたびに一時停止します。Effect TS は、止まったところで次のことをしています。

1. `yield*` された Effect を受け取って、実行する
2. 成功したら、その値を `next(値)` でジェネレータに戻す。これが `const res = yield* ...` の `res` になる
3. 失敗したら、`next()` をもう呼ばない。だから残りの処理は飛ばされる

自作のミニ版で再現すると、中心の部分は 10 行ほどで書けます（同期だけ・型はゆるめ）。

```ts
const gen = (body) => {
  const it = body()
  let step = it.next()
  while (!step.done) {
    const result = step.value.run() // yield* されたものを実行する
    if (!result.ok) return result // 失敗したら、続きはもう呼ばない
    step = it.next(result.value) // 成功したら、値を戻して続きを進める
  }
  return { ok: true, value: step.value }
}
```

### なんで async/await じゃないのか

async/await だと、Effect TS がやりたいことができません。

- `Promise<T>` には成功の型しかなく、`E` も `R` も載せられない
- Promise は作った瞬間に実行が始まるので、Effect TS が実行のタイミングを握れない。「作っただけでは実行されない」ができない
- ジェネレータなら、1 歩ごとに止めて、Effect TS が間に入れる。`yield*` した Effect の型も残るので、そこから `E` と `R` を集められる

## リトライとタイムアウト

最後に、はじめにの 3 つ目の問題、リトライとタイムアウトです。

API が落ちていたら、少し待ってからやり直したい。でも、都市が見つからないときは何度やっても同じなので、やり直したくない。応答が遅すぎるときは、途中で諦めたい。

Effect TS だと、`Effect.retry` と `Effect.timeout` をつなぐだけです。

```ts
import { Effect, Schedule } from "effect"

// 待ち時間を 50ms → 100ms → 200ms と倍々に増やして、最大 3 回までやり直す
const retryPolicy = Schedule.exponential("50 millis").pipe(Schedule.upTo({ times: 3 }))

// Effect<number, CityNotFound | ApiError | RequestError | TimeoutError, WeatherApi>
const getTemperatureWithRetry = (city: string) =>
  Effect.gen(function* () {
    const api = yield* WeatherApi
    return yield* api.getTemperature(city).pipe(
      Effect.timeout("1 second"), // 1 回あたりの制限時間
      Effect.retry({
        schedule: retryPolicy,
        while: (e) => e._tag !== "CityNotFound", // 何度やっても同じ失敗は、やり直さない
      }),
    )
  })
```

やり直し方（`retryPolicy`）は、値として切り出せます。ほかの API 呼び出しでも、同じものを使い回せます。

`while` で、やり直す失敗を `_tag` で選んでいます。失敗の種類を型で区別しているから、ここで書き分けられるんですね。

`Effect.timeout` をつけると、`E` に `TimeoutError` が足されます。これも `catchTags` で処理できます。

### 普通の TypeScript で書くと

比べるために、はじめにの `getTemperature`（async/await 版）で同じことを書いてみます。

```ts
async function getTemperatureWithRetry(city: string): Promise<number> {
  let delay = 50
  for (let attempt = 0; ; attempt++) {
    try {
      return await Promise.race([
        getTemperature(city),
        new Promise<never>((_, reject) => setTimeout(() => reject(new Error("Timeout")), 1000)),
      ])
    } catch (e) {
      // e は unknown。何の失敗かは、メッセージを見て調べるしかない
      if ((e instanceof Error && e.message.startsWith("City not found")) || attempt >= 3) throw e
      await new Promise((r) => setTimeout(r, delay))
      delay *= 2
    }
  }
}
```

やり直し方は for ループと `delay *= 2` で、失敗の見分け方はエラーメッセージの文字列で書いています。どちらも処理の中に直接書かれていて、切り出せません。

もう 1 つ違うのが、タイムアウトしたときです。`Promise.race` は、負けた側の Promise を止めません。タイムアウトしても、`fetch` は裏で走り続けます。

Effect TS の `timeout` は、実行中の処理を中断します。`fetch` まで止めたいときは、`Effect.tryPromise` から受け取れる `signal` を `fetch` に渡しておきます。

```ts
const res = yield* Effect.tryPromise({
  try: (signal) => fetch(`https://api.example.com/weather?city=${city}`, { signal }),
  catch: (cause) => new RequestError({ cause }),
})
```

タイムアウトすると `signal` が abort されて、`fetch` も止まります。

## おわりに

ぶっちゃけ、触ってみて「こんなに複雑にしなきゃいけないの？」とは思っちゃいました。

ただ、ジェネレータや `pipe` のように、普通の TypeScript ではあんまり使わない文法や関数が多くて、普段見ているコードとは全然違うものに見えちゃうんですよね。学習コストは高いなと感じました。もう少し綺麗にできないのかな？

とはいえ、失敗の種類や依存を型で表現したい、という意図は十分に理解できます。そういうところは大事だし、できていてしかるべきというのが持論です。しばらくは我慢しつつ、少しずつ慣れていこうと思います。

## 参考

- [Why Effect? | Effect Documentation](https://effect.website/docs/v4/getting-started/why-effect/)
- [Using Generators | Effect Documentation](https://effect.website/docs/v4/getting-started/using-generators/)
