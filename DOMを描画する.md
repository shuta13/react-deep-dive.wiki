まずはじめに DOM を描画出来るようにテンプレートを拡張していきましょう。

## `toy-react`

まずは `ToyReact.createElement` を実装します。 `createElement` 関数は以下のように受け取った引数に応じてオブジェクトを作成する関数です。

```js
const element = ToyReact.createElement('div', null, ToyReact.createElement('span', null));

/**
 * element = {
 *  type: 'div',
 *  props: {
 *    children: [
 *      { type: 'span', null, props: { children: [...] } }
 *    ]
 *  }
 * }
 */
```

生成されるオブジェクトのうち、`type` は HTML 要素を作成する際に `document.createElement` に渡す tagName です(`document.createElement('div')` のように使いますね！)。

`props` には JSX の全ての属性の key と value、また `children` が含まれます。`children` は配列で、React 要素の下の階層のオブジェクトが含まれています。

それでは以下のように `packages/toy-react/src/ToyReactElement.js` を変更してみましょう。

```js
'use strict';

function createTextElement(node) {
  return {
    type: 'TEXT_ELEMENT',
    props: {
      nodeValue: node,
      children: [],
    },
  };
}

export function createElement(type, config, ...children) {
  const props = {
    ...config,
    children: children.map((child) =>
      typeof child === 'object' ? child : createTextElement(child)
    ),
  };
  return {
    type,
    props,
  };
}

```

変更した箇所を見てみましょう。`createElement` は先に述べたように `type` と `props` のあるオブジェクトを返すようになりました。ここで急に現れた `createTextElement` について触れていきましょう。

`children` は React 要素の下の階層のオブジェクトが含まれているはずですが、これがただの文字列の場合、何かしらの方法で文字列を DOM に描画する必要があります。

そのために `createTextElement` 関数を用意し、`children` の各値がオブジェクトではなかった場合呼び出すようになっています。

本来の React では `children` が何もない場合や文字列だった場合、空の配列を作成や別のオブジェクトを生成するような処理は行われませんが、簡単のために今回はこういった形で進めていきます。

## `toy-react-dom`

次に `ToyReactDOM.render` を実装していきます。 `render` 関数は `createElement` で生成したオブジェクトを元に DOM ノードの作成や更新、削除を行います。

まずは DOM ノードを作成出来るように `packages/toy-react-dom/src/client/ToyReactDOMLegacy.js` を変更してみましょう。`createElement` は `type` と `props` のオブジェクトを返すので、`type` を使って DOM ノードの作成します。

これを実現する最も簡単な実装は以下の通りです。

```js
export function render(element, container) {
  const dom = document.createElement(element.type);
​
  container.appendChild(dom);
}

```

しかしこれでは `props.children` の各要素から DOM ノードを作成出来ていません。なので、`children` の各要素に対しても `render` を呼び出すような再帰関数になるように修正します。

```js
export function render(element, container) {
  const dom = document.createElement(element.type);

  element.props.children.forEach((child) => {
    render(child, dom)
  })
​
  container.appendChild(dom);
}

```

また `children` 以外の `props` を DOM ノードにマッピングするようにも修正する必要があります。完成した `render` 関数は以下の通りです。

```js
function isProperty(key) {
  return key !== 'children';
}

export function render(element, container) {
  const dom =
    element.type === 'TEXT_ELEMENT'
      ? document.createTextNode('')
      : document.createElement(element.type);

  Object.keys(element.props)
    .filter(isProperty)
    .forEach((name) => {
      dom[name] = element.props[name];
    });

  element.props.children.forEach((child) => {
    render(child, dom);
  });

  container.appendChild(dom);
}

```

ここまで行った後、確認のため counter-app を起動してみましょう(`yarn dev && yarn start` を行って下さい)。

「あれ、何も表示されないじゃん！」となると思います。一旦 `fixtures/counter-app/src/index.js` を開き、以下のように修正してみてください。

```js
'use strict';

const ToyReact = require('toy-react');
const ToyReactDOM = require('toy-react-dom');

// const { App } = require('./components/App');

ToyReactDOM.render(<h1>This is ToyReact!</h1>, document.getElementById('root'));
// ToyReactDOM.render(<App />, document.getElementById('root'));

```

これで再度ビルドを行いサーバーを立ち上げ直してみましょう。「This is ToyReact!」の文字がブラウザで見れればひとまず完了です！

> ※ 今は `<App />` を描画することが出来ませんが、ここは後々修正して動くようにします！

> ※※ 何度もビルドするのは煩わしいので、ターミナルをもう１つ開いて `yarn dev -w` をしておくと保存するごとにビルドが走るようになって良いです。

## `toy-react-reconciler`

DOM が描画出来たから一安心といきたいところですが、実はこの実装には大きな問題点があります。

気づいている方もいらっしゃると思いますが、`render` は自身を何度も呼び出す再帰関数です。もしネストの深い JSX を描画することになるとどうなるでしょうか...1度 `render` を呼び出してしまうと他の処理を長時間ブロックしてしまう可能性があります。

またユーザーの操作(入力など)の処理やアニメーションをスムーズに動かす処理を行うにも、このままでは DOM の描画が完了するまで待機する必要があります(即座に反映されないということです)。

ということでこの描画の処理をいくつかの単位に分けて、単位ごとに終了する度に他に実行する必要のある処理があれば描画を中断するように改良していきます。

---

[[ カウンターが動くようにする ]] へ続く