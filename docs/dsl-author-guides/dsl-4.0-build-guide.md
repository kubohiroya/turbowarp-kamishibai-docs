# DSL 4.0 配布用SB3のビルドガイド（build-dsl4）

Copyright © 2026 Hiroya Kubo. この文書は[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)で提供します。

対象: YAML台本と素材から、配布・再生に使うSB3をCLI（コマンドラインインターフェース）で作る台本作者。\
確認日: 2026年12月14日。npmで公開されている`@kubohiroya/turbowarp-kamishibai-app`の`4.0.93`と`4.0.83`、
同じ版のGitHub Releaseに添付されたSB3を使い、ランタイムを埋め込む手順を確認しました。

`build-dsl4`は、YAML台本を検証し、台本とローカル素材を一つのSB3にまとめます。
通常は再生用のプログラム（ランタイム）も作品に入ります。TurboWarpで直接開いてもらう場合は、この既定の方式を使います。
再生用のWebアプリを自分で管理できる場合は、[上演時にランタイムを選ぶ方法](#runtime-binding)もあります。

ブラウザーだけで作品を作る場合はこのコマンドは不要です。CIでの自動ビルド、同じ結果を繰り返し作るビルド、
大きな作品、配布形式の切り替えが必要なときに使います。

## 準備する

### CLIを入れる

Node.js 24.0.0以上が必要です。作業用フォルダーで、使う版を固定してCLIを入れます。
以下の例では`4.0.93`を使います。別の版を使う場合は、CLIとベースSB3の版を揃えてください。

```sh
npm init -y
npm install --save-exact @kubohiroya/turbowarp-kamishibai-app@4.0.93
npx --no-install turbowarp-kamishibai --version
```

pnpmを使う場合は`pnpm add --save-exact`で入れ、以下の`npx --no-install`を`pnpm exec`に読み替えます。

### ベースSB3を用意する

ベースSB3は、出力の土台にするSB3です。通常は、CLIと同じ版の
[GitHub Release](https://github.com/kubohiroya/turbowarp-kamishibai-app/releases)に添付された
`kamishibai-<版>.sb3`（例: `kamishibai-4.0.93.sb3`）を使います。

このSB3にはランタイムがすでに入っています。`--base`で指定するときは`--replace-existing`を付けて、
入っているランタイムを台本に合わせて置き換えます。付けないと次のエラーで止まります。

```text
stage=dsl4-source: DSL 4.0 runtime component already exists; replacement requires explicit authorization
```

登場人物を使う台本では、アクターIDと同名のScratchスプライトをベースSB3へ先に用意します。
`build-dsl4`は、台本の`actors`宣言やfile素材からスプライトを新しく作りません。

### 作品フォルダーを用意する

作品フォルダー（`--project-root`）には、入口の台本、include文で読み込む台本、`file`で指定する素材を置きます。
この文書では、CLIを入れた作業用フォルダーにベースSB3と作品フォルダーを置き、コマンドはすべて作業用フォルダーで実行します。

```text
作業用フォルダー/
├── package.json
├── node_modules/
├── kamishibai-4.0.93.sb3
└── my-story/
    ├── story.k4.yml
    ├── ocean.svg
    └── chapters/
        └── ending.k4.yml
```

```yaml
# story.k4.yml
kamishibai: '4.0'
include:
  - chapters/ending.k4.yml

controls:
  keymaps:
    production:
      Space: navigation.nextAction
    rehearsal:
      Space: rehearsal.skipPose
      ArrowRight: rehearsal.skipAction
      ArrowDown: rehearsal.skipScene

assets:
  Ocean:
    kind: backdrop
    file: ocean.svg

scenes:
  opening:
    - stage: Ocean
    - wait: 1
    - goto: ending
```

```yaml
# chapters/ending.k4.yml
scenes:
  ending:
    - wait: 1
```

`kamishibai: '4.0'`は入口の台本だけに書きます。include文で読み込む台本にも書くと、
`kamishibai may only be declared by the entry source`で止まります。

## ビルドする

作業用フォルダーで次を実行します。

```sh
npx --no-install turbowarp-kamishibai build-dsl4 \
  --base kamishibai-4.0.93.sb3 \
  --project-root my-story \
  --output dist/my-story.sb3 \
  --control-profile production \
  --channel bundled \
  --replace-existing
```

成功すると`Built my-story.sb3`と表示し、終了コード0で終わります。出力したSB3は、TurboWarpで開くと
ほかのファイルなしで再生できます。

ビルドは、台本と素材を読み込んで検証し、生成したSB3をもう一度読み直して確かめてから、出力先へ置きます。
途中で失敗した場合は、出力先にあった以前のファイルを残し、作りかけのファイルは残しません。

### 必須のオプション

次の表は例で使う4.0.93に対応します。4.0.97以降で同梱のベースSB3を使う場合は、`--base`と`--replace-existing`を省略できます。

| オプション                     | 意味                                                                      |
| ------------------------------ | ------------------------------------------------------------------------- |
| `--base FILE`                  | ベースSB3                                                                 |
| `--project-root DIR`           | 作品フォルダー。台本・素材・include文の位置の基準                         |
| `--output FILE`                | 出力するSB3                                                               |
| `--control-profile NAME`       | 使うキー割り当て。台本の`controls.keymaps`に書いた名前を指定する          |
| `--channel bundled\|unbundled` | 作品データの保存先。GitHub ReleaseのStandardベースには`bundled`を指定する |

`--control-profile`で、台本にない名前を指定すると`Control profile <名前> is not defined`で止まります。
本番用には`production`、通し稽古用には`rehearsal`のように、用途ごとのキー割り当てを台本に書いておき、
ビルドのときに選びます。

GitHub ReleaseのStandardベースは作品データを`bundled`側に格納しています。このSB3に`--channel unbundled`を指定すると、
`DSL 4.0 runtime component already exists in the opposite storage channel`で止まります。

### 入口の台本の選ばれ方

| 指定                     | 入口の台本                                                        |
| ------------------------ | ----------------------------------------------------------------- |
| 何も指定しない           | `project.source.json`があればその`path`、なければ直下の`*.k4.yml` |
| `--source FILE`          | 指定したファイル（作品フォルダー直下のファイル名で書く）          |
| `--source-manifest FILE` | 指定したmanifestの`path`                                          |

何も指定せず、直下に`*.k4.yml`が二つ以上あると
`Project root contains multiple .k4.yml entry sources; select one explicitly`で止まります。
その場合は`--source`で選ぶか、`project.source.json`を置きます。

```json
{
  "formatVersion": 1,
  "mode": "external",
  "sourceId": "main",
  "path": "story.k4.yml"
}
```

`--source-id ID`は、エラーメッセージに表示するソースIDを変えます（既定は`main`）。

## 目的に合わせてオプションを足す

### 通し稽古版を作る

台本に`rehearsal`のキー割り当てを書き、`--control-profile rehearsal`でビルドします。
本番用とは別のファイル名で出力すると、両方を手元に置けます。

```sh
npx --no-install turbowarp-kamishibai build-dsl4 \
  --base kamishibai-4.0.93.sb3 --project-root my-story \
  --output dist/my-story-rehearsal.sb3 \
  --control-profile rehearsal --channel bundled --replace-existing
```

### 台本のYAMLを含めずに配布する

`--distribution-profile compiled`を付けると、YAMLの代わりに検証済みの台本データだけをSB3へ入れます。
既定の`source`はYAMLを残します。`compiled`はファイルを小さくし、作業用の台本を配布物から外すためのもので、
暗号化ではありません。台本の原本と素材は別に保管してください。

```sh
npx --no-install turbowarp-kamishibai build-dsl4 \
  --base kamishibai-4.0.93.sb3 --project-root my-story \
  --output dist/my-story.sb3 \
  --control-profile production --channel bundled --replace-existing \
  --distribution-profile compiled
```

### 上演時にランタイムを選ぶ {#runtime-binding}

同じSB3を配布したまま、互換性のある修正版を次の上演から使いたい場合は、`remote-cacheable`を選べます。
**このSB3は通常のTurboWarpで直接再生できません。** 再生前にランタイムを選んで検証する処理（Runtime Adapter）を
組み込んだWebアプリなどが必要です。初回から通信できない会場では、ランタイムと必要な素材を埋め込んでください。

この節は[Appの変更 #1406](https://github.com/kubohiroya/turbowarp-kamishibai-app/pull/1406)に対応するCLI向けです。
前の例の4.0.93や4.0.98のCLIでは使えません。`npx --no-install turbowarp-kamishibai --help`に
`--runtime-binding`があることを確認してから、同梱のStandardベースで別のファイルに出力します。

```sh
npx --no-install turbowarp-kamishibai build-dsl4 \
  --project-root my-story --source story.k4.yml \
  --output dist/my-story-remote.sb3 \
  --control-profile production --channel bundled \
  --runtime-binding remote-cacheable
```

- 版を省略すると、`--runtime-version latest-compatible`と同じです。上演開始時に、作品に必要な機能を持つ4.0系の公開安定版を新しい順に探します。上演中に版は変わりません。
- 上演前に確認した版に固定するときは、たとえば`--runtime-version 4.0.98`を追加します。これは再生する版の指定です。その版が使えない場合は再生を中止します。
- 台本を保存する形式は独立して選べます。`source`と`compiled`のどちらでも`--channel bundled`を使います。

通信できないときは、同じブラウザーの同じ配信元に保存したランタイムを再検証します。
使える版が保存されていないと再生できません。外部の音声や画像、認識モデルは別途用意します。
配布前に[ホストへの組み込みとオフライン再生の条件](https://github.com/kubohiroya/turbowarp-kamishibai-app/blob/main/docs/dsl4-runtime-binding.ja.md)を確認し、本番の環境で試してください。

通常の配布に戻すには、元の台本とStandardベースから、`--runtime-binding`と`--runtime-version`を外してビルドし直します。

### 命令マクロを使う

`macros`と`include: {macro: …}`を使う台本は、`--action-macros`と`--distribution-profile compiled`を
一緒に指定します。

```sh
npx --no-install turbowarp-kamishibai build-dsl4 \
  --base kamishibai-4.0.93.sb3 --project-root my-story \
  --output dist/my-story.sb3 \
  --control-profile production --channel bundled --replace-existing \
  --action-macros --distribution-profile compiled
```

| 指定                                              | 結果                                                                    |
| ------------------------------------------------- | ----------------------------------------------------------------------- |
| `--action-macros`なし                             | `Action macros require dsl4ActionMacros (CLI: --action-macros)`で止まる |
| `--action-macros`のみ（`source`配布）             | `Source playback of action macros requires an opt-in runtime.`で止まる  |
| `--action-macros --distribution-profile compiled` | ビルドでき、通常のランタイムで再生できる                                |

### 作品の完成を宣言する

`--seal-asset-sources`を付けると、Web上の素材の入手元をすべて固定し、以後の変更をエラーにします。
付けない場合は、integrityで固定していないWeb上の素材を後から差し替えられます。

### 既にビルドしたSB3をベースにする

`build-dsl4`の出力を次のビルドのベースにする場合も、`--replace-existing`が必要です。
TurboWarpで編集・保存したSB3に台本を入れ直すときにこの使い方をします。
`remote-cacheable`で出力したSB3は実行契約をすでに含むため、同じ方式で作り直すときは元のStandardベースを使います。

### その他のオプション

| オプション                       | 用途                                                                                                                          |
| -------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| `--localized-story`              | 多言語の作品をビルドする。対応するベースSB3が必要                                                                             |
| `--embedded-source-documents`    | 台本の文書をSB3へ埋め込む                                                                                                     |
| `--enable-root-binary-entries`   | 素材を、内容から決まる名前のファイルとしてSB3の直下へ入れる                                                                   |
| `--history-navigation-available` | `history.*`のキー割り当てを許可する                                                                                           |
| `--asset-config` ほか4項目       | 素材の配布設定を使う。`--asset-lock`、`--asset-profile`、`--max-asset-config-bytes`、`--max-asset-lock-bytes`と一緒に指定する |

include文は常に処理します。`--enable-source-includes`と`--narrative-control`は互換のために受け付けるだけで、
付けても付けなくても動作は変わりません。

### 上限値

普通の作品では指定しません。素材の上限を上げる前に、メモリ・ディスク・通信量への影響を確認してください。

| オプション                 | 既定値  |
| -------------------------- | ------- |
| `--max-source-bytes`       | 1 MiB   |
| `--max-source-files`       | 64      |
| `--max-total-source-bytes` | 4 MiB   |
| `--max-include-depth`      | 32      |
| `--max-asset-file-bytes`   | 16 MiB  |
| `--max-asset-files`        | 256     |
| `--max-total-asset-bytes`  | 128 MiB |

## うまくいかないとき

エラーは`stage=<段階>: <内容>`の形で表示し、使い方の一覧を続けて表示します。
オプションの誤りは終了コード2、台本・素材・ベースSB3の問題は終了コード1で終わります。

| 表示                                                                            | 原因と対処                                                            |
| ------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| `Missing required option: --control-profile`                                    | 必須のオプションが足りない。必須のオプションの表を確認する            |
| `--channel must be either bundled or unbundled.`                                | `--channel`の値の誤り                                                 |
| `runtime component already exists; replacement requires explicit authorization` | `--replace-existing`を付ける                                          |
| `runtime component already exists in the opposite storage channel`              | ベースSB3と`--channel`が合っていない。ReleaseのSB3なら`bundled`にする |
| `Control profile <名前> is not defined`                                         | 台本の`controls.keymaps`にその名前がない                              |
| `Project root contains multiple .k4.yml entry sources`                          | `--source`で入口の台本を選ぶか、`project.source.json`を置く           |
| `kamishibai may only be declared by the entry source`                           | include文で読み込む台本から`kamishibai: '4.0'`を消す                  |
| `Action macros require dsl4ActionMacros`                                        | `--action-macros`を付ける                                             |
| `Source playback of action macros requires an opt-in runtime.`                  | `--distribution-profile compiled`を付ける                             |
| `Cannot read base SB3`                                                          | `--base`のパスを確認する。相対パスは実行したフォルダーが基準          |

include文を使わない台本は、ビルドの前に`validate-dsl4`で誤りの行と列を確かめられます。

```sh
npx --no-install turbowarp-kamishibai validate-dsl4 --input single.k4.yml --format pretty
```

include文を使う入口の台本を`validate-dsl4`に渡すと、`include`が未知の項目として報告されます。
その場合は`build-dsl4`か`preview-dsl4`で検証してください。

## 確認した内容

2026年12月14日に、npm公開版の`4.0.93`と`4.0.83`、それぞれ同じ版のGitHub Releaseに添付されたSB3で、
埋め込み方式のコマンド例を実行し、表のすべてのエラーを実際に起こして確認しました。
二つの版で、結果とエラーの表示は同じでした。

出力したSB3は、TurboWarp Packagerで単体のプレイヤーにしてChromeで開き、台本が最後まで再生されて
診断が出ないことを確かめました。`4.0.93`では本番用、通し稽古用、`compiled`、`--seal-asset-sources`、
命令マクロ、`project.source.json`の6種類、`4.0.83`では本番用、`compiled`、命令マクロの3種類です。

2026年12月15日に、[Appのコミット `db050e01`](https://github.com/kubohiroya/turbowarp-kamishibai-app/commit/db050e010d157c8a990939b05659e485fcb428b6)から
開発用のベースSB3とCLIを作り、このガイドの台本で出力を確認しました。
既定のSB3には再生用コードが入り、`remote-cacheable`ではそのコードが外れ、
`project.json`の`kamishibaiRuntime.version`に`latest-compatible`または指定した`4.0.98`が記録されました。
この確認はビルドとファイルの検査までです。

Web上の素材と素材の配布設定、`--localized-story`、ポーズ認識、Edge・Firefox・Safariでの再生は未確認です。

## 関連文書

- [台本作成ガイド](dsl-4.0-author-guide.md): 台本と素材の書き方
- [YAMLとブロック台本SB3の相互変換ガイド](dsl-4.0-block-script-conversion-guide.md): ビルドしたSB3からブロック台本を作る
- [アセット変換ガイド](dsl-4.0-asset-conversion-guide.md): 素材の置き場所を変える
- [開発者ガイド](../developer-guides/developer-guide-4.0.md): ビルドの内部手順
