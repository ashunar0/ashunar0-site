---
title: たまーに出てくる yield って何？
description: Solid 2.0 の勉強中に出てきた yield を調べました。yield で止まった関数を next() で再開する仕組みから、Solid の action で await ではなく yield を使う理由までをまとめています。
pubDate: 2026-12-13
tags: [JavaScript, Solid]
draft: false
---

## きっかけ

最近ようやく Solid 2.0 を触ってて、こんなコードが出てきました。

```js
const addTodo = action(function* (todo) {
  yield api.addTodo(todo);
  refresh(todos);
});
```

「`yield`」。

これなんだっけ...

確か Effect TS でも出てくるんですけど、普段 JS なり TS を書いてて、こいつを見かける機会あんまりないですよね。

というわけで今回はこの「`yield`」について勉強しました。

## ドパガキ向け超ざっくりまとめ

`yield` は、関数の実行を途中で止めるキーワードです。`function*` で宣言した関数の中でだけ使えます。

```js
// 通常の関数
function hello() {
  console.log("A");
  console.log("B");
}

// ジェネレータ関数
function* hello() {
  console.log("A");
  yield; // ここで止まる
  console.log("B");
}
```

`function*` で宣言した関数は**ジェネレータ関数**と呼ばれます。通常の関数は呼び出すと最後まで一気に実行されますが、ジェネレータ関数は `yield` の位置で止まり、後から再開できます。

## ジェネレータ関数の実行

ジェネレータ関数は、`next()` が呼ばれるたびに次の `yield` まで進んで止まります。

```js
function* hello() {
  console.log("A");
  yield;
  console.log("B");
}

const g = hello();
g.next(); // A
g.next(); // B
```

`hello()` を呼んだだけでは、実はまだ何も実行されません。返却される `g` はジェネレータオブジェクトと呼ばれ、`next()` というメソッドを持っています。

1回目の `g.next()` で `A` が出力されて止まり、2回目の `g.next()` で続きから再開して `B` が出力されます。

自分で書くのは `function*` と `yield` だけで、ジェネレータオブジェクトも `next()` も、定義する必要はありません。

止まっている間も関数の中の変数は消えずに残っているので、再開後は続きの処理をそのまま実行できます。

## `next()` の返り値

`yield` の後ろに値を書くと、止まるときに呼び出し側へ値を渡せます。

```js
function* numbers() {
  yield 1;
  yield 2;
}

const g = numbers();
g.next(); // { value: 1, done: false }
g.next(); // { value: 2, done: false }
g.next(); // { value: undefined, done: true }
```

このとき、`next()` の返り値は `{ value, done }` という形のオブジェクトです。

- `value`：`yield` の後の値
- `done`：関数が最後まで終わったか

数値でも文字列でもオブジェクトでも、何でも `yield` できます。

## `next()` の引数

`next()` に引数を渡すと、止まっていた `yield` の結果としてその引数を関数の中で受け取れます。

```js
function* greet() {
  const name = yield "名前は？";
  console.log(`こんにちは、${name}`);
}

const g = greet();
g.next();         // { value: "名前は？", done: false }
g.next("asahi");  // こんにちは、asahi
```

