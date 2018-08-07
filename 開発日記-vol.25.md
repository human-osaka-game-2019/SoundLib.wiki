色々修正したので共有。

## 再生中に再生停止するとアクセス違反発生
再生停止は`IXAudio2SourceVoice::Stop()`で行える。  
でもこれだけだと一時停止であり、再度再生するとXAudio2再生用バッファに残っているデータを続きから再生してしまう。  
このため、`IXAudio2SourceVoice::FlushSourceBuffers()`をその後に呼んでバッファをクリアしている。  
これもタイミングの問題で、バッファクリアした後に`IXAudio2VoiceCallback::OnBufferEnd()`コールバックが発生するとメモリアクセス違反となるのではなかろうか。

[[開発日記-vol.24#曲の終わりのメモリアクセス違反対応]]と同様に、再生停止メソッドが呼ばれたタイミングでは`XAUDIO2_END_OF_STREAM`をセットするのみとし、`IXAudio2VoiceCallback::OnStreamEnd()`コールバック内で`IXAudio2SourceVoice::FlushSourceBuffers()`を行うことにした。   

## プログラム終了時にアクセス違反発生
winapi_thunks.cpp の`__acrt_AppPolicyGetThreadInitializationTypeInternal()`内でエラーが発生する。  
調べても特に情報は得られなかったので、デストラクタの処理を見直す。  
元のコードは`IXAudio2Voice::DestroyVoice()`を行ってから`IXAudio2Voice`をdeleteしている。  
でもその後に呼んでいる`IXAudio2::Release()`で`IXAudio2Voice`の解放も行われるから、自分でdeleteはしなくてよさそう。
試しにdeleteしているところをコメントアウトしたらエラーが発生しなくなった。

## プログラム終了時にアクセス違反発生 その2
exit.cppの`exit_or_terminate_process()`でエラーが発生するようになった。  
調べたらこんなところに行き着いた。  
[Win32APIプログラムの終了時にエラーになります](https://social.msdn.microsoft.com/Forums/ja-JP/12b5bb0f-d2f1-470b-9b9b-39e3e834aa80/win32api?forum=vcgeneralja)  
ウイルスバスターでブロックされることがあるらしい。  
実際、devenv.exeをウイルスバスターのチェック対象外に追加したらエラーは発生しなくなった。

現状発生していたエラーはこれで全部解決。  
新たなエラーが出て来ないことを祈りつつ、リリース準備を進めることにする。