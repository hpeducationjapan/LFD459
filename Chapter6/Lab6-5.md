# 課題6.5: Testing the Policy

**1. さて、ingress と egress の両方をテストしたので、NetworkPolicy を実装します。**
```
student@cp: ̃/app2$ kubectl create -f $HOME/app2/allclosed.yaml

networkpolicy.networking.k8s.io/deny-defaultcreated
```

**2. もう一度、ingress と egress のテストを使用してください。このあとの 4 つのうち 3 つは最終的にタイムアウトするはずです。まず、test Pod からのアクセスを確認します。必要に応じて中断してください。**
```
student@cp: ̃/app2$ kubectl exec -ti test -- sh

/ #
```

**[test Pod内]**

```
/ # wget -T 1 -O - secondapp

wget: bad address 'secondapp'
```

```
/ # ping -c5 10.0.1.87

PING 10.0.1.87 (10.0.1.87): 56 data bytes

--- 10.0.1.87 ping statistics ---
5 packets transmitted, 0 packets received, 100% packet loss
```
```
/ # exit
```

**[test Podここまで]**


**3. 次に、secondapp Podへ接続して egress をテストします。コンテナからコンテナへは、フィルターが Pod の外側にあるため動作するはずです。次に、外部のWeb ページへの egress をテストしてください。最終的にタイムアウトするはずです。**
```
student@cp: ̃/app2$ kubectl exec -it -c busy secondapp -- sh
```

**[secondapp Podコンテナ内]**
```
/$ nc -vz 127.0.0.1 80

127.0.0.1 (127.0.0.1:80) open
```
```
/$ nc -vz www.linux.com 80

nc: bad address'www.linux.com'
```
```
/$ exit
```

**[secondapp Podコンテナここまで]**

**4. NetworkPolicy を更新し、Egress の行をコメントアウトします。その後、ポリシーを置き換えます。**
```
student@cp: ̃/app2$ vim $HOME/app2/allclosed.yaml
```

![Chap6-15](/uploads/8779cf3829a3a1a6a80c0ac70f20a248/Chap6-15.png)

[allclosed.yam](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter6/Labfiles/%20allclosed-2.yaml)

```
student@cp: ̃/app2$ kubectl replace -f $HOME/app2/allclosed.yaml

networkpolicy.networking.k8s.io/deny-default replaced
```

**5. test Podに接続して、外部サイトへの egress のアクセスをテストします。www.linux.comへのアクセスが open になっているはずです。**
```
student@cp: ̃/app2$ kubectl exec -it -c busy secondapp -- sh
```

**[secondapp Podコンテナ内]**
```
/ $ nc -vz www.linux.com 80

www.linux.com (151.101.185.5:80) open
```

```
/ $ exit
```

**[コンテナ内ここまで]**

**6. ここで、nginx コンテナへの ingress を許可するセレクタを追加します。**
```
student@cp: ̃/app2$ vim $HOME/app2/allclosed.yaml
```

![Chap6-18](/uploads/9d0cdd2aff44617ff2bdebaf1f9e629a/Chap6-18.png)

[allclosed.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter6/Labfiles/allclosed-3.yaml)

**7. ポリシーを再作成し、その構成を確認します。**
```
student@cp: ̃/app2$ kubectl replace -f $HOME/app2/allclosed.yaml

networkpolicy.networking.k8s.io/deny-default replaced
```
```
student@cp: ̃/app2$ kubectl get networkpolicy

NAME           POD-SELECTOR     AGE
deny-default   <none>           3m2s
```
```
student@cp: ̃/app2$ kubectl get networkpolicy -o yaml

apiVersion: v1
items:
- apiVersion: networking.k8s.io/v1
  kind: NetworkPolicy
  metadata:
<output_omitted>
```

**8. test コンテナを使って、secondapp Podへのアクセスを確認します。**
```
student@cp: ̃/app2$ kubectl exec -ti test -- sh

/ #
```

