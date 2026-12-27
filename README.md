# rbd sample league

[Ready by Daylight (rbd)](https://ready-by-daylight.shena47.workers.dev) が提供する、*Dead by Daylight* の競技バランシングのサンプルです。rbd はこのレポジトリを GitHub 連携で読み込んで公開します。

A sample competitive ruleset for *Dead by Daylight*, provided by Ready by Daylight (rbd), which publishes it from this repository through GitHub sync.

## 出典 / Source

このルールは、公開されている **DBD League (DBDL) S11** のルールを引用し、改変したものです。DBD League の公式ルールではなく、同リーグが監修・承認したものでもありません。

These rules are adapted, with changes, from the public rules of **DBD League (DBDL) S11**. They are not that league's official rules, and the league has not reviewed or endorsed them.

## ファイル / Files

| Path | 内容 |
| --- | --- |
| `manifest.yaml` | 名称、説明、カタログのバージョン、公開範囲 |
| `pool.yaml` | 使用するキラーやアイテムなど |
| `general.yaml` | 全試合共通の制限 |
| `groups/` | ティアの割り当てとティアごとの制限 |
| `killers/` | キラーごとのマップ、アドオン、パークの制限 |
| `changelog/` | 更新履歴 |

書式は [balancing schema](https://github.com/shenapse/ready-by-daylight/blob/main/docs/balancing-schema.md) を参照してください。

## ライセンス / License

[MIT](LICENSE)

This is an unofficial fan project. It is not affiliated with, endorsed or sponsored by Behaviour Interactive Inc. *Dead by Daylight* and its names belong to Behaviour Interactive Inc. and their respective owners, and the MIT license does not cover them.
