### 開発サーバ起動中に、データソースの更新を反映できるようにする

開発サーバ起動する
```
$ export ENABLE_GATSBY_REFRESH_ENDPOINT=1
$ npm run develop
```

データソースの更新を反映する
```
$ curl -X POST http://localhost:8000/__refresh
```