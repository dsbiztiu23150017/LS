動画のサムネ生成

av_video_images("movies/rawmovie/shortstage.mp4", destdir = "movies/thumnail", format = "png", trim = "start_frame=1:end_frame=2")


quarto render  
<-  webページ構築
git add . の前に絶対やること
また、やるときはdocsのフォルダを消してから行う事

av_encode_video("movies/rawmovie/shortstage.mp4", output = "movies/movies/shortstage_web.mp4", vfilter = "null")

動画をうぇｂ再適用に変換



<video width="100%" controls playsinline poster="movies/thumnail/shortstage.png" onloadedmetadata="this.playbackRate = 2.0;">
  <source src="movies/movies/shortstage_web.mp4" type="video/mp4">
</video>

webに動画を埋め込む




<video width="100%" controls playsinline poster="movies/thumnail/.png" onloadedmetadata="this.playbackRate = 2.0;">
  <source src="movies/movies/.mp4" type="video/mp4">
</video>
