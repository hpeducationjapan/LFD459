# 課題3.1: 新しいアプリケーションのデプロイ

**概要**

このラボでは、非常にシンプルな Python アプリケーションをデプロイし、Podman を使用してテストし、Kubernetes にインジェストして、プローブを使用して実行を継続することを確認します。このラボでは、前のラボ、Kubernetes クラスタのインストールと設定の完了が必要です。
Podmanとcrictlはdockerと同じ構文を使っているので、Dockerを代わりに使っている場合でも、ラボは同じように動作するはずであることに注意してください。

<br>

**シンプルなPythonスクリプトを操作する**

<br>

**1. cpノードにpythonをインストールします。以下の出力にあるように、すでにインストールされている場合もあります。**
```
student@cp:˜$ sudo apt-get -y install python3


Reading package lists... Done
Building dependency tree
Reading state information... Done
python3 is already the newest version (3.8.2-0ubuntu2).
The following package was automatically installed and is no longer required:
libnuma1
Use 'sudo apt autoremove' to remove it.
0 upgraded, 0 newly installed, 0 to remove and 0 not upgraded.

```

<br>

**2. システム上のpythonバイナリを探します。**
```
student@cp:˜$ which python3

/usr/bin/python3

```

<br>

**3. 新しいディレクトリを作成し、そこに変更します。Podmanのビルドプロセスは、デフォルトでカレントディレクトリからすべてをイメージファイルに引き込みます。選択したディレクトリが空であることを確認してください。**
```
student@cp:˜$ mkdir app1
student@cp:˜$ cd app1
student@cp:˜/app1$ ls -l

total 0
```

<br>

**4. 5秒ごとに時刻とホスト名を表示する簡単なpythonスクリプトを作成します。このスクリプトには6つのコメントされた部分があり、それぞれの部分が何をするつもりなのかを説明する必要があります。このスクリプトは、コースのtarファイルに他のものと一緒に含まれているので、以前に使用したfindコマンドを使用して、ファイルを見つけてコピーすることを検討してください。
コマンドではvimを例にしていますが、nanoなど他のテキストエディタも同様に動作します。**
```
student@cp:˜/app1$ vim simple.py

```
<br>

![chap3-1](/uploads/72a50c191ab8d498cc783ce79ef9692e/chap3-1.png)

[Dockerfile](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.26/-/blob/main/Chapter3/Labfiles/Dockerfile)

<br>

**5. このファイルを実行可能な状態にし、動作確認をしてください。Ctrl-Cを使って、20秒か30秒後にwhileループを中断してください。出力は、カレントディレクトリに新しく作成したdate.outというファイルに送られます。**
```
student@cp:˜/app1$ chmod +x simple.py
student@cp:˜/app1$ ./simple.py

ˆCTraceback (most recent call last):
File "./simple.py", line 42, in <module>
time.sleep(5)
KeyboardInterrupt

```

<br>

**6. 出力にノード名と時刻のスタンプがあることを確認します。**
```
student@cp:˜/app1$ cat date.out

2018-03-22 15:51:38
cp
2018-03-22 15:51:43
cp
2018-03-22 15:51:48
cp
<output_omitted>

```

<br>

**7.Dockerfileという名前のテキストファイルを作成します。**

**非常に重要**
名前は重要で、接尾辞をつけることはできません。

FROMは使用するPythonのバージョン、ADDはスクリプト、CMDはコンテナの動作を示すものです。より複雑な作業を行う場合は、追加のライブラリをインストールする必要があります。次の例では、RUN pip installとコメントアウトしています。
```
student@cp:˜/app1$ vim Dockerfile
```

![chap3-2](/uploads/11c221f0a80b7a78e773d595a5b0c318/chap3-2.png)

[Dockerfile](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.26/-/blob/main/Chapter3/Labfiles/Dockerfile)

<br>

**8. オープンソースのプロジェクトでは、上流のバージョンに問題があったり、利用できなかったりすることがあります。このような場合、ソースコードからツールを作成するか、誰かが作成したバイナリをインストールすることができます。ここでは時間の都合上、既に作成されているバイナリをインストールすることにします。このコマンドは2行に分かれていることに注意してください。1行で入力すれば、バックスラッシュは必要ありません。また、cpコマンドと末尾のスラッシュにも注意してください。これは、コピーの動作を変更する可能性があります。
以下のバイナリがない場合は、既存の最新のバイナリを検索することができます。**
```
student@cp:˜/app1$ curl -fsSL -o podman-linux-amd64.tar.gz \
https://github.com/mgoltzsche/podman-static/releases/latest/download/podman-linux-amd64.tar.gz

student@cp:˜/app1$ tar -xf podman-linux-amd64.tar.gz

student@cp:˜/app1$ sudo cp -r podman-linux-amd64/usr podman-linux-amd64/etc /
```

