---
title: Rex はただのターミナルにあらず！AI をオーケストレーションして並列開発しよう
description: ターミナルの Rex にある API を紹介します。CLI やイベント、OSC 7501 を使って作った、Claude Code を並列で動かす仕組みとタブの状態表示、まだ使っていないけど試してみた API について書いています。
pubDate: 2026-12-18
tags: [Rex, ターミナル, Claude Code, AIエージェント]
draft: false
---

## はじめに

この前、ターミナルを Rex に移した話を書きました！

https://ashunar0.dev/posts/rex-terminal/

その記事の最後で、API を使ってオーケストレーションの仕組みを自作したって話をちょろっとしたんですが、今回はその続きです。

今回言いたいのは、**Rex は、ただのターミナルじゃないんだぜ**！ってことです。

Rex には API がたくさんあって、タブを立てる、画面を読む、タブの中で起きたことを受け取る、みたいなことが全部コマンドからできちゃいます。

で、Rex がたまたま自分にすごいフィットしたので、もっとどんどんやっちゃおう！ってなって、これを使っていろいろ作ってます。

ということで今回は、Rex にどんな API があるのか、それを使って何を作ったのか、ついでにまだ使ってないけど気になってる API の話もしていきます！

## Rex の API 

前の記事でも書いたとおり、Rex はフロントエンドとバックエンドが分かれてます。なので、アプリから操作しても、コマンドから操作しても、相手は同じ Rex サーバーです。

コマンドから触る方法は、大きく分けて 5 種類あります。

| 種類 | 何ができるか | 例 |
| --- | --- | --- |
| CLI | タブを立てる・閉じる、画面を読む、文字を送る | `rex window new`、`rex capture`、`rex send` |
| サーバー API | サーバーのメソッドを直接呼ぶ。全部で 110 個 | `rex api ls`、`rex api call session.view` |
| Lua | キー割り当て、自作のアクション、スクリプト | `~/.config/rex/init.lua`、`rex do` |
| イベント | タブの中で起きたことを受け取る | `rex events`、Lua の `rex.on` |
| OSC 7501 | タブの中のプログラムの状態を、Rex に送る | `printf '\033]7501;state=working\033\\'` |

自分が使ってるのは、ほぼ CLI です。CLI にないことをしたいときは、サーバー API を直接呼べます。

## 司令塔とワーカー

最初に作ったのが、司令塔の Claude Code が Rex のタブにワーカーの Claude Code を立てて、並列で作業させる仕組みです。

司令塔に「〇〇と△△を並列でやって」と頼んだあとの流れです。

1. 司令塔が仕事を分けて、分担を表で見せる。OK を出したら次に進む
2. 司令塔が、ワーカーごとに Rex のタブを立てる
3. 司令塔からワーカーに、SendMessage で依頼を送る
4. ワーカーは自分の git worktree で作業して、終わったら SendMessage で返事を送る
5. 司令塔が全員の結果を表にまとめる。マージするかどうかは自分で決める
6. 終わったタブを閉じる

ワーカーのタブを立てるのは、コマンド 1 行です。

```sh
rex window new NAME -c "$repo" --focus=false --json -- claude -n NAME -w NAME
```

`--` より前が Rex のオプションで、後ろがタブの中で動かすコマンドです。

- `-c "$repo"`：リポジトリのルートで起動する
- `--focus=false`：今見てるタブから画面を切り替えない
- `--json`：立てたタブとペインの ID を JSON で返す。あとで画面を読んだり、タブを閉じたりするのに使う
- `claude -n NAME`：会話に名前を付ける。SendMessage の宛先になる
- `claude -w NAME`：`.claude/worktrees/NAME` に worktree を切って、その中で作業する

ポイントは、Rex で操作してるのはタブを立てる・閉じるところだけってことです。依頼と返事は、Claude Code の SendMessage（会話同士でメッセージを送り合う機能）でやりとりしてます。

`rex send` で文字を打ち込んで `rex capture` で画面を読む、というやり方もできます。ただ、画面の文字から返事を読み取るより、メッセージで受け取るほうが壊れにくいので、こっちにしました。`rex capture` は、ワーカーが止まったときに画面に何が出てるかを見るのにだけ使ってます。

わざわざタブに立ててるのは、ワーカーの出力を全部自分で読みたいからです。気になったらそのタブを開いて、途中で口を出せます。

## タブ名に状態を表示する

ワーカーが何個も並ぶと、どのタブが作業中で、どのタブが確認待ちで止まってるのかがわからなくなります。なので、タブ名の頭に絵文字を付けるようにしました(herdrっぽい感じ)。

| 絵文字 | 状態 | 付くタイミング（Claude Code の hook） |
| --- | --- | --- |
| 🟡 | 作業中 | `UserPromptSubmit`、`PostToolUse` |
| 🔴 | 確認待ち | `Notification`（許可を求めたとき） |
| 🟢 | 完了 | `Stop` |

