---
id: L2-013
title: L2-013
form: composition
visibility: public
spec_refs: ["§4.5（結合子）", "§4.3（nth）", "§3.5（束縛）", "§4.8（糖衣定義）"]
spec_head: v1.1.2
verified: impl
difficulty: 2
---

## 問題

「**毎月第 1・第 3 月曜**」（ごみ収集日の定番形）の本体式を書け（前提は wkst: Mon の @JP
のみ・データ不要）。

## 正答

```kairos
mondays = everyDay |> filter(d => weekday(d) == Mon)
(mondays |> within(month) |> nth(1)) | (mondays |> within(month) |> nth(3))
```

**判定基準**: 評価範囲 2026-09-01..2026-11-01 で 2026-09-07, 2026-09-21, 2026-10-05,
2026-10-19（別解可・束縛を使わない一本書きも可）。

## 解説

`nth` は序数を **1 つ**しか取らない（複数序数は言語の宿題）ので、「第 1 と第 3」は
**和 `|` で合成**するのが現行の正準形。月曜の列を束縛（`mondays = …`）してから 2 回使うと
重複が消えて読みやすい——束縛は式の整理に使ってよい（§3.5・§4.8。ただしラムダ変数を含む部分式の括り出しは除く——束縛右辺から呼び出し側のラムダ変数は見えない＝ADR-53・点依存の値は引数付き束縛で）。第 2・第 4 型
（隔週集金など）も同型で書ける。impl 実走検証済み（版は冒頭の spec_head）。

![L2-013 の図。2026 年 9 月と 10 月の暦。月曜を灰、第 1 と第 3 の月曜（9 月 7・21 日、10 月 5・19 日）を緑で示す](../assets/figures/L2-013-months.svg)

図の記法は、[図の読み方](../figures.md) を見る。

## 検証

```kairos
# eval: 2026-09-01..2026-11-01
premise JP {
  calendar-system: Gregorian
  tz: "Asia/Tokyo"
  wkst: Mon
}

@JP
mondays = everyDay |> filter(d => weekday(d) == Mon)
(mondays |> within(month) |> nth(1)) | (mondays |> within(month) |> nth(3))
```

```text
2026-09-07
2026-09-21
2026-10-05
2026-10-19
```
