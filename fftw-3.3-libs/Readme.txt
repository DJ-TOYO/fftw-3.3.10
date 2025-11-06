1) Copy fftw-3.3-libs-visual-studio-2010.zip to fftw-3.3 folder.
2) unzip the zip file to create a folder fftw-3.3-libs.
3) start visual studio 2010 and load the fftw-3.3-libs.sln

The solution supports building various combinations of 32 bit and 64 bit version of the fftw-3.3 library.

---------------------------------------------------------------------------------------------------------
上記をベースにVisualStudio2017/2019/2022に対応
・long doubleをサポートするlibfftwl3-3を追加
　※long doubleは、SSE2が使えないようです。
・VisualStudio2017/2019/2022でx32/x64、DLL/StaticLIBビルド出来るように修正

ビルド
1.Visual Studioでfftw-3.3-libs.slnを開く
2.ビルド構成からRelease/x64を選択
  ※Static LIBにしたい場合はStatic-Releaseを選択
  ※32BIT版にしたい場合はWin32を選択
3.ソリューションのビルドを実行
  ※目的のDLLだけなら以下の目的のプロジェクトだけReleaseビルドを行えばよい。
4.fftw-3.3-libs/x64/フォルダにDLL(Release)/LIB(Static-Release)が生成される
  ・libfftw3-3.dll/lib ・・・double版 ※通常はこれを使用すれば良い
  ・libfftwf3-3.dll/lib・・・float版
  ・libfftwl3-3.dll/lib・・・long double版 ※doubleよりさらに精度を求める場合。SSE2未サポートなので実行が遅いと思われる。
  ・bench.exe
  ・benchf.exe
