# 課題2.3: 基本的なPodを作成する

**1. Kubernetesで直接制御する最小単位がPodです。最小限のYAMLファイルを作成することで、Podを作成していきます。まず、現在のAPIオブジェクトとそのAPIGROUPのリストを取得します。値が表示されない場合は、SHORTNAMESと同様、存在しない可能性があります。PodsはAPIGROUPを宣言していないことに注意してください。現時点では、これは安定したv1グループの一部であることを示しています。**
```
student@cp:˜$ kubectl api-resources

NAME              SHORTNAMES APIVERSION NAMESPACED KIND
bindings                     v1         true       Binding
componentstatuses cs         v1         false      ComponentStatus
configmaps        cm         v1         true       ConfigMap
endpoints         ep         v1         true       Endpoints
.....
pods              po         v1         true       Pod
....

```
<br>

**2. 出力から、ほとんどが安定したオブジェクトを示す v1 であることがわかります。この情報をもとに、Pod に必要な他の 3 つのセクション、たとえば metadata、name、そして使用するコンテナイメージとコンテナの名前を宣言するspec を追加します。8 行
の YAML ファイルを作成することになります。ホワイトスペースとインデントが重要であり、タブは使わないでください。tarball にはbasic.yamlと、このファイルがどのようになるかを示すbasic-later.yamlがあります。インデントを把握するのに役立つこ
とでしょう。**
```
student@cp:˜$ vim basic.yaml
```

![chap2-1](/uploads/c1500b110cdc15cfeaf470691415d30f/chap2-1.png)

[basic.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter2/Labfiles/basic.yaml)
<br>


**3. 作成したYAMLファイルを使って、新しいポッドを作成します。**
```
student@cp:˜$ kubectl create -f basic.yaml

pod/basicpod created
```
<br>

**4. Podが作成されたことを確認し、describeサブコマンドで詳細を確認します。出力される他の値の中に、イメージとコンテナ名を見つけることができるはずです。**
```
student@cp:˜$ kubectl get pod

NAME     READY STATUS  RESTARTS AGE
basicpod 1/1   Running 0        23s
```
```
student@cp:˜$ kubectl describe pod basicpod

Name:       basicpod
Namespace:  default
Priority:   0
<output_omitted>

```
<br>

**5. ポッドをシャットダウンして、実行されなくなったことを確認します。**
```
student@cp:˜$ kubectl delete pod basicpod

pod "basicpod" deleted
```
```
student@cp:˜$ kubectl get pod

No resources found in default namespace.

```
<br>

**6. ここで、ポート 80 を公開するように Pod を設定します。この設定では、どのポートを開くかを決定するためにコンテナと対話することはありません。コンテナ内のプロセスが使用しているポート、この場合はウェブサーバーとしてのポート 80 を知る必要があります。ファイルの末尾にimage 定義のインデントに合わせる形で ports の 2 行追加します。**
```
student@cp:˜$ vim basic.yaml
```
![chap2-2](/uploads/209089a3f305ef6b368291a5e5d73ade/chap2-2.png)

[basic.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter2/Labfiles/basic-2.yaml)

<br>

**7. Pod を作成し、実行されていることを確認します。-o wide オプションを使用すると、Pod に割り当てられた内部 IP、スケジューラが使用するNOMINATED NODE、実験的な機能が有効かどうかを示すREADINESS GATES を確認できます。curl と Pod の IP アドレスを使用すると、デフォルトの nginx のウェルカム Web ページが表示されるはずです。**
```
student@cp:˜$ kubectl create -f basic.yaml

pod/basicpod created
```
```
student@cp:˜$ kubectl get pod -o wide

NAME     READY STATUS  RESTARTS AGE IP          NODE NOMINATED NODE READINESS GATES
basicpod 1/1   Running 0        9s  192.168.1.3 cp
<none>    <none>
```
```
student@cp:˜$ curl http://192.168.1.3

<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<output_omitted>
```
```
student@cp:˜$ kubectl delete pod basicpod

pod "basicpod" deleted

```
<br>

**8. ここで、クラスター内の他のノードや他の Pod に、Pod を公開するためのシンプルな Service を作成します。Service の YAMLは Pod と同じ 4 つのセクションを持ちますが、異なるspec の設定とselector の追加を行います。ここでも、ファイルを手入力する代わりに、tarball から例をコピーしてください。**
```
student@cp:˜$ vim basicservice.yaml
```
![chap2-3](/uploads/924d5b5995cfc2dc4bafeda524015f98/chap2-3.png)

[basicservice.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter2/Labfiles/basicservice.yaml)

<br>

**9. また、ポッドにラベルを追加し、サービスにセレクタを追加して、どのオブジェクトと通信すればよいかを知ることができるようにします。**
```
student@cp:˜$ vim basic.yaml

```
![chap2-4](/uploads/c8fb42307ef72f2ffbd59e0c81754f42/chap2-4.png)

[basic.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter2/Labfiles/basic-3.yaml)

<br>

**10. 新しいポッドとサービスを作成します。両方が作成されたことを確認します。出力の詳細については、後の章で学びます。**
```
student@cp:˜$ kubectl create -f basic.yaml

pod/basicpod created
```
```
student@cp:˜$ kubectl create -f basicservice.yaml

service/basicservice created
```
```
student@cp:˜$ kubectl get pod

NAME     READY STATUS  RESTARTS AGE
basicpod 1/1   Running 0        110s
```
```
student@cp:˜$ kubectl get svc

NAME         TYPE      CLUSTER-IP   EXTERNAL-IP PORT(S) AGE
basicservice ClusterIP 10.96.112.50 <none>      80/TCP  14s
kubernetes   ClusterIP 10.96.0.1    <none>      443/TCP 4h
```
<br>

**11. basicsサービスのCLUSTER-IPを使用して、Webサーバーへのアクセスをテストします。**
```
student@cp:˜$ curl http://10.96.112.50

<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<output_omitted>

```
<br>

**12. これから、この Service をクラスターの外にも公開することにします。Service を削除し、ファイルを編集してtype 宣言を追加します。**
```
student@cp:˜$ kubectl delete svc basicservice

service "basicservice" deleted
```
```
student@cp:˜$ vim basicservice.yaml

```
![chap2-5](/uploads/c092fe7a49f97b238ca0abdfa879e05e/chap2-5.png)

[basicservice.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter2/Labfiles/basicservice-2.yaml)

<br>

**13. サービスを再度作成します。TYPEとCLUSTER-IPが異なり、高番号のポートもあることに注意してください。**
```
student@cp:˜$ kubectl create -f basicservice.yaml

service/basicservice created
```
```
student@cp:˜$ kubectl get svc

NAME         TYPE      CLUSTER-IP     EXTERNAL-IP PORT(S)      AGE
basicservice NodePort  10.100.139.155 <none>      80:31514/TCP 3s
kubernetes   ClusterIP 10.96.0.1      <none>      443/TCP      47h
```
<br>

**14. ノードのパブリック IP アドレスとハイポートを使用して、Web サーバーへのアクセスをテストできるはずです。以下の例では、パブリック IP は ifconfig.ioへの curl によって表示されている 35.238.3.83 になります。環境によって IP は異なるでしょう。また、ハイポートもおそらく異なるはずです。GCE や AWS のノードからテストしても正常に動作しないことに注意してください。テストには、ローカルのターミナルやウェブブラウザを使用してください。**
```
student@cp:˜$ curl -4 ifconfig.io

35.238.3.83
```
```
local$ curl http://35.238.3.83:31514

<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<style>
<output_omitted>
```

以上

[Next](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter2/Lab2-4.md)


[Top](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31)

