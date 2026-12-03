# GUI と拡張

## 用途から探す

- メインメニューのボタンや行数を変更したい → Spigot の `gui.yml` を編集します。
- 外部プラグインのデータから統計進捗を読み込みたい → Bukkit Services に `StatProvider` を登録します。
- 外部データを更新した後、再参加なしで実績を反映したい → `ProgressUpdatedEvent` を呼び出します。
- 実績解除を受け取って処理したい → Spigot の `AchievementUnlockedEvent` などの API イベントを利用します。

## GUI の設定

メインメニューのレイアウトは各 Spigot サーバーの `plugins/AzisabaAchievements/gui.yml` で設定します。ファイルがない場合は既定ファイルが作成されます。変更を反映するには `/achievements reloadgui` を実行します。設定の読み込みに失敗した場合はエラーになり、直前のレイアウトが維持されます。

基本構造の例です。

```yaml
main-menu:
  rows: 3
  filler: BLACK_STAINED_GLASS_PANE
  player-head-slot: 22
  buttons:
    general:
      slot: 10
      item: DIRT
      type: category
      category: general
      name:
        ja: "&a全般"
        en: "&aGeneral"
    legacy:
      slot: 23
      item: DIAMOND_BLOCK
      type: legacy
      name:
        ja: "&a古い実績"
        en: "&aLegacy Achievements"
```

- `rows` は 1〜6。スロット番号は 0 始まりです。
- `filler` は空き枠に使う Material 名です。`AIR` を指定すると空欄になります。
- `player-head-slot` はポイント表示用プレイヤー頭の位置です。`-1` で非表示にできます。
- ボタンの `slot` と `item` は必須です。`type` は `category`（省略時の既定値）または `legacy` です。
- `category` は `type: category` のボタンが表示する実績カテゴリです。省略するとボタン ID が使われます。カテゴリ実績は `azisaba:<category>/` で始まるキーに対応します。期間限定実績もカテゴリ内に表示されますが、開催前は隠されます。
- `legacy` は `UNOBTAINABLE` フラグ付きの実績を表示します。
- `name` と `lore` は全言語共通の文字列、または `ja`・`en` などのロケール別マップにできます。色には `&` のカラーコードが使えます。`lore` の複数行には改行を使います。名前を省略すると `messages_*.yml` の `gui.achievementMainScreen.<id>.title` が使われます。
- ボタンのスロット同士、およびポイント表示スロットとの重複はできません。範囲外スロットや無効な Material を指定すると設定が拒否されます。
- 旧 `seasonal` ボタン種別は削除済みです。期間限定実績は統計の期間を設定し、通常のカテゴリ内で表示してください。

## 外部統計プロバイダー

既定では、組み込み `StatProvider` が統計値をデータベースに保存します。このプロバイダーの優先度は `Lowest` です。別の場所で統計を管理したい場合は Bukkit Services にプロバイダーを登録し、`provides(stat)` で担当する統計を限定します。各統計は、担当を宣言するプロバイダーのうち優先度が最も高いものが扱います。

```java
Bukkit.getServicesManager().register(
        StatProvider.class,
        provider,
        plugin,
        ServicePriority.Normal
);
```

イベント統計だけを外部管理にする例です。

```java
@Override
public boolean provides(@NotNull StatData stat) {
    return stat.getKey().namespace().equals("event");
}
```

`getStats(uuid)` は統計キーをキーとする値の map を返します。記録がない統計は map から省略してください。特に `MIN` では「未記録」と 0 は異なります。担当外の統計値は無視されます。外部側で更新操作も受ける場合は `updateStat` を実装します。期間外の統計については、このメソッドは呼び出されません。

外部プロバイダーが値を変更した後にイベントを呼び出すと、再参加なしで進捗同期と GUI の更新を促せます。

```java
new ProgressUpdatedEvent(player.getUniqueId()).callEvent();
```

実績条件の評価と期間判定は AzisabaAchievements 側で行われます。外部プロバイダーの読み込み・更新実装では、担当統計の値の整合性と保存を管理してください。