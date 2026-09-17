# 課題3.1: 新しいアプリケーションのデプロイ

**概要**

この演習では、非常にシンプルな Python アプリケーションをデプロイします。Podman を使用してそのアプリケーションをテストし、Kubernetes にデプロイし、稼働状態を継続するためにプローブを設定します。この演習では、Kubernetes クラスターのインストールと設定を行った前回の演習が完了していることを前提としています。

Podman と crictl は docker と同じ構文を使っているので、docker を代わりに使っている場合でも、本演習は同じように動作するはずです。


<br>

**シンプルなPythonスクリプトの操作**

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

**3. 新しいディレクトリを作成し、カレントディレクトリをそこに変更します。Podman のビルドプロセスは、デフォルトでカレントディレクトリからすべてをイメージファイルに引き込みます。選択したディレクトリが空であることを確認してください。**
```
student@cp:˜$ mkdir app1
student@cp:˜$ cd app1
student@cp:˜/app1$ ls -l

total 0
```

<br>

**4. 5 秒ごとに時刻とホスト名を表示する簡単な python スクリプトを作成します。このスクリプトには 6 つのコメントされた部分があり、それぞれの部分が何をするのかを説明する必要があります。このスクリプトは本コースの tar ファイルに他の部分と一緒に含まれているので、以前に使った find コマンドを使ってファイルを見つけてコピーするとよいでしょう。
テキストエディターコマンドとして vim を例にしていますが、nano など他のテキストエディターも同様に動作します。**
```
student@cp:˜/app1$ vim simple.py

```
<br>

![chap3-1](/uploads/72a50c191ab8d498cc783ce79ef9692e/chap3-1.png)

[simple.py](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter3/Labfiles/simple.txt)
<br>
クリックするとテキストが表示されますがそのまま使って下さい。
<br>

**5. このファイルを実行可能な状態にし、動作確認をしてください。Ctrl-C を使って、20 秒か 30 秒後にwhile ループを中断してください。出力は、カレントディレクトリに新しく作成した date.outというファイルに送られます。**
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

Dockerfile ファイル内において、FROM は使用する Python のバージョン、ADD はスクリプト、CMD はコンテナの動作を示すものです。より複雑な作業を行う場合は、追加のライブラリをインストールする必要があります。次の例では、RUN pip install をコメントアウトしています。

```
student@cp:˜/app1$ vim Dockerfile
```

![chap3-2](/uploads/11c221f0a80b7a78e773d595a5b0c318/chap3-2.png)

[Dockerfile](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter3/Labfiles/Dockerfile)

<br>

**8. cpノードとworkerノードにPodmanをインストールします。オープンソースのプロジェクトでは、アップストリームのバージョンに問題があったり、利用できなかったりすることがあります。このような場合、ソースコードからツールを自身で作成するか、誰かが作成したバイナリをインストールできます。ここでは時間の都合上、既に作成されているバイナリをインストールすることにします。最初のコマンドが 2 行にまたがっていることに注意してください。それぞれを 1 行ずつ入力するのであれば、バックスラッシュは必要ありません。また、cp コマンドと末尾のスラッシュにも注意してください。これはコピーの動作を変更する可能性があります。
以下のバイナリが存在しない場合、最新のバイナリを検索してください。**
```
student@cp:˜/app1$ curl -fsSL -o podman-linux-amd64.tar.gz \
https://github.com/mgoltzsche/podman-static/releases/latest/download/podman-linux-amd64.tar.gz

student@cp:˜/app1$ tar -xf podman-linux-amd64.tar.gz

student@cp:˜/app1$ sudo cp -r podman-linux-amd64/usr podman-linux-amd64/etc /
```
```
※workerノードで実施

student@worker:˜$ curl -fsSL -o podman-linux-amd64.tar.gz \
https://github.com/mgoltzsche/podman-static/releases/latest/download/podman-linux-amd64.tar.gz

student@worker:˜$ tar -xf podman-linux-amd64.tar.gz

student@worker:˜$ sudo cp -r podman-linux-amd64/usr podman-linux-amd64/etc /
```

