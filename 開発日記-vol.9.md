ACMでのmp3デコード時に、ファイルの最後まで再生し終わった後に1番最後の音がもう1回聞こえる用な現象が発生。  
調べたところ、ファイル末尾での変換サイズ指定をミスってた。

元のソースはこんな感じ。
```cpp
// ファイル読み込み
DWORD readSize;
ReadFile(this->hFile, this->pAsh->pbSrc, mp3Bytes, &readSize, NULL);
// デコード
MMRESULT result = acmStreamConvert(this->has, this->pAsh, ACM_STREAMCONVERTF_BLOCKALIGN);
```

とやっていて、変換元のバッファサイズには`this->pAsh->cbSrcLength`が使われる。  
`this->pAsh->cbSrcLength`は事前に1秒分のデータサイズを計算して設定している。  
ただファイル末尾の場合は残っているのが1秒分とは限らない。  
`ReadFile`ではファイル末尾までしか読み込まないけど、それが1秒分以下だった場合もデコード関数には1秒分変換してって命令してる.  
その結果、ファイル末尾の後は前回読み込んだ分を再変換してたのでした。

以下のように修正して解決。
```cpp
// ファイル読み込み
DWORD readSize;
ReadFile(this->hFile, this->pAsh->pbSrc, mp3Bytes, &readSize, NULL);
this->pAsh->cbSrcLength = readSize;
// デコード
MMRESULT result = acmStreamConvert(this->has, this->pAsh, ACM_STREAMCONVERTF_BLOCKALIGN);
```

ACMでのmp3デコードは参考サイトをほぼコピーしていけたから楽勝かと思っていたが、動かしてみると色々と修正が必要だった。