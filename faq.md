## man コマンドの日本語化

manコマンドで出る内容は、シェルの環境変数 $LANG で示される内容に従ったものになります。
bias4上では、 $LANG は ja_JP.UTF-8 であり、コマンドマニュアルに日本語がある場合、日本語で表示されます。

お使いのローカル環境において man で表示される内容を日本語にしたい場合、まず、 $LANG の値を確認します。

    echo $LANG

として、表示が en_US.UTF-8 の場合、英語での表示が優先されます。この場合、

    export LANG=ja_JP.UTF-8

として、$LANGの値を変更してください。

注意）MacOSの場合

MacOSの場合、$LANGの値は元々 ja_JP.UTF-8 ですが、日本語のmanデータ自体がデフォルトで存在しません。そのため、上記の$LANGの値を変更するのではなく、自力でLinux用の日本語manデータを流用し準備してやる必要があります。それなりに複雑ですので、参考ページを挙げるにとどめます。

[http://linuxserver.jp/linux/manコマンドの出力結果を日本語化する](http://linuxserver.jp/linux/manコマンドの出力結果を日本語化する)

[http://tukaikta.blog135.fc2.com/blog-entry-224.html](http://tukaikta.blog135.fc2.com/blog-entry-224.html)


***

## プロンプトが出なくなって操作を受け付けない：

Control キーを押しながら C キーを押す（実行中のプロセスに割り込みシグナルを送ってプロセスを終了させる）

***

## scp コマンドでリモートサーバ同士でファイルをやり取りする

scp コマンドは、-3 オプションによりリモートサーバ同士でファイルをコピーすることができます。

    scp -3 user01@host1:/tmp/test.txt user02@host2:/tmp

上記コマンドにより、 host1 というサーバにある test.txt を、 host2というサーバの /tmp にコピーします。

この -3 オプションを使用するには、 OpenSSH のバージョンが 5.7 以降であることが必要です。お使いの環境で使用できるかどうかは、man scp として、　-3 オプションがあるかどうかを確認してください。

    例）     -3      Copies between two remote hosts are transferred through the local
             host.  Without this option the data is copied directly between
             the two remote hosts.  Note that this option disables the
             progress meter.

注意）なお、bias4上では OpenSSH のバージョンが条件を満たしていませんので、上記のようなオプションは付与できません。

***

## emacs が操作を受け付けない
Ctl-g で抜けましょう

***

