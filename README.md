# mercari-auto-listing

商品写真とメモからメルカリ (https://jp.mercari.com) の出品下書きをワンショットで作成する Google Antigravity (agy) 用プラグインです.

外部プラグインや MCP サーバのセットアップは不要で, 普段使っている Google Chrome と Antigravity 標準の `/browser` 機能のみで動作します.

## インストール

```bash
agy plugin install https://github.com/jupemara/mecari-auto-listing
```

## 前提条件

- Google Chrome でメルカリ (https://jp.mercari.com) にログイン済みであること
- 普段の Chrome で `chrome://inspect/#remote-debugging` を開き, リモートデバッグを有効にしておくこと

## 使い方

チャット UI で `/browser` を先頭に付けて呼び出します. 商品写真を添付し, 商品名やメモを添えてください.

```text
/browser /mercari-auto-listing <商品名とメモ>
```

または:

```text
/browser mercari-auto-listing で <商品名とメモ> を出品して
```

## 主な動作

- 売り切れ (SOLD) 相場の中央値から価格を自動算出 (メモで価格指定がある場合はそれを優先)
- ガジェット等では公式画像と実物写真を組み合わせて表紙カードを生成
- 出品フォームを自動入力し, 下書きとして保存 ("出品する" ボタンは絶対に押しません)
- 初回実行時に過去出品のトンマナや配送設定を `references/user-preferences.md` に学習し, 2回目以降は高速化
