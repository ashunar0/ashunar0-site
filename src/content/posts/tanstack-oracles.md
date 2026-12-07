---
title: テストケースを自分で思いつかなくていい？ TanStack Oracles を試してみた
description: テストケースを自分で思いつかなくてもバグを見つけられる、という TanStack Oracles を、経費管理システムの残高の計算を例に試しました。ランダムな入力を生成する histories、別解で答えを出す model、実際に回して見つかったバグまで、いつもの vitest のテストと比べながら見ていきます。
pubDate: 2026-12-07
tags: [TanStack, TypeScript, テスト]
draft: false
---

## はじめに

TanStack から、TanStack Oracles というものが出たらしいので、調べて試してみました。

https://x.com/tan_stack/status/2128576101886918883?a=7Otvt-gqXSHWOffIPMs&s=20

TanStack Oracles は、ソフトウェアがどう動くべきかを決めておいて、実際のコードがそのとおりに動くかを確かめるためのフレームワークです。2026 年 12 月 3 日に、早期プレビューとして公開されました。作ったのは Kyle Mathews さんで、TanStack DB の開発の中から生まれたそうです。

背景にあるのは、コーディングエージェントがコードを大量に書くようになって、人間が全部はレビューしきれなくなった、という問題です。公式ブログでは「Verification is becoming the bottleneck.」（確かめる作業がボトルネックになりつつある）と書かれています。

普段 vitest でテストを書くときは、入力も答えも自分で書きますよね。当たり前ですが、バグのパターンを自分で思いつかない限り、そのバグが見つかることはありません。で、リリース後とかにバグ報告が上がってくるわけです。こればかりはどうしようもありません。だって思いつかないんだもん...

ところが Oracles は、ケースを自分で思いつかなくても、バグを見つけてくれるらしいんです。もちろんそれができたら嬉しいけど、なんでそんなことができるの？

この記事では、経費管理システムの残高の計算を例に、Oracles を実際に動かしながら、その仕組みを見ていきます。

バージョンは 0.0.1 です。

## 普段の vitest の書き方

例にするのは、経費管理システムの残高の計算です。入金と出金を記録していって、今の残高を出します。

素直に書くなら、記録した取引を最初から全部足し引きすれば残高になります。ただ、取引が何年分も溜まると、残高を出すたびに全部足すのは重くなります。

そこで「締め」を入れます。締めた日の残高を保存しておいて、残高を出すときは、それより後の取引だけ足します。大体年度末とかにやりますね。

```ts
// rules.ts
export type Transaction = { day: number; kind: "income" | "expense"; amount: number };

/** 締めたときの残高。closedOn までの取引はこの balance に入っている */
export type Snapshot = { closedOn: number; balance: number };

const signed = (t: Transaction) => (t.kind === "income" ? t.amount : -t.amount);

/** 今の残高。締めた残高に、締めた日より後の取引だけ足す */
export const balanceOf = (snapshot: Snapshot | null, transactions: ReadonlyArray<Transaction>) => {
  const from = snapshot?.closedOn ?? 0;
  return (snapshot?.balance ?? 0) +
    transactions.filter((t) => t.day > from).reduce((sum, t) => sum + signed(t), 0);
};

/** day で締める。前に締めた日の翌日から day までの取引を、締めた残高に足して持っておく */
export const closeOn = (snapshot: Snapshot | null, transactions: ReadonlyArray<Transaction>, day: number): Snapshot => {
  const from = snapshot?.closedOn ?? 0;
  return {
    closedOn: day,
    balance: (snapshot?.balance ?? 0) +
      transactions.filter((t) => t.day > from && t.day < day).reduce((sum, t) => sum + signed(t), 0),
  };
};
```

`day` は何日目かを表す数字です。説明を簡単にするために、日付の代わりとして使っています。

実はこのコードには、バグを 1 つわざと仕込んであります。`closeOn` の `t.day < day` は、`<=` が正しいです。このままだと、締めた日の当日の取引が、締めた残高にもその後の計算にも入らず、消えてしまいます。

さて、このコードに対して、いつものテストを書いてみます。

```ts
// rules.test.ts
import { expect, it } from "vitest";
import { balanceOf, closeOn, type Transaction } from "./rules";

it("締めた後に記録した取引も残高に入る", () => {
  const transactions: Transaction[] = [
    { day: 1, kind: "income", amount: 1000 },
    { day: 3, kind: "expense", amount: 300 },
  ];
  const snapshot = closeOn(null, transactions, 2);
  expect(balanceOf(snapshot, transactions)).toBe(700);
});
```

1 日目に 1000 円の入金、3 日目に 300 円の出金をして、2 日目に締めています。残高は 700 円のはずで、実際にこのテストは通ります。

締めた 2 日目には取引がないので、バグに当たりません。このバグを見つけるには、「締めた日の当日に取引があるじゃん！」というパターンを自力で思いついて、もう 1 本テストを書くしかないんですね。

