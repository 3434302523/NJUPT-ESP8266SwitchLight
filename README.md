<div align="center">

# NJUPT-ESP8266SwitchLight

南京邮电大学电装实习-远程遥控开关/智能物联网项目


![ESP8266](https://img.shields.io/badge/ESP8266-ESP--12F-E7352C)
![Arduino](https://img.shields.io/badge/Arduino-IDE-00979D)
![License](https://img.shields.io/badge/license-MIT-blue)
![Servo](https://img.shields.io/badge/舵机-SG92R-orange?style=flat-square)
![RF](https://img.shields.io/badge/遥控-433MHz-success?style=flat-square)



</div>

<div align="center">
  
[抖音](https://v.douyin.com/ayE_5xzojjI/) | [B站](https://www.bilibili.com/video/BV1Ndk9zXEiF/?share_source=copy_web&vd_source=3d7c86694db556b9445cd1cf624d1d6e) | [小红书](https://www.xiaohongshu.com/discovery/item/6b16c49900000000130057ac?source=webshare&xhsshare=pc_web&xsec_token=ABUHpGq89Tzyl8E3revGwdKB9DtwTIT5JGR4ndu2W2Khs=&xsec_source=pc_share)

</div>




<p align="center">
  <img src="pictures/cover.jpg" width="400" />
</p>
<p align="center">
  <img src="pictures/celesync.jpg" width="150" />
</p>

本项目使用 SG92R 180° 舵机拨动墙上开关的远程控制器。接收端使用 ESP8266 最小系统板（ESP-12F，USB 转串口 CH340）。本项目针对老式豆式开关进行改良，兼容新式开关（需改 3D 模型参数）

# 一、元器件购买
| 序号 | 名称 | 品牌 | 规格 | 备注 | 购买链接 |
| --- | --- | --- | --- | --- | --- |
| 1 | 焊枪 | 德力西 | 60W 数显调温 13 件套 | | [淘宝](https://e.tb.cn/h.juapBjs8J11EIi6?tk=eEXm6k9IL7k) |
| 2 | 433M 接收模块 | risym | 433MHz | | [淘宝](https://e.tb.cn/h.juaKGS0TY6qnvKv?tk=Mpcb6k9Ifu9) |
| 3 | 杜邦线 | 炬信数码 | 0.2m 纯铜镀金加粗；公对公 / 公对母 / 母对母 | 多买一些 | [淘宝](https://e.tb.cn/h.juaq2SFhHydeGGv?tk=P1UV6k9siVu) |
| 4 | 人体感应模块 | touglesy | HC-SR501 | | [淘宝](https://e.tb.cn/h.juaq9TPgKG0TTP7?tk=AwgD6k9H2sw) |
| 5 | 电池 | - | 18650 2000mAh | | [淘宝](https://e.tb.cn/h.jILLrbimuI4TrQW?tk=DGtl6k9sz3S) |
| 6 | 电池仓 | - | 单节 | 单节续航一般，也可以双节，不影响 | [淘宝](https://e.tb.cn/h.jsFc4FJYqeqePKa?tk=B1Of6k9tlmL) |
| 7 | 舵机 | zave | SG92R 180° | | [淘宝](https://e.tb.cn/h.jt5kqJF8y6pZkr1?tk=y2lF6k9ttj0) |
| 8 | 光敏模块 | zave | 四针脚 | | [淘宝](https://e.tb.cn/h.jsFcxA1kBSSrLEP?tk=fa046k9Grpd) |
| 9 | 开关 | zave | KCD1 二脚二档 | | [淘宝](https://e.tb.cn/h.jILq7GAP9K1wBKf?tk=CTBn6k9tuxW) |
| 10 | 螺丝 | zave / 固万基 | M2*4、M3*5 / M2*4 | | [圆头螺丝](https://e.tb.cn/h.jsFXsz0pqmr3j6r?tk=hOoC6k9tDcP)、[自攻螺丝](https://e.tb.cn/h.jsFWZeOEtuHEOgK?tk=AaDA6k9v1RO) |
| 11 | 齐平螺母 | 双圣 | M3-2、M2-2 | | [淘宝](https://e.tb.cn/h.jt5lEyJJvP4cy35?tk=FTht6k9FTSb) |
| 12 | 电源充放一体模块 | zave | 标准版 4.2V，焊好 USB-A 母座 | | [淘宝](https://e.tb.cn/h.jILrbGKX2bQtDql?tk=pxRQ6k9ueeY) |
| 13 | 433 发射遥控器 | JiloT | Y34A-433M 四键 | | [淘宝](https://e.tb.cn/h.jsFdUXEtOwe5WrI?tk=2toT6k9ux7J) |
| 14 | UV 胶 + 美甲灯 | - | - | | [淘宝](https://e.tb.cn/h.jILNvfs6uQhIER4?tk=jvbS6k9JiKR) |
| 15 | 排母 | - | 1×4P、1×7P、1×9P | | [淘宝](https://e.tb.cn/h.juaptvrZLqi9yO8?tk=DiIG6k9sYgx) |

**ESP8266成品板链接：https://m.tb.cn/h.jIqCObc**
# 二、硬件部分
## 控制方式
控制方式1：手机连接板子的 WiFi 热点后打开网页
控制方式2：使用 433MHz 射频遥控

## 功能

- WiFi 热点网页：开灯、关灯
- 433MHz 遥控：需单独进行对码
- 开灯角度 40°，关灯角度 140°
- 绿灯（LED2，GPIO4，低电平亮）表示开灯
- 模块蓝灯（GPIO2，低电平亮）表示关灯
- 光敏模块、HC-SR501 人体传感的接线见下文。当前固件由网页和 433 遥控控制，尚未用这两个传感器自动拨动舵机

## 硬件

| 部件 | 说明 |
| --- | --- |
| 主控板 | ESP8266 最小系统板，ESP-12F + CH340 |
| 舵机 | SG92R，180°，塑料齿。不要用 360° 连续旋转舵机 |
| 433MHz 接收头 | 超再生，5V 供电，DATA 需分压后进 GPIO |
| 433MHz 遥控 | 成品遥控 |
| 光敏模块 | 模拟输出 AO，进 ADC |
| 人体传感 | HC-SR501 |
| 供电 | 板载 USB-C，或 5V 充电宝 / 5V1A 以上适配器 |

## 电源排针

| 排针 | 含义 |
| --- | --- |
| J1 | 5V |
| J2 | GND |
| J3 | 3V3 |

供电请使用板载 USB-C。

⚠️注意：电脑 USB 口电流偏小，带 SG92R 时容易掉电。电脑 USB 适合下载程序，下载时拔掉舵机红线。带舵机运行时，用充电宝或 5V1A 以上适配器。

## 板上引出座

下列是各座上有哪些信号。物理排列以板上丝印为准。

| 引出座 | 包含的信号 | 说明 |
| --- | --- | --- |
| P3 | GND、3V3、TXD、RXD、IO5、IO4、IO0、IO2、IO15 | IO2 不要外接。IO0、IO15 是启动脚，不要挂负载 |
| P4 | GND、5V、ADC、IO16、IO14/SCL、IO12、IO13 | 舵机、433、人体传感、光敏的信号从这里取 |
| CN1 | 3V3、GND、IO4、IO14、IO12、IO5、IO2 | 3V3、GND 可用。不要用 IO2 |
| J1 / J2 / J3 | 5V / GND / 3V3 | 见电源排针 |
| P2 | DHT11 | 本项目不用，拔掉 |
⚠️注意：OLED 占用 GPIO2，本项目不用，拔掉。

## GPIO 对照

| GPIO | 板上位置 | 接到 | 说明 |
| --- | --- | --- | --- |
| GPIO12 | P4 IO12 | SG92R 信号线（橙） | 舵机 PWM |
| GPIO13 | P4 IO13 | 433 接收头 DATA，经分压 | rc-switch 接收 |
| GPIO14 | P4 IO14/SCL | HC-SR501 OUT，对地并 10k 下拉 | 人体传感 |
| ADC | P4 ADC | 光敏 AO，经分压 | ESP8266 ADC 量程约 0～1V |
| GPIO4 | 板上 LED2 | 绿灯，低电平亮 | 开灯指示 |
| GPIO2 | 模块蓝灯 | 蓝灯，低电平亮 | 关灯指示。启动时须为高，引出的 IO2 不要外接 |
| GPIO5 | P3 IO5 | 不使用 | 与 P2 的 DHT11 共用 |
| GPIO0 | P3 IO0 | 不使用 | 启动脚 |
| GPIO15 | P3 IO15 | 不使用 | 启动脚 |
| GPIO16 | P4 IO16 | 不使用 | — |
| TXD / RXD | P3 | 串口 | 115200 |

## 接线

### 舵机 SG92R

| 舵机线 | 接到 |
| --- | --- |
| 红（电源正） | J1 5V |
| 棕（地） | J2 GND |
| 橙（信号） | P4 IO12 |

### 433MHz 接收头

| 接收头 | 接到 |
| --- | --- |
| VCC | J1 5V |
| GND | J2 GND |
| DATA | P4 IO13 |
| 天线 | 约 17 cm，拉直，远离电源和舵机 |

超再生接收头的距离大约是室外空旷 5 m、室内 2 m。墙体、人体遮挡、WiFi 和附近其他 433 信号会再缩短距离。需要更远的室内覆盖时，可换成超外差接收头（例如 RXB6 / SYN470R）。遥控码和 IO13 前的分压可以沿用，更换前核对新模块的引脚丝印。

### 光敏模块

优先使用 3.3V 供电。

| 光敏 | 3.3V 供电 |
| --- | --- |
| VCC | J3 3V3 |
| GND | J2 GND |
| AO | ADC |

### 人体传感 HC-SR501

| HC-SR501 | 接到 |
| --- | --- |
| VCC | J1 5V |
| GND | J2 GND |
| OUT | P4 IO14 |

## 指示灯
该项可通过编程自定义（LED1 常亮除外）
| 灯 | 引脚 | 电平 | 含义 |
| --- | --- | --- | --- |
| LED2 绿灯 | GPIO4 | 低电平亮 | 开灯 |
| ESP-12F 蓝灯 | GPIO2 | 低电平亮 | 关灯 |
| LED1 | 电源指示 | — | 上电常亮，不表示开关状态! |

上电默认关灯，蓝灯亮。舵机在收到第一次开灯命令前不动作。

## 软件

| 项目 | 值 |
| --- | --- |
| 开发环境 | Arduino IDE |
| 板型 | NodeMCU 1.0 或 Generic ESP8266 Module |
| 串口 | 115200 |
| WiFi 热点 | `ESP-Switch` |
| 热点密码 | `12345678` |
| 网页 | http://192.168.4.1 |
| 开灯 | `/on`，舵机 40° |
| 关灯 | `/off`，舵机 140° |
| 库 | ESP8266WiFi、ESP8266WebServer、DNSServer、Servo、rc-switch |

rc-switch 在库管理器中搜索 “rc-switch”，作者 Suat Özgür。

程序引脚（仅供参考）：

```cpp
const int PIN_SERVO   = 12;
const int PIN_RF      = 13;
const int PIN_LED_ON  = 4;   // LED2 绿灯，低电平亮
const int PIN_LED_OFF = 2;   // 模块蓝灯，低电平亮

const int ANGLE_ON  = 40;
const int ANGLE_OFF = 140;

const unsigned long CODE_ON  = 6418696;
const unsigned long CODE_OFF = 6418692;
```
舵机脉宽使用 `servo.attach(PIN_SERVO, 500, 2400)`。

## 使用

1. 按上文接线，用充电宝或 5V 适配器给板子供电。
2. 用 Arduino IDE 选择 NodeMCU 1.0 或 Generic ESP8266（和 12E 通用），串口监视器设为 115200，烧录程序。
3. 手机连接热点 `ESP-Switch`，密码 `12345678`，浏览器打开 http://192.168.4.1。
4. 网页上的开灯、关灯，或 433 遥控的对应按键，会把舵机转到 40° 或 140°。
5. 再次发送已经处于的状态时，对应指示灯闪烁，舵机不动。
# 三、3D 模型
3D 模型已经上传至仓库：
Switch-v1.0.stl是开关主体，V_switch (1).stl是适应于豆式开关的部件
<p align="center">
  <img src="pictures/微信图片_20261208205439_393_88.png" width="500" />
  <img src="pictures/微信图片_20261208210828_394_88.png" width="500" />
</p>

该 3D 模型只适用于对应尺寸的板卡，**只可小不可大！**
<p align="center">
  <img src="pictures/微信图片_20261209110101_418_88.png" width="700" />
</p>

# 四、ESP8266
8266 原型板已提交到仓库，可以嘉立创打印，买回来自己贴片。
**建议还是上网买成品板，这样不需要自己手工焊接贴片。**