<svg viewBox="0 0 480 284" role="img" aria-label="g.next() で greet が yield まで進んで止まり、&quot;名前は？&quot; が返る。g.next(&quot;asahi&quot;) で再開して name に &quot;asahi&quot; が入り、console.log を実行して終わる流れの図" style="display:block;width:100%;max-width:480px;margin:1.5rem auto;font-size:12px;letter-spacing:0">
  <defs>
    <marker id="yield-next-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0 0L10 5L0 10z" style="fill:var(--color-fg-muted)"/></marker>
  </defs>
  <g style="fill:var(--color-brand);fill-opacity:0.12">
    <rect x="333" y="61" width="111" height="21" rx="4"/>
    <rect x="283" y="181" width="34" height="21" rx="4"/>
  </g>
  <g style="fill:none;stroke:var(--color-fg-muted);stroke-width:1.25">
    <path d="M88 36H388V58" marker-end="url(#yield-next-arrow)"/>
    <path d="M388 84V108H266" marker-end="url(#yield-next-arrow)"/>
    <path d="M138 156H300V178" marker-end="url(#yield-next-arrow)"/>
    <path d="M300 238V264H262" marker-end="url(#yield-next-arrow)"/>
  </g>
  <g style="fill:var(--color-fg);font-weight:700;font-size:13px">
    <text x="130" y="14" text-anchor="middle">呼び出し側</text>
    <text x="360" y="14" text-anchor="middle">greet の中</text>
  </g>
  <g style="fill:var(--color-brand)">
    <circle cx="8" cy="36" r="8"/>
    <circle cx="8" cy="108" r="8"/>
    <circle cx="8" cy="156" r="8"/>
    <circle cx="8" cy="264" r="8"/>
  </g>
  <g style="fill:var(--color-surface);font-size:11px;font-weight:700" text-anchor="middle">
    <text x="8" y="40">1</text>
    <text x="8" y="112">2</text>
    <text x="8" y="160">3</text>
    <text x="8" y="268">4</text>
  </g>
  <g style="fill:var(--color-fg);font-family:ui-monospace,SFMono-Regular,Menlo,monospace">
    <text x="24" y="40">g.next()</text>
    <text x="24" y="112">{ value: "名前は？", done: false }</text>
    <text x="24" y="160">g.next("asahi")</text>
    <text x="24" y="268">{ value: undefined, done: true }</text>
    <text x="242" y="76">const</text>
    <text x="285" y="76">name</text>
    <text x="321" y="76">=</text>
    <text x="335.5" y="76">yield</text>
    <text x="378.5" y="76">"名前は？"</text>
    <text x="441" y="76">;</text>
    <text x="242" y="196">const</text>
    <text x="285" y="196">name</text>
    <text x="321" y="196">=</text>
    <text x="335.5" y="196">yield</text>
    <text x="378.5" y="196">"名前は？"</text>
    <text x="441" y="196">;</text>
    <text x="242" y="232">console.log(`こんにちは、${name}`);</text>
  </g>
</svg>

`yield` 1つで、値を外に渡すことも、外から受け取ることもできます。

## for...of との組み合わせ

ジェネレータオブジェクトは `for...of` で回せます。`for...of` で回すと、内部で `next()` が呼ばれ続け、`done` が `true` になるまで `value` が1個ずつ取り出されます。

```js
function* range(start, end) {
  for (let i = start; i <= end; i++) {
    yield i;
  }
}

for (const n of range(1, 3)) {
  console.log(n); // 1, 2, 3
}
```

値は `next()` が呼ばれるたびに1個ずつ生成されます。配列と違って、全部の値を先に用意しておくわけではありません。

自分でジェネレータ関数を書いて `for...of` で回す機会は、通常のアプリ開発ではあまりありません。`yield` を見かけるのは、Solid の `action` のように、ライブラリの API にジェネレータ関数を渡すときが多いです。

## async / await との関係

ジェネレータと async 関数は、どちらも関数を途中で止めて後から再開する仕組みという点では似ていますが、再開の仕方が違います。

|  | 止まる場所 | 再開のしかた |
| --- | --- | --- |
| `async` / `await` | `await` | Promise が解決したら自動で再開 |
| `function*` / `yield` | `yield` | `next()` を呼ぶと再開 |

`await` は Promise を待つ専用の構文で、Promise が解決すると関数が自動で再開されます。`yield` で止まった関数は、`next()` を呼ぶまで再開されません。

呼び出し側に「Promise を受け取ったら解決を待ち、結果を `next()` に渡す」という処理を書いておけば、`yield` は `await` とほぼ同じ動きになるんですね。

```js
function* save() {
  const res = yield fetch("/api/save");
  console.log(res.status);
}

const g = save();
const { value: promise } = g.next();  // fetch の Promise を受け取る
promise.then((res) => g.next(res));   // 解決したら結果を渡して再開
```

## まとめ

- `yield` は、関数の実行を途中で止めるキーワード。`function*` で宣言したジェネレータ関数の中でだけ使える
- `next()` を呼ぶたびに、次の `yield` まで進んで止まる
- `yield 値` で値を外に渡し、`next(値)` で値を外から受け取る
- `await` との違いは再開のしかた。`await` は Promise が解決すると自動で、`yield` は `next()` を呼ぶと再開する
