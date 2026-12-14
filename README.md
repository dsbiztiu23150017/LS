動画のサムネ生成

av_video_images("movies/shortstage.mp4", destdir = "movies", format = "png", trim = "start_frame=1:end_frame=2")


quarto render  <-  webページ構築
git add . の前に絶対やること
また、やるときはdocsのフォルダを消してから行う事

av_encode_video("movies/shortstage.mp4", output = "movies/shortstage_web.mp4", vfilter = "null")

動画をうぇｂ再適用に変換



<video width="100%" controls playsinline poster="movies/shortstage.png">
  <source src="movies/shortstage_web.mp4" type="video/mp4">
</video>

webに動画を埋め込む
