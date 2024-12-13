# 課題2.1: 概要と準備

2 ノードの Ubuntu 20.04 クラスターを作成します。2 つのノードを使用することで、本番環境で見られるいくつかの問題や構成を理解できます。今回は、2 つの vCPU と 8G のメモリで、演習を行います。イメージを扱うので、コントロールプレーン（cp）ノードに少なくとも20G のディスクスペースを割り当てることが推奨されます（多いほど良い）。他の Linux ディストリビューションも同様に動作するはずですが、テストはしていません。

**サマリ**

- 2つのCPU
- 8Gメモリ
- コントロールプレーンノード上の20GB以上のディスクスペース
- ノードに192.168のネットワークを使用しない
- Firewallの無効化
- SWAPの無効化
- SELinuxとAppArmorの無効化


**重要**

使用するプラットフォーム（VirtualBox、VMWare、AWS、GCE、ベアメタル）に関わらず、SELinux、AppArmor、ファイアウォール設定などのセキュリティソフトウェアによって演習が動作しないことがあることをご留意ください。商用環境で行うべきことではありませんが、ファイアウォールやセキュリティソフトウェアを無効にすることを検討してください。
GCE では、新しい VPC を作成し、すべてのトラフィックを通すことを許可するルールが必要です。すべてのポートを開くことができない場合、ネットワークと接続性の問題のトラブルシューティングを開始するには、wireshark を使用することが有用です。
kubeadm ユーティリティは現在、すべてのノードで swap をオフにすることを要求しています。swapoff -a コマンドは次の再起動が行われるまでの間、swap をオフにします。永続的に swap をオフにする方法はいくつかあります。クラウドプロバイダはswap をオフにした状態でインスタンスのデプロイを行う場合が多いです。


**シェルスクリプトとYAMLファイルのダウンロード**

クラスタのセットアップを支援するために、シェルスクリプトとYAMLファイルのtarballをダウンロードしてください。k8scp.shとk8sWorker.shは、kubeadmを使用してKubernetesクラスタをデプロイし、ネットワークにProject Calicoを使用するスクリプトです。ファイルが見つからない場合は、ブラウザを使って親ディレクトリを探してみてください。

```
$ wget  wget https://cm.lf.training/LFD459/LFD459 V1.31.1 SOLUTIONS.tar.xz \
--user=LFtraining --password=Penguin2014

$ tar -xvf LFD459 V1.31.1 SOLUTIONS.tar.xz

```

[Next](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter2/Lab2-2.md)

[Top](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31)