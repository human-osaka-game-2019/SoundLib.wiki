AACの再生について、再生途中で停止して最初から再生し直すと曲の終わりでメモリアクセス違反が発生することが判明。  
ファイルの先頭までシーク位置を移動するやり方がおかしいんだと思うけど、ループ再生のときも同じ関数呼んでるのにこっちは問題なし。
  
[Fixstars Tech Blog /proc/cpuinfo - FFmpeg APIの使い方(2): シークやAVFrameなど](http://proc-cpuinfo.fixstars.com/2017/09/ffmpeg-api-seek-and-avframe/)
によると

> av_seek_frameでファイルをシークしたら、パケットをデコーダに入れる前に、デコーダをリセットする必要があります。  
> av_seek_frameはAVFormatContextに対して呼び出すので、AVFormatContextと何の関係もないAVCodecContextは、シークされたことを知らないからです。  
> そのままシーク後のパケットを渡すと、壊れたフレームが返ってきます。  
> ```cpp
> avcodec_flush_buffers(codec_context);
> ```
> これで、リセットできます。  
> ただ、AVCodecContextを一旦削除して作り直したほうが安全のようです。

とあったので、AVCodecContextを作り直すように変更したらエラーは発生しなくなった。