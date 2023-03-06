# 課題2.2: 新しいクラスターを展開する


**Kubeadmを使用したControl Plane Nodeのデプロイメント**

**1. PuTTYを使用するか、ターミナルウィンドウからSSHを使用してノードにログインします。講師の指示がない限り、使用するユーザー名はstudentになります。以下のコマンドに示すように、pem（Windowsの場合はppk）ファイルのパーミッションを変更する必要がある場合があります。ファイル名とノードのIPアドレスはおそらく異なるでしょう。**

PuTTYを使用する場合は、ppkキーを使用してインスタンスにアクセスする手順を検索してください。PuTTYで聞かれた場合は、ユーザー名:studentを使用します。

localTerm:˜$ chmod 400 LF-Class.pem
localTerm:˜$ ssh -i LF-Class.pem student@WW.XX.YY.ZZ

```
student@cp:˜$
```

**2. 上記のwgetとtarコマンドを使用して、コースのtarボールをダウンロードし、cpノードに展開します。wgetをインストールする
がインスタンス上で見つからない場合は、そのコマンドを使用します。**

**3. 練習問題で出てくるコマンドは、コピー＆ペーストではなく、必ずタイプしてください。タイプすることで、コマンドを覚えることになりますが、コピー＆ペーストは吸収されない傾向があります。また、空白の問題はラボの速度を低下させ、落胆させるので、コースのtarballに含まれているYAMLファイルを使用してください。**

**4. cp kubernetesサーバーのインストールと設定を開始するためのスクリプトを確認します。を変更する必要があるかもしれませんが、find
コマンドの検索ディレクトリは、tarballをダウンロードした場所と方法に応じて、あなたのホームディレクトリになります。**
```
ファイルを作成するのではなく、位置を特定してカレントディレクトリにコピーする場合は、find コマンドが表示されます。今後のコマンドでは表示されない可能性があるので、参考までにマークしておいてください。

student@cp:〜$ find $HOME -name <YAML File> 
student@cp:〜$ cp LFD459/<Some Path>/<YAML File> .

student@cp:〜$ find $HOME -name k8scp.sh student@cp:〜$ more LFD459/SOLUTIONS/s_02/k8scp.sh

....
# Install the Kubernetes software, and lock the version。
sudo apt update
sudo apt -y install kubelet=1.26.1-00 kubeadm=1.26.1-00 kubectl=1.26.1-00
sudo apt-mark hold kubelet kubeadm kubectl

# Ensure Kubelet is running
sudo systemctl enable --now kubelet

# Disable swap just in case
sudo swapoff -a
....


```

****
