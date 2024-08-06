## API仕様書

## 概要
* APIの目的：メモの新規作成、保存済みメモ一覧表示、メモの編集、メモの削除を行うためのエンドポイントを提供する。
* ベースURL： api.example.com/v1/memos

## 認証
* ?

## 機能ごとの情報

### ①メモの新規作成
#### エンドポイント情報
* HTTPメソッド：'POST'
* URL：'/memos'

#### リクエスト情報
* リクエストヘッダー：'Content-Type: application/json'
* リクエストボディ：

```json
{
  "title": "メモのタイトル",
  "content": "メモの本文"
}
```

### ②メモの一覧取得
#### エンドポイント情報
* HTTPメソッド：'GET'
* URL：'/memos'

#### リクエスト情報
* リクエストヘッダー：'Accept: application/json'
* リクエストボディ：不要

### ③メモの編集
#### エンドポイント情報
* HTTPメソッド：'PATCH'
* URL：'/memos/{id}'

#### リクエスト情報
* リクエストヘッダー：'Content-Type: application/json'
* リクエストボディ：

```json
{
  "title": "更新後のメモのタイトル",
  "content": "更新後のメモの本文"
}
```

### ④メモの削除
#### エンドポイント情報
* HTTPメソッド：'DELETE'
* URL：'/memos/{id}'

#### リクエスト情報
* リクエストヘッダー：不要
* リクエストボディ：不要
