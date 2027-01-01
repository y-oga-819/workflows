# workflows

複数のリポジトリから呼ぶ、共通の GitHub Actions workflow を置く。

| workflow | すること |
|---|---|
| [`attach-screenshots.yml`](.github/workflows/attach-screenshots.yml) | CI で撮った写真を、PR の説明に貼る |

## 使う版

呼ぶ側は、コミットのハッシュで版を決める。ハッシュの中身はあとから変わらないので、ここを直しても、呼ぶ側の動きは変わらない。新しい版を使うときは、呼ぶ側のハッシュを書き換える。

## 写真を PR の説明に貼る

写真を撮る job のあとに、`attach` の job を足す。鍵(シークレット)は要らない。

```yaml
permissions:
  contents: read

jobs:
  shoot:
    runs-on: ubuntu-latest
    steps:
      # ここで画面を撮り、shots/ に PNG を置く
      - uses: actions/upload-artifact@v7
        with:
          name: screenshots
          path: shots/
          retention-days: 1

  attach:
    needs: shoot
    permissions:
      contents: write
      pull-requests: write
    uses: y-oga-819/workflows/.github/workflows/attach-screenshots.yml@64cfc4ff5fab91aca5d8c0dc9f53989600591d01 # 2026-12-30
    with:
      pr: 123 # 貼る先の PR。省くと、動かした PR に貼る
```

- 写真は「スクリーンショット」の見出しの下に入る。もう一度動かすと写真だけが入れ替わり、ほかの文は変わらない。
- ファイル名が写真の説明になり、名前の順に並ぶ。頭の番号は説明に出ない。
- `11_直す前_一覧.png` と `12_直したあと_一覧.png` のように、同じ画面の2枚を続けて並べると、1つの表で左右に並ぶ。片方しかないときは、もう片方に「写真なし」と出る。
- 名前が「直す前」「直したあと」で始まらない写真は、1枚で出る。
- 名前に使えるのは、文字、数字、`_`、`-` だけ。`_` は、説明では空白になる。
- 10枚、1枚10MBまで。10枚のときは `01_` のように桁をそろえる。
- `shoot` は PR のコードを動かすので、書き込む権限を渡さない。`attach` は、フォークの PR では動かない。

GitHub が2026年12月15日に始めたプレビュー機能を使っている。GitHub が変えると貼れなくなり、そのときは `attach` が失敗する。
