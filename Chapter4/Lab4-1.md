# 課題4.1: Deployment の計画

**概要**

この演習では、一般的なネットワークプラグインを調査します。各 kubelet エージェントは、一度に 1 つのプラグインを使用します。複雑なため、クラスター全体ではアプリケーションのデプロイ前に設定される 1 つのプラグインを使用します。一部のプラグインは、ネットワークポリシーのようなセキュリティ設定を処理しません。ネットワークポリシーを使用するデプロイメントを設計した場合、エラーは発生しませんが、ポリシーは適用されません。開発者は通常、このような仕組みはあまり気にしないでしょうが、新しく分離されたマイクロサービスの機能の可用性とトラブルシューティングに影響を与える可能性があります。

ま だ Container Network Interface （CNI） 仕様は新しいものの、コミュニティはその仕様 ( https://github.com/containernetworking/cni ) に向かって進んでいます。これは、急速に変化するコンテナネットワーキングの領域において、最良の柔軟性と機能を提供するものです。

一般的な代替案は kubenets で、ルーティングとクロスノードネットワーキングの処理をクラウドプロバイダに依存する基本プラグインです。以前の演習では、Project Calico を設定しました。クラシックモードと外部モードも可能です。最近、Kubernetes を意図したいくつかのソフトウェア定義ネットワークプロジェクトが作成され、定期的に新機能が追加されています。Calico は、継続的かつ頻繁に変更される動的なプロジェクトであることを認識しておいてください。


**ネットワークプラグイン早わかり**

開発者がクラスターネットワーキングを設定する必要はありませんが、使用されているプラグインやその特有の機能、癖を理解する必要があるかもしれません。このセクションでは、最も一般的に使用されるプラグインを簡単に確認し、必要に応じてより多くの情報を見つけることができるようにします。

<br>

**1.ノードが CNI プラグインを使用していることを確認します。CNI の起動プロセスを読み進めましょう。各メッセージは、メッセージの種類とタイムスタンプで始まり、その後にメッセージの詳細が表示されます。TAB を使用してノード名にを補完できます。コントローラーとプロキシ Pod の両方を調べます。**
```
student@cp:˜$ kubectl -n kube-system logs kube-controller-manager-<TAB>

I0216 17:06:11.729548 1 serving.go:348] Generated self-signed cert in-memory
I0216 17:06:12.318263 1 controllermanager.go:196] Version: v1.26.1
I0216 17:06:12.321279 1 dynamic_cafile_content.go:156] "Starting controller" name=....
I0216 17:06:12.321311 1 secure_serving.go:200] Serving securely on 127.0.0.1:10257
....

student@cp:˜$ kubectl -n kube-system logs kube-proxy-<TAB>

I0216 17:06:19.299029 1 node.go:163] Successfully retrieved node IP: 10.128.0.67
I0216 17:06:19.299337 1 server_others.go:138] "Detected node IP" address="10.128.0.67"
I0216 17:06:19.299515 1 server_others.go:561] "Unknown proxy mode, assuming iptables proxy"
,→ proxyMode=""

```

<br>

**2. CNI プロバイダーは数多く存在します。以下のリストは、より一般的な選択肢の一部ですが、すべてを網羅しているわけではありません。多くの新しいプラグインが開発されているため、あなたのニーズをよりよく満たす別のプラグインが存在するかもしれません。これらのウェブサイトを利用して、質問に答えてください。私たちは正確な回答を保つよう努力していますが、この分野には多くの注目と開発があり、頻繁に変化していることを認識してください。**

• Project Calico<br>
https://docs.projectcalico.org/v3.0/introduction/

• Calico with Canal<br>
https://docs.projectcalico.org/v3.0/getting-started/kubernetes/installation/hosted/canal

• Weave Works<br>
https://www.weave.works/docs/net/latest/kubernetes/kube-addon

• Flannel<br>
https://github.com/coreos/flannel

• Cilium<br>
http://cilium.io/

• Kube Router<br>
https://www.kube-router.io

<br>

**3. vxlansを許可するプラグインはどれですか？**

**4. レイヤー2 プラグインはどれですか？**

**5. レイヤー3 プラグインはどれですか？**

**6. ネットワークポリシーを許可するものどれですか？**

**7. すべての TCP と UDP のトラフィックを暗号化できるのはどれですか？**

<br>
<br>


**マルチコンテナ Pod に関する考察**

本章で学んだ情報をもとに、以下の問いを考えてみてください。

**1. 1つのポッドに複数のアプリケーションを配置する方法と、1つのポッドに1つのアプリケーションを配置する方法とでは、どちらが最も柔軟に対応できるでしょうか。**

**2. 最もきめ細かいスケーラビリティを実現できる Deployment 方式はどれでしょうか？**

**3. 一番性能が良いのはどれでしょうか？**

**4. 1Pod あたり何個の IP アドレスが割り当てられるでしょうか？**

**5. コンテナが同じ Pod 内で通信する方法には、どのようなものがあるでしょうか？**

**6. 1 つの Pod に複数のコンテナを用意すべき理由は何でしょうか？**

<br>
<br>

**本当に知っていますか？**

いつ、なぜマルチコンテナポッドを使うのでしょうか？  
YAMLの例をネットで見つけましたか？  
これらの質問に簡単に答えられない場合は、マルチコンテナ Pod のタイプと分離に関するコンテンツに戻り、復習してください。前の章で 2 つ目のロギングとレディネスのコンテナを追加することに触れましたが、今後の演習でロギングについてさらに詳しく説明します。

<br>
<br>

**解 4.1**

<br>
<br>

**プラグインの回答**

**1. vxlans を許可するプラグインはどれですか？**

Canal, Project Calico, Flannel, Weave Net, Cilium

**2. レイヤー 2 プラグインはどれですか？**

Canal, Flannel, Weave Net

**3. レイヤー 3 プラグインはどれですか？**

Project Calico, Romana, Kube Router

**4. ネットワークポリシーを許可するものどれですか？**

Project Calico, Canal, Kube Router, Weave Net, Cilium

**5.すべての TCP と UDP のトラフィックを暗号化できるのはどれですか？**

Project Calico, Weave Net, Cilium

<br>
<br>


**マルチ Pod の解答**

**1. 1 つの Pod に複数のアプリケーションを配置する方法と、1 つの Pod に 1 つのアプリケーションを配置する方法とでは、どちらが最も柔軟に対応できるでしょうか？**

1 つの Pod に 1 つのアプリケーション

**2. 最もきめ細かいスケーラビリティを実現できる Deployment 方式はどれでしょうか？**

1 つの Pod に 1 つのアプリケーション

**3. 一番性能が良いのはどれでしょうか？**

1 つの Pod に複数のアプリケーション.

**4. 1Pod あたり何個の IP アドレスが割り当てられるでしょうか？**

1 つ

**5. コンテナが同じ Pod 内で通信する方法には、どのようなものがあるでしょうか？**

IPC、ループバック、共有ファイルシステムアクセス。

**6. 1 つの Pod に複数のコンテナを用意すべき理由は何でしょうか？**

無駄のないコンテナには、ロギングなどの機能がない場合があります。無駄のない実行を維持しつつ、Ambassadors やSidecar コンテナのように、必要に応じて機能を追加することが可能です。



以上

[Next](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter4/Lab4-2.md)


[Top](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31)
