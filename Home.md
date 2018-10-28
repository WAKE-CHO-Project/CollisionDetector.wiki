# 衝突検知センサのタイプ
衝突検知センサは二種類用意する.

* 超音波センサを用いたセンサ
* IntelRealSenseを用いたセンサ

各タイプの特徴は以下のとおりである.

## 超音波センサ
安価に作成可能. それゆえ大量に作れる

検出精度に難あり. 前にあるのがどんな形状か把握できない. 近いかどうかはわかる.

## IntelRealSense
高価である

検出精度は高い. 前にある形状がわかる.

# ソフトについて
それぞれについて述べる

# 超音波センサ

* リアルタイム性を重視するため, [ArduinOS](http://webviewer.php.xdomain.jp/ConMAS/?content=.%2FMaster%2FContents%2FArduino%2FArduinOS%2FArduinOS)を用いる.
* センサ前に障害物があるとき, 指定した閾値以下で衝突前検出と判断.
* 検出時, ブザーが鳴る. LEDが光る. 何らかのシリアルを放出する.

# IntelRealSense

