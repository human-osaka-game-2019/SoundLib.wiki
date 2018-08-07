2日間configureとmakeコマンドを繰り返し、なんとかmake installまで完了した。  
生成されたファイルを見ると、拡張子がlibではなくaになってる。  
調べたところ、拡張子aのファイルもlibファイルと同様に扱えるらしい。

そういえば、ffmpegのlibをダウンロードしたzipの中には.dll.aという拡張子のファイルも入ってた。  
あれ、それならこのaファイルをlibの代わりにインクルードに指定したら、自分でビルドしたファイル使わなくてもよいのでは…？

試しにやってみたら、リンクは通ったけど実行時にすぐエラー発生。  
ライブラリのエントリポイントが見つからないとかなんとか。  
[Linking libav libraries in Visual Studio 2008](https://stackoverflow.com/questions/19057403/linking-libav-libraries-in-visual-studio-2008)によると、.dll.aファイルはVisualStudioでは上手く動かないこてがあるから、.libがほしかったら自分でビルドしなさいと…。

気を取り直して、自分でコンパイルした.aファイルを追加の依存ファイルに設定してビルドしたら、大量のリンクエラー…。  
多分configureのオプションが足りてない。  
ということで、configureのオプション追加してまたffmpegのビルドしてみる……。