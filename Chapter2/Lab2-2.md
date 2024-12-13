# 課題2.2: 新しいクラスターをデプロイする※本研修では実施済み※


**Kubeadm を使用してコントロールプレーンノードをデプロイする**  
<br>

**1. PuTTYを使用するか、ターミナルウィンドウからSSHを使用してノードにログインします。講師の指示がない限り、使用するユーザー名はstudentになります。以下のコマンドに示すように、pem（Windowsの場合はppk）ファイルのパーミッションを変更する必要がある場合があります。ファイル名とノードのIPアドレスはおそらく異なるでしょう。**
```
PuTTYを使用する場合は、ppkキーを使用してインスタンスにアクセスする手順を検索してください。PuTTYで聞かれた場合は、ユーザー名:studentを使用します。

localTerm:˜$ chmod 400 LF-Class.pem
localTerm:˜$ ssh -i LF-Class.pem student@WW.XX.YY.ZZ

student@cp:˜$
```

**2.  wget と tar コマンドを使用して、コースの tarball をダウンロードし、cp ノードとworkerノードに展開します。wget が見つからない場合は、インストールしてください。**
```
$ wget https://cm.lf.training/LFD459/LFD459_V1.31.1_SOLUTIONS.tar.xz \
--user=LFtraining --password=Penguin2014

$ tar -xvf LFD459_V1.31.1_SOLUTIONS.tar.xz

```
コースのtarballは更新されている場合があります。

**3. 練習問題に出てくるコマンドは、コピー＆ペーストではなく、必ずタイプしてください。タイプすることでコマンドを覚えやすくなりますが、コピー＆ペーストではコマンドが覚えにくい傾向があります。また、ホワイトスペースの問題は演習の速度を低下させ、やる気を失いやすいので、コースの tarball に含まれている YAML ファイルを使用してください。**

**4. cp kubernetes サーバーのインストールと設定を開始するためのスクリプトを確認します。find コマンドが対象とする検索ディレクトリを、tarball をダウンロードした場所と方法に応じて、あなたのホームディレクトリなどに変更する必要があるかもしれません。**

ファイルを作成するのではなく、位置を特定してカレントディレクトリにコピーする場合は、find コマンドが表示されます。今後のコマンドでは表示されない可能性があるので、参考までにマークしておいてください。  
student\@cp:〜\$ find \$HOME -name \<YAML File\>   
student\@cp:〜\$ cp LFD459/\<Some Path\>/\<YAML File\> \.  

```
student@cp:〜$ find $HOME -name k8scp.sh 
student@cp:〜$ more LFD459/SOLUTIONS/s_02/k8scp.sh

....
# Install the Kubernetes software, and lock the version
sudo apt update
sudo apt-get -y install kubelet=1.31.1-1.1 kubeadm=1.31.1-1.1 kubectl=1.31.1-1.1
sudo apt-mark hold kubelet kubeadm kubectl

# Ensure Kubelet is running
sudo systemctl enable --now kubelet

# Disable swap just in case
sudo swapoff -a

....
```

**5. スクリプトを bash シェルの引数として実行します。今後のステップでワーカー／ミニオンノードを追加する際に、スクリプトの出力の末尾付近に表示されるkubeadm join コマンドが必要になります。スクリプトの出力でkubeadm join を見つける際にスクロールバックできない場合に備えて、tee コマンドを使用してスクリプトの出力を保存してください。以下は、1 つのコマンドとその出力であることに注意してください。**

