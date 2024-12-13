# 課題6.2: Secret の作成と消費

Secret は、以前の演習で取り上げた ConfigMap と同様の方法で消費されます。保管時のデータ暗号化（at-rest encryption）は簡単に設定できるようになりましたが、歴史的には Secret は単に base64 エンコードされたものでした。設定可能な暗号化にはいくつかの種類があります。

**1. まず、base64エンコードされたパスワードを生成することから始めます。**
```
student@cp: ̃/app2$ echo LFTr@1n | base64

TEZUckAxbgo=
```

**2. API オブジェクトの種類を Secret に設定したオブジェクトの YAML ファイルを作成します。エンコードされたキーをパスワードパラメーターとして使用します。**
```
student@cp: ̃/app2$ vim secret.yaml
```

![Chap6-3](/uploads/68e8377b4be73417188cf826cfdaad2c/Chap6-3.png)

[secret.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter6/Labfiles/secret.yaml)

**3. 新しいオブジェクトをクラスターに取り込みます。**
```
student@cp: ̃/app2$ kubectl create -f secret.yaml

secret/lfsecretcreated
```

**4. secondapp の YAML ファイルを編集して、Secret を /mysqlpasswordの下にマウントされたボリュームとして使用します。volumeMounts: はコンテナのname: と同じところに並んでいます。volumes: は containers: と並んでいます。Pod は 3600秒ごと、つまり 1 時間ごとに sleep コマンドが終了したときに再起動するということに注目してください。**
```
student@cp: ̃/app2$ vim second.yaml
```

![Chap6-4](/uploads/491e17e162bf8c85082546d972c38cbe/Chap6-4.png)

[second.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter6/Labfiles/second-3.yaml)

```
student@cp: ̃/app2$ kubectl delete pod secondapp

pod "secondapp" deleted
```
```
student@cp: ̃/app2$ kubectl create -f second.yaml

pod/secondapp created
```

**5. Pod が動作していることを確認し、パスワードが期待される場所にマウントされているかどうかを確認します。パスワードがクリアテキストでデコードされた状態で利用できることを確認します。**
```
student@cp: ̃/app2$ kubectl get pod secondapp

NAME        READY     STATUS    RESTARTS   AGE
secondapp   1/1       Running   0          34s
```
```
student@cp: ̃/app2$ kubectl exec -ti secondapp -- /bin/sh
```

**[コンテナ内]**
```
/ $ cat /mysqlpassword/password

LFTr@1n
```

**6. ディレクトリの場所を表示します。..dataへのシンボリックリンクであり、別のディレクトリへのシンボリックリンクであることに注意してください。コンテナ内のファイルシステムを見た後、ノードに戻ります。**

**[コンテナ内]**
```
/ $ cd /mysqlpassword/
```
```
/mysqlpassword $ ls

password
```
```
/mysqlpassword $ ls -al

total 4
drwxrwxrwt    3 root     root           100 May 19 16:06 .
dr-xr-xr-x    1 root     root          4096 May 19 16:06 ..
drwxr-xr-x    2 root     root            60 May 19 16:06 ..2021_05_19_16_06_41.694089911l
rwxrwxrwx     1 root     root            31 May 19 16:06 ..data ->..2021_05_19_16_06_41.694089911
lrwxrwxrwx    1 root     root            15 May 19 16:06 password -> ..data/passwor
```
```
/mysqlpassword $ exit
```

**[コンテナ内ここまで]**

<br>

[Next](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter6/Lab6-3.md)


[Top](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31)