## ランダムな値でいろんなパターンを試す

Oracles では、テストの入力値を自分で決めず、**ランダムに作ります**。決めておくのは「1〜5 日目」「1〜10000 円」のような範囲だけで、値はテストを回すたびにその中から選ばれます。この入力を histories と呼びます。

ランダムになるのは数値だけではありません。「何日目にいくら入金して、何日目に締めて…」という操作の並びも、毎回変わります。

ここで使うのが、fast-check というライブラリです。ランダムな値を生成して、テストを何回も回すためのライブラリで、Oracles はこれに依存しています。

```ts
import fc from "fast-check";

type Op = { type: "record"; transaction: Transaction } | { type: "close"; day: number };
const dayOf = (op: Op) => (op.type === "record" ? op.transaction.day : op.day);

const day = fc.integer({ min: 1, max: 5 });
const ops = fc
  .array(
    fc.oneof(
      // 取引の記録
      fc.record({
        type: fc.constant("record" as const),
        transaction: fc.record({
          day,
          kind: fc.constantFrom("income" as const, "expense" as const),
          amount: fc.integer({ min: 1, max: 10000 }),
        }),
      }),
      // 締め
      fc.record({ type: fc.constant("close" as const), day }),
    ),
  )
  .map((list) => [...list].sort((a, b) => dayOf(a) - dayOf(b))); // 日付順に並べる
```

`fc.integer` で整数、`fc.record` でオブジェクト、`fc.array` で配列、のように組み合わせて、生成する値の形を決めます。ここでは「1〜5 日目に、取引の記録と締めがランダムに並ぶ」という範囲にしています。

試しに 4 つ生成してみました。

```
2日目 締め → 3日目 -8940
1日目 +7062 → 3日目 -585
1日目 締め → 1日目 +8738 → 2日目 締め → 3日目 -2684 → 5日目 締め
1日目 +7157 → 3日目 締め → 3日目 締め → 3日目 +5 → 3日目 締め → 5日目 -2928
```

fast-check はバグを狙っているわけではなく、サイコロを振るようにランダムな入力で順番に実行しているだけです。それでも何十回、何百回と回せば、自分では思いつかないような並びがたまーに偶然混ざります。3 つ目や 4 つ目なんかは、締めた日の当日に取引があります。さっきのテストでは思いつけなかったパターンです。

ただ、ここで 1 つ問題があります。ランダムな並びの正しい残高を、どうやって知ればいいんでしょう？

## 答えは別解で検算する

いつものテストでは、答えの 700 円を自分で計算して、`toBe(700)` に書いていました。でも、ランダムな並びが何百通りもあると、その答えを全部書くことはできません。

そこで Oracles では、答えそのものではなく、答えの出し方を書きます。これを model と呼びます。

model は、本番のコードとは別のやり方で、同じ問題を解くコードです。テストファイルの中だけに書いて、`rules.ts` からは import しません。

```ts
// oracleProperty に渡す model
model: (history: ReadonlyArray<Op>) =>
  history.reduce(
    (sum, op) =>
      op.type === "record"
        ? sum + (op.transaction.kind === "income" ? op.transaction.amount : -op.transaction.amount)
        : sum,
    0,
  ),
```

締めのことは無視して、記録された取引を最初から全部足し引きしているだけです。遅いですが、間違えようがありません。

本番の `balanceOf` と `closeOn` は、これを速くするために、締めの残高を使って工夫したものです。同じ問題を 2 通りのやり方で解いて、答えが合うかを確かめる。つまり検算ですね。

ここで、model に本番の `balanceOf` を使い回してはいけません。本番と同じバグを持った計算同士で比べることになって、いつも答えが合ってしまいます。公式ブログでも、model が本番から独立していることについて「That independence matters」（その独立性が大事）と書かれています。

とはいえ、別解を一から考える必要はあまりありません。「残高って何？」と聞かれたら、まず「取引を全部足し引きしたもの」と答えると思います。model に書くのは、その最初に思いつくやり方です。

## 2 つの解き方で解いて、答えを比べる

残りは、ランダムな並びを本番のコードで解く部分と、2 つの答えを比べる部分です。ここまでのものを全部まとめて、`oracleProperty` に渡します。