<br>

**9. コンテナをビルドします。必要なソフトウェアがダウンロードされたので、下の出力はend-buildを表示しています。このコマンドを実行するためには、sudoを使用する必要があります。4つのステップのプロセスが完了した後、出力の最後の行が成功を示しているはずです。コマンドの最後にあるドット(.)は、カレントディレクトリを示すことに注意してください。
Podmanコマンドは、dockerの機能をすべて置き換えるように構築されており、同じ構文を受け入れる必要があります。オープンソースで変化の激しいプロジェクトと同様に、若干の違いがあるかもしれません。プロセスが終了するまでに1分近くかかり、出力に1～2回の休止があることにお気づきでしょうか。dockerをpodmanと呼ぶ人もいるかもしれません。
docker.io版のpythonを使用することを選択します。**
```
student@cp:˜/app1$ sudo podman build -t simpleapp .


STEP 1/3: FROM python:3
Resolved "python" as an alias (/etc/containers/registries.conf.d/000-shortnames.conf)
Trying to pull docker.io/library/python:3...
Getting image source signatures
Copying blob 0c6b8ff8c37e done
Copying blob 724cfd2dc19b done
Copying blob 808edda3c2e8 done
Copying blob 461bb1d8c517 done
Copying blob e6d3e61f7a50 done
Copying blob 412caad352a3 done
Copying blob 1bb6570cd7ac done
Copying blob aca06d6d45b1 done
Copying blob 678714351737 done
Copying config dfce7257b7 done
Writing manifest to image destination
Storing signatures
STEP 2/3: ADD simple.py /
--> 0e0bd8b3671
STEP 3/3: CMD [ "python", "./simple.py" ]
COMMIT simpleapp
--> 5b825f8d5f3
Successfully tagged localhost/simpleapp:latest
5b825f8d5f3a69660f2278a7119716e2a0fc1a5756d066800429f8030f83e978

```

<br>

**10. ビルドプロセス中にダウンロードされたもの、クラスタをサポートするためにインストールされたもの、またはすでに作業したことのあるものの中に、新しいイメージがあることを確認してください。新しく作成されたsimpleappイメージが最初に表示されるはずです。**
```
student@cp:˜/app1$ sudo podman images

REPOSITORY TAG IMAGE ID CREATED SIZE
localhost/simpleapp latest 8dd4fa975329 39 seconds ago 925 MB
docker.io/calico/node v3.19.0 b0744cc52c19 12 days ago 155 MB
docker.io/calico/pod2daemon-flexvol v3.19.0 a5decf77918d 12 days ago 21.8 MB
docker.io/calico/cni v3.19.0 3d17cd6307a4 12 days ago 146 MB
<output_omitted>

```

<br>

**11. sudo podmanを使用して、新しいイメージを使用したコンテナを実行します。スクリプトが実行されている間は、何も出力されず、シェルはバックグラウンドでイメージを実行することに専念します。30秒後にctrl-cで中断してください。ローカルの date.out ファイルは新しい時刻で更新されず、代わりにコンテナイメージのファイルが出力されます。**
```
student@cp:˜/app1$ sudo podman run localhost/simpleapp

ˆCTraceback (most recent call last):
File "./simple.py", line 24, in <module>
time.sleep(5)
KeyboardInterrupt
```

<br>

**12. 新しく作成された date.out ファイルを探します。次のコマンドで、この名前のファイルが2つ表示されるはずです。simple.pyを実行したときに作成されたものと、podmanやcrioコンテナを介して実行したときに/var/lib/containersの下に作成されたものがあります。**
```
student@cp:˜/app1$ sudo find / -name date.out

/home/student/app1/date.out
/var/lib/containers/storage/overlay/
0dea104afa098f608dff06b17b2196d0ba12d09a775243781862abf016e3378a/diff/date.out
```

<br>

**13.Podmanで作成したdate.outファイルの中身を表示します。今回はPodmanでファイルを作成したため、sudoが必要であり、所有者はrootであることに注意してください。長い名前は、例では数行で表示されていますが、タイプしたりコピーしたりすると1行になります。**
```
student@cp:˜/app1$ sudo tail \
/var/lib/containers/storage/overlay/
0dea104afa098f608dff06b17b2196d0ba12d09a775243781862abf016e3378a/diff/date.out


2018-03-22 16:13:46
53e1093e5d39
2018-03-22 16:13:51
53e1093e5d39
2018-03-22 16:13:56
53e1093e5d39
```

以上

[Next](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.26/-/blob/main/Chapter3/Lab3-2.md)