![Rex のタブ一覧。brain と gs-staging の頭に 🟡、secretary の頭に 🟢 が付いている](./media/rex-api-1.png "🟡 は作業中、🟢 は完了")

Claude Code の hook から、状態ごとにシェルスクリプトを呼んでます。Rex のタブの中では `REX_BLOCK` という環境変数に自分のペインの ID が入ってるので、そこから自分のタブを探せます。

```sh
# 自分のペインがあるタブの ID
window=$(rex block inspect "$REX_BLOCK" --json | jq -r '.block.window_id')
# 今のタブ名
label=$(rex window ls --json | jq -r --arg w "$window" '.windows[] | select(.window_id == $w) | .label')
# 頭の絵文字を付け替える
base=$(sed -E 's/^(🟡|🔴|🟢) //' <<<"$label")
rex window rename "$window" "$icon $base"
```

あわせて、OSC 7501 も送ってます。OSC は、プログラムからターミナルに送る特殊な文字列で、7501 番は Rex の Program Status Protocol です。これを送ると、タブに読み込み中の表示が出たり、終わったときに音が鳴ったりします。

```sh
printf '\033]7501;state=blocked:kind=permission:app=claude-code\033\\'
```

じゃあ OSC 7501 だけでよくない？と思うかもですが、OSC 7501 だけだと、確認待ちと完了の見た目が同じなんですよね（違うのは音だけ）。なので、タブ名の絵文字も足しました。

## まだ使ってないけど気になる API

ここからは、自分はまだ使ってないけど、ドキュメントを読んで気になった API です。今回、記事を書くついでに実際に試してみました。

| API | できること | 試した結果 |
| --- | --- | --- |
| `rex open` | Rex のアプリを開いてる端末で、URL やファイルを開く | Mac の localhost を iPhone で開けた |
| `rex events` | タブの中で起きたことを、1 行ずつ JSON で受け取る | ベル、ポート、プログラムの状態が流れてきた |
| Lua の `rex.on` | イベントを受け取ったら Lua の処理を動かす | ベルが鳴ったタブのラベルを変えられた |
| `rex wait` | タブの中のコマンドが終わるまで待つ | 終了コードがそのまま返ってきた |
| `rex -S HOST` | 別のマシンの Rex を操作する | 別のマシンがなくて試せなかった |

### Mac の dev サーバーを iPhone で開く

個人的に一番おおっ！ってなったのが、`rex open` です。

```sh
rex -C iPhone open http://localhost:8765
```

Mac で立てたサーバーの URL を `rex open` に渡すと、iPhone のブラウザで開きます。しかも、iPhone の 8765 番から Mac の 8765 番への転送が自動で張られるので、iPhone で `localhost:8765` を開くとそのまま Mac のサーバーにつながります。

`-C` を付けないと、`rex open` を打ったペインを操作してるアプリで開きます。なので、iPhone から Claude Code を触ってるときに dev サーバーを立てさせて `rex open` させれば、そのまま iPhone で画面を確認できるはずです（ここはまだ試してないです）。

ちなみに、ページを開いたあとも転送は残ってたので、`rex forward ls` で確認して `rex forward close` で閉じました。

### タブの中で起きたことを受け取る

`rex events` を動かしておくと、タブの中で起きたことが 1 行ずつ JSON で流れてきます。試したときには、ベルやポートのイベントなどが流れてきました。

- `bell`：ベルが鳴った
- `ports_changed`：ポートが開いた。ポート番号、PID、プロセス名まで入ってる
- `program_status_changed`：OSC 7501 で状態が送られた。`"state":"blocked"` のように中身も入ってる
- `process_changed`：タブの中で動いてるプログラムが変わった

Lua で書くと、受け取ったときに何をするかも決められます。公式ドキュメントに載ってる、ベルが鳴ったタブにラベルを付ける例です。

```lua
rex.on("terminal.bell", function(ctx, ev)
  rex.session.set_block_label{ block_id = ctx.block_id, label = "needs attention" }
end)
```

`rex do watch.lua` で動かして、別のタブでベルを鳴らしたら、ちゃんとラベルが `needs attention` に変わりました。

## おわりに

自分は一旦、今の状態で割と満足してます。とはいえ、まだ気づいてないだけで、便利な API がほかにもあるかもしれません。

Rex を使ってる人は、ぜひ API まで触ってみてください！

今回作った司令塔とワーカーの skill と、タブの状態表示の hook は、GitHub に置いてます。

https://github.com/ashunar0/rex-orchestrate

## 参考

- [What's Rex（公式ドキュメント）](https://www.superlogical.com/rex/docs/what-is-rex)
- [CLI command targets（公式ドキュメント）](https://www.superlogical.com/rex/docs/automate/cli)
- [Lua scripts（公式ドキュメント）](https://www.superlogical.com/rex/docs/automate/lua-scripts)
- [Lua event handlers（公式ドキュメント）](https://www.superlogical.com/rex/docs/automate/lua-events)
- [Events reference（公式ドキュメント）](https://www.superlogical.com/rex/docs/reference/events)