Ubuntu 20.04 を使用すると、インストール中に質問されることがあります。再起動を許可し（yes）、アップデート中に質問された場合は、通常（オプション 2）、ローカルにインストールされているソフトウェアを使用します。
まずホームディレクトリにファイルをコピーします。
```
student@cp:˜$ cp LFD459/SOLUTIONS/s_02/k8scp.sh .
student@cp:˜$ bash k8scp.sh | tee $HOME/cp.out

<output_omitted>

Your Kubernetes control-plane has initialized successfully!

To start using your cluster, you need to run the following as a regular user:

  mkdir -p $HOME/.kube
  sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
  sudo chown $(id -u):$(id -g) $HOME/.kube/config

Alternatively, if you are the root user, you can run:

  export KUBECONFIG=/etc/kubernetes/admin.conf

You should now deploy a pod network to the cluster.

Run "kubectl apply -f [podnetwork].yaml" with one of the options listed at:
  https://kubernetes.io/docs/concepts/cluster-administration/addons/

Then you can join any number of worker nodes by running the following on each as root:

kubeadm join 10.128.0.93:6443 --token zu7icq.2o0ouw7s044yi9w9 \
  --discovery-token-ca-cert-hash
  ,sha256:a26f2166ad39b6aba0fc0dd663ac2b3455af19526bd9fe80af5439255dd

<output_omitted>

NAME STATUS ROLES AGE VERSION
cp NotReady control-plane 20s v1.31.1

Script finished. Move to the next step
```

**ワーカーノードをデプロイする**

**6. ワーカーとなる 2 台目のノードに、別のターミナルを開きます。両方のターミナルセッションを持つことで、2 番目のノードを追加している間、クラスターのステータスを監視できます。2 台目のノードの色やその他の特徴を変更するターミナルを作成し、最初のものと視覚的に区別できるようにします。これにより、間違ったインスタンスでコマンドを実行することを防げます。**

先ほどの wget コマンドで、ワーカーノードに tarball をダウンロードします。前回と同様に tar でファイルを解凍します。k8sWorker.shファイルを探し、student のホームディレクトリにコピーし、それを表示します。cp セットアップスクリプトと同じ初期ステップが表示されるはずです。

```
student@worker:˜$ find $HOME -name k8sWorker.sh 
student@worker:˜$ cp LFD459/SOLUTIONS/s_02/k8sWorker.sh .
student@worker:˜$ more k8sWorker.sh

....
# Install the Kubernetes software, and lock the version
sudo apt update
sudo apt -y install kubelet=1.31.1-11 kubeadm=1.31.1-11 kubectl=1.31.1-11
sudo apt-mark hold kubelet kubeadm kubectl

# Ensure Kubelet is running
sudo systemctl enable --now kubelet

# Disable swap just in case
sudo swapoff -a
....
```

**7. 2 台目のノードでスクリプトを実行します。更新中に質問が出るかもしれないので、再度注意してください。デーモンの再起動を許可し、yes と入力し、ローカルにインストールされたバージョン（通常はオプション 2）を使用します。トラブルシューティングのために、tee コマンドを使ってスクリプトの出力をファイルに書き出すことが有効な場合もあります。**
```
student@worker:˜$ bash k8sWorker.sh | tee worker.out

<output_omitted>
```

**8. スクリプトが完了すると、ワーカーノードがクラスターに参加する準備が整います。kubeadm join ステートメントは、cp ノードのkubeadm init 出力の終わり近くにあります。また、cp.out ファイルにも記載されているはずです。あなたのノードは、以下の例とは異なる IP アドレスとハッシュを使用します。cp ノードからコピーしたスクリプトを実行するために、事前に sudo を実行する必要があります。また、Linux 以外の OS やツールでは、複数行のサンプルをコピー＆ペーストすると余計な文字が挿入されることがあります。一度に 1 行ずつコピーすることで、この問題は回避できます。コントロールプレーンノード上で grep -A2 join cp.out コマンドを実行することで、ファイル内から kubeadm join の行を探し出せることでしょう。**
```
student@worker:˜$ sudo kubeadm join --token 118c3e.83b49999dc5dc034 \
10.128.0.3:6443 --discovery-token-ca-cert-hash \
sha256:40aa946e3f53e38271bae24723866f56c86d77efb49aedeb8a70cc189bfe2e1d

<output_omitted>
```

**コントロールプレーンノードを設定する**


**9. cp ノードに戻ります。テキストエディターをインストールします。この演習では vim を使用していますが、emacs や nano など、どのテキストエディターでもかまいません。Windows のエディターでは、特殊文字に問題がある場合がありますのでご注意ください。まだ bash-completion がインストールされていない場合は、そのパッケージもインストールします。ローカルにインストールされているパッケージのバージョンを使用するように指示された場合は、そのパッケージを使用します。**
```
student@cp:˜$ sudo apt-get install bash-completion vim -y

<output_omitted>
```

