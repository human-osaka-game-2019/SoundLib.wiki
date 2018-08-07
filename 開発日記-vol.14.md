## ffmpegの静的libが必要
落としてきたコンパイル済みのffmpegはdll版。  
これを使うとなるとSoundLibもdll版になる。  
となると、SoundLibを使って作ったexeもdll版になる。  
そうすると、そのexeを実行するためにはffmpegのdll6つとSoundLibのdllを常にexeとセットで置く必要があり、更にそのPCにはC/C++ランタイムとDirectXがインストールされている必要がある。  
これは使い勝手悪すぎる。

ということでffmepgのソースコードをダウンロードしてlib版をコンパイルして作ることに。

## ffmpeg開発環境構築
msys2というターミナルソフトとMinGWというLinuxエミュレータ(?)を入れてGCCでコンパイルするらしい。  
参考にしたのは下記。  
[MSYS2 による gcc 開発環境の構築](https://qiita.com/spiegel-im-spiegel/items/ba4e8d2418bdfe0c8049)
