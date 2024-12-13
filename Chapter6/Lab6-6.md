# 課題6.6: 出題範囲の確認

**重要**  
本確認に含まれる元となるページや内容は、常に変更される可能性があります。最新の情報をあなたの責任を以て確認してください。

カリキュラム概要にある CKAD の出題範囲リストを再確認し、この章で取り上げたトピックの参考にしてください。

- 認証、認可、アドミッションコントロールについて理解する。
- Secret を作成、使用する
- ServiceAccount を理解する
- セキュリティコンテキストを理解する
- NetworkPolicy の基本を理解する
。

まず、必要なファイルやプロセスをすべて理解することに集中しましょう。必要な YAML サンプルのブックマークがあり、各ステップを素早く完了し、各オブジェクトが適切に実行されていることを確認できるまで、復習を繰り返します。

1.	nginx イメージを使用する新しい Deployment を作成します。
2.	新しく作成した Deployment を公開するために、新しい LoadBalancer Service を作成し、動作することをテストします。
3.	netblock という新しい NetworkPolicy を作成し、この Deployment 内の Pod のみへのすべてのトラフィックをブロックします。す
べての Deployment へのトラフィックがブロックされることをテストします。
4.	ポート 80 のみで Pod へのトラフィックを許可するように、netblock のポリシーを更新します。デフォルトの nginx ウェブページにアクセスできることをテストします。
5.	security-review1.yamlファイルを見つけて使用し、Pod を作成します。  
student@cp:〜$ kubectl create -f security-review1.yaml

6.	Pod のステータスを表示します。
7.	以下のコマンドを使用して、Pod の問題の原因を突き止めます。  
student@cp:〜$ kubectl get pod securityreview  
student@cp:〜$ kubectl describe pod securityreview  
student@cp:〜$ kubectl logs securityreview  

8.	エラーを発見したら、コンテナにログインして、nginx ユーザーの適切な ID を見つけます。
9.	yaml を編集し、Pod がエラーなく実行されるように Pod を再作成します。
10.	securityaccount という新しいServiceAccount を作成します。
11.	secrole という名前の ClusterRole を作成し、すべての apiGroups の Pod の作成、削除、リスト表示のみを許可するようにします。
12.	ServiceAccount に clusterRole をバインドします。
13.	securityaccount の token を探します。/tmp/securitytoken というファイルを作成します。token: の値が等しい、eyJh で始まり数行に及ぶ長い文字列だけを入れます。その文字列だけがファイル内に存在するように注意しましょう。
14.	この復習の中で追加したリソースを削除します。

<br>
以上
<br>

[Top](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31)
