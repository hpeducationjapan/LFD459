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
**2. 出力から、ほとんどが安定したオブジェクトを示すv1であることがわかります。この情報をもとに、Podに必要な他の3つのセクション、たとえばメタデータ、名前、そして使用するコンテナイメージとコンテナの名前を宣言するスペックを追加します。8行のYAMLファイルを作成します。ホワイトスペースとインデントが重要です。Tabsは使わないでください。tarballにはbasic.yamlと、このファイルがどのようになるかを示すbasic-later.yamlがあり、インデントを把握するのに役立つことがあります。**

![chap2-1](/uploads/c1500b110cdc15cfeaf470691415d30f/chap2-1.png)

[basic.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.26/-/blob/main/Chapter2/Labfiles/basic.yaml)




