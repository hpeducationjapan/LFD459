# 課題5.1: Deployment を構成する: ConfigMap

**重要**  
演習の一部を繰り返したい場合や、タイプミスや空白の問題でファイルが使いにくい場合に備えて、$HOME/app1/simpleapp.yamlファイルのコピーを保存しておいてください。
```
student@cp: ̃$ cp $HOME/app1/simpleapp.yaml $HOME/beforeLab5.yaml
```
セキュリティ編の演習で Secret の使い方を説明します。  

**概要**  
この演習では、本番で必要となる可能性のある設定を行い、Deployment にリソースを追加します。  
ConfigMap がデータを取り込む方法には、リテラル値から、ファイルから、ファイルのディレクトリからという 3 つの方法があります。

<br>
<br>

**1. 色の情報を含む ConfigMap を作成します。ConfigMap に取り込むための一連のファイルを作成することにします。まず、primary というディレクトリを作成し、そこに 4 つのファイルを入れます。次に、ホームディレクトリに好きな色のファイルを作成します。**

※ホームにいない場合は戻っておいてください
```
student@cp: ̃/app1$ cd
```
```
student@cp: ̃$ mkdir primary
student@cp: ̃$ echo c > primary/cyan
student@cp: ̃$ echo m > primary/magenta
student@cp: ̃$ echo y > primary/yellow
student@cp: ̃$ echo k > primary/black
student@cp: ̃$ echo "known as key" >> primary/black
student@cp: ̃$ echo blue > favorite

```

**2. 3 つの方法それぞれで ConfigMap を生成します。**
```
student@cp: ̃$ kubectl create configmap colors \
--from-literal=text=black \
--from-file=./favorite \
--from-file=./primary/

configmap/colors created
```

**3. 新しく作成されたconfigMapを表示します。取り込まれたデータの表示方法に注目してください。**
```
student@cp: ̃$ kubectl get configmap colors

NAME      DATA      AGE
colors    6         11s
```
```
student@cp: ̃$ kubectl get configmap colors -o yaml

apiVersion: v1
data:
  black: |
    k
    known as key
  cyan: |
    c
  favorite: |
    blue
  magenta: |
    m
  text: black
  yellow: |
    y
kind: ConfigMap
metadata:
<output_omitted>
```

**4. アプリケーションの YAML ファイルを更新して、ConfigMap を環境パラメータとして利用できるようにします。env: の行からkey:favorites までの 6 行を追加します。**
```
student@cp: ̃$ vim $HOME/app1/simpleapp.yaml
```
![Chap5-1](/uploads/4c8eef0db98230656a4a4192e2977b4e/Chap5-1.png)

[simpleapp.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter5/Labfiles/simpleapp.yaml)

**5. Deployment を削除し、新しいパラメータで再作成します。**
```
student@cp-lab-7xtx: ̃$ kubectl delete deployment try1

deployment.apps "try1" deleted
```
```
student@cp-lab-7xtx: ̃$ kubectl create -f $HOME/app1/simpleapp.yaml

deployment.apps/try1 created
```

**6. try1 Pod は完全に準備ができている状態ではないにもかかわらず、実行されており、有用です。kubectl exec を使用して、変数の値を表示します。Pod の状態を表示し、simpleapp コンテナ内でilike の値を見ることができるかどうかを確認します。なお、ダブルダッシュ（- -）の使用は、シェルに以下を標準入力として渡すように指示します。**
```
student@cp: ̃$ kubectl get pod

student@set99-cp:~$ kubectl get pods
NAME                        READY   STATUS    RESTARTS        AGE
nginx-79ff9c85db-vxv5m      1/1     Running   2 (3h56m ago)   23h
registry-7d7db4bd8f-zksvq   1/1     Running   2 (3h56m ago)   23h
try1-7845d5b88-4fbmh        1/2     Running   0               94s
try1-7845d5b88-b5pz5        1/2     Running   0               94s
try1-7845d5b88-fjqn5        1/2     Running   0               94s
try1-7845d5b88-n2jfz        1/2     Running   0               94s
try1-7845d5b88-s6zgw        1/2     Running   0               94s
try1-7845d5b88-v2g64        1/2     Running   0               94s
```
```
student@cp: ̃$ kubectl exec -c simpleapp -it try1-7845d5b88-4fbmh \
-- /bin/bash -c 'echo $ilike'

blue
```

