## GraphQLのスキーマを作りたい
- Backendリポジトリ
  - 最新のamplify情報を取得
    - amplify pullを実行
  - スキーマを作成
    - amplify/backend/api/backend/schema/{スキーマ名}.graphqlのような感じで作る
    - amplify pushを実行
      - amplifyに反映されます（GraphQLスキーマがAppSyncに作成される）
## FrontでGraphQLのAPIを叩きたい
- Frontendリポジトリ
  - 最新のamplify情報を取得
    - amplify pullを実行
  - amplifyの最新スキーマ情報からqueryやmutationを生成
    - amplify codegenを実行
      - /src/graphql/mutation.tsや/src/graphql/queries.tsが更新される
      - あとは、生成されたmutationファイルやqueriesファイルを使ってAPIを利用するだけ

## 参考
- https://docs.amplify.aws/lib/graphqlapi/getting-started/q/platform/js/