**10. コマンドライン補完を設定し、両方のノードがクラスターに追加されたことを確認します。最初のコマンドは、現在のシェルで補完を設定します。2番目のコマンドは、将来のシェルで補完が行われるようにするためのコマンドです。コマンドライン補完がエラーなく動作するように、シェルを終了してログインし直す必要がある場合があります。**
```
student@cp:˜$ source <(kubectl completion bash)

student@cp:˜$ echo "source <(kubectl completion bash)" >> $HOME/.bashrc

※いったん端末からexitしてloginし直します。
```

**11. 両方のノードがクラスターの一部になっていることを確認します。そして、TATUS がReady になっていることを表示します。**
```
student@cp:˜$ kubectl get node

NAME   STATUS ROLES         AGE   VERSION
cp     Ready  control-plane 4m11s v1.31.1
worker Ready  <none>        61s   v1.31.1

```

**12. Kubernetesを使った作業の大半は、kubectlコマンドを使用することになります。コマンドのオプションと引数に慣れるために、ヘルプ出力を確認してください。**
```
student@cp:˜$ kubectl --help

kubectl controls the Kubernetes cluster manager.

Find more information at:
https://kubernetes.io/docs/reference/kubectl/overview/

Basic Commands (Beginner):
  create Create a resource from a file or from stdin.
  expose Take a replication controller, service,
deployment or pod and expose it as a new Kubernetes Service
  run Run a particular image on the cluster
  set Set specific features on objects

Basic Commands (Intermediate):

<output_omitted>

```
**13. 40以上の引数があり、--helpオプションで各引数を調べることができます。ここでは、taintを例にとって、いくつかの引数を詳しく見てみましょう。**
```
student@cp:˜$ kubectl taint --help

Update the taints on one or more nodes.
  * A taint consists of a key, value, and effect. As an argument
   here, it is expressed as key=value:effect.
  * The key must begin with a letter or number, and may contain
   letters, numbers, hyphens, dots, and underscores, up to
   253 characters.
  * Optionally, the key can begin with a DNS subdomain prefix
   and a single '/',
like example.com/my-app
<output_omitted>

```

**14. デフォルトでは、cp ノードはセキュリティ上の理由から一般的なコンテナをデプロイすることを許可しません。これはTaint を介したものです。この Taint を許容するコンテナだけが、このノードへスケジュールされます。クラスターには 2 つのノードしかないので、Taint を削除し、両方のノードでコンテナをデプロイできるようにします。これは、セキュリティとリソース競合の理由から、通常、商用環境では行われません。次のコマンドは、すべてのノードから Taint を削除するため、1 つの成功と 1 つのnot found エラーが表示されるはずです。ワーカー／ミニオンノードにはもともと Taint がありません。コマンドの最後にあるマイナス記号に注意してください。これは先行する値を削除するものです。**
```
student@cp:˜$ kubectl describe nodes | grep -i taint

Taints: node-role.kubernetes.io/control-plane:NoSchedule
Taints: <node>

student@cp:˜$ kubectl taint nodes --all node-role.kubernetes.io/control-plane-

node/cp untainted
error: taint "node-role.kubernetes.io/control-plane" not found

```

**15. 両方のノードにTaint がないことを確認します。両方のノードに Taint がない場合、ノードはReady と表示されるはずです。すべてのインフラストラクチャ Pod がReady 状態になり、ノードがReady 状態を示すようになるまで 1～2 分かかる場合があります。**
```
student@cp:˜$ kubectl describe nodes | grep -i taint

Taints: <none>
Taints: <none>

student@cp:˜$ kubectl get nodes

NAME   STATUS ROLES         AGE   VERSION
cp     Ready  control-plane 6m1s  v1.31.1
worker Ready  <none>        5m31s v1.31.1
```

以上

[next](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter2/Lab2-3.md)

[Top](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31)