```ts
// rules.oracle.test.ts
import fc from "fast-check";
import { differs, oracleProperty, pass } from "@tanstack/oracles";
import { balanceOf, closeOn, type Snapshot, type Transaction } from "./rules";

// Op、dayOf、ops は前の節と同じ

oracleProperty({
  id: "ledger.balance",

  // コードが満たすべき性質
  law: {
    statement: "いつ締めても、残高はすべての取引を最初から足し引きした値と同じ",
    authority: "締めは残高を速く出すための仕組みで、残高の値は変えない",
    limits: "口座は 1 つ、1〜5 日目だけ",
  },

  // ランダムな並びを 100 通り試す
  histories: { arbitrary: ops, runs: 100, fixedSeeds: [] },

  // 別解：全部足し引きする
  model: (history: ReadonlyArray<Op>) =>
    history.reduce(
      (sum, op) =>
        op.type === "record"
          ? sum + (op.transaction.kind === "income" ? op.transaction.amount : -op.transaction.amount)
          : sum,
      0,
    ),

  // 本番のコードで、同じ並びを解く
  driver: (history, observe) => {
    const transactions: Transaction[] = [];
    let snapshot: Snapshot | null = null;
    for (const op of history) {
      if (op.type === "record") transactions.push(op.transaction);
      else snapshot = closeOn(snapshot, transactions, op.day);
    }
    observe("balance", balanceOf(snapshot, transactions));
  },

  // 2 つの答えを比べる
  check: (_history, trace, expected) =>
    differs("balance", "ledger.balance", trace.find((o) => o.checkpoint === "balance")?.value, expected) ?? pass,
});
```

`fixedSeeds` は、0.0.1 では空でも書かないと動きませんでした。

`oracleProperty` に渡すもののうち、中心になるのは 5 つで、ここまでの話とそれぞれ対応しています。

| 名前 | 役割 |
| --- | --- |
| `law` | コードが満たすべき性質。`statement` に中身、`authority` に根拠、`limits` に確かめる範囲を書く |
| `histories` | ランダムな入力 |
| `model` | 別解 |
| `driver` | 本番のコードで解いて、結果を `observe` で記録する |
| `check` | 記録した値と model の答えを比べる。一致しなければ `differs` が失敗を返し、合っていれば `pass` |

実行するのは、普段と同じ vitest です。`oracleProperty` の中で vitest のテストが登録されるので、vitest の設定で `*.oracle.test.ts` を読み込むようにしておけば、いつも通り `vitest run` で回ります。

## 実際に回してみた

さっそく `vitest run` で回したところ、1 つ目の並びでいきなり落ちました。出力のうち、大事なところだけ抜き出しました。

```
Property failed after 1 tests
Shrunk 12 time(s)

Law: いつ締めても、残高はすべての取引を最初から足し引きした値と同じ
History: [{"type":"close","day":2},{"type":"record","transaction":{"day":2,"kind":"income","amount":1}}]
Authority: 締めは残高を速く出すための仕組みで、残高の値は変えない
Known limits: 口座は 1 つ、1〜5 日目だけ

- Expected
+ Received

- 1
+ 0
```

残った並びは「2 日目に締める → 2 日目の日付で 1 円入金」の 2 つだけです。model の答えは 1 円なのに、本番は 0 円でした。

しかもこれ、仕込んだバグじゃなくて、マジバグでした。締めた後に、締めた日付で取引を記録すると、その取引が消えてしまいます。あっぶねー。

`Shrunk 12 time(s)` は、失敗した並びを、失敗する最小の形まで 12 回縮めた、という意味です。

落ちたときは、期待値と実際の値と一緒に、破った law とその根拠（authority）も表示されます。

### どっちが正しいかを先に決める

直す前に、締めた日以前の取引を記録できていいのかを決めます。これは仕様の問題で、今回は記録できないことにしました。

なので本番では、締めた日以前の取引を記録しようとしたらエラーにします。histories からは、その並びを外します。

```ts
const ops = fc
  .array(/* 前の節と同じ */)
  .map((list) => [...list].sort((a, b) => dayOf(a) - dayOf(b)))
  // 締めた日以前の取引は記録できない
  .map((list) => {
    let closed = 0;
    return list.filter((op) => {
      if (op.type === "close") {
        closed = op.day;
        return true;
      }
      return op.transaction.day > closed;
    });
  });
```

### 仕込んだバグが見つかる

もう一度回すと、また 1 つ目の並びで落ちました。

```
History: [{"type":"record","transaction":{"day":1,"kind":"income","amount":1}},{"type":"close","day":1}]

- 1
+ 0
```

今度は「1 日目に 1 円入金 → 1 日目に締める」です。締めた日の当日の取引が消える、仕込んだ `<` のバグそのものです。

`closeOn` の `t.day < day` を `t.day <= day` に直して回すと、全部通りました。

## おわりに

2 通りの解法がないと使えないので、どこにでも入れられるわけではありません。`price * quantity - discount` みたいな 1 行の計算だと、別解を書いても同じ式になるだけです。

それでも、はじめに「だって思いつかないんだもん...」と書いたバグを、思いついていないまま見つけられるかもしれません。実際、仕込んでもいないマジバグが 1 つ見つかりました。自分では気づけないエラーケースを潰せる可能性があるのは、シンプルにありがたいですね。

## 参考

- [Introducing TanStack Oracles | TanStack Blog](https://tanstack.com/blog/introducing-tanstack-oracles)
- [Overview | TanStack Oracles Docs](https://tanstack.com/oracles/latest/docs/overview)
- [TanStack/oracles | GitHub](https://github.com/TanStack/oracles)
- [fast-check](https://fast-check.dev/)