**[test Pod内]**

```
/ # wget -T 1 -O - secondapp

Connecting to secondapp (10.102.169.4:80)
writing to stdout
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<style>
html { color-scheme: light dark; }
body { width: 35em; margin: 0 auto;
font-family: Tahoma, Verdana, Arial, sans-serif; }
</style>
</head>
<body>
<h1>Welcome to nginx!</h1>
<p>If you see this page, the nginx web server is successfully installed and
working. Further configuration is required.</p>

<p>For online documentation and support please refer to
<a href="http://nginx.org/">nginx.org</a>.<br/>
Commercial support is available at
<a href="http://nginx.com/">nginx.com</a>.</p>

<p><em>Thank you for using nginx.</em></p>
</body>
</html>
-                    100% |**********************************************************************************************|   615  0:00:00 ETA
written to stdout
```

```
/ # ping -c5 10.0.1.87

PING 10.0.1.87 (10.0.1.87): 56 data bytes
64 bytes from 10.0.1.87: seq=0 ttl=63 time=0.149 ms
64 bytes from 10.0.1.87: seq=1 ttl=63 time=0.068 ms
64 bytes from 10.0.1.87: seq=2 ttl=63 time=0.073 ms
64 bytes from 10.0.1.87: seq=3 ttl=63 time=0.070 ms
64 bytes from 10.0.1.87: seq=4 ttl=63 time=0.094 ms

--- 10.0.1.87 ping statistics ---
5 packets transmitted, 5 packets received, 0% packet loss
round-trip min/avg/max = 0.068/0.090/0.149 ms
```
```
/ # exit
```

**[test Podここまで]**

**9. ポート80 の TCP トラフィックのイングレスのみを許可するようにポリシーを更新し、テストしてください。wget はうまくいくはずですが ping は失敗するはずです。ports の項目は、数行上の from の項目と同じ並びにします。**
```
student@cp: ̃/app2$ vim $HOME/app2/allclosed.yaml
```

![Chap6-17](/uploads/a54c27e8e6c27a1767870daa45271525/Chap6-17.png)

[allclosed.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter6/Labfiles/allclosed-4.yaml)

```
student@cp: ̃/app2$ kubectl replace -f $HOME/app2/allclosed.yaml

networkpolicy.networking.k8s.io/deny-default replaced
```

```
student@cp: ̃/app2$ kubectl exec -ti test -- sh

/ #
```

**[test Pod内]**

```
/ # wget -T 1 -O - secondapp

Connecting to secondapp (10.102.169.4:80)
writing to stdout
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<style>
html { color-scheme: light dark; }
body { width: 35em; margin: 0 auto;
font-family: Tahoma, Verdana, Arial, sans-serif; }
</style>
</head>
<body>
<h1>Welcome to nginx!</h1>
<p>If you see this page, the nginx web server is successfully installed and
working. Further configuration is required.</p>

<p>For online documentation and support please refer to
<a href="http://nginx.org/">nginx.org</a>.<br/>
Commercial support is available at
<a href="http://nginx.com/">nginx.com</a>.</p>

<p><em>Thank you for using nginx.</em></p>
</body>
</html>
-                    100% |**********************************************************************************************|   615  0:00:00 ETA
written to stdout
```

```
/ # ping -c5 10.0.1.87

PING 10.0.1.87 (10.0.1.87): 56 data bytes

--- 10.0.1.87 ping statistics ---
5 packets transmitted, 0 packets received, 100% packet loss
```
```
/ # exit
```

**[test Podここまで]**


**10. レジストリや他の Pod にアクセスしたい場合に備えて、default-deny ポリシーを削除しておきましょう。**
```
student@cp: ̃/app2$ kubectl delete networkpolicies deny-default

networkpolicy.networking.k8s.io "deny-default" deleted
```

<br>

[Next](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter6/Lab6-6.md)


[Top](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31)