<br>

**9. コンテナをビルドします。以下の出力例では必要なソフトウェアがダウンロードされたので、ビルドが終了したことを表示しています。このコマンド podman build を実行するためには、sudo を使用する必要があります。ビルドプロセスが完了した後、出力されたメッセージの最後の行が成功を示しているはずです。コマンドの最後にあるドット（.）は、カレントディレクトリを示すことに注意してください。
podman コマンドは、docker の機能をすべて置き換えるため、docker コマンドと同じ構文を受け入れるように作られています。しかし変化の激しいオープンソースプロジェクトのため、若干の違いがあるかもしれません。ビルドプロセスが完了するまでに1 分近くかかり、途中 1～2 回の休止に直面するかもしれません。docker のエイリアスとして podman が設定されていることもあります。
STEP1でpythonイメージの選択が表示された場合は docker.io バージョンの python を使用することを選択します。**
```
student@cp:˜/app1$ sudo podman build -t simpleapp .

以下のようにイメージの選択が表示された場合は docker.io/library/python:3 を選択（アンダーラインが表示されている事を確認してエンター）してください。
STEP 1/3: FROM python:3
? Please select an image:
  ? docker.io/library/python:3
    registry.fedoraproject.org/python:3
    registry.access.redhat.com/python:3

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

**10. ビルドプロセス中にダウンロードされたイメージ、クラスターをサポートするためにインストールされたイメージ、また既に使用したことがあるイメージとともに、新しいイメージが存在することを podman images で確認してください。新しく作成されたsimpleapp イメージがコンテナイメージのリストの最初に表示されています。**
```
student@cp:˜/app1$ sudo podman images

REPOSITORY                TAG         IMAGE ID      CREATED         SIZE
localhost/simpleapp       latest      aaff3fba20b4  12 minutes ago  1.04 GB
docker.io/library/python  3           fc7a60e86bae  4 weeks ago     1.04 GB
<output_omitted>

```

<br>

**11. sudo podman を使用して、新しいイメージを使用したコンテナを実行します。スクリプトが実行されている間は、何も出力されず、シェルはバックグラウンドでイメージを実行することに専念します。30 秒後に ctrl-c で中断してください。ローカルのdate.outファイルは新しい時刻で更新されず、代わりにコンテナイメージのファイルが出力されます。**
```
student@cp:˜/app1$ sudo podman run localhost/simpleapp

ˆCTraceback (most recent call last):
  File "./simple.py", line 24, in <module>
    time.sleep(5)
KeyboardInterrupt
```

<br>

**12. 新しく作成されたdate.outファイルを探します。次のコマンドで、この名前のファイルが 2 つ表示されるはずです。simple.py を実行したときに作成されたものと、Podman もしくは crio コンテナを介して実行したときに/var/lib/containers の下に作成されたものがあります。**
```
student@cp:˜/app1$ sudo find / -name date.out

/home/student/app1/date.out/var/lib/containers/storage/overlay/0dea104afa098f608dff06b17b2196d0ba12d09a775243781862abf016e3378a/diff/date.out
```

<br>

**13.Podman で作成したdate.outファイルの中身を表示します。今回は Podman でファイルを作成したため、sudo が必要であり、所有者は root になっています。以下の例では長い名前のため数行で表示されていますが、タイプしたりコピーしたりすると 1行になります。**
```
student@cp:˜/app1$ sudo tail \
/var/lib/containers/storage/overlay/0dea104afa098f608dff06b17b2196d0ba12d09a775243781862abf016e3378a/diff/date.out


2018-03-22 16:13:46
53e1093e5d39
2018-03-22 16:13:51
53e1093e5d39
2018-03-22 16:13:56
53e1093e5d39
```

以上

[Next](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter3/Lab3-2.md)


[Top](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31)
