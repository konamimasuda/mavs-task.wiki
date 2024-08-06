## API仕様書

## 概要
* APIの目的：メモの新規作成、保存済みメモ一覧表示、メモの編集、メモの削除を行うためのエンドポイントを提供する。
* ベースURL： api.example.com/v1/memos

## 認証
* ?

## エンドポイント
### ①メモの新規作成
* HTTPメソッド：'POST'
* URL：'/memos'


### ②メモの一覧取得
* HTTPメソッド：'GET'
* URL：'/memos'


### ③メモの編集
* HTTPメソッド：'PUT'
* URL：'/memos/{id}'


### ④メモの削除
* HTTPメソッド：'DELETE'
* URL：'/memos/{id}'
