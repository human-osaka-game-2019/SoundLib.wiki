# 環境構築
## msys2導入
公式サイトからインストーラをダウンロードしてインストールする。  
(以下、`C:\msys64`にインストールしたとして記述しています。)  
msys2-mingw32, msys2-mingw64, msys2のどれかを起動する。  

以下のコマンドでパッケージマネージャpacmanの全パッケージのアップデートを行う。
```sh
pacman -Syuu
```
初回実行時はmsys2の再起動を促されるので再起動する。  
再起動後、再度上記コマンドを実行しパッケージのアップデートを行う。  
数回コマンドを再実行し、これ以上アップデートするものがないというメッセージが表示されるまで繰り返す。

下記のツールをインストールする。
```sh
pacman -S make
pacman -S diffutils
pacman -S yasm
pacman -S mingw-w64-i686-gcc
pacman -S mingw-w64-x86_64-gcc
```

## 環境変数の設定
コマンドプロンプトからmsys2を開いたときに、元々のWindowsシェルのパスを引き継いでmsys2シェルを起動するように設定する。  
`C:\msys64\msys2_shell.cmd`をテキストエディタで開き、冒頭部の下記コメントのコメントを外す。
```cmd
rem To export full current PATH from environment into MSYS2 use '-use-full-path' parameter
rem or uncomment next line
set MSYS2_PATH_TYPE=inherit
```

## ffmpegソースコード取得
msys2上で`git clone`を行い、公式サイトからffmpegのソースコードをダウンロードする。  
(以下、`/tmp/ffmpeg/ffmpeg`にダウンロードしたとして記述しています。)

# ffmpegビルド
## ビルド用msys2起動
VisualStudioはクロスコンパイル用に、ホスト環境とターゲット環境の組み合わせに対してツールキットを切り替える仕組みになっている。  
作成するffmpegのlibの環境に合わせて、起動するVisualStudioのコマンドプロンプトを以下の様に切り替える。
- 32bit用のlibを生成する場合  
  - [スタート] > [Visual Studio Tools] > [VC] > [VS 20xx用 x64_x86 Cross Tools コマンドプロンンプト]を起動
  - 以下のコマンドでmsys2起動
  ```cmd
  C:\msys64\msys2_shell.cmd -mingw32
  ```
- 64bit用のlibを生成する場合  
  - [スタート] > [Visual Studio Tools] > [VC] > [VS 20xx用 x64 Native Tools コマンドプロンンプト]を起動
  - 以下のコマンドでmsys2起動
  ```cmd
  C:\msys64\msys2_shell.cmd -mingw64
  ```

## PATH設定
linkコマンド実行時に、msys2に導入されているものではなく、VisualStudioのものを使用するようにPATHの順番を変更する。  
まず、今パスが通っているVCのパスを取得する。
```sh
$ which -a cl
/c/Program Files (x86)/Microsoft Visual Studio/2017/Community/VC/Tools/MSVC/14.14.26428/bin/HostX64/x64/cl
```

このclの入っているフォルダにlinkも入っているので、PATHの最初に追加する。
```sh
export PATH="/c/Program Files (x86)/Microsoft Visual Studio/2017/Community/VC/Tools/MSVC/14.14.26428/bin/HostX64/x64:$PATH"
```

下記のコマンドを実行し、追加したパスが最初に出てくることを確認する。
```sh
$ which -a link
/c/Program Files (x86)/Microsoft Visual Studio/2017/Community/VC/Tools/MSVC/14.14.26428/bin/HostX64/x64/link
/usr/bin/link
/bin/link
/c/Program Files (x86)/Microsoft Visual Studio/2017/Community/VC/Tools/MSVC/14.14.26428/bin/HostX64/x64/link
```

## configure
ビルド結果を格納するディレクトリ`/tmp/ffmpeg/out`を作成する。  
カレントディレクトリをoutフォルダに移動する。  
以下のコマンドでconfigureを実行。(32bit用。64bit用に変更する部分は後述)
```sh
../ffmpeg/configure \
--toolchain=msvc \
--prefix=./x86Debug \
--cpu=i686 \
--target-os=mingw32 \
--arch=x86 \
--enable-static \
--disable-shared \
--enable-cross-compile \
--disable-doc \
--disable-htmlpages \
--disable-manpages \
--disable-podpages \
--disable-txtpages \
--disable-swscale \
--disable-avfilter \
--disable-avdevice \
--disable-postproc \
--disable-ffmpeg \
--disable-ffplay \
--disable-ffprobe \
--disable-network \
--optflags="-O2" \
--extra-cflags="-I/mingw32/include -MTd" \
--extra-ldflags="-LIBPATH:/mingw32/lib" \
--extra-libs="user32.lib" \
--pkg-config-flags="--static" \
--enable-small \
--enable-debug
```

### ポイント
- コンパイラをVisualStudioにする。  
  ```sh
  toolchain=msvc
  ```
- static lib生成
  ```sh
  --enable-static 
  --disable-shared 
  --pkg-config-flags="--static" 
  --extra-cflags="-I/mingw32/include -MT"
  ```
  `extra-cflags`はデバッグ用には`-MTd`、リリース用には`-MT`を設定する。  
  CRTをdll利用にする場合は`-MDd`(デバッグ用)、`-MD`(リリース用)を設定する。
- 最適化
  ```sh
  --optflags="-O2"
  ```
  最適化をかけないと、ARM等他のプラットフォーム用のコードもコンパイル対象になってしまい、生成後のlibを自プロジェクトでビルドした時にリンクエラーが発生する。
- GCC用の命令をMSVC用に変更
  ```sh
  --extra-ldflags="-LIBPATH:/mingw32/lib"
  --extra-libs="user32.lib"
  ```
  色々なサイトではGCCでコンパイルする場合の命令が書かれているので、参考にする場合は以下の部分をMSVC用に書き換える。  
  `-L`は`-LIBPATH:`に、`-lfoo`は`foo.lib`に変更する。
- 64bitの場合の変更点
  ```sh
  --cpu=x86_64
  --arch=x86_64
  --extra-cflags="-I/mingw64/include -MT"
  --extra-ldflags="-LIBPATH:/mingw64/lib"
  ```

## make
configureが完了したら、以下のコマンドを1つずつ実行し、libを生成する。
```sh
make clean
make
make install
```
生成したlibはconfigureのprefixオプションに設定したパスに置かれる。  
拡張子.aのファイルが生成されるが、.libファイルと同じようにVisualStudioで追加のライブラリに設定することが可能。

# libを自プロジェクトで使用
VisualStuioでプロジェクトのプロパティから追加のライブラリにBcrypt.libを追加する。

# おまけ
`\etc\pacman.conf`に`ILoveCandy`と追記すると、pacmanでパッケージインストール時のプログレスバーがパックマンに変化する。

# 参考サイト
- [ffmpegをwindows向けにビルドした方法](https://qiita.com/omochimetaru/items/35df0524594255354885)
- [FFmpegのビルド](http://mylabo.webcrow.jp/ffmpeg.php)