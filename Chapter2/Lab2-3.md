# 課題2.3: 基本的なポッドを作成する

**1. Kubernetesで直接制御する最小単位がPodです。最小限のYAMLファイルを作成することで、Podを作成していきます。まず、現在のAPIオブジェクトとそのAPIGROUPのリストを取得します。値が表示されない場合は、SHORTNAMESと同様、存在しない可能性があります。PodsはAPIGROUPを宣言していないことに注意してください。現時点では、これは安定したv1グループの一部であることを示しています。**
```
student@cp:˜$ kubectl api-resources

NAME SHORTNAMES APIVERSION NAMESPACED KIND
bindings v1 true Binding
componentstatuses cs v1 false ComponentStatus
configmaps cm v1 true ConfigMap
endpoints ep v1 true Endpoints
.....
pods po v1 true Pod
....

```
<br>

**2. 出力から、ほとんどが安定したオブジェクトを示すv1であることがわかります。この情報をもとに、Podに必要な他の3つのセクション、たとえばメタデータ、名前、そして使用するコンテナイメージとコンテナの名前を宣言するスペックを追加します。8行のYAMLファイルを作成します。ホワイトスペースとインデントが重要です。Tabsは使わないでください。tarballにはbasic.yamlと、このファイルがどのようになるかを示すbasic-later.yamlがあり、インデントを把握するのに役立つことがあります。**

![chap2-1](/uploads/c1500b110cdc15cfeaf470691415d30f/chap2-1.png)

[basic.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.26/-/blob/main/Chapter2/Labfiles/basic.yaml)
<br>


**3. 最近作成したYAMLファイルを使って、新しいポッドを作成します。**
```
student@cp:˜$ kubectl create -f basic.yaml

pod/basicpod created
```
<br>

**4. Podが作成されたことを確認し、describeサブコマンドで詳細を確認します。出力される他の値の中に、イメージとコンテナ名を見つけることができるはずです。**
```
student@cp:˜$ kubectl get pod

NAME READY STATUS RESTARTS AGE
basicpod 1/1 Running 0 23s


student@cp:˜$ kubectl describe pod basicpod

Name: basicpod
Namespace: default
Priority: 0
<output_omitted>

```
<br>

**5. ポッドをシャットダウンして、実行されなくなったことを確認します。**
```
student@cp:˜$ kubectl delete pod basicpod

pod "basicpod" deleted

student@cp:˜$ kubectl get pod

No resources found in default namespace.

```
<br>

**6. ここで、ポート80を公開するようにPodを構成します。この構成では、どのポートを開くかを決定するためにコンテナと対話することはありません。コンテナ内のプロセスが使用しているポート、この場合はウェブサーバーとしてのポート80を知る必要があります。ファイルの末尾に2行追加します。インデントと画像宣言を並べます。**
```
student@cp:˜$ vim basic.yaml
```
![chap2-2](/uploads/209089a3f305ef6b368291a5e5d73ade/chap2-2.png)

[basic.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.26/-/blob/main/Chapter2/Labfiles/basic-2.yaml)

<br>

**7. Podを作成し、実行されていることを確認します。o wideオプションを使用すると、Podに割り当てられた内部IP、スケジューラが使用するNOMINATED NODE、実験的な機能が有効かどうかを示すREADINESS GATESを確認できます。curlとポッドのIPアドレスを使用すると、デフォルトのnginxのウェルカムWebページが表示されるはずです。**
```
student@cp:˜$ kubectl create -f basic.yaml

pod/basicpod created

student@cp:˜$ kubectl get pod -o wide

NAME READY STATUS RESTARTS AGE IP NODE
NOMINATED NODE READINESS GATES
basicpod 1/1 Running 0 9s 192.168.1.3 cp
<none> <none>

student@cp:˜$ curl http://192.168.1.3

<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<output_omitted>

student@cp:˜$ kubectl delete pod basicpod

pod "basicpod" deleted

```
<br>

**8. ここで、クラスタ内の他のノードやポッドにポッドを公開するためのシンプルなサービスを作成することにします。サービスのYAMLはポッドと同じ4つのセクションを持ちますが、異なる仕様の設定とセレクタの追加を行います。ここでも、ファイルを手入力する代わりに、tarballから例をコピーしてください。**
```
student@cp:˜$ vim basicservice.yaml
```
![chap2-3](/uploads/924d5b5995cfc2dc4bafeda524015f98/chap2-3.png)

[basicservice.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.26/-/blob/main/Chapter2/Labfiles/basicservice.yaml)

<br>

**9. また、ポッドにラベルを追加し、サービスにセレクタを追加して、どのオブジェクトと通信すればよいかを知ることができるようにする予定です。**
```
student@cp:˜$ vim basic.yaml

```
![chap2-4](/uploads/c8fb42307ef72f2ffbd59e0c81754f42/chap2-4.png)

[basic.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.26/-/blob/main/Chapter2/Labfiles/basic-3.yaml)

<br>

**10. 新しいポッドとサービスを作成します。両方が作成されたことを確認します。出力の詳細については、後の章で学びます。**
```
student@cp:˜$ kubectl create -f basic.yaml

pod/basicpod created

student@cp:˜$ kubectl create -f basicservice.yaml

service/basicservice created

student@cp:˜$ kubectl get pod

NAME READY STATUS RESTARTS AGE
basicpod 1/1 Running 0 110s

student@cp:˜$ kubectl get svc

NAME TYPE CLUSTER-IP EXTERNAL-IP PORT(S) AGE
basicservice ClusterIP 10.96.112.50 <none> 80/TCP 14s
kubernetes ClusterIP 10.96.0.1 <none> 443/TCP 4h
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

**12. これから、このサービスをクラスタの外にも公開することにします。サービスを削除し、ファイルを編集して型宣言を追加します。**
```
student@cp:˜$ kubectl delete svc basicservice

service "basicservice" deleted

student@cp:˜$ vim basicservice.yaml

```
![chap2-5](/uploads/c092fe7a49f97b238ca0abdfa879e05e/chap2-5.png)

[basicservice.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.26/-/blob/main/Chapter2/Labfiles/basicservice-2.yaml)

<br>

**13. サービスを再度作成します。TYPEとCLUSTER-IPが異なり、高番号のポートもあることに注意してください。**
```
student@cp:˜$ kubectl create -f basicservice.yaml

service/basicservice created

student@cp:˜$ kubectl get svc

NAME TYPE CLUSTER-IP EXTERNAL-IP PORT(S) AGE
basicservice NodePort 10.100.139.155 <none> 80:31514/TCP 3s
kubernetes ClusterIP 10.96.0.1 <none> 443/TCP 47h
```
<br>

**14. ノードのパブリックIPアドレスとハイポートを使用して、Webサーバーへのアクセスをテストすることができるはずです。以下の例では、パブリックIPは35.238.3.83であり、ifconfig.ioへのcurlによって報告されています。あなたのIPは異なるでしょう。また、ハイポートもおそらく異なるでしょう。GCEやAWSのノードからテストしてもうまくいかないことに注意してください。テストには、ローカルのターミナルやウェブブラウザを使用してください。**
```
student@cp:˜$ curl ifconfig.io

35.238.3.83

local$ curl http://35.238.3.83:31514

<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<style>
<output_omitted>
```

以上

[Next](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.26/-/blob/main/Chapter2/Lab2-4.md)



