# 紙芝居DSL 4.0 台本作成ガイド

Copyright © 2026 Hiroya Kubo. この文書は[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)で提供します。

対象: DSL 4.0の台本作者、教材作成者、授業設計者、開発者\
扱う台本: 先頭に`kamishibai: '4.0'`と書く4.0用の台本

このガイドは、台本へ場面や機能を加えるときに、必要な項目を調べるための文書です。最初の作品を
一つ完成させたい方は、先に入門チュートリアル[「紙芝居を作る」](../tutorials/create.md)を使ってください。
本書を最初から最後まで読む必要はありません。

最初に出てくる言葉は、次の意味です。

| 言葉                | このガイドでの意味                                                       |
| ------------------- | ------------------------------------------------------------------------ |
| YAML台本            | 場面、セリフ、動きなどを、項目と字下げで記録するテキストファイル         |
| 作品フォルダー      | 台本、画像、音声、ポーズ用データをまとめて置くフォルダー                 |
| 素材（asset）       | 作品で使う画像、音声、衣装、ポーズ用データ                               |
| 命令（action）      | 背景を変える、話す、動くなど、場面の中で順番に実行する指示               |
| プレビュー          | 完成ファイルを作る前に、ブラウザーで動きや変更を確かめること             |
| 検査                | 台本の書き方や参照先に問題がないかを確認すること                         |
| SB3の作成（ビルド） | 台本と素材を、TurboWarpやScratchで開ける一つの作品ファイルへまとめること |
| Schemaリファレンス  | 台本の各項目について、使える値や必須条件を検索するための仕様一覧         |

<a id="公開サンプルをフォーム編集で開く"></a>

## 公開サンプルをTurboWarp-Plus-Editorで編集する

次のボタンから、公開済みのブロック台本SB3を日本語のTurboWarp-Plus-Editorへ直接読み込めます。

- 地震安全チュートリアルのブロック台本： <a class="twpe-edit-button" href="https://kubohiroya.github.io/turbowarp-plus-editor/editor.html?lang=ja&amp;twPlusYamlEditor=1&amp;project_url=https%3A%2F%2Fkubohiroya.github.io%2Fturbowarp-kamishibai-samples-earthquake%2Flatest%2Ftutorial-blocks-4.0.sb3"><img src="https://kubohiroya.github.io/turbowarp-plus-editor/assets/icon.svg" width="32" height="32" alt="" aria-hidden="true">TurboWarp-Plus-Editorで編集</a>
- 浦島太郎のブロック台本： <a class="twpe-edit-button" href="https://kubohiroya.github.io/turbowarp-plus-editor/editor.html?lang=ja&amp;twPlusYamlEditor=1&amp;project_url=https%3A%2F%2Fkubohiroya.github.io%2Fturbowarp-kamishibai-samples-urashima%2Flatest%2Furashima-blocks-4.0.sb3"><img src="https://kubohiroya.github.io/turbowarp-plus-editor/assets/icon.svg" width="32" height="32" alt="" aria-hidden="true">TurboWarp-Plus-Editorで編集</a>

