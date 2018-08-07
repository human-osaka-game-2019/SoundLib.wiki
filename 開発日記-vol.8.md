ffmpegでのデコード時のメモリリーク直ったー！  
原因はfltp PCMデータをs16 PCMデータに変換する `swr_convert()` 関数の使い方でした。  
関数の説明には以下のように書かれています。  
> If more input is provided than output space, then the input will be buffered.

このバッファリングされた変換元データが残ったままになっていたっぽい。  
`av_frame_unref()`を呼んでいるんだけど、それではダメみたい。  
この関数の説明は以下のようになってるからいけるかと思ったんだけど、参照は外すけどメモリには残ったまま…ってことなのかな？  
> Unreference all the buffers referenced by frame and reset the frame fields.

残ったままになった変換元データを取得できないかと色々してみたんだけど上手くいかず。
仕方がないので、変換先のデータサイズは常に変換元と同じようになるように作成し、再生用バッファに入り切らない場合はインスタンスメンバ内に保持しておくことにした。  
次に関数が呼ばれたときに、まず保持していたデータを再生用バッファに移送してから元々行っていたデコード処理をするという流れ。 