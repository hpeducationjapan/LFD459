# 課題6.6: ドメインレビュー

**非常に重要**  
このレビューのソースページや内容は、いつでも変更される可能性があります。その場合は、お客様の責任において最新の情報をご確認ください。

カリキュラムの概要にあるCKADのドメインリストを再確認し、この章で取り上げたトピックのいくつかを見つける。

- 認証、認可、アドミッション・コントロールについて理解する。
- シークレットを作成・消費する
- ServiceAccountを理解する
- SecurityContextsを理解する
- NetworkPoliciesの基本的な理解を示す
。

まず、必要なファイルやプロセスをすべて理解することに集中しましょう。必要なYAMLサンプルのブックマークがあり、各ステップを素早く完了し、各オブジェクトが適切に実行されていることを確認できるまで、レビューを繰り返します。

1.	nginx イメージを使用する新しいデプロイメントを作成します。
2.	新しく作成したデプロイメントを公開するために、新しい LoadBalancer サービスを作成します。それが動作することをテストします。
3.	netblockという新しいNetworkPolicyを作成し、このデプロイメント内のPodのみへのすべてのトラフィックをブロックします。すべてのトラフィックがデプロイメントにブロックされることをテストします。
4.	ポート 80 でのみポッドへのトラフィックを許可するように netblock ポリシーを更新します。デフォルトのnginxウェブページにアクセスできることをテストします。
5.	security-review1.yamlファイルを見つけて使用し、Podを作成します。  
student@cp:〜$ kubectl create -f security-review1.yaml

6.	ポッドのステータスを表示します。
7.	以下のコマンドを使用して、ポッドに問題がある原因を突き止めます。  
student@cp:〜$ kubectl get pod securityreview  
student@cp:〜$ kubectl describe pod securityreview  
student@cp:〜$ kubectl logs securityreview

8.	エラーを発見したら、コンテナにログインして、nginxユーザーの適切なIDを見つけます。
9.	yamlを編集し、Podがエラーなく実行されるようにPodを再作成します。
10.	securityaccountという新しいserviceAccountを作成します。
11.	secroleという名前のClusterRoleを作成し、すべてのapiGroupsのPodの作成、削除、リスト表示のみを許可するようにします。
12.	serviceAccountにclusterRoleをバインドします。
13.	securityaccountのtokenを探します。tmp/securitytokenというファイルを作成します。token:の値が等しい、eyJhで始まり数行に及ぶ長い文字列だけを入れる。その文字列だけがファイル内に存在するように注意する。
14.	このレビュー中に追加したリソースを削除する

<br>
以上
<br>
[Top](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.26)
