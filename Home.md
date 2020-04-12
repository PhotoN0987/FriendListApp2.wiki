# TypeScript環境構築

## TypeScriptコンパイル環境

1. テンプレートフォルダをダウンロードして解凍
2. フォルダの直下に移動

下記コマンド実行
```bash
# 環境構築
npm init
npm install --save-dev typescript
```

distフォルダに以下のindex.htmlを作成

```html
<!DOCTYPE html>
<html lang="ja">

<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>
</head>

<body>
</body>

<script src="index.js"></script>

</html>
```

srcフォルダにindex.tsを作成

```ts
class HelloWorld
{
    constructor(public displayText : string) {}

    greet()
    {
        return this.displayText;    
    }
}

var helloWorld = new HelloWorld("HelloWorld");
document.body.innerHTML = helloWorld.greet();
```

下記コマンドを実行して、index.jsが作成されたらOK

```bash
./node_modules/.bin/tsc src/index.ts
```

作成されたindex.jsをdistフォルダに移動して、動作を確認してみよう。

## WebPackによるモジュール化&自動コンパイル環境

```bash
npm install ts-loader webpack webpack-cli --save-dev
```

package.jsonの以下の部分を書き換える

```json:package.json
...

"scripts": {
  "build": "webpack",
  "watch": "webpack -w"
},
"private": true

...

```

下記のコマンドを実行後、ファイルを変更して上書き保存して、index.jsがコンパイルされることを確認しよう

```bash
npm run watch

# 終了するときは「control+C」キー（Macの場合）
```

