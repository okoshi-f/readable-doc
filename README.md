# readable-doc-skills

読者が前に戻らずに最後まで読める、日本語の文書を書かせるためのスキル集です。次の2つが入っています。

- `readable-doc`: 報告書、設計書、障害報告、手順書、READMEなどを書く。
- `avoid-wording`: わかりにくかった言葉を記録し、次回から使わないようにする。

## 導入する

Node.jsが必要です。次を実行し、画面の質問に答えて導入先を選びます。

    npx skills add okoshi-f/readable-doc-skills#v0.2.0

Claude Codeで、すべてのプロジェクトから使う場合は、次を実行します。

    npx skills add okoshi-f/readable-doc-skills#v0.2.0 --global --agent claude-code

`#` の後の `v0.2.0` は、導入する版の番号です。公開済みの版は、[Releases](https://github.com/okoshi-f/readable-doc-skills/releases)で確認できます。

## 使う

文書を書くよう普通に頼むか、スキルの名前を付けて呼び出します。

    /readable-doc 障害報告を書いて

`readable-doc` は次の順に進みます。

1. 読者と、読んだ後にしてほしいことを決める。
2. 結論を先に置いた構成を作り、本文を書く。
3. 文書を初めて読む役のサブエージェント(別の文脈で動くAI)に読ませ、わからない箇所を直す。

サブエージェントを使えない環境では、3の確認を省きます。

## わかりにくい言葉を次回から避ける

AIが書いた言葉の意味を尋ねると、`avoid-wording` が質問に答えた後、次回から避けるかを問い合わせます。了承すると、言い換えと一緒に記録します。

「導線って、手順のこと?」のように代わりの言葉を示して尋ねた場合は、問い合わせずにその言葉を採用し、記録したことを伝えます。示した言葉が元の意味と違う場合は、説明したうえで問い合わせます。

記録先は `~/.claude/rules/avoided-wording.md` です。Claude Codeは、このファイルをすべてのプロジェクトで会話の開始時に読み込みます。使うほど、自分に合った言葉づかいになります。記録は自分の環境だけに残り、このリポジトリには送られません。

「避ける言葉の一覧を見せて」「この言葉は使ってよい」と頼むと、確認や取り消しができます。ファイルを直接編集してもかまいません。

この記録の仕組みは、Claude Code向けです。

## 確認役を登録する(任意)

確認役の `first-reader` はスキルに同梱しているので、登録しなくても使えます。Claude Codeでは、登録すると次の2点が変わります。

- 使えるツールが、ファイルの読み取りだけに限られる。
- `CLAUDE.md` を読まないので、プロジェクトの背景を知らない状態で確認できる。この動作にはClaude Code 2.1.271以降が必要です。

`--global` で導入した後に、次を実行します。同じ名前の設定があると上書きされます。

    mkdir -p ~/.claude/agents
    cp ~/.claude/skills/readable-doc/agents/first-reader.md ~/.claude/agents/

## 更新する

新しい版の番号を付けて、導入コマンドをもう一度実行します。たとえば `v0.3.0` が公開されたら、次を実行します。

    npx skills add okoshi-f/readable-doc-skills#v0.3.0

`--global --agent claude-code` を付けて導入した場合は、更新するときにも付けます。

`npx skills update` では、新しい版になりません。導入したときに指定した版を使い続けるためです。

更新すると、導入先のファイルが置き換わります。導入先のファイルを直接書き換えていた場合、その変更は消えます。

確認役の `first-reader` を `~/.claude/agents/` に登録している場合、その登録は更新されません。スキルを更新した後に、登録時と同じ `cp` コマンドをもう一度実行してください。

## ファイルの構成

| ファイル | 役割 |
| --- | --- |
| `skills/readable-doc/SKILL.md` | 文書を書く手順 |
| `skills/readable-doc/references/examples.md` | 書き換えの例 |
| `skills/readable-doc/agents/first-reader.md` | 確認役への指示 |
| `skills/avoid-wording/SKILL.md` | 避ける言葉を記録する手順 |
| `skills/avoid-wording/assets/avoided-wording.md` | 記録ファイルのひな形 |

## ライセンス

[MIT License](LICENSE)