**7. YAML ファイルをもう一度編集し、今度は ConfigMap を使う別の方法を追加します。envFrom はenv と同じインデント、configMapRef はconfigMapKeyRef と同じインデントで、3 行を追加します。**
```
student@cp: ̃$ vim $HOME/app1/simpleapp.yaml
```

![Chap5-2](/uploads/5a6bf0e2b2ee872431ac982b9e4cc301/Chap5-2.png)

[simpleapp.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter5/Labfiles/simpleapp-2.yaml)

**8. もう一度 Deployment を削除し、再作成します。Pod の再起動を確認します。**
```
student@cp: ̃$ kubectl delete deployment try1

deployment.apps "try1" deleted
```
```
student@cp: ̃$ kubectl create -f $HOME/app1/simpleapp.yaml

deployment.apps/try1 created
```
```
student@cp: ̃$ kubectl get pods

NAME                         READY  STATUS        RESTARTS   AGE
nginx-6b58d9cdfd-9fnl4       1/1    Running       1          23h
registry-795c6c8b8f-hl5w     1/1    Running       2          23h
try1-d4fbf76fd-46pkb         1/2    Running       0          40s
try1-d4fbf76fd-9kw24         1/2    Running       0          39s
try1-d4fbf76fd-bx9j9         1/2    Running       0          39s
try1-d4fbf76fd-jw8g7         1/2    Running       0          40s
try1-d4fbf76fd-lppl5         1/2    Running       0          39s
try1-d4fbf76fd-xtfd4         1/2    Running       0          40s
```

**9. Pod のtry1 コンテナ内の設定を表示します。以下の出力は、数カ所で切り捨てられています。コンテナ名を省略して挙動を観察します。また、最初にコンテナにログインするのではなく、すべての環境変数を確認するためにコマンドを実行します。**
```
student@cp: ̃$ kubectl exec -it try1-d4fbf76fd-46pkb -- /bin/bash -c 'env'

Defaulting container name to simpleapp.
Use'kubectl describe pod/try1-d4fbf76fd-46pkb -n default'to see all of the containers in this pod.
REGISTRY_PORT_5000_TCP_ADDR=10.105.119.236
HOSTNAME=try1-d4fbf76fd-46pkb
TERM=xterm
yellow=y
<output_omitted>
REGISTRY_SERVICE_HOST=10.105.119.236
KUBERNETES_SERVICE_PORT=443
REGISTRY_PORT_5000_TCP=tcp://10.105.119.236:5000
KUBERNETES_SERVICE_HOST=10.96.0.1
text=black
REGISTRY_SERVICE_PORT_5000=5000
<output_omitted>
black=k
known as key

<output_omitted>
ilike=blue
<output_omitted>
magenta=m

cyan=c
<output_omitted>
```

**10. 柔軟性と拡張性を高めるために、ConfigMap は YAML ファイルから作成し、必要に応じてデプロイと再デプロイを行うことができます。クラスターに取り込まれたデータは、他のオブジェクトと同じ方法で取得することができます。今度は YAML ファイルから別の ConfigMap を作成します。**
```
student@cp: ̃$ vim car-map.yaml
```
![Chap5-3](/uploads/ac7ba8c7fd53b4e872955b6e6d06191a/Chap5-3.png)

[car-map.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter5/Labfiles/car-map.yaml)


```
student@cp: ̃$ kubectl create -f car-map.yaml

configmap/fast-car created
```

**11. 取り込まれたデータを表示し、作成されたファイルと同じように出力されることに注意してください。**
```
student@cp: ̃$ kubectl get configmap fast-car -o yaml

apiVersion: v1
data:
  car.make: Ford
  car.model: Mustang
  car.trim: Shelby
kind: ConfigMap
metadata:
<output_omitted>
```

