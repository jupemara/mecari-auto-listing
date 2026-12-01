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