公式の拡張だけを使う作品は、通常、確認画面が出ずに開きます。
「確認: この作品は機能拡張を使います」と表示された場合は、機能拡張の名前と配布元を確かめ、信頼できるときだけ「すべて有効にして実行」を押します。
確認画面が出る理由と各ボタンの意味は[機能拡張セキュリティの説明](../user-guides/user-guide-4.0.md#extension-security)を参照してください。
ステージのコードにある専用定義ブロックの白い書類アイコンを押すと、JSONをフォームで編集できます。
編集後は、EditorのファイルメニューからSB3をコンピューターへ保存します。

## 公開プレリリースと文書基準

文書状態: 公開プレリリース`4.0.0-rc.58`の固定実装基準を説明する台本作成ガイド\
個別検証の調査基準: TurboWarp-Kamishibai `367a94986b4f7232d7b996eb6c21c86ee90d7c4d`、2026年10月21日

正式版は`v4.0.0`（2026年11月20日）から公開しています。公開runtimeとSchemaの対応版は[4.0の入口](https://kubohiroya.github.io/turbowarp-kamishibai-docs/4.0/)で確認します。
同期したSchemaの固定commitとハッシュは[Schemaリファレンス](dsl-4.0-schema-reference.md)を正本とします。Schemaはruntime実装から生成するものではありません。台本の宣言は`kamishibai: '4.0'`のままです。
`audio` / `audioControl`はrc.39から利用できます。旧BGM/SE命令も引き続き使えます。

旧rc.58のSchema調査基準: `9fe9d9335e5cca82c430a1d557bc26c6dd6d8a3f`（当時の公開tag）。現在の同期参照を示すものではありません。
本文・図版の個別検証記録は`4.0.0-rc.41`など作成当時の版を保持します。公開サンプルの参照版は各作品の生成記録で確認してください。
本文中のrc.25などの表記は、その機能が公開された時点や図版の作成基準を示します。
旧版のSchema snapshotは履歴として保持し、新しい台本は現在のSchemaで検査します。

## rc.25以降の制作・カメラ・失敗表示

YAMLとブロック台本は同じ`StoryDocument`へ正規化されます。CLIでは
`validate-dsl4 --format canonical-json`で正規形を取得し、`author-block-dsl`でYAMLからブロック台本SB3を作り、
`export-block-dsl`でYAMLへ戻せます。include文のあるSB3からの書き出しは、主台本と参照先を一緒に扱います。
rc.71までの方式では、include文付きのYAMLからラベル付き台本と`includeBlocks`を生成します。rc.79の名前付き文書・独立した開始点・3つの編集形式は、[新しい文書方式](dsl-4.0-block-script-conversion-guide.md#named-document-root)を参照してください。
サンプルの4形式はYAML台本、台本埋め込みSB3、ブロック台本SB3、Web版です。

両コマンドの実行例と、TurboWarpで編集・保存してYAMLへ書き戻す手順は、
[「YAMLとブロック台本SB3の相互変換ガイド」](dsl-4.0-block-script-conversion-guide.md)を参照してください。
**旧形式の互換説明:** 公開rc.25はシーンと命令を実ブロックで配置し、編集・保存・YAMLへの書き戻しに対応します。Stage上の名前が空の`kamishibai [4.0] []`がルートです。対応するfile素材を同梱したSB3なら、緑の旗で起動してタイトルを閉じると、そのブロック台本を再生します。編集後に開始し直すと現在のブロックを読み直します。素材の追加・変更には素材バンドルの再ビルドが必要です。

カメラはCamera Sourceが所有し、認識側が映像を借ります。プレビューは映像をそのまま表示し、推論には中央の
正方形を切り出して左右反転した入力を使います。プレビューの左右反転と推論入力の処理を同一視しないでください。
カメラを使うときは、Editorの停止ボタンの後ろ、またはHTMLの共通Dockにある「カメラ」を押します。未起動時はブラウザーの許可と開始、起動中はカメラ選択と左右反転の設定を、同じ入口から操作します。
rc.16にはカメラleaseの不具合があるため、ポーズ作品の実行には使わず現行の4.0.1を選びます。

ローカルプレビューはリモート素材を読み込みません。rc.25では失敗時にダイアログが表示されます。
`K4-ASSET-REMOTE-DISABLED`ならローカル配信へ変更するか、ビルドした作品で確認してください。
ブラウザーの取得失敗はOFFLINE／CORS／CONNECTに分かれ、CONNECTでは証明書・DNS・サーバ停止などの可能性を確認します。
CLIはTLSエラーを`K4-ASSET-REMOTE-TLS-001`で報告します。TurboWarp-Plus-Editorの確認画面では、必要な実行モードを表示します。
旧Editorでサンドボックス内の実行を選び動かなかった場合は、パレットの案内に従い開き直し、信頼できる拡張の「サンドボックスなし」を選んで許可します。

## チュートリアルと本書の使い分け

入門チュートリアル「紙芝居を作る」は、配布されたひな形を一つ変更して、最初の作品を
完成させるための短い実習です。本書のすべての書き方や命令を順に読む前提ではありません。

| 資料                               | 対象読者                                       | 前提                                  | 完了するとできること                                                   | 次に使う資料                       |
| ---------------------------------- | ---------------------------------------------- | ------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------- |
| 入門チュートリアル「紙芝居を作る」 | 初めて4.0の台本を書く方                        | 大人向け概要、配布されたひな形        | セリフの変更、画面確認、エラー修正、完成したSB3の再生                  | 本書の必要な節、Schemaリファレンス |
| 本書「台本作成ガイド」             | 作品の機能を広げる作者、教材作成者、授業設計者 | 4.0の概要、またはチュートリアルの完了 | 作品の配置、台本の分割、命令、入力、エラーへの対処を必要な範囲で調べる | Schemaリファレンス、開発者向け文書 |
| Schemaリファレンス                 | 項目や命令の値・必須条件を検索する方           | 調べたい項目が分かっていること        | 台本に書ける正確な値と制約を確認する                                   | 入門手順は扱わない                 |

チュートリアルがまだ公開されていない間は、最短経路を「大人向け概要 → 本書の記法 → 最小台本 →
作品フォルダーへファイルを置く → ブラウザーで確認する → エラーを直す → 作成時のチェックリスト」とします。チュートリアル
公開後は、最初の作品を完成させる目的ならチュートリアルを先に使い、機能を追加するときだけ本書の該当節へ
移ります。どちらの場合も、本書を最初から最後まで通読する必要はありません。

## このガイドの読み進め方

初めて台本を書く場合は、次の順序で進めてください。Schemaリファレンスは最初から通読せず、手順の途中で
項目や命令の詳細が必要になったときに参照します。

| 段階 | 本書で読む範囲                                       | 到達点                   |
| ---- | ---------------------------------------------------- | ------------------------ |
| 1    | DSL 4.0の記法、最小台本                              | 一つの場面を読める       |
| 2    | 作品フォルダー、YAMLの規則、名前、素材、登場人物     | 台本と素材の対応を作れる |
| 3    | 表紙、入力、見た目、場面、命令                       | 短い作品を書ける         |
| 4    | 安定した識別名、ブラウザーでの確認、総合サンプル     | 変更を安全に確認できる   |
| 5    | エラー表示、チェックリスト                           | 配布前に台本を検査できる |
| 補足 | 必要なときだけ、台本の分割、すべての命令、詳細な制約 | 作品の機能を広げられる   |

<figure class="concept-flow"><figcaption>台本を段階的に完成させる順序</figcaption><div class="concept-flow__track"><span>最小台本</span><b aria-hidden="true">→</b><span>台本と素材を配置</span><b aria-hidden="true">→</b><span>場面と命令を追加</span><b aria-hidden="true">→</b><span>台本を検査</span><b aria-hidden="true">→</b><span>ブラウザーで確認</span><b aria-hidden="true">→</b><span>SB3を作成</span></div><p class="concept-flow__note"><strong>エラーが出た場合:</strong> 表示されたファイルと行を直してから、もう一度検査します。</p></figure>

すでに3系作品がある方は、先に
[3系作品の変換ガイド](dsl-3.2-to-4.0-conversion-guide.md)で別ファイルへ変換し、
生成されたYAMLを本書の「最小台本」「作品フォルダーへファイルを配置する」「診断と安全停止」と照合してください。
実装状況や公開状況を調べる必要がある場合は、巻末の「付録: 実装基準と実装根拠」を参照してください。台本を書くだけなら、そのまま「最小台本」へ進めます。

## DSL 4.0の記法

DSL 4.0は制限付きYAML 1.2で記述します。引数には名前が付き、背景、位置、時間などの意味を
台本から読み取れます。一つの項目には命令を一つだけ書きます。

```yaml
- Hero.show:
    skin: HeroHappy
    x: 0
    y: -60
    scale: 30
```

標準のファイル名の末尾は`.k4.yml`、版の宣言は`kamishibai: '4.0'`です。場面は`scenes`の下へ、
命令は一つのキーを持つ項目として書きます。複数の指定値は`x`、`y`、`seconds`のような名前で表します。

## 最小台本

ファイルをUTF-8で保存します。新規projectでは短い`.k4.yml`を推奨します。

```yaml
kamishibai: '4.0'

assets:
  Beach: backdrop
  HeroIdle: costume:Hero

actors:
  Hero: HeroIdle

scenes:
  opening:
    - stage: Beach
    - Hero.say:
        text: こんにちは！
        seconds: 2
    - wait: 1
```

この台本は、次の内容を表します。

1. `Beach`をプロジェクト内の背景として登録する
2. `HeroIdle`を`Hero`用のコスチュームとして登録する
3. `Hero`アクターの初期コスチュームを`HeroIdle`にする
4. 最初の`opening`シーンで背景を変更する
5. `Hero`が2秒間話し、1秒待つ

`kamishibai`と`scenes`だけがトップレベルの必須項目です。`scenes`には一つ以上のシーンが必要です。
通常実行は、`scenes`へ最初に書いたシーンから始まり、明示的な遷移がなければ記述順に次のシーンへ
進みます。これはYAMLのmapping一般の保証ではなくDSL 4.0固有の規則です。sceneの並べ替えに関する注意は
[「sceneの記述順を保つ」](#sceneの記述順を保つ)を参照してください。

## 作品フォルダーへファイルを配置する

一般作者向けの最小構成では、YAML、画像、音声をプロジェクトルート直下へ置けます。ポーズモデルだけは複数のファイルを
一つの束として扱うため、モデル単位のディレクトリにまとめます。

```text
tutorial-story/
├── project.source.json
├── story.k4.yml
├── ocean.svg
├── hero-happy.svg
├── opening.mp3
├── rescue-pose/
│   ├── model.json
│   ├── metadata.json
│   └── weights.bin
└── chapters/
    ├── rescue.k4.yml
    └── rescue-background.svg
```

`assets/`、`images/`、`sounds/`、`pose-models/`等の分類用ディレクトリは必須ではありません。作品が大きく
なった場合に任意で使用できます。単一ソースまたはプロジェクトルートの`story.k4.yml`で宣言した`file: ocean.svg`は
プロジェクトルートの`ocean.svg`を示します。読み込み先ソースで宣言したアセットは、そのソースのディレクトリを基準に
解決します。

Web Previewで選択するのはYAML fileではなく`tutorial-story/`に当たるプロジェクトルートのディレクトリです。
Web Previewはプロジェクトルート直下の`project.source.json`を読み、次の規則でYAMLを一つに決定します。

- 新規の作品フォルダーではプロジェクトルート直下の`story.k4.yml`を`path`へ明示する
- `path`省略時は後方互換の既定値`story.kamishibai.yaml`を使用する
- 別名を指定する場合も、プロジェクトルート直下にある、正式な拡張子を持つファイル名だけを使用する
- `stories/main.k4.yml`のようにディレクトリを含むエントリーパスは使用しない
- ディレクトリ内のDSLソースを走査して推測しない
- manifestが不正な場合は既定値へfallbackせず、診断を表示する

新規の作品フォルダーでは、`project.source.json`へ次のようにエントリーソースを明示します。

```json
{
  "formatVersion": 1,
  "mode": "external",
  "sourceId": "main",
  "path": "story.k4.yml"
}
```

正式に受理する拡張子は`.k4.yml`、`.k4.yaml`、`.kamishibai.yml`、`.kamishibai.yaml`です。短い
`.k4.yml`を新規ソースの推奨表記とし、長い表記は既存の作品フォルダーとの互換性のため維持します。
`build-dsl4`は`--source-manifest`でこのmanifestを指定し、`validate-dsl4 --input`は検証するYAMLを
直接指定します。

## 台本を複数ファイルへ分ける（`include`）

エントリーソースのtop-levelに`include`を書くと、指定したファイルを読み込み、一つの台本として合成します。
機能フラグやCLIの指定は要りません（4.0.24から。公開版では4.0.29以降）。`include`を書かない台本は、これまでどおり
一つのファイルとして読みます。`include`は一件の文字列またはlistで指定します。

長い物語を章ごとのファイルに分けるときもincludeを使います。合成後はすべてのsceneが一つの名前空間に入るため、
別のファイルで宣言したsceneへも`goto`で移れます。変数も物語全体で引き継がれます。以前の章（segment）、
`gotoSegment`ブロック、`publication.json`による複数章の作品は4.0.24で廃止しました。

```yaml
# story.k4.yml
include:
  - chapters/rescue.k4.yml

kamishibai: '4.0'
assets:
  Ocean:
    kind: backdrop
    file: ocean.svg
scenes:
  opening:
    - goto: rescue
```

```yaml
# chapters/rescue.k4.yml
assets:
  RescueBackground:
    kind: backdrop
    file: rescue-background.svg
scenes:
  rescue:
    - stage: RescueBackground
```

`chapters/rescue.k4.yml`の`file: rescue-background.svg`は、宣言元を基準に
`chapters/rescue-background.svg`へ解決されます。絶対パス、URL、backslash、プロジェクトルート外へのescapeと
プロジェクトルート外のsymlinkは、ソースまたはアセットのバイト列を読む前に拒否されます。

include文には次の規則があります。

- `kamishibai`はエントリーソースだけに書き、読み込み先ソースへ重ねて宣言しない
- 同じnamespaceの同じIDは、内容が同じでも複数ソースへ宣言しない
- `cover`、`loading`、`recognition`、`presentation`、`audio`、`controls`などの単一設定は読み込んだ全ファイルで一度だけ宣言する
- プロジェクトルート優先、include順による後勝ち、shadowingはなく、全宣言を確定してから参照を解決する
- include cycleは経路付き`K4-INCLUDE-CYCLE`で停止する
- 一つのソース、ソース件数、全ファイルの合計バイト数、合成後バイト数、include depthに有限上限を設ける

`include`はSchema検証の前に処理するinclude文で、合成後の台本から取り除かれます。
全ソースと参照するローカルアセットを二回安定取得し、同じ世代の同一性になった場合だけプレビューへ反映します。
途中保存、ソースだけ新しい状態、アセットだけ新しい状態は実行中の世代を置き換えません。
既定のビルドでは合成した台本、宣言元の論理ソースIDと範囲、ローカル素材、再生用ランタイムをSB3に保存します。
端末の絶対パスやブラウザーのファイルハンドルは保存しません。
対応する再生環境があれば、台本の書き方を変えずに[再生時にランタイムを選ぶ](dsl-4.0-build-guide.md#runtime-binding)こともできます。

CLIプレビューとビルドは、エントリーソースが`include`を宣言していれば追加の指定なしで合成します。
graph上限の`--max-source-files`、`--max-total-source-bytes`、`--max-include-depth`は任意で、省略時は
64ファイル、合計4 MiB、深さ32です。一つのソースの上限`--max-source-bytes`とasset上限は従来どおり指定します。

## ファイル全体の構造

合成後の台本で使用できるトップレベルキーは次のものだけです。表にないキーは警告ではなくエラーに
なります。`include`は前節のinclude文の前処理だけが受理し、JSON Schemaのトップレベルfieldではありません。

| キー                  | 必須 | 役割                                                     |
| --------------------- | ---- | -------------------------------------------------------- |
| `kamishibai`          | 必須 | 文字列`'4.0'`を指定する                                  |
| `assets`              | 任意 | 背景、音、costume、認識モデル、UI画像を登録する          |
| `actors`              | 任意 | アクターと初期コスチュームを対応付ける                   |
| `titleScreen`         | 任意 | タイトルに出す題名、作者名、素材クレジットを指定する     |
| `ending`              | 任意 | 最後のシーンが終わったときのカードを指定する             |
| `cover`               | 任意 | 表紙の背景とBGMを指定する                                |
| `textStyles`          | 任意 | SVG Textの名前付きスタイルを定義する                     |
| `bubbleStyles`        | 任意 | say／thinkの名前付き吹き出しstyleを定義する              |
| `bubbleClosePolicies` | 任意 | say／thinkの名前付き終了条件を定義する                   |
| `variables`           | 任意 | 物語で使う変数の初期値を定義する                         |
| `loading`             | 任意 | 読み込み中の背景とコスチューム列を指定する               |
| `recognition`         | 任意 | ポーズ・画像認識、プレビュー表示、任意の操作UIを設定する |
| `controls`            | 任意 | 実行環境ごとの操作キーを定義する                         |
| `branches`            | 任意 | 順序付きの条件分岐を登録する                             |
| `presentation`        | 任意 | 切り替え方の既定値と、字幕の表示形式を指定する           |
| `audio`               | 任意 | BGMの切り替え方の既定値を指定する                        |
| `scenes`              | 必須 | 一つ以上のシーンとアクションを記述する                   |

推奨する並び順は表の順番です。YAMLのmappingの字下げには空白を使用し、タブは使いません。

## YAMLを書くときの規則

DSL 4.0はYAMLをそのまま受け入れるのではなく、安全に、そして常に同じ結果へ解析できる範囲へ絞って使います。ここでは、その制限のうち台本を書くときに必ず出会うものをまとめます。

### バージョンは文字列で書く

```yaml
kamishibai: '4.0'
```

引用符のない`4.0`はYAMLの数値として解釈されるため、DSL 4.0として受理されません。

### アクションはlistとして並べる

各アクションは`-`で始め、一つのアクションmappingにはキーを一つだけ書きます。

```yaml
scenes:
  opening:
    - stage: Beach
    - wait: 1
```

次のように二つの命令を一つの項目へまとめることはできません。

```yaml
# エラー
- stage: Beach
  wait: 1
```

### 単一引数だけ短く書ける

意味が一つに決まるアクションにはscalarの短形式があります。

```yaml
- stage: Beach
- bgm: OpeningSound
- wait: 1
- goto: ending
- Hero.setSkin: HeroHappy
```

位置と時間のように意味の異なる値が複数ある場合は、名前付きmappingを使用します。

```yaml
- Hero.moveTo:
    x: 40
    y: -57
    seconds: 1.5
```

`[40, -57, 1.5]`のような位置引数listは受理されません。

### 長い文字列はblock scalarで書ける

```yaml
- narration:
    text: |-
      朝日が昇りました。
      港には、出発を待つ船が並んでいます。
    waitFor: advance
```

`|-`の次の行から字下げした範囲が文字列になります。

### YAMLの一部機能は使用できない

DSL 4.0では、安全で決定的に解析するため、次の機能を禁止します。

- duplicate key
- YAMLのanchor（`&name`）とalias（`*name`）。アクションの`anchor` fieldとは別のものです
- merge key
- custom tag
- 一つのファイル内の複数YAML文書

コメントには`#`を使用できます。色の`#112233`、条件式、記号を含む文字列など、YAMLの解釈が
紛らわしい値は引用符で囲んでください。

## 名前の規則

アクター、テキストスタイル、変数、分岐、`anchor`などの構文識別子には、Unicodeの文字、数字、
`_`、`-`を使用できます。先頭は文字または`_`にします。

```yaml
assets:
  Beach_1: backdrop
  主人公-通常: costume:主人公
```

次の名前は使用できません。

```yaml
# 先頭が数字
actors:
  1stActor: HeroIdle

# 空白を含む
variables:
  player score: 0

# actor actionの区切りとして予約された`.`を含む
actors:
  main.hero: HeroIdle
```

日本語名はUnicode NFCで保存します。大文字と小文字は別の識別子として扱われます。

アセットIDとシーンIDはScratch上の名前をそのまま保持する空でない文字列で、空白や記号も使用できます。
値をtrim、alias化、Unicode正規化しません。YAMLとして解釈が曖昧になる名前は引用符で囲みます。

```yaml
assets:
  'Beach / evening': backdrop
scenes:
  'Scene 1: opening': []
```

`bubbleStyles`と`bubbleClosePolicies`の名前も内部の空白や日本語を使用できます。ただし、先頭・末尾の
空白、改行、tab、制御文字は使用できません。

## 素材（asset）を登録する

`assets`には、台本で使う背景、コスチューム、音、ポーズモデル、UI画像を、アセットIDという名前で登録します。
一つの素材について決めることは、次の二つです。二つは独立しており、組み合わせて使います。

| 決めること                   | 選択肢                                                    | 書き方                                               |
| ---------------------------- | --------------------------------------------------------- | ---------------------------------------------------- |
| どこからデータを持ってくるか | ①SB3内の素材、②作品フォルダーのファイル、③Web上のファイル | 短形式／`name`、`file`、`delivery: remote`＋`source` |
| いつ使える状態にするか       | 開始前（eager）、使うシーンの直前（lazy）                 | `loading: eager`／`loading: lazy`                    |

素材の置き方を変更する場合は、[アセット変換ガイド](dsl-4.0-asset-conversion-guide.md)を参照してください。
`convert-dsl4-assets`で、SB3内とローカルファイルの相互変換、リモート素材の取り込みができます。

### 入手元を選ぶ

![SB3内の素材、作品フォルダーのファイル、Web上のファイルの三つの入手元と、SB3作成時・実行時の扱い](../images/dsl4-asset-sources.svg)

_図: 書き方によって、データの入手元と、配布するSB3へ中身が入るかが決まります。①と②はSB3だけで動き、③は実行時にネットワークから取得します。_

| 入手元                    | 書き方                                 | 配布するSB3            | 実行時のネットワーク | 向いている場面                                       |
| ------------------------- | -------------------------------------- | ---------------------- | -------------------- | ---------------------------------------------------- |
| ①SB3内の素材              | 短形式（`costume:Hero`等）または`name` | 中身が入っている       | 不要                 | TurboWarp Editorで描いた・取り込んだ素材を使う       |
| ②作品フォルダーのファイル | `file`                                 | 作成時に中身を埋め込む | 不要                 | 外部の画像・音声editorで作った素材を管理する（推奨） |
| ③Web上のファイル          | `delivery: remote`と`source.url`       | URLだけが入る          | 必要                 | 大きな素材でSB3を小さくしたい、公開済みモデルを使う  |

①は、TurboWarp Editorで作品へ登録済みの素材（base SB3内の素材）を名前で参照します。②は、
台本と同じ作品フォルダーにあるファイルを、`build-dsl4`がSB3へ埋め込みます。①と②は`delivery: embedded`
（既定値）であり、書く必要はありません。③だけは`delivery: remote`を明示します。

素材の種類（`kind`）によって、使用できる入手元が異なります。

| `kind`             | 用途                           | ①短形式 | ①`name` | ②`file`                   | ③remote                                 |
| ------------------ | ------------------------------ | ------- | ------- | ------------------------- | --------------------------------------- |
| `backdrop`         | ステージの背景                 | ○       | ○       | ○                         | ○                                       |
| `costume`          | アクターのコスチューム         | ○       | ○       | ○                         | ○                                       |
| `sound`            | 音                             | ○       | ○       | ○                         | ○                                       |
| `recognitionModel` | ポーズ認識・画像認識のモデル   | ×       | ×       | ○（モデルのディレクトリ） | ○（TurboWarp Teachable MachineのURL等） |
| `image`            | カメラプレビューの操作アイコン | ×       | ×       | ○                         | ○                                       |

一つのアセットでは、`name`、`file`、`source`のうち一つだけを指定します。`costume`では、どの入手元でも
`target`（アクターID）が必須です。

### 短形式

①SB3内の素材を、アセットIDと同じ名前で参照する場合に使用します。短形式は常に`eager`です。

```yaml
assets:
  Beach: backdrop
  HeroIdle: costume:Hero
  OpeningSound: sound
```

| 書式              | 意味                           |
| ----------------- | ------------------------------ |
| `backdrop`        | ステージの同名背景             |
| `costume:ActorID` | 指定アクターの同名コスチューム |
| `sound`           | ステージの同名音               |

### 名前付き形式

入手元を明示する場合や、`loading`等を指定する場合は名前付き形式を使います。次の例は、三つの入手元と
二つの準備時期を組み合わせています。

```yaml
assets:
  # ① SB3内の素材。実名がアセットIDと異なるため name で指定する
  HeroHappy:
    kind: costume
    target: Hero
    name: happy

  # ① SB3内の素材を、開始前に準備する
  OpeningSound:
    kind: sound
    name: Opening Theme
    loading: eager

  # ② 作品フォルダーのファイルを埋め込み、使うシーンの直前に準備する
  Ocean:
    kind: backdrop
    file: ocean.svg
    loading: lazy

  # ② ポーズ認識モデルのディレクトリを埋め込む
  救助Pose:
    kind: recognitionModel
    file: rescue-pose
    loading: lazy

  # ② カメラプレビューの操作アイコン。eagerだけを使用できる
  CameraMenuButton:
    kind: image
    file: select-camera.svg
    loading: eager

  # ③ Web上の大きな音声を、使うシーンの直前に取得する
  EndingTheme:
    kind: sound
    delivery: remote
    source:
      url: https://example.com/kamishibai/ending.ogg
    loading: lazy
```

`image`はapp shellが表示するカメラプレビューの操作アイコン用であり、Scratch spriteやcostumeを追加する
機能ではありません。

bitmapのbackdropとcostumeは`bitmapResolution: 1`または`2`で論理解像度を指定できます。省略時は`1`です。
SVGなどのベクター素材には表示上の効果がないため、元素材の種類に合わせて使用してください。

#### `file`に書けるパス

`file`は宣言を書いたソースのディレクトリを基準に解決する、安全なPOSIX相対パスです。プロジェクトルート直下のentry
ソースではプロジェクトルート基準になります。

| 書き方                             | 可否 | 理由                                  |
| ---------------------------------- | ---- | ------------------------------------- |
| `ocean.svg`、`images/ocean.svg`    | ○    | 宣言したソースからの相対パス          |
| `/ocean.svg`                       | ×    | 絶対パス                              |
| `C:\ocean.svg`、`images\ocean.svg` | ×    | Windows絶対パスやバックスラッシュ     |
| `./ocean.svg`、`../ocean.svg`      | ×    | `.`または`..` segment                 |
| `https://example.com/ocean.svg`    | ×    | URI。Web上のファイルは③の書き方を使う |

ビルダーはfileのバイト列を成果物へ埋め込み、実行環境からのネットワーク取得を不要にします。
include文を使う場合は、正規化後のパスとsymlink実体の両方がプロジェクトルート内であることをバイト列の読込前に確認します。

#### Web上のファイル（remote）の内容を固定する

`source.url`にはHTTPS URLを指定します。検証情報を省略した場合は、取得した時点の内容を使います。公開先の
ファイルが差し替えられても同じ内容だけを使う場合は、`integrity`、`contentType`、`size`を三つとも指定します。
一部だけの指定はSchema errorです。

```yaml
assets:
  EndingTheme:
    kind: sound
    delivery: remote
    loading: lazy
    source:
      url: https://example.com/kamishibai/ending.ogg
      integrity: sha256-0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef
      contentType: audio/ogg
      size: 1024
```

recognitionModelのURLは、検証情報を省略した場合は通常のTurboWarp Teachable Machineのディレクトリ、検証情報を指定した場合は
model archiveを指します。ネットワークなしで動かす必要がある作品では、remoteではなく②の`file`を指定し、
ビルダーでSB3へ埋め込みます。

### eagerとlazy

名前付きアセットには`loading: eager`または`loading: lazy`を指定できます。省略時と短形式は`eager`です。

![eagerの素材は開始前のLoading表示中に、lazyの素材はそのシーンへの移動が決まった後に準備する時間の流れ](../images/dsl4-asset-loading-timeline.svg)

_図: eagerの素材は物語の開始前にまとめて準備します。lazyの素材は、そのシーンへ移動することが決まってから、
そのシーンが参照する分だけを準備します。_

|                    | `eager`（既定値）                        | `lazy`                                         |
| ------------------ | ---------------------------------------- | ---------------------------------------------- |
| 準備する時期       | 作品を開いた後、最初のシーンの前         | そのシーンへの移動が決まった後、シーン開始の前 |
| 開始までの待ち時間 | 長くなる                                 | 短くなる                                       |
| シーンの切り替え   | 待たない                                 | 準備が終わるまでLoading表示で待つことがある    |
| 準備に失敗した場合 | 物語を開始せず診断を表示                 | そのシーンのアクションを開始せず診断を表示     |
| 向いている素材     | 最初から使う素材、多くのシーンで使う素材 | 後半や一部の分岐だけで使う大きな素材           |

入手元と準備時期を組み合わせると、次のように動きます。

| 入手元                    | `eager`                                             | `lazy`                                                        |
| ------------------------- | --------------------------------------------------- | ------------------------------------------------------------- |
| ①SB3内の素材              | SB3内のデータを開始前に使える状態にする             | SB3内のデータを、使うシーンの直前に使える状態にする           |
| ②作品フォルダーのファイル | 埋め込んだデータを開始前に使える状態にする          | 埋め込んだデータを、使うシーンの直前に使える状態にする        |
| ③Web上のファイル          | 開始前にURLから取得する。オフラインでは開始できない | 使うシーンの直前にURLから取得する。取得するまで待つことがある |

①と②では、`lazy`でもデータ自体は配布するSB3に入っています。`lazy`で変わるのは、使える状態にする処理
（展開や登録）の時期だけで、SB3の大きさは変わりません。SB3を小さくしたい場合は③を使います。

カメラプレビューの操作から参照する`image`はプレビュー開始時に必要なため、`loading: eager`だけを使用します。
`lazy`のcontrol画像参照は意味検証でエラーになります。

### 選び方の目安

| したいこと                                          | 書き方                                                     |
| --------------------------------------------------- | ---------------------------------------------------------- |
| TurboWarp Editorで描いたコスチュームをそのまま使う  | 短形式`costume:Hero`、実名が違えば`name`                   |
| 外部editorで作った画像・音声をフォルダーで管理する  | `file`（必要に応じて`loading: lazy`）                      |
| ネットワークのない教室でも確実に動かす              | ①または②。③のremoteは使わない                              |
| 物語の開始を早くしたい                              | 後半だけで使う素材を`loading: lazy`にする                  |
| SB3のファイルサイズを小さくしたい                   | 大きな素材を③`delivery: remote`にする                      |
| 公開済みのTurboWarp Teachable Machineのモデルを使う | `kind: recognitionModel`、`delivery: remote`、`source.url` |

## 登場人物（Actor）を登録する

`actors`では、アクターIDと初期コスチュームを対応付けます。

```yaml
assets:
  HeroIdle: costume:Hero
  HeroHappy: costume:Hero
  TurtleIdle: costume:Turtle

actors:
  Hero: HeroIdle
  Turtle: TurtleIdle
```

初期コスチュームは`costume`アセットであり、その`target`がアクターIDと一致している必要があります。
アクションでは`Hero.show`、`Turtle.say`のように、アクターIDと命令を`.`でつなぎます。

## 表紙、読み込み表示、ポーズ認識、カメラ映像を設定する

ここまでで素材と登場人物がそろいました。次は、物語が始まる前と、物語の外側に出る画面の設定です。いずれもトップレベルのキーとして一度だけ書き、シーンごとに書き分けるものではありません。

### 表紙

```yaml
cover:
  backdrop: Beach
  bgm: OpeningSound
```

`backdrop`は必須で、背景アセットを指定します。`bgm`は任意で、音アセットを指定します。

### 終演カードと素材クレジット（4.0.85以降） {#ending-card}

最後のシーンが終わったときに、締めの言葉と素材クレジットを載せたカードを表示できます。

```yaml
titleScreen:
  title: ある夜の物語
  credits:
    - title: 夜の曲
      author: 作曲者の名前
      source: https://example.com/night-song
      license: CC BY 4.0
      licenseUrl: https://creativecommons.org/licenses/by/4.0/
ending:
  card:
    title: おしまい
    message: ご覧いただきありがとうございました。
    seconds: 5
    backgroundColor: '#172323'
    textColor: '#ffffff'
```

- `card: {}`とだけ書くと、「おしまい」（英語の表示では「The End」）を5秒間表示します。`seconds`は0より大きく120以下です。
- `titleScreen.credits`に書いた素材クレジットは、タイトルの「クレジットを表示」とカードの両方に出ます。カードに出さないときは`showCredits: false`を指定します。
- 指定した秒数が過ぎるか「次へ」を押すとカードが閉じ、タイトルに戻ります。タイトルを出さずに始めた作品は、タイトルへ戻りません（4.0.126以降）。
- 途中で停止したとき、場面のスキップで終えたとき、エラーのときは、カードを表示しません。
- 古い台本の`returnToTitle`は読み込めますが、非推奨です。新しい台本には書きません。

### 読み込み中の表示

```yaml
assets:
  LoadingBackground: backdrop
  Loading1: costume:Loading
  Loading2: costume:Loading

loading:
  backdrop: LoadingBackground
  costumes: [Loading1, Loading2]
```

`loading`を記述する場合は、背景と一つ以上のコスチュームが必要です。`costumes`は同じ意味の値の集合なので
YAML listで指定します。

### 認識音

ポーズ認識と画像認識の設定は、トップレベルの`recognition`へまとめて書きます。

```yaml
recognition:
  idleSound: ClockTicking
  chargeSound: Success
```

`idleSound`と`chargeSound`はそれぞれ任意です。両方を省略した無音、片方だけ、両方を指定した設定を
受理します。指定する場合、参照先は音アセットでなければなりません。音を省略してもsequence、selection、
feedback、navigation、プレビューは独立して設定できます。

### Poseモデルの初期化方法

sceneをskipしたり遷移先を変更したりする作品では、不要になったモデル初期化をcancelして、直近で必要な
モデルだけを準備できます。

```yaml
recognition:
  modelInitialization:
    policy: latest-needed
    parallel: true
```

`policy: latest-needed`は重い初期化を実行中1件、最新待機1件までに制限します。Aの初期化中にB、Cの順で
要求が変わった場合、Bを開始せず、Aを安全境界でcancelしてCだけを開始します。poseを使わないsceneへ
skipした場合は待機要求を破棄し、新しいモデル初期化を開始しません。

![モデルAの初期化中にB、Cの順で必要なモデルが変わり、Bは待機中にCへ置き換えられ、Aをcancelした後にCだけを初期化する時間の流れ](../images/dsl4-pose-model-initialization.svg)

_図: `latest-needed`では、途中で不要になったモデルの初期化を続けず、最後に必要になったモデルだけを準備します。_

`parallel: true`では、cameraの起動とモデル準備、モデル記述子の復号・SHA検証とclassifier loadなど、
依存関係のない処理を重ねます。最初の認識だけがcameraと登録済みモデルの両方を待ちます。モデル初期化の
cancelだけでcameraは停止しません。

省略時は`policy: legacy`、`parallel: false`です。これは従来動作へ設定だけで戻せる安全な既定値です。

| 設定                        | 動作                                                             | 向いている作品                                   |
| --------------------------- | ---------------------------------------------------------------- | ------------------------------------------------ |
| `policy: legacy`（既定値）  | 従来どおりの初期化                                               | sceneを順番どおりに進める作品                    |
| `policy: latest-needed`     | 実行中1件、最新待機1件まで。不要になった初期化をcancelする       | sceneのskipや分岐で遷移先が変わる作品            |
| `parallel: false`（既定値） | 依存関係のない処理を重ねない                                     | 動作を従来と揃えたい作品                         |
| `parallel: true`            | cameraの起動とモデル準備などを重ねる。最初の認識だけが両方を待つ | ポーズ認識が始まるまでの待ち時間を短くしたい作品 |

`latest-needed`の実行にはTurboWarp Teachable Machine 1.10.0以降が必要です。公開プレリリース4.0.0-rc.25はTurboWarp Teachable Machine 3.5.1をexact pinします。

### カメラ映像の表示と操作

story全体の左右反転既定と、必要な操作UIを`recognition.preview`へ記述します。

```yaml
assets:
  ShowMirroredButton:
    kind: image
    file: ui/show-mirrored.svg
    loading: eager
  ShowUnmirroredButton:
    kind: image
    file: ui/show-unmirrored.svg
    loading: eager
  CameraMenuButton:
    kind: image
    file: ui/select-camera.svg
    loading: eager

recognition:
  idleSound: ClockTicking
  chargeSound: Success
  preview:
    mirroring: mirrored
    controls:
      mirroring:
        position: top-center
        opacity: 0.8
        assets:
          showMirrored: ShowMirroredButton
          showUnmirrored: ShowUnmirroredButton
      cameraMenu:
        position: bottom-center
        opacity: 0.8
        buttonAsset: CameraMenuButton
```

`mirroring`は`mirrored`または`unmirrored`で、省略時は従来表示と同じ`mirrored`です。これはpreview
canvasの見た目だけを変更し、認識へ渡すframe、pose confidence、sequence／selection判定を変更しません。

カメラ映像まわりの設定が何に影響するかは、次のとおりです。

| 設定                                    | カメラプレビューの表示               | 認識へ渡す映像                 | confidence・ポーズ判定 |
| --------------------------------------- | ------------------------------------ | ------------------------------ | ---------------------- |
| `preview.mirroring`                     | story全体の左右反転を変える          | 変えない                       | 変えない               |
| sceneの`posePreview.mirroring`          | そのsceneだけ左右反転を変える        | 変えない                       | 変えない               |
| `preview.controls.mirroring`            | 左右反転を切り替えるbuttonを表示する | 変えない                       | 変えない               |
| `preview.controls.cameraMenu`           | camera選択menuを表示する             | 選んだcameraの映像に切り替わる | 変えない               |
| `preview.overlay`（関節・ボーンの表示） | 関節とボーンを重ねて描く             | 変えない                       | 変えない               |

`controls`には左右反転buttonとcamera選択menuの一方または両方を記述します。配置は
`top-center`、`bottom-center`、`left-center`、`right-center`と四隅の8 anchor、`opacity`は0〜1です。
同じanchorでは左右反転button、camera menuの順に並びます。controlを省略した場合はUIを生成せず、
暗黙の標準iconも補いません。buttonには台本画像とは別にlocale対応の名前、focus表示、keyboard操作を
app shellが提供します。

camera menuは開くたびに利用可能な入力を列挙します。`default`、`front`、`back`と検出済みcameraを
選べますが、端末固有の物理device IDは台本、StoryDocument、`variables`へ保存しません。opaqueなIDと
UIの選択状態はapp shellがsession内だけで保持し、camera切替失敗時は以前のcameraと表示へ戻します。
起動時固定・既定OFFの`dsl4CameraPreviewControls`がOFFならcontrol画像、DOM、listener、上流camera APIへ
接続しません。

#### rc.41の共通カメラ入口とDock

Standard SB3では、Camera Sourceがカメラの共通入口を管理します。Editorでは停止ボタンの後ろの「カメラ」、Packager HTMLでは共通Dockの「カメラ」を使います。未起動時は許可・開始、起動中は使用するカメラとミラーリングの設定を開きます。カメラを許可する入口と設定用の入口を別々に探す必要はありません。

上記の`controls`に残る画像・8方向anchorは、従来の描画API向けの互換設定です。rc.41のStandard SB3で共通入口を左右の隅へ配置する指定ではありません。Editorの入口は停止ボタン後ろに固定し、HTMLではDockの「設定」から上下左右の配置と自動非表示を選びます。`recognition.preview.mirroring`やsceneの`posePreview.mirroring`は引き続きプレビューの左右反転を指定します。

YAML台本を外部ファイルから開いて制作している間は、同じ操作領域に「更新検知」が表示されます。台本ファイルや関連素材の更新を検知してプレビューへ反映する機能です。人やカメラ映像を対象にするものではありません。タイトル画面やメニュー、自己完結の完成作品を再生するだけの場面では、このボタンを操作する必要はありません。

#### ポーズの関節とボーンを重ねる

認識中の17関節と12本の標準ボーンをカメラプレビューへ重ねる場合は、
`recognition.preview.overlay`を記述します。

```yaml
recognition:
  preview:
    mirroring: mirrored
    overlay:
      visible: true
      jointStyles:
        leftWrist:
          color: '#ff00aa'
          opacity: 0.8
          radius: 6
        rightWrist:
          color: '#ff00aa'
          radius: 6
      boneStyle:
        color: '#00e5ff'
        opacity: 0.9
        width: 3
      minimumConfidence: 0.5
      confidenceScaling:
        jointOpacity: true
        jointRadius: false
        boneOpacity: true
        boneWidth: false
```

`jointStyles`では次の17個のPoseNet関節名をkeyにし、円の`color`、`opacity`、`radius`から必要な値だけを
上書きします。

`nose`、`leftEye`、`rightEye`、`leftEar`、`rightEar`、`leftShoulder`、`rightShoulder`、
`leftElbow`、`rightElbow`、`leftWrist`、`rightWrist`、`leftHip`、`rightHip`、`leftKnee`、
`rightKnee`、`leftAnkle`、`rightAnkle`

関節の既定値は`color: '#00e5ff'`、`opacity: 1`、`radius: 4`です。`boneStyle`は12本で共通し、
既定値は`color: '#00e5ff'`、`opacity: 0.9`、`width: 3`です。opacityは0〜1、radiusとwidthは
0以上の有限値にします。空白だけのcolorは使用できません。

`minimumConfidence`は0〜1で、省略時は`0.5`です。関節は自身のconfidenceがこの値未満なら隠れ、
ボーンは両端のどちらか一方でも未満なら隠れます。`confidenceScaling`の四項目は省略時にすべて`false`です。
`true`にした関節のopacity／radiusはその関節のconfidenceを、ボーンのopacity／widthは両端のうち低い
confidenceを倍率として、0から設定値まで変化します。この表示設定は認識入力や判定値を変更しません。

`overlay`を書いた場合の`visible`は省略時に`true`です。一方、`overlay`自体を省略した既存のDSL 4.0台本は
従来互換で非表示になります。overlayだけを隠しても認識は継続します。カメラプレビューを隠すとoverlayも隠れ、
認識停止では描画が消え、camera停止ではSVG要素も破棄されます。表示はpreviewの配置と左右反転に追従します。

| 状態・操作                          | overlayの表示                                |
| ----------------------------------- | -------------------------------------------- |
| `overlay`を省略                     | 表示しない（従来互換）                       |
| `overlay`を書き、`visible`を省略    | 表示する                                     |
| `visible: false`                    | 隠す。認識は続く                             |
| カメラプレビューを隠す              | プレビューと一緒に隠れる                     |
| 認識を停止する                      | 描画が消える                                 |
| cameraを停止する                    | 描画用のSVG要素も破棄する                    |
| confidenceが`minimumConfidence`未満 | その関節、または片端がその関節のボーンを隠す |

実行にはTurboWarp Teachable Machine 1.12.0以降が必要です。DSL runtimeは同版のcomposition APIだけを呼び、独自の描画実装を
持ちません。専用機能フラグはなく、すべてのruntime profileで同じように利用できます。問題時は
`overlay`設定を台本から削除すると、既存台本と同じ非表示へ戻せます。

## SVG Textを設定する

DSL 4.0の標準テキスト表現はSVG Textです。最初に`textStyles`で名前付きスタイルを定義します。

```yaml
textStyles:
  title:
    background: '#112233'
    color: '#ffffff'
    font: Noto Sans JP
    size: 150
    align: center
```

| 項目         | 値                        |
| ------------ | ------------------------- |
| `background` | 背景色を表す文字列        |
| `color`      | 文字色を表す文字列        |
| `font`       | 空でないフォント名        |
| `size`       | 0より大きい数値           |
| `align`      | `left`、`center`、`right` |

`textStyles` は Bubble の本文、選択肢ラベル、SVG Text のアクターで共有できます。舞台上の看板など、
アクター自身の文字を書き換える場合は `Actor.setText` を使います。

```yaml
- Sign.setText:
    text: 港の案内所
    style: title
```

地の文やト書きは [`narration`](#ナレーションを表示する)、選択肢の文言は
[`choice` の `label`](#選択肢の文言を表示する) に書きます。

## ナレーションを表示する

App 4.0.76 以降では、地の文やト書きに `narration` を使います。台本の冒頭は
`kamishibai: '4.0'` のままです。話者を指定するときはセリフのアクションを使い、話者のいない本文は
`narration` に書きます。本文は既定でステージ下部の Bubble に表示されます。

```yaml
kamishibai: '4.0'
bubbleStyles:
  StoryOpening:
    placement: CENTER
    characterIntervalSeconds: 0.06
scenes:
  opening:
    - narration:
        text: 夜が更け、森の奥から物音がしました。
        styles: [StoryOpening]
        waitFor: advance
```

`styles` を省略するとステージ下部に表示します。名前付きの Bubble スタイルを使えば、配置をステージ上部
（`HEADER_LIKE`）、中央（`CENTER`）、下部（`FOOTER_LIKE`）から選び、文字送りや見た目も調整できます。
`waitFor: advance` はクリック・タップやキー入力、`seconds` は指定秒数で本文を閉じます。両方を
書くと先に成立した条件で閉じます。名前付きの `closePolicy` も使えます。

### 字幕の表示形式を選べるようにする（4.0.85以降） {#caption-modes}

`presentation.captions`を書くと、同じ`say`と`narration`の本文を、吹き出し以外の形でも表示できます。
表示形式ごとにセリフを書き分ける必要はありません。

```yaml
textStyles:
  CaptionText: {size: 24, color: '#ffffff'}
presentation:
  captions:
    modes: [bubble, bottom, left, intertitle, hidden]
    default: bottom
    textStyles: {bottom: CaptionText}
```

| 値           | 表示                                                   |
| ------------ | ------------------------------------------------------ |
| `bubble`     | 台本で指定した通常の吹き出し                           |
| `bottom`     | ステージ下部の字幕                                     |
| `left`       | ステージ左端の縦書き                                   |
| `intertitle` | ステージ全体を覆う幕間カード                           |
| `hidden`     | 文字を表示しない。文字送り、音声、待ち時間は台本に従う |

- `modes`には、作品で選べるようにする表示を1つ以上並べます。2つ以上あると、再生する人が再生設定画面の「字幕の表示形式」で選べます。
- `default`は最初の表示です。省略すると`modes`の先頭を使います。
- `textStyles`には、`bottom`、`left`、`intertitle`に使う文字の見た目を、登録済みの`textStyles`の名前で指定します。省略できます。
- 切り替えは次のセリフから反映します。字幕の言語とは別に選べます。`think`の考えごとは吹き出しのまま表示します。
- `captions`を書かない作品は、これまでどおりに表示します。

## セリフの見た目（bubble style）を設定する

`Actor.say`と`Actor.think`で同じ吹き出し表現を再利用するときは、トップレベルの`bubbleStyles`へ
名前付きの部分styleを定義します。style名には内部の空白や日本語も使用できます。

```yaml
bubbleStyles:
  Typing:
    characterIntervalSeconds: 0.05
    characterSound: Typewriter
    noSoundCharacters: '「」'
    restCharacters: '、。…'
    restCharacterIntervalSeconds: 0.5
  Hero style:
    styles:
      - Typing
    textStyle: title
    placement: FOOTER_LIKE
    visualStyle: NARRATION
```

style定義の`styles`配列で既存styleを記載順に合成し、その定義自身の値で上書きできます。循環参照、
未定義style、同じstyleの重複指定はエラーです。各styleは部分設定にでき、文字送りの相互依存は合成後の
effective styleに対して検査します。

`characterIntervalSeconds`はUnicode grapheme cluster一つを表示してから次を表示するまでの秒数です。
`characterSound`は各文字のsound、`noSoundCharacters`は文字音を鳴らさない文字、`restCharacters`は
表示後の間隔を`restCharacterIntervalSeconds`へ置き換える文字です。

`textStyle`、`placement`、`visualStyle`、`portrait`、`continueIndicator`で吹き出しを構成できます。
さらに`reveal`、`audio`、`showAnimation`、`hideAnimation`、`visibleAnimations`で段階表示、音、animationを
指定できます。各fieldの列挙値と必須条件はSchemaリファレンスの「吹き出しstyle」を参照してください。

### 吹き出しの形と配置の見本

次の図は、吹き出しを描画するTurboWarp Bubbleの説明書から引用したものです。`bubbleStyles`に書く値と、
実際の見た目の対応を確認できます。

`visualStyle`には次の10種類を指定できます。

![10種類のBubble visual styleを同じSVG rendererで比較する図](../images/turbowarp-bubble-bubble-style-gallery.svg)

_図: `NORMAL`、`THINKING`、`DREAMING`、`YELLING`、`OFF_PANEL`、`WAVY`、`WHISPERING`、`ANNOUNCEMENT`、
`NARRATION`、`NO_BUBBLE`の形。`NO_BUBBLE`は本体を描かず、文字や表情だけを表示します。_

`placement`には、アクターを基準にした16方向（`up-right`等）または0〜360度と、背景を基準にした
`HEADER_LIKE`、`CENTER`、`FOOTER_LIKE`を指定できます。

![Actor相対の16方向・角度指定と、背景相対の3配置を比較する図](../images/turbowarp-bubble-placement-guide.svg)

_図: アクター相対の配置ではしっぽがアクターを向き、背景相対の配置ではしっぽを付けず、アクターの位置に
関係なく画面の上部、中央、下部へ置きます。_

アクター相対の配置では、`distance`、`tailLength`、`offset`で吹き出しとアクターの距離を調整できます。
背景相対の配置では、これらの値を使いません。

![Actor相対のdistance、tail length、offset、scaleを比較する図](../images/turbowarp-bubble-actor-transform-guide.svg)

_図: `distance`はアクターの外枠からしっぽの先まで、`tailLength`は吹き出し本体からしっぽの先までの長さです。
`offset`は`[x, y]`または`[x, y, 倍率]`で位置と大きさをずらします。_

`portrait`の`blink`（目パチ）と`lipSync`（口パク）、`continueIndicator`（次へ進む合図）は、セリフの状態に
応じて動きが変わります。

![portrait base、blink、lip-sync、continue indicatorを別レイヤーとして重ねる概念図](../images/turbowarp-bubble-animation-mode-guide.svg)

_図: セリフの表示中（talking）は目パチと口パク、読み手の入力待ち（awaiting-continue）は目パチと次へ進む合図、
表示したままの停止中（idle）は目パチだけが動きます。_

実装基準`a68f8dc`では、`portrait`へTurboWarp Bubbleと同じ`placement`、`offset`、`cornerRadius`を指定できます。
この3項目はrc.25の公開Schemaに含まれ、以下の配置例を公開rc.25で利用できます。

```yaml
bubbleStyles:
  Hero portrait:
    portrait:
      base: HeroFace
      placement: top-left
      offset: [-4, 6, 120]
      cornerRadius: 12
```

| field          | 指定できる値                                                                      | 省略時        |
| -------------- | --------------------------------------------------------------------------------- | ------------- |
| `placement`    | `left`、`right`、`top-left`、`top-right`、`bottom-left`、`bottom-right`           | `left`        |
| `offset`       | 吹き出し本体の`offset`と同じ`[x, y]`または`[x, y, 倍率]`。倍率は0より大きい百分率 | `[0, 0, 100]` |
| `cornerRadius` | 0以上の角丸半径                                                                   | `0`           |

これらの値は変換せずにTurboWarp Bubbleへ渡されます。

出典: [TurboWarp Bubble README](https://github.com/kubohiroya/turbowarp-bubble/blob/ad5b008e89f95c0182977f3e2e77d58fc2041b16/README.ja.md)
（固定commit `ad5b008`）。これら4図には[MPL-2.0](https://www.mozilla.org/MPL/2.0/)が適用されます。

styleには本文、終了条件、吹き出し開始時の音声を含めません。`text`、`closePolicy`、`seconds`、
`waitFor`、`startSound`はセリフ側の設定です。見た目の`bubbleStyles`と終了条件の
`bubbleClosePolicies`は別のregistryとして扱います。

吹き出しの設定は、次の三か所へ分けて書きます。

| 設定                                                                                                                        | `bubbleStyles` | `bubbleClosePolicies` | `Actor.say`／`Actor.think`       |
| --------------------------------------------------------------------------------------------------------------------------- | -------------- | --------------------- | -------------------------------- |
| 本文`text`、開始時の音`startSound`                                                                                          | ×              | ×                     | ○                                |
| 閉じる条件`seconds`、`waitFor`                                                                                              | ×              | ○                     | ○（`closePolicy`とどちらか一方） |
| 閉じる条件の名前`closePolicy`                                                                                               | ×              | ×                     | ○                                |
| 文字送り`characterIntervalSeconds`、`characterSound`、`noSoundCharacters`、`restCharacters`、`restCharacterIntervalSeconds` | ○              | ×                     | ○（styleの後に適用）             |
| 見た目`textStyle`、`placement`、`visualStyle`、`portrait`、`continueIndicator`、`reveal`、`audio`、各animationなど          | ○              | ×                     | ×（`styles`で名前を参照する）    |

`Actor.say`／`Actor.think`には、`closePolicy`、`seconds`、`waitFor`のどれかが必要です。

## 吹き出しを閉じる条件（bubble close policy）を設定する

同じ終了条件を複数の`Actor.say`／`Actor.think`で使う場合は、トップレベルの`bubbleClosePolicies`へ
名前を付けて定義し、actionの`closePolicy`で1件だけ参照します。

```yaml
bubbleClosePolicies:
  after-3-seconds:
    seconds: 3
  user-advance:
    waitFor: advance
  advance-or-timeout:
    seconds: 10
    waitFor: advance

scenes:
  opening:
    - Hero.say:
        text: 次へ進みます
        closePolicy: user-advance
```

| 指定                       | 閉じる時点                                                        | 向いている場面                 |
| -------------------------- | ----------------------------------------------------------------- | ------------------------------ |
| `seconds`だけ              | 吹き出しの表示開始から指定秒数後                                  | 自動で進むナレーション         |
| `waitFor: advance`だけ     | Stageのprimary pointer／tapまたは修飾キーなしの任意キー入力のとき | 読み手のペースで進めるセリフ   |
| `seconds`と`waitFor`の両方 | 入力とtimeoutのうち先に成立した方                                 | 操作がなくても止まらない展示等 |

文字送りの途中で閉じる条件が成立した場合は、残りの本文を文字音と文字別の休止なしで即時表示してから閉じます。

policyの継承や合成はありません。`closePolicy`と、同じaction内の`seconds`／`waitFor`は併用できません。
未定義のpolicy名は`K4-REF-001`です。従来のinline指定は引き続き使えるので、一度しか使わない条件まで
無理に名前へ切り出す必要はありません。

runtimeはaction開始前にpolicyを既存の`seconds`／`waitFor`へ展開します。live reloadの途中ですでに表示中の
セリフは開始時に解決した値を使い続け、更新したpolicyは次に開始する物語の世代から適用されます。

## 変数と条件分岐を設定する

物語の途中で選択の結果を覚えておき、あとの場面で道を分けたい場合は、変数と分岐を組み合わせます。変数はトップレベルの`variables`で初期値を宣言し、分岐は`branches`で条件と移動先の組を登録してから、シーンの中で名前で呼び出します。

### 変数

```yaml
variables:
  score: 1
  takeSeaRoute: false
  playerName: ななし
```

初期値に使用できる型はstring、number、booleanだけです。list、mapping、`null`、式を初期値には
使用できません。宣言時の型と異なる値へ暗黙変換しません。

実行中に値を変更するには、次のGlobal actionを使います。

```yaml
- setVariable: {name: playerName, value: うみ}
- changeVariable: {name: score, by: 1}
- toggleVariable: takeSeaRoute
```

| action           | 対象の型                | 動作                                 |
| ---------------- | ----------------------- | ------------------------------------ |
| `setVariable`    | string／number／boolean | 宣言時と同じ型のリテラル値を代入する |
| `changeVariable` | number                  | `by`の数値を加える（負の数で減らす） |
| `toggleVariable` | boolean                 | 現在の値を反転する                   |

宣言していない変数は`K4-VARIABLE-WRITE-UNKNOWN`、型の違う値は`K4-VARIABLE-WRITE-TYPE`でactionが失敗します。
`score + 1`のような式は書けません。更新はactionが成功したときだけ確定し、cancel、skip、失敗で終わった
actionの更新は破棄されます。

`variables`は物語の意味を持つ値だけに使います。cameraの物理device ID、プレビューのボタンの選択状態、
DOM node、listener、Object URLはapp shell所有の一時状態であり、story変数やScratch変数へ写さないでください。

#### 巻き戻しても得点を重複させない

巻き戻しでは台本変数の値を保持します。たとえば、得点に `changeVariable` で1点を加えるアクションを巻き戻して再実行すると、同じ得点がもう一度加算されます。

重複を避けたい作品では、得点要素ごとに固有の真偽値フラグを `variables` に宣言し、初期値を `false` にします。シーン内の得点操作は、対応するフラグに `setVariable` で `true` または `false` を代入するだけにします。得点は必要なときにフラグから式で計算します。得点の式では `true` が1、`false` が0になります。

次の例では「手がかり発見」に3点、「案内役を助けた」に2点を割り当てます。同じフラグに `true` を繰り返し代入しても、式の得点は変わりません。

```yaml
kamishibai: '4.0'
variables:
  foundClue: false
  helpedGuide: false

branches:
  scoreResult:
    - if: '3 * foundClue + 2 * helpedGuide >= 5'
      goto: success
    - else: retry

scenes:
  opening:
    - setVariable: {name: foundClue, value: true}
    - setVariable: {name: helpedGuide, value: true}
    - branch: scoreResult
  success:
    - goto: ending
  retry:
    - goto: ending
  ending: []
```

### 分岐

分岐は上から順に条件を評価し、最初に真になった移動先を選びます。最後の規則は必ず`else`にします。

```yaml
branches:
  rescueResult:
    - if: 'score == 1'
      goto: seaRoute
    - if: takeSeaRoute
      goto: seaRoute
    - else: ending
```

条件式は文字列として記述します。`if`と`goto`は同じmappingへ書き、`else`は分岐内に一つだけ、末尾へ
置きます。すべての移動先シーンが定義済みでなければなりません。

4.0.0-rc.8では、条件式は`branch` action開始時点のトップレベル`variables:`を不変snapshotとして参照します。
ASCIIのbare nameは`score == 1`のように書けます。日本語や`-`などbare nameにできない文字を含む名前は、
`vars["救助回数"] >= 2`のように完全一致のstring literalで指定します。Stage／sprite変数、Temporary Variables、
`ポーズ認識`、`チャージ`は条件式へ自動では入りません。

シーンから分岐を実行します。

```yaml
- branch: rescueResult
```

条件式の評価器と利用できる演算は、利用するreleaseのDSL 4.0機能一覧で確認してください。

## 操作キーを設定する

`controls`では、development用とproduction用など、実行環境ごとに完全なkeymapを定義できます。

```yaml
controls:
  keymaps:
    development:
      Space: navigation.nextAction
      Enter: navigation.nextScene
      ArrowLeft: history.previousAction
      ArrowUp: history.previousScene
      ArrowDown: history.nextScene
    production:
      Space: rehearsal.skipPose
```

ビルダーは`controlProfile`を明示的に一つ選び、選択されたprofileのkeymapだけを有効にする設計です。
profile間の継承、merge、fallbackはありません。

使用できるnavigation commandは次の8個です。

| command                  | 動作                                   |
| ------------------------ | -------------------------------------- |
| `navigation.nextAction`  | 通常実行として次のアクションへ進む     |
| `navigation.nextScene`   | 通常実行として次のシーンへ進む         |
| `rehearsal.skipPose`     | 現在のpose stepを完了する              |
| `rehearsal.skipAction`   | 現在のactionを最終状態へ進める         |
| `rehearsal.skipScene`    | 現在のsceneを安全な最終状態へ進める    |
| `history.previousAction` | 実行履歴上の前のアクションへ移動する   |
| `history.previousScene`  | 実行履歴上の前のシーンの先頭へ移動する |
| `history.nextScene`      | 実行履歴上の次のシーンの先頭へ移動する |

キー名には`KeyboardEvent.code`を使用します。`Space`、`Enter`、方向キー、`Digit0`〜`Digit9`、
`KeyA`〜`KeyZ`、`Numpad0`〜`Numpad9`、`F1`〜`F12`などがschemaで列挙されています。
`Shift+Space`のようなmodifierとの組み合わせは使用できません。

選択profileに`history.*`が一つでもある場合だけ、時系列historyを有効にします。history移動で実行位置は
変わりますが、物語の変数や表示状態を完全に巻き戻す機能ではありません。同じ物理キーを`controls`と
作品内の`keyInputToChangeScene`へ重ねて割り当てないでください。

`rehearsal.skipPose`はpose action内の次stepへ進み、`rehearsal.skipAction`は現在のaction全体、
`rehearsal.skipScene`は現在のsceneを完了します。これらは実行履歴を移動しません。keymapへ明示したprofileで
だけ有効になります。

### 再生する人が変えられる設定（4.0.1） {#playback-settings}

4.0.1から、作品を再生する人はタイトルの「設定 / Config」または再生中の`Esc`で再生設定画面を開けます。
台本の書き方と作品ファイルの形式は変わりません。台本の値は初期値として使われ、再生する人がその場で変えられます。

- ポーズ待ちのスキップ: `recognition.navigation.allowSkip`が初期値です。再生する人は許可・禁止を上書きできます。上書きはその作品の再生中だけ有効で、保存されません。
- BGMと効果音: 台本が指定した音量とフェードに、再生する人が選んだ係数（オン／オフと0〜100）を掛けます。台本の音量指定は変わりません。
- `Esc`: 再生中の`Esc`は設定画面を開きます。`controls`や`keyInputToChangeScene`で`Esc`を割り当てても、再生中はこちらが優先されます。

画面に出る項目は、作品が使う機能から決まります。詳しくは[操作説明書の再生設定画面](../user-guides/user-guide-4.0.md#playback-settings)を参照してください。

## シーンを書く

`scenes`の下には、シーンIDをキーとしてシーンを並べます。シーンの書き方には、アクション列だけを書く短形式と、シーン固有の設定を添える長形式の二つがあります。どちらで書いても、検証後には同じ内部表現へ正規化されます。

### 短形式

シーン固有の設定が不要なら、アクション列を直接書きます。

```yaml
scenes:
  opening:
    - stage: Beach
    - wait: 1
```

### 長形式

認識モデルなどのシーン固有設定がある場合は、`actions`を持つmappingにします。

```yaml
scenes:
  rescue:
    recognitionModel: 救助Pose
    posePreview:
      mirroring: unmirrored
    actions:
      - stage: Ocean
      - Hero.pose:
          steps:
            - pose: help
              skin: HeroHelp
              sound: Success
```

長形式では`actions`が必須です。`recognitionModel`、`posePreview`とアクションを同じ階層へ混在させず、
アクションは必ず`actions`のlistへ入れます。`posePreview.mirroring`はそのsceneだけの上書きです。次に入る
sceneへ指定がなければstory既定へ戻り、前sceneの値を持ち越しません。短形式と長形式は、検証後に同じ
内部の`SceneNode`へ正規化されます。

長形式では、ほかに次の設定を書けます。

| 設定              | 値                   | 意味                                                                                    |
| ----------------- | -------------------- | --------------------------------------------------------------------------------------- |
| `recognitionMode` | `pose`または`image`  | `recognitionModel`をポーズ認識と画像認識のどちらに使うか。画像認識では`image`を明示する |
| `entryTransition` | 秒数または切り替え方 | このシーンへ入るときの画面の切り替え方。`presentation.transitions.scene`より優先する    |

画像認識でシーンを選ぶ例です。

```yaml
assets:
  FoodClassifier:
    kind: recognitionModel
    file: food-image-model

scenes:
  quiz:
    recognitionModel: FoodClassifier
    recognitionMode: image
    entryTransition: 0.8
    actions:
      - imageInputToChangeScene:
          apple: appleScene
          banana: bananaScene
```

最初の開始、restart、rehearsal、履歴移動、live reloadでは、`entryTransition`を指定していてもcrossfadeしません。

### sceneの記述順を保つ

`scenes` mappingでは、ソースへ書いたscene keyの順番が通常実行のscene順です。最初のsceneから開始し、
`goto`、`branch`、入力action等が別sceneを選ばない限り、scene末尾では次に書いたsceneへ進みます。
全体の流れは[「次に実行するシーンの決まり方」](#次に実行するシーンの決まり方)の図を参照してください。

YAML 1.2一般ではmappingのkey順にapplication上の意味はありません（[YAML 1.2.2 Mapping Key Order](https://yaml.org/spec/1.2.2/#3221-mapping-key-order)）。
DSL 4.0は例外として、ソースYAMLの
serialization treeに現れる`scenes`のpair順を実行順に使用します。これは「YAMLをobjectへ変換すれば
常に記述順になる」という意味ではありません。

scene keyをアルファベット順や数値順へ並べ替えるYAML formatter、serializer、editorを使用しないでください。
並べ替え後もSchema検証には成功しますが、台本の実行順が変わります。DSL 4.0対応toolは保存時にscene keyを
sortせず、読み込みと書き出しを繰り返しても同じ順序を保持する必要があります。

現行frontendはYAMLをJavaScript objectへ変換してからsceneを配列化するため、`"10"`、`"2"`等の数字だけの
scene IDでは記述順を保証できません。これは意図したDSL仕様ではなく既知の実装制約です。修正されるまでは
`scene10`、`scene2`のように数字以外を含むscene IDを使用してください。

## 舞台への命令（Global action）

Global actionはアクター名を付けずに記述します。

| action                    | 短形式または主な引数           | 役割                               |
| ------------------------- | ------------------------------ | ---------------------------------- |
| `stage`                   | 背景ID                         | 背景を変更する                     |
| `bgm`                     | 音ID                           | BGMの再生を依頼する                |
| `stopBgm`                 | なし、またはfade-outの秒数     | BGMを止める                        |
| `setBgmVolume`            | 0〜100の音量                   | BGMの音量を変える                  |
| `sound`                   | 音ID                           | 効果音の再生を依頼する             |
| `wait`                    | 0以上の秒数                    | 指定時間待つ                       |
| `debugger`                | `null`                         | development debugの停止境界を置く  |
| `broadcastMessageAndWait` | message名                      | message receiverの完了を待つ       |
| `transition`              | `effect`、`seconds`            | 見た目の遷移効果を実行する         |
| `narration`               | `text`と終了条件               | 話者のいない本文を表示する         |
| `goto`                    | シーンID                       | 指定シーンへ移動する               |
| `branch`                  | 分岐ID                         | 条件分岐を評価して移動する         |
| `setVariable`             | `name`、`value`                | 変数へ値を代入する                 |
| `changeVariable`          | `name`、`by`                   | 数値の変数へ値を加える             |
| `toggleVariable`          | 変数名                         | 真偽値の変数を反転する             |
| `keyInputToChangeScene`   | キーからシーンへのmapping      | キー入力を待って移動する           |
| `touchInputToChangeScene` | アクターからシーンへのmapping  | タッチ入力を待って移動する         |
| `poseInputToChangeScene`  | ポーズからシーンへのmapping    | 最初に認識したポーズで移動する     |
| `imageInputToChangeScene` | 画像classからシーンへのmapping | 最初に認識した画像classで移動する  |
| `choice`                  | `options`                      | 選択肢を示し、選ばれた先へ移動する |

### 背景、音、待機

```yaml
- stage: Beach
- bgm: OpeningSound
- sound: Success
- wait: 1.5
```

`wait`は0以上です。背景と音のIDは、使用箇所に合う`kind`のアセットを参照します。

### 切り替え方を指定する

`dsl4CrossfadeTransitions`が有効なruntimeでは、シーン、背景、アクターのコスチュームと表示、BGMを
crossfadeで切り替えられます。作品全体の既定値はトップレベルの`presentation`と`audio`へ書きます。

```yaml
presentation:
  transitions:
    scene: 0.5
    backdrop: 0.3
    actorSkin: 0.2
    actorVisibility: 0.15
audio:
  bgm:
    transition:
      effect: crossfade
      seconds: 1.5
      curve: equalPower
```

個々のactionの`transition`は既定値より優先します。

```yaml
- stage: {backdrop: Sunset, transition: 0.4}
- Hero.setSkin: {skin: HeroSmile, transition: 0.2}
- Hero.hide: {transition: 0.15}
- bgm: {sound: EndingTheme, transition: 1.2, restart: true}
```

| 書き方                                 | 意味                                                                   |
| -------------------------------------- | ---------------------------------------------------------------------- |
| 秒数（例: `0.4`）                      | その秒数でcrossfadeする。`0`は切り替えるだけ（`cut`）                  |
| `{effect: cut}`                        | すぐに切り替える                                                       |
| `{effect: crossfade, seconds, easing}` | 画面の切り替え。`easing`は`linear`か`easeInOut`（省略時は`easeInOut`） |
| `{effect: crossfade, seconds, curve}`  | BGMの切り替え。`curve`は`linear`か`equalPower`（省略時は`equalPower`） |

秒数は0〜60です。指定しなかった項目は`cut`になるため、既存の台本の見た目とtimingは変わりません。
crossfadeを明示的にOFFにしたruntimeでは、`transition`を含む台本を`K4-TRANSITION-FLAG-001`で実行前に拒否します。

### BGMを止める、音量を変える

```yaml
- bgm: {sound: Theme, volume: 80}
- setBgmVolume: {volume: 30, seconds: 1}
- stopBgm: 2
```

`volume`は0〜100です。`setBgmVolume`は再生中のBGMの音量を変え、`seconds`を指定するとその時間で
線形に変化させます。`stopBgm`は再生中のBGMを止め、秒数を指定するとその時間でfade-outしてから止めます。
引数なしの`stopBgm:`はすぐに止めます。fade中は完了を待ってから次のactionへ進みます。

BGMが鳴っていないときの`stopBgm`と`setBgmVolume`は何もしません。次に鳴るBGMの音量として覚えておくことも
ありません。fade-inは、BGMが鳴っていない状態で`bgm`へcrossfadeの`transition`を指定すると得られます。
同じBGMが鳴っている間の`bgm`は、`restart: true`を指定しない限り何もしません。

#### BGMを繰り返す（4.0.85以降） {#bgm-loop}

`loop`を省略した`bgm`は、曲を一度だけ再生します。`loop: true`を指定すると繰り返します。

```yaml
scenes:
  opening:
    - bgm: {sound: Theme, loop: true, volume: 50}
  voyage:
    - bgm: {sound: SeaTheme, loop: true, transition: 1.5}
  ending:
    - stopBgm: 2
```

場面を移っても再生位置を保ち、別の曲へ切り替えるか、`stopBgm`を実行するか、再生が終了・中断するまで続きます。

- 曲を切り替えるときに`loop`を省略すると、新しい曲は一度だけ再生します。続けて繰り返すには、新しい曲にも`loop: true`を書きます。
- 同じ曲で`loop`を省略すると、現在の設定を引き継ぎます。
- 現在と異なる`loop`を指定すると、その曲を曲頭から再生し直します。

### 動画を表示・操作する

公開済みのrc.37では、`video` でID付きの矩形領域を表示し、`videoControl` で再生・停止などを操作できます。
台本の版は4.0のままです。Standard SB3と制作プレビューで標準ONのため、有効化用URLパラメータは不要です。
背景／前面を選ぶ `plane` と、同じ面での重なり順を決める `zIndex` も指定できます。
このガイドの固定基準rc.25から追加された動画について、[動画再生ガイド](dsl-4.0-video-guide.md)で対応実装、入力欄、使い方と制約を説明します。

### debug停止とTurboWarp message

```yaml
- debugger:
- broadcastMessageAndWait: playMiniGame
- broadcastMessageAndWait:
    anchor: endingEffects
    message: showEndingEffects
```

`debugger`はdevelopment debug実行でaction開始前に停止する境界です。引数やactor prefixは指定できません。
production／埋め込み作品では副作用のないno-opとして直ちに完了します。

`broadcastMessageAndWait`はScratch／TurboWarpの「メッセージを送って待つ」に相当します。指定messageで開始した
receiver threadがすべて終了してから次actionへ進みます。終了しないreceiverを持つmessageには使用しないでください。

### 画面効果

```yaml
- transition:
    effect: fadeOut
    seconds: 0.5
```

`transition`は見た目の効果だけを実行し、シーンを移動しません。移動が必要なら、次に`goto`または
`branch`を書きます。`effect`には次の名前を使います。

| `effect`        | 効果                                   |
| --------------- | -------------------------------------- |
| `fadeOut`       | 黒へ暗転する                           |
| `fadeUp`        | 黒から明転する                         |
| `fadeToWhite`   | 白へ変化する                           |
| `fadeFromWhite` | 白から戻る                             |
| `reset`         | かかっている効果を外し、元の表示へ戻す |

#### 覆いをかけたまま場面を替える（4.0.85以降） {#overlay-transition}

`layer: overlay`を指定すると、背景と登場人物の全体を黒または白の覆いで隠します。覆いは次のシーンへ移っても残るので、
暗転中に背景や登場人物を入れ替え、準備ができてから明転できます。

```yaml
scenes:
  departure:
    - transition: {effect: fadeOut, layer: overlay, seconds: 0.8, holdSeconds: 0.4}
    - goto: return
  return:
    - stage: Village
    - transition: {effect: fadeUp, layer: overlay, seconds: 1}
```

`holdSeconds`は、覆い終わってから次のアクションへ進むまで待つ秒数です。省略でき、`layer: overlay`と一緒のときだけ使えます。
白い覆いは`fadeToWhite`でかけ、`fadeFromWhite`で外します。かける効果と外す効果の両方に`overlay`を指定してください。
再生を終了・停止すると覆いは外れます。

### シーン移動

```yaml
- goto: ending
- branch: rescueResult
```

参照するシーンまたは分岐は、同じ台本内で定義済みでなければなりません。

### キー入力による移動

```yaml
- keyInputToChangeScene:
    Digit1: rescue
    Digit2: ending
```

`anchor`を付ける場合は、経路を`routes`の下へ移します。

```yaml
- keyInputToChangeScene:
    anchor: routeSelection
    routes:
      Digit1: rescue
      Digit2: ending
```

### タッチ入力による移動

```yaml
- touchInputToChangeScene:
    Hero: rescue
    Caption: ending
```

左側には登録済みアクター、右側には登録済みシーンを指定します。

### 選択肢の文言を表示する

`choice` の各選択肢に `label` を書くと、文言を表示してから入力を待ちます。`style` には `textStyles` の名前を指定します。
`label.actor` には文字を描くアクターを指定します。省略すると `touch` のアクターに描きます。

```yaml
- choice:
    options:
      sea:
        scene: seaRoute
        key: Digit1
        touch: SeaButton
        label: {text: 海へ行く, style: ChoiceLabel, actor: SeaLabel}
      end:
        scene: ending
        key: Digit2
        touch: EndButton
        label: {text: ここで終わる, style: ChoiceLabel, actor: EndLabel}
```

翻訳する文言には `text` の代わりに `labelId` を指定し、言語稿の `labels` に訳を書きます。

### 選択肢のボタンを表示する（4.0.85以降） {#choice-buttons}

選択肢に`button`を書くと、クリックやタップで選べるボタンをステージに表示します。
ボタン用の登場人物や画像を用意する必要はありません。

```yaml
- choice:
    presentation:
      title: どちらに進みますか？
      layout: row
      position: bottom
      theme:
        panel: '#231b17e8'
        button: '#70462e'
        text: '#fff4df'
        hover: '#8a593d'
        focus: '#ffd582'
        cornerRadius: 10
    options:
      sea:
        scene: seaRoute
        key: Digit1
        button: {text: 海へ行く}
      end:
        scene: ending
        key: Digit2
        button: {text: ここで終わる}
```

- ボタンは`options`の記述順に並びます。`layout`は`column`（縦、省略時）か`row`（横）、`position`は`bottom`（省略時）、`center`、`top`です。
- `presentation`は省略できます。`theme`の色は6桁、または透明度を含む8桁の16進数で指定し、`cornerRadius`は0〜40です。
- 各選択肢には`scene`と、`button`、`key`、`touch`の少なくとも一つが必要です。`key`を併記すると、キーでも選べます。
- 表示したときは先頭のボタンにフォーカスがあります。TabとShift+Tabで移動し、EnterかSpaceで決定できます。
- 翻訳する文言には`text`の代わりに`labelId`を指定し、言語稿の`labels`に訳を書きます。
- 選択が決まったとき、時間切れになったとき、再生を中断したときに、ボタンは消えます。

### 次に実行するシーンの決まり方

シーンの中ではアクションを上から順に実行します。移動するアクションを実行するとその移動先へ、移動しないまま
アクションがなくなると`scenes`に書いた次のシーンへ進みます。

![シーンを開始してアクションを順に実行し、移動するアクションなら移動先へ、なければ記述順の次のシーンへ進み、次がなければ物語が終了する流れ](../images/dsl4-scene-progression.svg)

_図: 移動先を決めるのは、移動するアクションと`scenes`の記述順の二つだけです。`transition`は画面効果だけで、
シーンを移動しません。_

| アクション                | 移動先の決め方                                                                         | 移動する前に待つもの |
| ------------------------- | -------------------------------------------------------------------------------------- | -------------------- |
| `goto`                    | 書いたシーンID                                                                         | なし                 |
| `branch`                  | `branches`の規則を上から評価し、最初に成立した`if`の`goto`、どれも成立しなければ`else` | なし                 |
| `keyInputToChangeScene`   | 押されたキーに対応するシーン                                                           | キー入力             |
| `touchInputToChangeScene` | タッチされたアクターに対応するシーン                                                   | タッチ入力           |
| `poseInputToChangeScene`  | 最初に認識したポーズに対応するシーン                                                   | ポーズ認識           |
| `choice`                  | 選ばれた選択肢の`scene`                                                                | 選択肢の入力         |
| 移動するアクションなし    | `scenes`の記述順で次のシーン。最後のシーンなら物語が終了する                           | シーンの全アクション |
| `transition`              | 移動しない。続けて`goto`または`branch`を書く                                           | 画面効果の秒数       |

## 登場人物への命令（Actor action）

Actor actionは`ActorID.command`をキーにします。

| action                     | 必須引数                                          | 役割                                       |
| -------------------------- | ------------------------------------------------- | ------------------------------------------ |
| `Actor.show`               | `skin`、`x`、`y`、`scale`                         | コスチューム、位置、倍率を指定して表示する |
| `Actor.hide`               | なし                                              | アクターを非表示にする                     |
| `Actor.setTransparency`    | 0〜100または`from`、`to`、`seconds`               | 幽霊効果を即時設定または線形に変化させる   |
| `Actor.moveTo`             | `x`、`y`、`seconds`                               | 任意のeasingで指定位置へ移動する           |
| `Actor.say`／`Actor.think` | `text`と、`closePolicy`または`seconds`／`waitFor` | セリフまたは思考を表示する                 |
| `Actor.setSkin`            | コスチュームID                                    | コスチュームを変更する                     |
| `Actor.setLayer`           | `front`／`back`／相対layer数                      | アクターの重なり順を変更する               |
| `Actor.loop`               | `steps`                                           | コスチューム列を繰り返す                   |
| `Actor.setText`            | `text`、`style`                                   | SVG Textを更新する。rubyも書ける           |
| `Actor.pose`               | `steps`                                           | ポーズを順に認識してcostumeと音を適用する  |

### 表示する

```yaml
- Hero.show:
    skin: HeroHappy
    x: 0
    y: -60
    scale: 30
```

`scale`は0より大きい数値です。`skin`は、そのアクターを`target`とするコスチュームアセットを
指定します。

### 非表示にする

```yaml
- Hero.hide: {}
```

visible stateをfalseにします。透明度effectとは別で、次の`Actor.show`が同じactorを再表示します。

### 透明度を変える

即時設定では0〜100の数値を直接指定できます。

```yaml
- Hero.setTransparency: 50
```

`0`は完全不透明、`50`はScratch／TurboWarpの「幽霊の効果を50にする」、`100`は完全透明です。
値の反転や換算は行いません。`anchor`を付ける場合は名前付きの`transparency`形式を使います。

```yaml
- Hero.setTransparency:
    anchor: heroHalfTransparent
    transparency: 50
```

`from`、`to`、`seconds`を指定すると、透明度を線形に変化させます。

```yaml
- Hero.setTransparency:
    from: 0
    to: 50
    seconds: 1
    background: true
```

`background`を省略するか`false`にすると完了まで待ち、`true`では`from`を同期適用した直後に
次actionへ進みます。途中でskip、停止、再開始、破棄された場合や、同じactorへ次の透明度変化を始める場合は、
先の変化を`to`へ確定してtimerを回収します。

### 移動する

```yaml
- Hero.moveTo:
    x: 40
    y: -57
    seconds: 1.5
    easing: easeInOut
```

`seconds`は0以上です。`easing`は`linear`、`easeIn`、`easeOut`、`easeInOut`から選び、省略時は
`linear`です。XとYへ同じ補間率を使い、0秒、完了、skip時は指定した終点へ確定します。

### セリフと思考を表示する

```yaml
- Hero.say:
    text: 助けに行こう
    closePolicy: advance-or-timeout
    styles:
      - Typing
      - Hero style
    startSound: HeroGreetingVoice
- Hero.think:
    text: どうしよう……
    closePolicy: user-advance
    characterIntervalSeconds: 0.1
    characterSound: Typewriter
```

`closePolicy`はトップレベルの`bubbleClosePolicies`に定義した名前です。`seconds`だけなら表示開始から指定秒数後、
`waitFor: advance`だけならprimary pointer／tapまたは有効な任意キーの入力後に完了します。
policyまたはinlineで両方を指定すると、入力とtimeoutのうち先に成立した方で完了します。
speech開始に使った同じ入力、interactive UI、IME composition、modifier shortcut、key repeatは
advanceとして再利用しません。

一度だけ使う終了条件は従来どおりinlineにも書けます。

```yaml
- Hero.say:
    text: 3秒だけ表示します
    seconds: 3
```

`styles`には`bubbleStyles`の名前を1件以上のYAML配列で指定します。記載順に合成し、最後にaction内の
文字送りfieldを適用します。同じstyleの重複、未定義style、単数形`style`はエラーです。styleを使わない
inline形式も使用できます。

<figure class="concept-flow"><figcaption>セリフに使うstyleを合成する順序（後の段階ほど優先）</figcaption><div class="concept-flow__track"><span><code>styles</code>の1件目<br>例: <code>Typing</code></span><b aria-hidden="true">→</b><span><code>styles</code>の2件目以降<br>記載順に上書き。例: <code>Hero style</code></span><b aria-hidden="true">→</b><span>action内の文字送りfield<br>例: <code>characterIntervalSeconds: 0.1</code></span><b aria-hidden="true">→</b><span>このセリフで使うstyle</span></div><p class="concept-flow__note"><strong>各styleの中身:</strong> 定義内の<code>styles</code>を記載順に合成し、その定義自身の値で上書きした結果を一つのstyleとして重ねます。同じ項目は後から重ねた値が使われます。</p></figure>

`startSound`は吹き出し表示開始時に1回再生し、speech完了、入力、timeout、cancelで停止します。
文字送り途中に入力またはtimeoutした場合は、残り全文を文字音と文字別休止なしで即時表示して完了します。
`Actor.say`と`Actor.think`は同じlifecycleを使い、吹き出しの種類だけが異なります。

### コスチュームを変える

```yaml
- Hero.setSkin: HeroHelp
```

`anchor`を付ける場合は名前付き形式を使用します。

```yaml
- Hero.setSkin:
    anchor: heroRescueSkin
    skin: HeroHelp
    scale: 100
```

`scale`を指定すると、costumeを適用した後に正のサイズ百分率を設定します。

### 重なり順を変える

```yaml
- Hero.setLayer: front
- Guide.setLayer: -1
```

`front`／`back`は絶対位置、正の数値は前方、負の数値は後方への相対移動です。

### コスチュームを繰り返す

```yaml
- Hero.loop:
    steps:
      - skin: HeroWalk1
        seconds: 0.2
      - skin: HeroWalk2
        seconds: 0.2
```

先頭skinを直ちに適用し、各秒数後に次のskinへ進むbackground loopです。少なくとも一つの`seconds`は
0より大きくします。同じactorの`setSkin`、runtime停止、environment破棄でloopを終了します。

### SVG Text のアクターを更新する

舞台上の看板などを `Actor.setText` で更新するときは、`text` に文字列と `ruby` を並べてルビを付けられます。

```yaml
- Sign.setText:
    text:
      - ruby: {base: 浦島, reading: うらしま}
      - 港
    style: title
```

並びは書いた順のまま表示し、隣り合う文字列をつなげたり前後の空白を削ったりしません。`base`と`reading`は
空にできません。backlogや読上げへ渡す文字列には`base`だけが残ります。`narration`、`Actor.say`、`Actor.think` の
本文にも同じ書き方でルビを付けられます。

### ポーズを認識する

```yaml
- Hero.pose:
    steps:
      - pose: help
        skin: HeroHelp
        sound: Success
      - pose: jump
        skin: HeroHappy
        sound: Success
```

`steps`は一つ以上必要です。各項目は、順に認識する`pose`、認識後に表示する`skin`、再生する`sound`を
一組として持ちます。シーン側の長形式で`recognitionModel`も指定してください。

## 直リンクと再読み込みに備えて`anchor`を付ける

`anchor`は、アクションに付ける任意の名前です。`?label=`の直リンクで作品の途中から再生を始めるときの
行き先になり、台本のlive reloadでは変更前後の同じアクションを特定します。通常の台本で
すべてのアクションへ付ける必要はありません。付ける場合は文書全体で一意にします。

4.0.114までの名前`stableId`も非推奨の別名として`anchor`と同じに読み込みますが、警告
`K4-ANCHOR-003`を出します。1つのアクションに`anchor`と`stableId`の両方を書くと`K4-ANCHOR-002`の
エラーです。マクロ本体・`repeat`・`forEach`の中の`stableId`は展開ごとに複製されるため`anchor`にできず、
読み飛ばして警告`K4-ANCHOR-004`を出します。今後の版に備えて`anchor`へ書き換えてください。

```yaml
- wait:
    anchor: waitBeforeEnding
    seconds: 1
```

`anchor`は名前付きmappingにだけ指定できます。`wait: 1`のようなscalar短形式へ追加することは
できません。

## 保存した変更をブラウザーの確認画面へ反映する

Issue #390のWeb Previewでは、対応ブラウザーで「プロジェクトを開く」を押し、プロジェクトルートをread-onlyで
選択します。Web Previewに組込みeditorはなく、YAMLとassetは任意の外部editorで変更します。選択した
ディレクトリハンドルはsession中だけ保持し、YAML、manifest、SB3、user設定へ保存しません。

最初の正常なYAMLはreload選択を挟まず先頭から開始します。その後に`story.k4.yml`を保存すると、
Web Previewは一定間隔で変更を検出し、書込み途中ではない安定した状態を解析・検証します。正常な
候補だけが次の再開位置の選択へ進みます。

<figure class="concept-flow"><figcaption>保存した変更が確認画面へ反映されるまで</figcaption><div class="concept-flow__track"><span>外部editorで台本や素材を保存</span><b aria-hidden="true">→</b><span>Web Previewが一定間隔で変更を検出</span><b aria-hidden="true">→</b><span>書込み途中ではない安定した状態を待つ</span><b aria-hidden="true">→</b><span>台本と参照する素材をまとめて解析・検証</span><b aria-hidden="true">→</b><span>再開位置を選ぶ<br>先頭／現在のscene／現在のaction</span><b aria-hidden="true">→</b><span>新しい台本と素材で再開</span></div><p class="concept-flow__note"><strong>検証に失敗した場合:</strong> 実行中の台本と素材を置き換えず、診断を表示して次の保存を待ちます。台本と素材の一部だけを反映することはありません。</p></figure>

1. 先頭から
2. 現在のsceneから
3. 現在のactionから

現在のactionから再開できるかは、actionが一意でreplay-safeかなどの条件で決まります。`anchor`は
変更前後の同じactionを特定しやすくしますが、すべてのactionへ付ける必要はありません。YAMLが不正、
missing、unstableの場合は現在実行中のimmutable snapshotを置き換えず、診断を表示して次の保存を待ちます。
pageがbackgroundの場合はブラウザーのタイマー制限により検出が遅れることがあります。

### 手元の素材を追加・更新する

Issue #391の候補仕様では、`backdrop`、`costume`、`sound`、`recognitionModel`について次をlive reload対象に
します。

- 既存アセットID、kind、パスを維持したままファイル内容だけを更新する
- 新しい一意なアセットIDとローカルファイル／pose model bundleを追加し、同じ候補YAMLから参照する

新しいファイルを先に置いても、YAMLを先に保存してもかまいません。両方が揃ってstableになり、ソース、
アセットの参照関係、ファイル内容、参照関係の検証がすべて成功した場合だけ、一つの不変の候補として
一括で反映します。途中のファイル、pose model bundleの一部、検証に失敗したアセットだけを部分反映
しません。参照されていないファイルは無視し、プロジェクトルート全体を再帰走査せず、activeまたは候補YAMLが宣言した
宣言どおりのパスだけを読みます。

アセットIDの削除やrename、base SB3の変更などは同じlive reloadへ混ぜず、full rebuildの対象です。
変更の種類ごとの反映方法は次のとおりです。

| 変更した内容                                                   | 反映方法                                         |
| -------------------------------------------------------------- | ------------------------------------------------ |
| 台本（`story.k4.yml`等）                                       | 再読み込み。再開位置を選ぶ                       |
| 既存アセットのファイル内容だけ（アセットID、kind、パスは同じ） | 再読み込み                                       |
| 新しいアセットIDとファイルを追加し、同じ台本から参照           | 再読み込み。台本とファイルがそろってから一括反映 |
| 既存アセットIDの削除／rename、kind／パスの変更                 | full rebuild                                     |
| 既存pose modelのbundle構成                                     | full rebuild                                     |
| base SB3、app shell、extension、ビルダー設定、control profile  | full rebuild                                     |
| 同じTurboWarp Editor内の既存costume                            | 即時表示されることがある（再読み込みの対象外）   |
| 別Editor／別VMで保存したbase SB3                               | full rebuild                                     |

再読み込みの対象になる素材は`backdrop`、`costume`、`sound`、`recognitionModel`です。

### TurboWarp Editor内の作品素材

`HeroHappy: costume:Hero`のような短形式や、`name`を使うアセットはローカルファイルではなく、base SB3内の
プロジェクト内アセットを参照します。同一TurboWarp Editor／同一VMで既存costumeを編集した場合は、同じrenderer
skinの更新として実行中表示へ即時反映されることがあります。これはWeb Previewが一括反映するアセット候補
ではなく、再読み込みの確認画面、安全境界、巻き戻しの対象にもなりません。

costumeの削除後の同名追加、import、renameによる自動再bindは保証しません。別Editor／別VMで保存した
base SB3も実行中VMへ自動反映されず、full rebuildが必要です。YAML保存と同時期にproject costumeを編集しても、
両者を一つのtransactionへ束ねるatomicityは保証しません。

production用にbuildした自己完結SB3には、ディレクトリハンドル、poll timer、候補、reload dialog状態を
含めません。watchとlive reloadは開発プレビューだけの機能です。

## 総合サンプル

次の例は、アセット、表紙、ナレーション、セリフ、bubble style、変数、keymap、分岐、入力、ポーズ認識を一つの台本へ
まとめたものです。利用するreleaseでDSL 4.0と必要な機能フラグを有効にして実行します。

```yaml
kamishibai: '4.0'

assets:
  Beach: backdrop
  Ocean:
    kind: backdrop
    file: ocean.svg
    loading: lazy
  HeroIdle: costume:Hero
  HeroHappy: costume:Hero
  HeroHelp: costume:Hero
  OpeningSound: sound
  ClockTicking: sound
  Success: sound
  Typewriter: sound
  HeroGreetingVoice: sound
  HeroThinkingVoice: sound
  ShowMirroredButton:
    kind: image
    file: show-mirrored.svg
    loading: eager
  ShowUnmirroredButton:
    kind: image
    file: show-unmirrored.svg
    loading: eager
  CameraMenuButton:
    kind: image
    file: select-camera.svg
    loading: eager
  救助Pose:
    kind: recognitionModel
    file: rescue-pose
    loading: lazy

actors:
  Hero: HeroIdle

cover:
  backdrop: Beach
  bgm: OpeningSound

textStyles:
  title:
    background: '#112233'
    color: '#ffffff'
    font: Noto Sans JP
    size: 150
    align: center

bubbleStyles:
  Typing:
    characterIntervalSeconds: 0.05
    characterSound: Typewriter
    noSoundCharacters: '「」'
    restCharacters: '、。…'
    restCharacterIntervalSeconds: 0.5
  Hero style:
    styles:
      - Typing
    textStyle: title
    placement: FOOTER_LIKE

bubbleClosePolicies:
  user-advance:
    waitFor: advance
  advance-or-timeout:
    seconds: 8
    waitFor: advance

variables:
  score: 1
  takeSeaRoute: false

recognition:
  idleSound: ClockTicking
  chargeSound: Success
  preview:
    mirroring: mirrored
    overlay:
      visible: true
      boneStyle:
        color: '#00e5ff'
        opacity: 0.9
        width: 3
      minimumConfidence: 0.5
    controls:
      mirroring:
        position: top-center
        opacity: 0.8
        assets:
          showMirrored: ShowMirroredButton
          showUnmirrored: ShowUnmirroredButton
      cameraMenu:
        position: bottom-center
        opacity: 0.8
        buttonAsset: CameraMenuButton

controls:
  keymaps:
    development:
      Space: navigation.nextAction
      ArrowLeft: history.previousAction
      ArrowUp: history.previousScene
      ArrowDown: history.nextScene
    production:
      Space: rehearsal.skipPose

branches:
  rescueResult:
    - if: 'score == 1'
      goto: seaRoute
    - if: takeSeaRoute
      goto: seaRoute
    - else: ending

scenes:
  opening:
    - stage: Beach
    - bgm: OpeningSound
    - narration:
        text: 朝日が昇り、港では船が出発を待っていました。
        waitFor: advance
    - Hero.show:
        skin: HeroHappy
        x: 0
        y: -60
        scale: 30
    - Hero.setTransparency:
        from: 100
        to: 0
        seconds: 0.5
    - Hero.say:
        text: 助けに行こう。救助に向かうなら1、ここで終わるなら2を押してね。
        closePolicy: advance-or-timeout
        styles:
          - Hero style
        startSound: HeroGreetingVoice
    - keyInputToChangeScene:
        Digit1: rescue
        Digit2: ending

  rescue:
    recognitionModel: 救助Pose
    posePreview:
      mirroring: unmirrored
    actions:
      - stage: Ocean
      - Hero.setSkin: HeroHelp
      - Hero.pose:
          steps:
            - pose: help
              skin: HeroHelp
              sound: Success
            - pose: jump
              skin: HeroHappy
              sound: Success
      - branch: rescueResult

  seaRoute:
    - Hero.moveTo:
        x: 40
        y: -57
        seconds: 1.5
        easing: easeInOut
    - Hero.think:
        text: 海路で帰ろう……
        closePolicy: user-advance
        startSound: HeroThinkingVoice
    - transition:
        effect: fadeOut
        seconds: 0.5
    - goto: ending

  ending:
    - stage: Beach
```

## 診断と安全停止

DSL 4.0のソースフロントエンドは、YAMLを読み込んだあと、構造と参照関係の検証が成功するまでアセット準備や
アクション実行を始めません。診断にはcode、severity、ソースID、行・列、Story Pathが含まれます。

| code                          | 主な意味                                              |
| ----------------------------- | ----------------------------------------------------- |
| `K4-YAML-*`                   | YAML構文または禁止機能の使用                          |
| `K4-VERSION-001`              | `kamishibai`が文字列`'4.0'`ではない                   |
| `K4-SCHEMA-001`               | 型、必須field、構造がschemaと一致しない               |
| `K4-SCHEMA-UNKNOWN-KEY`       | schemaにないキーを使用した                            |
| `K4-ID-INVALID` / `K4-ID-001` | 識別子の文字規則またはUnicode NFC違反                 |
| `K4-REF-001`                  | 参照先が未定義                                        |
| `K4-REF-002`                  | 参照先アセットの`kind`が用途と一致しない              |
| `K4-REF-003`                  | コスチュームの`target`がアクターと一致しない          |
| `K4-ASSET-001`                | `file`が安全なローカル相対パスではない                |
| `K4-BRANCH-001`               | 分岐の末尾が`else`ではない                            |
| `K4-ANCHOR-001`               | `anchor`が文書内で重複している                        |
| `K4-ANCHOR-002`               | 1つのアクションに`anchor`と旧名`stableId`の両方がある |
| `K4-KEY-UNSUPPORTED`          | 対応外のキーやmodifierを指定した                      |
| `K4-KEY-001`                  | navigation keymapと作品内キー入力が衝突した           |
| `K4-INCLUDE-CYCLE`            | include文による読み込み関係に循環がある               |
| `K4-INCLUDE-LIMIT-001`        | ソース件数、合計バイト数、include深度の上限超過       |
| `K4-SOURCE-SIZE-001`          | ソース一件のバイト数が上限を超えた                    |
| `K4-DECLARATION-DUPLICATE`    | include文で読み込んだファイル内で同じ宣言が重複した   |

runtime接続後は、action、scene、branch、port、戻り値などの実行時エラーにも`K4-RUNTIME-*`診断を
使用します。入力バイト数、YAML node数、nesting深度、scalar長、シーン数、アクション数、アセット数、
診断数には安全上の有限上限があります。include文の各上限はpreview／buildのCLI引数とhost設定で明示し、
一件のソースと全ファイルの合計／合成後ソースを別の責務として検証します。

## 作成時のチェックリスト

- [ ] ファイルをUTF-8で保存し、新規ソースでは`.k4.yml`を使用した
- [ ] 先頭が`kamishibai: '4.0'`になっている
- [ ] トップレベルとactionに未知のキーがない
- [ ] インデントに空白を使い、一つのaction itemへ命令を一つだけ書いた
- [ ] IDが文字または`_`で始まり、Unicode NFCになっている
- [ ] 背景、音、コスチューム、ポーズモデルの`kind`が参照箇所と一致している
- [ ] ポーズoverlayを使う場合、関節名、opacity、radius、width、minimumConfidenceが範囲内である
- [ ] コスチュームの`target`が使用するアクターと一致している
- [ ] `file`が宣言元sourceからproject内へ解決できる安全な相対パスになっている
- [ ] `include`にcycle、プロジェクトルート外のパス、同じnamespaceの重複宣言がない
- [ ] すべてのシーン、分岐、スタイル、アセット参照が定義済みである
- [ ] 各分岐の最後に一つだけ`else`がある
- [ ] `anchor`が文書全体で重複していない
- [ ] navigation用キーと作品内の遷移キーが衝突していない
- [ ] YAML以外の行形式commandを混在させていない
- [ ] 利用するreleaseでDSL 4.0と必要な機能フラグが有効であることを確認した

## 付録: 実装基準と実装根拠

ここから先は、公開状況や実装の追跡が必要な方のための付録です。台本を書くうえでは読み飛ばせます。

2026年10月19日の公開rc.25基準では、次の実装がTurboWarp-Kamishibaiへ入っています。

- 制限付きYAMLの解析、JSON Schema検証、参照関係の意味検証
- 行・列とStory Pathを保持するSource Map、`K4-*`診断
- 検証後の台本をimmutableな`StoryDocument`へ正規化するソースフロントエンド
- action実行、分岐、シーン遷移、停止を扱うpure runtime controller
- control profileの解決、キー入力adapter、時系列history reducer、runtime navigation control
- カメラプレビューのstory既定、scene固有の非stickyな左右反転指定、任意の操作UI
- TurboWarp Teachable Machine 3.5.1を使う、関節とボーンのSVG overlay設定
- `Actor.say`／`Actor.think`の入力待ち、文字送り、音、portrait、animation、名前付き`bubbleStyles`
- `bubbleClosePolicies`と`closePolicy`による、秒数・入力待ち・両者のraceの名前付き再利用
- `Actor.moveTo`の`linear`、`easeIn`、`easeOut`、`easeInOut`
- `Actor.setTransparency`の即時指定、foreground／backgroundの線形変化
- `broadcastMessageAndWait`、`debugger`、`Actor.hide`／`setLayer`／`loop`
- rehearsal skip、bitmap論理解像度、asset／sceneのliteral ID
- include文で複数ソースを決定的に合成する処理、宣言元相対asset解決、自己完結SB3 packaging
- Web／CLIプレビューのtransactional reload、Source Map、packaging後のsource origin復元
- navigation入力と作品内input actionを一つのsemantic consumerへ限定する入力arbitration

builder、TurboWarp runtime surface、ブラウザー／CLIプレビューを含むend-to-end実装は完成しています。
ただし、完成した機能の一部は起動時固定・既定OFFの機能フラグで段階導入されます。実装完成は、
すべての公開releaseで自動的に有効になることを意味しません。

### 実装根拠を確認する場合

仕様の正本は、`turbowarp-kamishibai-app`リポジトリの
[紙芝居DSL 4.0 表層仕様](https://github.com/kubohiroya/turbowarp-kamishibai-app/blob/a68f8dc4d38b4609c8387192d3be0376963735e3/docs/design/dsl-4-surface.md)と
[JSON Schema](https://github.com/kubohiroya/turbowarp-kamishibai-app/blob/a68f8dc4d38b4609c8387192d3be0376963735e3/schema/dsl-4.schema.json)です。
カメラプレビュー操作UIは[Issue #388](https://github.com/kubohiroya/turbowarp-kamishibai-app/issues/388)、
ポーズoverlayは[Issue #624](https://github.com/kubohiroya/turbowarp-kamishibai-app/issues/624)、
`bubbleStyles`は[Issue #476](https://github.com/kubohiroya/turbowarp-kamishibai-app/issues/476)以降、
`Actor.moveTo.easing`は[Issue #398](https://github.com/kubohiroya/turbowarp-kamishibai-app/issues/398)、
`Actor.setTransparency`は[Issue #406](https://github.com/kubohiroya/turbowarp-kamishibai-app/issues/406)、
include文の複数ファイル対応は[Issue #417](https://github.com/kubohiroya/turbowarp-kamishibai-app/issues/417)から
上記commitまでにmergeされています。プロジェクトディレクトリ選択とYAML live reloadは
[Issue #390](https://github.com/kubohiroya/turbowarp-kamishibai-app/issues/390)、ローカルアセットの追加・内容更新のlive reloadは
[Issue #391](https://github.com/kubohiroya/turbowarp-kamishibai-app/issues/391)で実装されています。

rc.8より後には、crossfade（[#652](https://github.com/kubohiroya/turbowarp-kamishibai-app/pull/652)）、
`recognition`／`recognitionModel`への改名と`imageInputToChangeScene`（rc.11）、変数更新action
（[#797](https://github.com/kubohiroya/turbowarp-kamishibai-app/pull/797)）、`stopBgm`と`setBgmVolume`
（[#798](https://github.com/kubohiroya/turbowarp-kamishibai-app/pull/798)）、`Actor.setText`のruby
（[#799](https://github.com/kubohiroya/turbowarp-kamishibai-app/pull/799)）、portraitの配置
（[#879](https://github.com/kubohiroya/turbowarp-kamishibai-app/pull/879)）がSchemaへ入りました。

## 関連資料

- [DSL 4.0 アセット変換ガイド](dsl-4.0-asset-conversion-guide.md): 組み込み・ローカル・リモートの変換と、変換後のビルド

- [紙芝居DSL 4.0 Schemaリファレンス](dsl-4.0-schema-reference.md): 固定Schemaに基づくfield、型、制約、action一覧
- [DSL 4.0ランタイム変数ガイド](dsl-4.0-runtime-variable-guide.md): 実行中に参照できる変数と、その扱い方
- [3系作品の変換ガイド](dsl-3.2-to-4.0-conversion-guide.md): 3系の台本を4.0のYAMLへ変換する手順
- [紙芝居DSL 4.0 リリース履歴](dsl-4.0-history.md): 版ごとの追加機能と変更点
- [DSL 4.0表層仕様](https://github.com/kubohiroya/turbowarp-kamishibai-app/blob/a68f8dc4d38b4609c8387192d3be0376963735e3/docs/design/dsl-4-surface.md): 4.0の規範的な作者向け構文
- [DSL 4.0 JSON Schema](https://github.com/kubohiroya/turbowarp-kamishibai-app/blob/a68f8dc4d38b4609c8387192d3be0376963735e3/schema/dsl-4.schema.json): 機械可読な構造仕様
- [DSL 4.0 include文の複数ファイル対応](https://github.com/kubohiroya/turbowarp-kamishibai-app/blob/a68f8dc4d38b4609c8387192d3be0376963735e3/docs/design/dsl-4-source-include-preview.md): include、transaction、有限上限、rollback
- [DSL 4.0 ポーズoverlay実装 Issue #624](https://github.com/kubohiroya/turbowarp-kamishibai-app/issues/624): Schema、TurboWarp Teachable Machine 1.12.0 composition API mapping、YAML opt-in、rollback
- [DSL 4.0総合fixture](https://github.com/kubohiroya/turbowarp-kamishibai-app/blob/a68f8dc4d38b4609c8387192d3be0376963735e3/test/fixtures/dsl4/valid/comprehensive.kamishibai.yaml): schemaと意味検証を通る総合例

## rc.39の音声再生

4.0.0-rc.39では、`audio`で停止状態の音声をIDへ準備し、`audioControl`で個別に再生・停止・一時停止・再開・シーク・音量・ミュート・速度を操作できます。再生時は`fadeIn`・`volume`・`fadeOut`、停止時は`fadeOut`を指定できます。音量は100が既定で0以上の有限数、100超は増幅です。

対応するブロックは次の2つです。空の追加入力は省略・継承を表します。

- `prepare audio [ID] from [SOURCE_TYPE] [SOURCE] fade in [FADEIN] seconds volume [VOLUME] % fade out [FADEOUT] seconds`
- `audio [ID] [OPERATION] value [VALUE] fade in [FADEIN] seconds volume [VOLUME] % fade out [FADEOUT] seconds`

旧BGM/SEの命令と寿命・crossfadeは維持します。scene単位の新しい音声IDと、sceneを跨ぐ旧BGMは寿命が異なるため、既存作品のBGMを一律に置換しません。詳細は[音声再生ガイド](dsl-4.0-audio-guide.md)を参照してください。

## 物語の反復と条件分岐（DSL 4.0 RC改訂）

App **4.0.0-rc.44以降のStandard**では、物語の有限反復・条件分岐・型付き参照を実験flagなしで利用できます。
宣言は`kamishibai: '4.0'`のままです。rc.43以前の配布物は対応しないため、台本・ベースSB3・CLIの対応版を揃えます。
[App #989](https://github.com/kubohiroya/turbowarp-kamishibai-app/issues/989)で標準配布へ昇格しました。
低水準APIの`dsl4NarrativeControl`は既定OFFを維持し、Standardは起動時固定でONにします。通常の4.0作品の意味は維持します。

[三人の訪問の公開ページ](https://kubohiroya.github.io/turbowarp-kamishibai-samples-three-visits/editions/app-4.0.74-afe1562/stories/three-visits/)から、
Web再生・ブロック台本SB3のダウンロード・TurboWarp-Plus-Editorでの編集を始められます。
現在の公開版は**4.0.1**です。CLIは[公開版を固定する手順](dsl-4.0-block-script-conversion-guide.md#migrate-embedded-yaml)で準備できます。同版のnpm公開状態は[4.0の入口](https://kubohiroya.github.io/turbowarp-kamishibai-docs/4.0/)で確認し、公開済みnpmを使う場合もSB3と版を揃えてください。
CLIは前記手順でローカル導入後、`npx --no-install turbowarp-kamishibai --help`で起動できます。
ベースSB3もCLIと同じ公開版へ揃えます。追加の`--narrative-control`は不要です。
安定版3.2系列の既存作品・導線は引き続き利用できます。

### 同じ展開と各回の違いを分ける

説話には、同じ訪問を繰り返し、人物の態度によって結末が少しずつ異なる構成があります。
共通の展開を`forEach.do`へ一度だけ書き、人物と態度を`items`の表で指定します。
次の例では`Narrator`と衣装をベース作品で用意します。

```yaml
kamishibai: '4.0'
controls:
  keymaps:
    production:
      Space: navigation.nextAction
assets:
  NarratorIdle: costume:Narrator
actors:
  Narrator: NarratorIdle
scenes:
  visits:
    - forEach:
        as: visit
        items:
          - {name: 長兄, kind: false}
          - {name: 次兄, kind: false}
          - {name: 末弟, kind: true}
        do:
          - Narrator.say: {text: {ref: visit.name}, seconds: 0}
          - if:
              condition: {ref: visit.kind}
              then:
                - Narrator.say: {text: 贈り物, seconds: 0}
              else:
                - Narrator.say: {text: 何もなし, seconds: 0}
```

台詞は「長兄 → 何もなし → 次兄 → 何もなし → 末弟 → 贈り物」の順です。
行の`kind`を変えると、共通の展開を複製せず各人物の結果を比較できます。
素材を含む完全な例は[Samplesの三人の訪問](https://github.com/kubohiroya/turbowarp-kamishibai-samples/tree/main/stories/three-visits)にあります。

### 3種類の囲みと参照

| 構造      | 書く内容                              | 再生時の意味                               |
| --------- | ------------------------------------- | ------------------------------------------ |
| `if`      | `condition`、`then`、省略可能な`else` | 到達時に一度判定し、選んだ側の後で合流する |
| `repeat`  | `times`、省略可能な`as`、`do`         | 固定の整数回だけ同じ展開を繰り返す         |
| `forEach` | `as`、`items`、`do`                   | 固定一覧の各行の値で共通の展開を再生する   |

`repeat: {times: 3, as: round, do: [{wait: {ref: round.number}}]}`は1秒・2秒・3秒と待ちます。
`round.index`は0から、`round.number`は1から始まります。
`{ref: visit.name}`は反復内だけで使える型付き・読み取り専用の値です。
任意のJavaScriptやScratch式としては実行しません。未知の列、型の不一致、重複するスコープはエラーです。

条件には真偽値、既存の条件式、真偽値の行参照を使えます。ブロックでは作品変数・比較・論理の専用入力も使えます。
例えば`{compare: {left: {variable: score}, operator: ">=", right: 2}}`です。
評価器は既存のRuntime Expressionを再利用します。

### ブロックで一覧を編集する

`if`は2つ、`repeat`と`forEach`は1つの囲みを持ちます。
一覧フォームでは列名・型・値、行の追加・削除・並べ替えを表で編集します。
編集中は下書きだけを変え、保存時に入力へ一度反映します。キャンセルは元の入力を保ちます。
列名を変えた場合は、その列を使う参照ブロックも更新してください。対応フォームのないホストはSchemaフォームを使います。

`useSection`は編集時に使う部分の採否です。再生時に判定する`if`とは区別します。
標準Scratchの「もし」「くりかえす」がそのまま台本として動く仕様にはなりません。
エラーの日本語ブロック名・ステージ／スプライト名と移動・強調表示から修正箇所へ戻ります。

### 上限・中断・切戻し

固定回数・一覧は最大1024、入れ子は最大16、列は最大32です。
通常のシーン1024／作品4096アクション上限には内部境界も含みます。
0回・空一覧は何も再生しませんが、その本体や`if`の未選択側も検証します。
未選択側の音声・入力を実行しません。素材の事前読み込みは両側を含みます。
反復中に`goto`、`branch`、入力で別シーンへ移ると残りの反復を終了します。暗黙には戻りません。
巻き戻しは回次と選択分岐を復元し、作品変数は既存方針どおり巻き戻しません。
停止・reloadは既存の中断と資源解放へ接続します。

対応Releaseからbuildした通常CLIの`validate-dsl4`、`author-block-dsl`、`export-block-dsl`、
`build-dsl4`、`preview-dsl4`で利用できます。明示的な`--no-narrative-control`は互換性の切り分け用です。
対応runnerのない物語制御構文を使う4.0作品は起動・出力を拒否します。rc.43以前のSB3へ新台本だけを移しても動きません。
切戻しはrc.43の台本・SB3・Docs／Samples導線を一式で戻します。新構文を残したままflagだけOFFにしません。
npmの公開・dist-tag変更と4系の正式安定版化は別の公開判断です。

正確な制限、位置復元、回帰・配布検証は[Appの仕様正本](https://github.com/kubohiroya/turbowarp-kamishibai-app/blob/main/docs/design/dsl-4-narrative-control.md)を参照してください。
無限反復、再帰、名前付き共通エピソードの呼出しは初期版の対象外です。

### 開発用4.1形式からの移行と対応版

4.1は公開系列として新設しません。以前の開発YAML・SB3の原本を保存し、必要なら旧開発ツールでYAMLを書き出します。
作業コピーの宣言を`kamishibai: '4.0'`へ直し、対応CLIの通常コマンドで検証し、対応runnerで別名のSB3を生成し直します。
新しいfrontendは旧4.1宣言を移行案内付きで拒否します。hatだけを直して旧runnerへ渡しても対応できません。
構造のSchemaはAppの`schema/dsl-4-narrative-control.schema.json`、通常命令は展開後に4.0 Schemaで検証します。

Standard配布は、Appの公開Releaseのcommitと固定SB3を正本に、SamplesのSB3／WebとDocsの参照を既存workflowで更新します。
公開ページの対応App版と生成記録を確認してください。安定版3.2系と開発版4.0 RC系の最新公開版を別々に案内します。
未公開mainを最新公開版と扱わず、npmが未公開でも同じ版のCLIをRelease tagからbuildできます。
構造Schemaは[公開スナップショット](https://kubohiroya.github.io/turbowarp-kamishibai-docs/4.0/schema/dsl-4-narrative-control.schema.json)で確認できます。
構造を解決・有限展開した後、通常命令を従来の4.0 Schemaで検証します。通常命令Schemaだけで未展開の物語構造を検証することはできません。