**12. simpleapp.yamlファイルに ConfigMap の設定をボリュームとして追加します。try1 Deployment の両方のコンテナは、volumeMounts ステートメントを使用して、同じボリュームにアクセスできます。volume 節は containers 節と同じ深さであり、コンテナが宣言された後に来るべきであることを忘れないでください。下の例では、status: の直前にボリュームが追加されています。**
```
student@cp: ̃$ vim $HOME/app1/simpleapp.yaml
```

![Chap5-4](/uploads/9cd25f03230cd885ebb76e8644d61539/Chap5-4.png)

[simpleapp.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter5/Labfiles/simpleapp-3.yaml)


**13. Deployment を削除して再作成します。**
```
student@cp: ̃$ kubectl delete deployment try1

deployment.apps"try1" deleted
```
```
student@cp: ̃$ kubectl create -f $HOME/app1/simpleapp.yaml

deployment.apps/try1 created
```

**14. Deployment が実行されていることを確認します。コンテナ内の /tmp/healthy ファイルの作成をまだ自動化していないため、for ループを使用してファイルを作成するまで AVAILABLE カウントがゼロのままであることに注意してください。次のステップでこれを改善します。**
```
student@cp: ̃$ kubectl get deployment

NAME        READY   UP-TO-DATE   AVAILABLE   AGE
nginx       1/1     1            1           1d
registry    1/1     1            1           1d
try1        0/6     6            0           39s
```

**15. ここまででヘルスチェックはコマンド実行の成功を確認していました。既存のreadinessProbe のコマンドを編集して、マウントされた ConfigMap ファイルの存在を確認し、Deployment を再作成することにします。1 分後には、Deployment のそれぞれのPod に対して両方のコンテナが利用可能になるはずです。必ず、goproxy セクションではなく、simpleapp セクションを編集してください。**
```
student@cp: ̃$ kubectl delete deployment try1

deployment.apps "try1" deleted
```
```
student@cp: ̃$ vim $HOME/app1/simpleapp.yaml
```

![Chap5-5](/uploads/bfc4fa9229f164cfd00725c1bc73c97d/Chap5-5.png)

[simpleapp.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter5/Labfiles/simpleapp-4.yaml)

```
student@cp: ̃$ kubectl create -f $HOME/app1/simpleapp.yaml

deployment.apps/try1 created
```

**16. 約 1 分待って、Deployment と Pod を表示します。6 つのレプリカがすべて実行され、2/2 のコンテナが内部で準備完了状態にあることが報告されているはずです。**
```
student@cp: ̃$ kubectl get deployment

NAME       READY   UP-TO-DATE   AVAILABLE   AGE
nginx      1/1     1            1           1d
registry   1/1     1            1           1d
try1       6/6     6            6           1m
```
```
student@cp: ̃$ kubectl get pods

NAME                        READY     STATUS    RESTARTS   AGE
nginx-6b58d9cdfd-9fnl4      1/1       Running   1          1d
registry-795c6c8b8f-hl5wf   1/1       Running   2          1d
try1-7865dcb948-2dzc8       2/2       Running   0          1m
try1-7865dcb948-7fkh7       2/2       Running   0          1m
try1-7865dcb948-d85bc       2/2       Running   0          1m
try1-7865dcb948-djrcj       2/2       Running   0          1m
try1-7865dcb948-kwlv8       2/2       Running   0          1m
try1-7865dcb948-stb2n       2/2       Running   0          1m
```

**17. コンテナにマウントされた新しいボリューム内のファイルを表示します。ConfigMap 内に作成したデータと一致するはずです。ファイルには carriage-return がないため、次のプロンプトの前に表示されます。**
```
student@cp: ̃$ kubectl exec -c simpleapp -it try1-7865dcb948-stb2n \
-- /bin/bash -c 'cat /etc/cars/car.trim'

Shelby student@cp:
```
<br>

[Next](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter5/Lab5-2.md)


[Top](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31)




