## RESTful な方針で設計する

* 動作は HTTP Verbs で区別
    * 参考: https://developer.github.com/v3/#http-verbs
* POST や PATCH の失敗はステータスコードで表す
    * 「入力された値に不備があり、受け付けられなかった場合」などは `422 Unprocessable Entity` を返す

## リスト系の API からのレスポンス

リソースのみを含むレスポンスにする
```json
[
  {
    "id": 1
  },
  {
    "id": 2
  },
]
```

以下のようにメタ情報は含まないようにしたい。
```json
{
  "prevPage": 1,
  "nextPage": 3,
  "total": 100,
  "objects": [
    {
      "id": 1
    },
    {
      "id": 2
    },
  ]
}
```

メタ情報はレスポンスヘッダに入れる (どんな風に入れるかは検討。大きくないなら JSON で入れてもいいかもしれない)
```
Link: <https://api.bitkids.com/resource?page=2>; rel="next", <https://api.bitkids.com/resource?page=5>; rel="last"
X-Object-Count: 100
```

## 同じURLからのレスポンスはユーザー毎には変わらない (ユニーク)

* `/questions/1` という URL があった時、どのユーザーが見てもレスポンスは同じ
  * 「見える/見えない」の違いはある

例えば以下のようなことはしない。

* クライアント1へのレスポンス
```json
{
  "secret_column": "my secret data"
}
```

* クライアント2へのレスポンス
```json
{
  "secret_column": null
}
```

## 関連するリソースは、関連先が1つ (1, 0..1) なら積極的に含む、複数なら含まない (*, 1..*)

* 回答 (answer) のリソースは含まない
    * 回答の数は、場合によっては必要に応じて含むかもしれない

```json
{
  "student": {
    "name": "A Student",
  },
  "answers_count": 10,
}
```

## エラー時のレスポンス

* GitHub の API の方針が良さそう https://developer.github.com/v3/#client-errors

## やらないこと

### バージョン番号をパスに入れたりはしない

* `/v1/questions` のような形はとらない
  * 必要になったらリクエストヘッダで `X-Api-Version: 1` するなどを考える