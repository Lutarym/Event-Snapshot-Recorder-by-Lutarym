# Event Snapshot Recorder by Lutarym

[English](README.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · **日本語**

ドアベルが押されるたびに記録し、カメラのスナップショットを撮影して、設定した日数が過ぎるとスナップショットを削除する Home Assistant の統合です。

[Doorbell Camera Card by Lutarym](https://github.com/Lutarym/Doorbell-Camera-by-Lutarym) のバックエンドとして動作します。

## 機能

- ドアベルが押されるたびに記録します（押したときだけ。離したときは対象外）
- 押されるたびにカメラのスナップショットを撮影します
- スナップショットは設定した日数が過ぎると自動で削除されます
- 呼び出しの記録は、レコーダーの設定に関係なく1年間保存されます
- スナップショットは `www` フォルダーの外に保存され、ログインしたユーザーだけが見られます
- セットアップとオプションはすべて UI で設定でき、ドイツ語、英語、フランス語、日本語に対応しています

## インストール

### HACS（カスタムリポジトリ）

1. Home Assistant で HACS を開きます。
2. メニュー（右上の3つの点）を開き、**カスタムリポジトリ** を選びます。
3. このリポジトリの URL を追加し、タイプに **統合** を選びます。
4. **Event Snapshot Recorder by Lutarym** を検索してダウンロードします。
5. Home Assistant を再起動します。

### 手動

1. `custom_components/lutarym_event_snapshot_recorder` を `/config/custom_components/` にコピーします。
2. Home Assistant を再起動します。

## セットアップ

1. **設定 > デバイスとサービス > 統合を追加** を開きます。
2. **Event Snapshot Recorder by Lutarym** を検索します。
3. ドアベルのエンティティ、カメラのエンティティ、スナップショットの保存日数を選びます。

カメラと保存日数は、後から統合の **設定** で変更できます。

## 保存場所

- スナップショット: `/config/lutarym_event_snapshot_recorder/<entry_id>/`
- 呼び出しの記録: `/config/.storage/lutarym_event_snapshot_recorder.<entry_id>`

統合を削除すると、すべてのスナップショットと呼び出しの記録も削除されます。

## 補足

- `binary_sensor` などのエンティティでは、`on` への変化だけを呼び出しとして数えます。
- `event` エンティティでは、新しいイベントごとに呼び出しとして数えます。
- 期限切れのスナップショットは1時間ごと、および保存日数を変更した直後に削除されます。

## ライセンス

GNU General Public License v3.0 (GPL-3.0)。[LICENSE](LICENSE) を参照してください。
