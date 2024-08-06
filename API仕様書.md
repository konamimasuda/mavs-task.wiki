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

#### レスポンス情報
成功時
* ステータスコード：'201 Created'
* レスポンスボディ：
```json
{
  "id": "123",
  "title": "メモのタイトル",
  "content": "メモの本文",
  "createdAt": "2024-08-08T00:00:00Z",
  "updatedAt": "2024-08-08T00:00:00Z"
}
```
バリデーションエラー時
* ステータスコード：'400 Bad Request'
* レスポンスボディ：
```json
{
  "error": "Invalid input data",
  "message": "Either title or content is required."
}
```
サーバーエラー時
* ステータスコード：'503 Service Unavailable'
* レスポンスボディ：
```json
{
  "error": "Service Unavailable",
  "message": "The server is currently unavailable. Please try again later."
}
```

### ②メモの一覧取得
#### エンドポイント情報
* HTTPメソッド：'GET'
* URL：'/memos'

#### リクエスト情報
* リクエストヘッダー：'Accept: application/json'
* リクエストボディ：不要

#### レスポンス情報
成功時
* ステータスコード：'200 OK'
* レスポンスボディ：
```json
{
  "status": "success",
  "data": [
    {
      "id": "1",
      "title": "Sample Memo 1",
      "content": "This is the content of the 1st memo.",
      "createdAt": "2024-08-08T00:00:00Z",
      "updatedAt": "2024-08-08T00:00:00Z"
    },
    {
      "id": "2",
      "title": "Sample Memo 2",
      "content": "This is the content of the 2nd memo.",
      "createdAt": "2024-08-09T11:11:11Z",
      "updatedAt": "2024-08-09T11:11:11Z"
    }
  ],
}
```
エラー時
* ステータスコード：'400 Bad Request', '404 Not Found', '500 Internal Server Error'
* レスポンスボディ：
```json
```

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
