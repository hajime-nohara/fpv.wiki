# モーターが回らない - motor dose not work
## FC MAMBA F405 MK2 が原因 - Because of MAMBA F405 MK2 FC
### version
```
# Betaflight / STM32F405 (S405) 4.2.9 Apr 27 2021 / 19:33:01 (e097f4ab7) MSP API: 1.43
# config: manufacturer_id: DIAT, board_name: FURYF4OSD, version: acd41165, date: 2021-04-27T20:17:19Z
```
### 現象 - Details
CLI タブで、`feature LED_STRIP` を実行して LED_STRIP を有効にするとモーター4が回らなくなる。LED_STRIP を無効にしましょう。Disabledにするコマンド: `feature -LED_STRIP`  
This firmware version is something wrong, if you exec command `feature LED_STRIP` in CLI for enable LED_STRIP, motor4 will not work. Exec `feature -LED_STRIP` to disable LED_STRIP.

## ケーブル断線が原因 - Because of disconnection
### 現象 - Details
- ESCの起動音はなる
- スロットル入れると少し回って止まるを繰り返す
- スロットルを入れていても完全に止まってESCの起動音がなる  
  
_この一連挙の動が起きた場合、モーターケーブルの3本中のいずれかが断線してモーターに十分な電力供給できていない可能性あります。_

- ESC sounds boot signal
- motor little move and stop again again
- motor stop completely even if you throttle up  
  
_If this series of movements occurs, it is possible that one of the three motor cables is broken and the motor is not being supplied with sufficient power._

## ESC 故障が原因 - ESC broken
モーターを手で回すと抵抗ありモーターワイヤーを外すと普通に回る
There is resistance when turning the motor by hand. It turns normally when the motor wire is removed.


# Betaflight configurator で GPS が有効にならない - GPS does not turn on in betaflight configurator

先ずGPSモジュールを正しくFCに取り付ける必要があります。  
At first we connect GPS module to FC correctly.  

## ポート設定ミスが原因 - Because of port setting wrong
### 現象 - Details
例えばGPSモジュールのTXをFCのRX2に接続した場合、betaflight configurator のポートタブでUART2のセンサー入力をGPSにする必要があります。これを間違えるとGPSはONにできません。  
  
For example, if you connect the GPS module TX to the FC RX2, you need to set the UART2 sensor input to GPS on the port tab of the betaflight configurator.  If it's wrong, GPS cannot be turned on.

## 配線ミスが原因 - becauae of a wiring wrong
### 現象 - Details
例えばGPSモジュールのTXをFCのTX2に接続した場合、これは間違いでGPSはONにできません。初心者がしばしばやりがちな間違いです。  
  
For example, if you connect the TX of the GPS module to the TX2 of the FC, this is a mistake and GPS cannot be turned on.  This is a mistake that beginners often make.

# バインドしない - Transmitter can not bind to reciever.
## Frsky XM+
マルチモジュールで使う場合、最近のはものによってはファームウェアをダウングレードする必要がある
因みにファームウェアのアップデートは、OpenTXのTプロポと接続して行う
For multi-module use, some recent firmware needs to be downgraded
 By the way, the firmware is updated by connecting to the T radio of OpenTX.
 https://dr006.blog.fc2.com/blog-entry-233.html

# 機体をロストした - lost quad
## 捜索方法1
墜落しロスト後、再バインドせず、映像は生きてる場合、ImmersionRC rapidFIREの機体サーチ機能を活用する
If the image is alive without rebinding after crashing and lost, use the aircraft search function of ImmersionRC rapidFIRE
https://twitter.com/madxfpv/status/1425431817419591687?s=19

# スロットルを入れるとクアッドがぶっ飛ぶ - quad dangerous spinning when throttle up
アームは正常でスロットルを入れるとクアッドがあらぬ方向にぶっ飛ぶ場合はおそらくモーターマッピングが間違っています。Betaflight Configurator のCLI タブで設定しましょう

`$ resource`  
で今割当たってるアドレスを表示して  
`$ resource motor 番号 アドレス`  
で割り当て  
終わったら  
`$ save`  
こんなふうにです  
`$ resource motor 1 A01`  

If the arm is normal and the quad flies in the wrong direction when throttled, the motor mapping is probably wrong.  
Let's set it in the CLI tab of Betaflight Configurator

`$ resource`  
 Display the address you are currently assigning  
`$ resource motor number address`  
Assign new address
 when finished  
`$ save`  
 Like this  
`$ resource motor 1 A01`

# DJI ゴーグル用の OSD が取れない - Can't get ODS for DJI Goggles
## FalcoX configurator version or FalcoX firmware version is old
### version
```
# falcoX
```
FalcoXConfiguratorとFCのファームをアップデートしたらconfiguration -SERIAL-ProtocolのところにMSP（DJI OSD）って項目が表示されるかもしれません。  
If you update the FalcoX Configurator and FC farm, the item MSP (DJI OSD) maybe appeared in the configuration -SERIAL-Protocol

# FCがジャイロを認識しない - FC does not recognize the gyro
## BetaFlight firmware is incorrect
ファームが違うとジャイロを認識しないです。
一回書き換え必要があります。  
It doesn't recognize the gyro if the farmware is incorrect.  
It needs to be rewritten once.




