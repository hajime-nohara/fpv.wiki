# モーターが回らない - motor dose not work
## FC MAMBA F405 MK2 が原因 - Because of MAMBA F405 MK2 FC
### version
```
# Betaflight / STM32F405 (S405) 4.2.9 Apr 27 2021 / 19:33:01 (e097f4ab7) MSP API: 1.43
# config: manufacturer_id: DIAT, board_name: FURYF4OSD, version: acd41165, date: 2021-04-27T20:17:19Z
```
### 現象 - Details
CLI タブで、`feature LED_STRIP` を実行して LED_STRIP を有効にするとモーター4が回らなくなる。LED_STRIP を無効にしましょう。Disabledにするコマンド: `feature -LED_STRIP`  
This firmware version is something wrong, if you exec command `feature LED_STRIP` in CLI for enable LED_STRIP, motor4 will not work. Exec 'feature -LED_STRIP' to disable LED_STRIP.