---
title: The Bazaar ヘルパー
tagline: The Bazaar で今なにを選べばよいかを教えてくれるおすすめツール
repository: Kyeongrok/the-bazaar-helper
banner: /assets/images/bazaar-advisor.jpg
banner_position: center top
order: 4
downloads:
  - match: '^BazaarHelper-win-Setup\.exe$'
    label: ⬇ インストール
    sub: インストーラー版 · 自動アップデート（推奨）
    primary: true
  - match: '^BazaarAdvisor-v[\d.]+-win-x64\.exe$'
    label: 単体の実行ファイル
    sub: インストールせずに起動
---

## 概要

**The Bazaar** のプレイ中に、今のショップや選択肢から何を選べばよいかを教えてくれる Windows アプリです。
ゲーム内のプラグインが現在の状況をアプリに渡し、ビルドガイドと戦闘計算をもとにおすすめを表示します。

<img class="screenshot" src="{{ '/assets/images/bazaar-advisor.jpg' | relative_url }}" alt="The Bazaar ヘルパーの画面">

## 機能

- **ショップ · スキル · イベントのおすすめ** — 今選べるものに順位を付け、理由を表示
- **目標ビルドの判定** — 持っているカードからどのビルドが有力か、主要アイテムがどれだけ揃ったかを表示
- **配置のおすすめと戦闘シミュレーション** — カードデータで戦闘を計算し、より良い配置を提案
- **敗北の振り返り** — 負けた戦闘で勝てる組み合わせがあったかを確認
- **ゲーム内ショートカットキー** — キーひとつで選択肢やおすすめ1位を選択
- **表示言語** — 韓国語、英語（日本語には未対応）

ビルドガイドは **Mak** と **Karnok** の2人のヒーローについて、それぞれ5種類を収録しています。

## インストール方法

1. [BepInEx 5](https://github.com/BepInEx/BepInEx/releases) を The Bazaar のゲームフォルダーにインストールします。
2. インストーラー版または単体の実行ファイルをダウンロードして実行します。
3. ゲームを終了した状態で、左上の ⚙ から**プラグインのインストール**（英語表示では Install plugin）を押します。
4. ゲームを起動してランを始めると、おすすめが表示されます。

## 注意

- 個人が作った非公式ツールで、ゲームの開発元とは関係ありません。
- ゲーム内のショートカットキーやボタンを押すと、そのたびにプラグインがカードの選択や購入を代わりに行います。ゲームの利用規約に反する可能性があるため、ご確認のうえお使いください。

## 動作環境

- Windows 10 / 11（64ビット）
- The Bazaar（Steam）
- BepInEx 5
