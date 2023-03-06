# 課題2.1: 概要と準備

2ノードのUbuntu 20.04クラスタを作成します。2つのノードを使用することで、本番環境で見られるいくつかの問題や構成を理解することができます。現在、2つのvCPUと8Gのメモリで、迅速なラボが可能です。イメージを扱うので、コントロールプレーン（cp）ノードに少なくとも20Gのディスクスペースを割り当てることが推奨されます（多いほど良い）。他のLinuxディストリビューションも同様に動作するはずですが、テストはしていません。

**概要**

- 2 CPU
- 8Gメモリ
- コントロールプレーンノード上の20G以上のディスク
- ノードに192.168のネットワークを使用しない
- ファイアウォールなし
- スワップを無効にする
- SELinuxとAppArmorを無効にする


**非常に重要**

使用するプラットフォーム（VirtualBox、VMWare、AWS、GCE、ベアメタル）に関わらず、SELinux、AppArmor、ファイアウォール設定などのセキュリティソフトウェアによってラボが動作しないことがあることを忘れないでください。本番で行うべきことではありませんが、ファイアウォールやセキュリティソフトを無効にすることを検討してください。
GCE では、新しい VPC を作成し、すべてのトラフィックを含めることを許可するルールが必要です。すべてのポートを開くことができない場合、ネットワークと接続性の問題のトラブルシューティングを開始するには、wiresharkを使用することが有用です。
スワップは無効にします。

**シェルスクリプトとYAMLファイルのダウンロード**

クラスタのセットアップを支援するために、シェルスクリプトとYAMLファイルのtarballをダウンロードしてください。k8scp.shとk8sWorker.shは、kubeadmを使用してKubernetesクラスタをデプロイし、ネットワークにProject Calicoを使用するスクリプトです。ファイルが見つからない場合は、ブラウザを使って親ディレクトリを調査することができます。

```
$ wget https://training.linuxfoundation.org/cm/LFD459/LFD459_V1.26.1_SOLUTIONS.tar.xz \
--user=LFtraining --password=Penguin2014

$ tar -xvf LFD459_V1.26.1_SOLUTIONS.tar.xz

```

[Next](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.26/-/blob/main/Chapter2/Lab2-2.md)
