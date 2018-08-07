# ffmpegのlib作れたー!!!

最適化をかけてffmpegをビルドしたら、生成されたffmpegのlibをSounLibに組み込んでビルドしたときに出るリンクエラーは減ったけど、まだ少し残っていた。  
関数名で調べるとWindowsのBcrypt.libに入っているものらしい。  
ffmpegビルド時の追加ライブラリにBcrypt.libを追加してみたけど変化なし。  
ダメもとでSoundLibの追加ライブラリにBcrypt.libを追加したらリンクエラーはなくなった。  
理屈はわからないけど…動くもの作れたー！

かなり苦労したので、手順をWikiにまとめた。  
[[VisualStudioプロジェクト用ffmpegのstatic lib作成方法]]

これであとはリリース準備を残すのみ。  
やっと終わりが見えた。