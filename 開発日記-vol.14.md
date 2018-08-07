[ルーチェ's Homepage - Unicode対応コーディング](https://www.ruche-home.net/program/tips/unicode)を見てわかったんだけど
- ライブラリ内の`TCHAR`は、ライブラリをコンパイルしたときのプロジェクトの言語設定で`char`又は`wchar_t`に置換される。
- ライブラリを使用するプロジェクトのコンパイル時にはライブラリは既にコンパイル済みなので、プロジェクトの言語設定はライブラリ内までは反映されない。

ということで、ライブラリのインターフェースとなるメソッドは、`char`を引数に受け取るものと`wchar_t`を引数に受け取るものの2種類用意しないといけないらしい。  
そしてヘッダファイルで言語設定によりどちらを使うか分けるようにして、利用側は意識しなくてよいようにする。
```c
#ifdef UNICODE
#define SomeFunction SomeFunctionW
#else
#define SomeFunction SomeFunctionA
#endif // UNICODE
```