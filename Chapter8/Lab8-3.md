# 課題8.3: オプション演習: Conformance Testing

cncf.io グループは、適合する Kubernetes クラスターとみなされるものを正式化する過程にあります。このプロジェクトが成熟する一方、Sonobuoy https://sonobuoy.io/ が提供する便利な既存ツールがあります。このツールを動作させるためには、より新しいバージョンの Golang がインストールされていることを確認する必要があります。github からコードをダウンロードし、gitか go で（最も慣れ親しんだツールのどちらか）で確認できます。物事はすぐに変わるので、これらの手順はうまくいかないかもしれません。


**1. コンパイルされたバイナリをダウンロードします。リンクが変わっている必要がある場合に備えて、短い URL が最初に表示され、次に長い URL が表示されます。同じファイルをダウンロードする必要があります。**
```
student@cp: ̃$ curl -sLO https://tinyurl.com/4cdeyz55
```
```
student@cp: ̃$ mv 4cdeyz55 sonobuoy.tar.gz
```
```
student@cp: ̃$ tar -xvf sonobuoy.tar.gz


LICENSE
sonobuoy
```
```
student@cp: ̃$ curl -sLO \https://github.com/vmware-tanzu/sonobuoy/releases/download/v0.56.8/sonobuoy_0.56.8_linux_amd64.tar.gz
```

**2. テストを実行します。--wait オプションを使用すると、テストが終了するまで画面をキャプチャすることができます。テストが終了するまでに 1 時間程度かかる可能性があります。テストオブジェクトが作成されたことを示す出力が得られるはずです。**
```
student@cp: ̃$ sudo mv sonobuoy /usr/local/bin/
```
```
student@cp: ̃$ sonobuoy run --wait


INFO[0000] create request issued                         name=sonobuoy namespace=resource=namespaces
INFO[0000] create request issued                         name=sonobuoy-serviceaccountnamespace=sonobuoy resource=serviceaccounts
INFO[0000] create request issued                         name=sonobuoy-serviceaccount-sonobuoy namespace= resource=clusterrolebindings
INFO[0000] create request issued                         name=sonobuoy-serviceaccount-sonobuoy namespace= resource=clusterroles
INFO[0000] create request issued                         name=sonobuoy-config-cmnamespace=sonobuoy resource=configmaps
INFO[0000] create request issued                         name=sonobuoy-plugins-cmnamespace=sonobuoy resource=configmaps
INFO[0000] create request issued                         name=sonobuoy namespace=sonobuoy resource=podsINFO[0000] create request issued                         name=sonobuoy-aggregatornamespace=sonobuoy resource=services
14:45:09          PLUGIN       NODE     STATUS   RESULT                                PROGRESS
14:45:09             e2e     global    running            Passed:  0, Failed:  0, Remaining:354
14:45:09    systemd-logs       cp-1   complete14:45:09    systemd-logs   worker-1   complete
14:45:0914:45:09 Sonobuoy is still running. Runs can take 60 minutes or more dependingon cluster and plugin configuration.

<output_omitted>

16:38:29             e2e     global    running            Passed:345, Failed:  3, Remaining:  6
16:38:49             e2e     global   complete            Passed:351, Failed:  3, Remaining:  0
16:38:49 Sonobuoy plugins have completed. Preparing results for download.
16:39:09             e2e     global   complete   failed   Passed:351, Failed:  3, Remaining:  0
16:39:09    systemd-logs       cp-1   complete   passed
16:39:09    systemd-logs   worker-1   complete   passed
16:39:09 Sonobuoy has completed. Use`sonobuoy retrieve`to get results.
```

**3. テストが完全に完了するまで待ちたくない場合は、2 番目のターミナルセッションを開き、cp ノードに接続し、status と logs のサブコマンドを使用してください。**
```
student@cp: ̃$ sonobuoy status


PLUGIN  STATUS      RESULT   COUNTPROGRESS
e2e    running     1   Passed: 31, Failed:  0, Remaining:323systemd-logs  complete    2
Sonobuoy is still running. Runs can take 60 minutes or more depending oncluster and plugin configuration.
```
```
student@cp: ̃$ sonobuoy logs


namespace="sonobuoy" pod="sonobuoy-systemd-logs-daemon-set-34bef90c2026439b-x7q7g"
container="sonobuoy-worker"
time="2022-07-23T14:44:51Z" level=trace msg="Invoked command single-node with args
[] and flags [level=trace logtostderr=true sleep=-1 v=6]"
time="2022-07-23T14:44:51Z" level=info msg="Waiting for 
waitfile"waitfile=/tmp/sonobuoy/results/done
time="2022-07-23T14:44:51Z" level=info msg="Starting to listen on port 8099 for
progress updates and will relay them to
https://[192.168.193.162]:8080/api/v1/progress/by-node/cp-1/systemd-logs"
....
```

**4. テスト結果が出るまで待ちます。もしくはコンテナにログインしてテスト結果を探します。**
```
student@cp: ̃$ sonobuoy retrieve


202207231444_sonobuoy_7d9c5bb5-e547-4827-bb2e-07e12f8fed25.tar.gz
```

**5. テスト結果を確認します。**
```
student@cp: ̃$ sonobuoy results 202207231444_sonobuoy_7d9c5bb5-e547-4827-bb2e-07e12f8fed25.tar.gz


Plugin: e2e
Status: failed
Total: 6971
Passed: 351
Failed: 3
Skipped: 6617

Failed tests:
[sig-scheduling] SchedulerPredicates [Serial] validates that NodeSelector is respected if notmatching  [Conformance]
<output_omitted>
```

**6. Sonobuoy が作成した Pod と Namespace を削除します。**
```
student@cp: ̃$ sonobuoy delete --wait
```


<br>

[Next](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter8/Lab8-4.md)


[Top](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31)





