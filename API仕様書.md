## API仕様書

## 概要
* APIの目的：メモの新規作成、保存済みメモ一覧表示、メモの編集、メモの削除を行うためのエンドポイントを提供する。
* ベースURL： api.example.com/v1/memos

## 認証
* JWT認証を使用する。

## 機能ごとの情報

### ①メモの新規作成
#### エンドポイント情報
* HTTPメソッド：'POST'
* URL：'/createArticle'

#### リクエスト情報
* リクエストヘッダー：
- **Content-Type**: `application/json`
- **Authorization**: `<Token>`
  - 認証に使用するトークンを指定する。`<Token>`は、サーバーから発行されたJWTの認証トークンに置き換える。
* リクエストボディ：

```json
{
  "title": "Memo title",
  "content": "Memo contents"
  "author_id": "Author's id"
}
```

#### レスポンス情報
成功時
* ステータスコード：'200 Created'
* レスポンスボディ：
```json
{
  "id": "123",
  "title": "Memo title",
  "content": "Memo contents",
  "authorId": "1",
  "createdAt": "2024-08-08T00:00:00Z",
  "updatedAt": "2024-08-08T00:00:00Z"
}
```
バリデーションエラー時
* ステータスコード：'400 Bad Request'
* レスポンスボディ：
```json
{
  "status": "error",
  "message": "Invalid data provided. The input data does not meet the required format or constraints. Please ensure that all required fields are correctly filled and adhere to the specified rules."
}

```
サーバーエラー時
* ステータスコード：'500 Internal Server Error'
* レスポンスボディ：

```json
{
  "status": "error",
  "message": "An internal server error occurred. Please try again later."
}
```

### ②メモの一覧取得
#### エンドポイント情報
* HTTPメソッド：'GET'
* URL：'/getArticleList'

#### リクエスト情報
* リクエストヘッダー：
- **Accept**: `application/json`
- **Authorization**: `<Token>`
  - 認証に使用するトークンを指定する。`<Token>`は、サーバーから発行されたJWTの認証トークンに置き換える。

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
      "authorId": "1",
      "createdAt": "2024-08-08T00:00:00Z",
      "updatedAt": "2024-08-08T00:00:00Z"
    },
    {
      "id": "2",
      "title": "Sample Memo 2",
      "content": "This is the content of the 2nd memo.",
      "authorId": "1",
      "createdAt": "2024-08-09T11:11:11Z",
      "updatedAt": "2024-08-09T11:11:11Z"
    }
  ],
}
```

リクエストエラー時
* ステータスコード：'400 Bad Request'
* レスポンスボディ：

```json
{
  "status": "error",
  "message": "There was an issue with the request. Please verify the data and try again."
}
```

サーバーエラー時
* ステータスコード：'500 Internal Server Error'
* レスポンスボディ：
```json
{
  "status": "error",
  "message": "An internal server error occurred. Please try again later."
}
```

### ③特定のメモ1件の情報取得
#### エンドポイント情報
* HTTPメソッド：'GET'
* URL：'/getArticle'

#### リクエスト情報
* リクエストヘッダー：
- **Content-Type**: `application/json`
- **Authorization**: `<Token>`
  - 認証に使用するトークンを指定する。`<Token>`は、サーバーから発行されたJWTの認証トークンに置き換える。

* リクエストボディ：不要

#### レスポンス情報
成功時
* ステータスコード：'200 OK'
* レスポンスボディ：
```json
{
  "status": "success",
  "data": {
      "id": "1",
      "title": "Sample Memo 1",
      "content": "This is the content of the 1st memo.",
      "authorId": "1",
      "createdAt": "2024-08-08T00:00:00Z",
      "updatedAt": "2024-08-08T00:00:00Z"
  }
}
```

リクエストエラー時
* ステータスコード：'400 Bad Request'
* レスポンスボディ：

```json
{
  "status": "error",
  "message": "There was an issue with the request. Please verify the data and try again."
}
```

サーバーエラー時
* ステータスコード：'500 Internal Server Error'
* レスポンスボディ：
```json
{
  "status": "error",
  "message": "An internal server error occurred. Please try again later."
}
```

### ④メモの編集
#### エンドポイント情報
* HTTPメソッド：'PUT'
* URL：'/updateArticle'

#### リクエスト情報
* リクエストヘッダー：
- **Content-Type**: `application/json`
- **Authorization**: `Bearer <Token>`
  - 認証に使用するトークンを指定する。`<Token>`は、サーバーから発行されたJWTの認証トークンに置き換える。

* リクエストボディ：

```json
{
  "title": "Updated memo title",
  "content": "Updated memo contents",
  "updatedAt": "2024-08-08T11:11:11Z",
}
```

#### レスポンス情報
成功時
* ステータスコード：'200 OK'
* レスポンスボディ：
```json
{
  "status": "success",
  "message": "Memo updated successfully.",
  "data": {
    "id": "1",
    "title": "Updated memo title",
    "content": "Updated memo contents",
    "authorId": "1",
    "createdAt": "2024-08-08T00:00:00Z",
    "updatedAt": "2024-08-08T11:11:11Z"
  }
}
```

バリデーションエラー時
* ステータスコード：'400 Bad Request'
* レスポンスボディ：

```json
{
  "status": "error",
  "message": "Invalid data provided. The input data does not meet the required format or constraints. Please ensure that all required fields are correctly filled and adhere to the specified rules."
}
```

サーバーエラー時
* ステータスコード：'500 Internal Server Error'
* レスポンスボディ：

```json
{
  "status": "error",
  "message": "An internal server error occurred. Please try again later."
}
```

### ⑤メモの削除
#### エンドポイント情報
* HTTPメソッド：'DELETE'
* URL：'/deleteArticle'

#### リクエスト情報
* リクエストヘッダー：
- **Authorization**: `<Token>`
  - 認証に使用するトークンを指定する。`<Token>`は、サーバーから発行されたJWTの認証トークンに置き換える。
* リクエストボディ：不要

#### レスポンス情報
成功時
* ステータスコード：'204 No Content'
* レスポンスボディ： {} (空の状態で、情報を含まない)

リクエストエラー時
* ステータスコード：'400 Bad Request'
* レスポンスボディ：

```json
{
  "status": "error",
  "message": "There was an issue with the request. Please verify the data and try again."
}
```

サーバーエラー時
* ステータスコード：'500 Internal Server Error'
* レスポンスボディ：

```json
{
  "status": "error",
  "message": "An internal server error occurred. Please try again later."
}