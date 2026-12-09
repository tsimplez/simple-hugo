---
title: 团子 bmcu-esp
date: 2026-11-06
slug: bmcu
categories:
    - bmcu
tags:
    - bmcu
---

# 项目简介 (团子 BMCU-ESP)
致力于统一 BMCU 固件(针对EPS32系列)
- 全io可配置
- 项目切换(允许有多个不同pcb)
- 支持多种挤出机 tt电机 n20电机 电磁离合 以及 370电机
- 模块的自由扩展

非常欢迎大家来根据本项目做出独属于自己的 BMCU

- [交流群 1093447641 欢迎加入](https://qm.qq.com/q/hrK8NNwo6Y)
- [BOM清单 https://b.242499.xyz/bmcu](https://b.242499.xyz/bmcu)
- [仓库 https://github.com/tsimplez/bmcu-esp](https://github.com/tsimplez/bmcu-esp)
- [pcb https://oshwhub.com/tz_simple/project_vsifmgrt](https://oshwhub.com/tz_simple/project_vsifmgrt)
- [挤出机模型地址 https://makerworld.com.cn/zh/models/3120969](https://makerworld.com.cn/zh/models/3120969)

团子 BMCU 是一套面向 3D 打印机的自动材料更换控制单元固件，实现了与 Bambu Lab 打印机的 BambuBus 通信协议

> 本固件基于社区逆向工程实现，与 Bambu Lab 官方无关，仅供学习研究，非官方支持版本

## 烧录教程

| 板型 | ESPHome Web 首次烧录 | BMCU 网页 OTA 更新 |
| --- | --- | --- |
| ESP32-S3（16 MB Flash、OPI PSRAM） | `esp32s3-*.factory.bin` | `esp32s3-*.bin` |
| 合宙 ESP32-C3 经典款 / 简约款 | `esp32c3_air-*.factory.bin` | `esp32c3_air-*.bin` |

ESPHome Web 手动选文件时会擦除 Flash 并从 `0x0` 写入；普通 `.bin` 只包含应用，不能用于这个烧录入口。已能正常启动且需要保留设置时，请使用 BMCU 网页 OTA

1. 在 [Releases](https://github.com/tsimplez/bmcu-esp/releases) 下载对应板型的 `.factory.bin` 完整镜像
2. 电脑使用typec连接好esp32
3. 打开 [在线烧录网站](https://web.esphome.io)
4. 点击连接 -> 左上角选择串行端口 -> 点击安装（在 准备首次使用 旁边） -> 选择下载好的固件安装就可以了
5. 最后连接esp32 的 wifi（BMCU_xxxxxx）访问 [192.168.4.1](http://192.168.4.1) 或 [http://bmcu.local](http://bmcu.local)

在 Web 管理页的「配网」中可切换「WiFi 指示灯」。关闭后，配网、连接和重连期间均保持熄灯。设置立即生效，重启或忘记网络后保留。旧配置默认开启，恢复出厂设置后重新开启

## 和打印机连接
BMCU 先不和打印机连接 打印机
1. AMS类型切换 AMS/AMS 2 Pro/AMS HT
2. 版本需要 01.07.02.00

(不然就第一次有效，后续打印会失败(具体可以看这个 https://github.com/jarczakpawel/BMCU-C-PJARCZAK/blob/main/bmcu-vs-firmware-locks.md))
3. 都准备好后接线, 接线为【A - A】【B - B】【GND - GND】【24v - 24v】(这个24v可以不要，用数据线供电就行)

拓竹A1打印机端 4P接口线序

<img src="/bmcu/ams2.png" alt="ams2.png" height="160"> <img src="/bmcu/ams1.png" alt="ams1.png" height="160">

## 扩展说明
- 通道微动（每个通道一个，实现自吸和耗材在线检测、辅助进料）
- 缓冲微动（设置在各电机处）辅助送料，减轻打印机压力(阻力变小，打印机更轻松的拉动耗材)并减少空打情况
- 五通缓冲微动（和缓冲微动一样的原理，但是只有一个）打印机进料会导致五通下压，下压会触发微动开关并短暂启动电

可在网页选择「压下补料一次」（默认）或「压住间歇补料」。两种方式共用进料时长；间歇模式在电机停下后等待设定的间隔，仍压着才启动下一轮，松开不打断已启动的一轮

[适配机械键盘按键轴体 模型地址 https://makerworld.com.cn/zh/models/1911184-huan-chong-wei-dong-gua-pei-ji-jie-jian-pan-an-jia](https://makerworld.com.cn/zh/models/1911184-huan-chong-wei-dong-gua-pei-ji-jie-jian-pan-an-jia)

[适配K12微动-21x6.4mm 模型地址 https://makerworld.com.cn/zh/models/1911156-huan-chong-wei-dong-gua-pei-k12wei-dong-21x6-4mm](https://makerworld.com.cn/zh/models/1911156-huan-chong-wei-dong-gua-pei-k12wei-dong-21x6-4mm)

- 单霍尔（需要搭配 home assistant (不然没办法知道当前阶段是否在打印)）（本项目独有）

需要把 离线 切换回 在线或者自动（功能使用电机堵转实现（打印机会退料在进料（只能直接离线）有概率提示堵转））

## 方案

### 最低成本（杜邦线计划）（无io扩展模块，4色（最低24元）或者8色）
*** 必须 ***
- esp32（合宙esp32c3）
- tt电机（1/48黑头单轴）
- ttl转485模块（TX和RX最好，有DE也可以用就是了）
- drv8833电机驱动（黑版最好）
- 杜邦线

--- 可选 ---
- pcb版（没有画，用杜邦线连接吧）
- 微动（三脚带柄13.5mm按键微动）
- 弹簧外径5*长度10*线径0.4
- M3*20沉头螺丝
- M3*5沉头螺丝
- AMS数据线（4pin公对公，原厂线序，不是延长线）
- MX3 2*2 弯针座

### 团子pcb板子（最大支持16色）
*** 必须 ***
- esp32（合宙esp32c3）
- tt电机（1/48黑头单轴）
- ttl转485模块（TX和RX最好，有DE也可以用就是了）
- drv8833电机驱动（黑版最好）
- 杜邦线

--- 可选 ---
- [嘉立创pcb版 https://oshwhub.com/tz_simple/project_vsifmgrt](https://oshwhub.com/tz_simple/project_vsifmgrt)
- 微动（三脚带柄13.5mm按键微动）
- PCF8575 (io扩展模块)
- AMS数据线（4pin公对公，原厂线序，不是延长线）
- MX3 2*2 弯针座
- 弹簧外径5*长度10*线径0.4
- M3*20沉头螺丝
- M3*5沉头螺丝

## 关于 BMCU
### 通信方式说明
1. 485(和官方AMS一样),方便(推荐)
2. mqtt(局域网通信),不限制打印机版本和机型.不过这样手机就不能发起打印了

### 工作方式说明
- 没离合的挤出机 打印中 电机必须启动（耗电，电机容易坏）
- 有离合的挤出机 可以在打印中 电机不启动,阻力会大一点。可以通过 五通微动 缓存 让打印中电机也启动，助力减小

### 功能说明
- 微动 进料的第一个微动（实现自吸和耗材在线检测） 第二个微动（实现最大退料距离）
- 霍尔
  一般都是用来实现缓冲功能（可以减少对打印头的压力，打印机拉耗材更轻松）
  也可以用来实现耗材空打和检测（本项目就是）

### 网页布局与日志

- 页头「网页连接」同时显示当前模式（WebSocket 或 HTTP 轮询）与连接状态，点击可打开「网页设置」并定位到「网页通信方式」
- 右上角「网页设置 → 布局方式」可选自动、水平优先或垂直，只保存在当前浏览器。自动在窗口宽度达到 1200 CSS 像素时并排，水平优先从 960 CSS 像素开始，低于该宽度仍用单列
- 横排时状态、设置和日志都铺满窗口可用宽度。状态页左侧为「通道」，右侧上下排列「I2C 设备与温湿度」和「运行状态」；设置页左列为通信方式、I2C 总线和五通总微动，中列为通道配置，右列为 AMS 序列号与版本、设备操作
- 日志页宽窗默认同时显示主板和 BambuBus 日志，也可单独查看一路；窄窗可点「同时显示」上下查看。两路各自筛选、滚动、清空和下载，同时显示不会开启 BambuBus 原始报文记录

### Home Assistant 打印机状态

- 在「选择打印机实体」中选择一台打印机，可填入同机的当前阶段、打印状态和挤出机耗材实体。找不到或有多项匹配的字段留空，也可手动调整；点「保存实体选择」才生效
- 挤出机耗材状态可留空。保存 `binary_sensor.*_extruder_filament` 后，页头显示有料、无料或未知，只用于显示，不参与电机控制；升级保留原 HA 连接和两项打印状态实体

## 关于挤出机
### tt挤出机模型
以下两种方案来自群内大佬【Ethan QQ: 12204597】
- 【tup】可用【压脉带(医院打针前 绑大手臂那个)】替换 规格【内径4，外径8】
- 齿轮可以用【滚花螺母(中间接触耗材处需要打磨一下)】替换 规格【m6 6~12 10】

### 进料问题
- [到五通不进料  https://b23.tv/3ujCycz](https://b23.tv/3ujCycz)
- 离合型tt挤出力比较小

## BOM清单
也可以看这个清单 https://b.242499.xyz/bmcu
### 必须
| 品名 | 参考图  | 数量 | 说明 |
|---|---|---|---|
| esp32 | <img src="/bmcu/esp32c3.jpeg" alt="esp32c3" height="160">  | 1 | 简约 和 经典 都可以 |
| RS485模块 TTL转RS485 | <img src="/bmcu/485.png" alt="485" height="160"> <img src="/bmcu/485de.png" alt="485de" height="160"> | 1 | 两种都可以 |
| PCF8575 | <img src="/bmcu/PCF8575.png" alt="PCF8575" height="160">| 2 | 一个就是4色 两个就是8色 3个12色 4个16色 |
| DRV8833电机驱动 | <img src="/bmcu/DRV8833.png" alt="DRV8833" height="160">| 4 | 一个控制两个电机 |
| TT电机 1/48黑头单轴 | <img src="/bmcu/tt.png" alt="tt电机" height="160">| 8 | 白头应该也可以 几色就几个 |
| 压板弹簧外径5*长度10*线径0.4 |  | 8 | 无所谓，长了就剪 |
| M3沉头螺丝 |  | * | 推荐每个规格都买(平时也用的到) 一种的话推荐(M3*20 长了就剪) |

### 可选
| 品名 | 参考图  | 数量 | 说明 |
|---|---|---|---|
| 三脚带柄13.5mm按键微动 | <img src="/bmcu/wd.png" alt="wd" height="160"> | 8 | 可以不要 功能(可自吸和耗材在线检测) 至少一个电机一个|
| AMS数据线（4pin公对公，原厂线序，不是延长线） | <img src="/bmcu/ams.png" alt="线" height="160">| 1 | 杜邦线也不是不能用 打印机ams接口是(上左 B 上右 A 下左 GND 下右 24V)和485模块的关系是(A接A B接B) |
| MX3 2*2 弯针座 | <img src="/bmcu/amsm.png" alt="amsm" height="160"> | 1 | AMS数据线接口 |
| mini 5V电源模块 | <img src="/bmcu/dy.png" alt="电源" height="160">| 1 | 不用也可以 用手机数据线(type-c)接esp32 |
| 2.54排母，要4P 5P 6P 10P 16P 可以直接买一份1x40P的自己剪断 | <img src="/bmcu/pm.png" alt="pm" height="160">  | * | 不要也可以 直接焊接到pcb上(不方便拆) 买2P和3P组合使用也可以|
| xh2.54直针插座| <img src="/bmcu/xh.png" alt="xh" height="160"> | * | 一个电机一个 |
| 温湿度模块|  | * | 可选|

### 模块使用说明
#### 关于 485 模块
有点容易坏
显示 固件和打印机不匹配是正常的

就亮一个灯，很多种情况可以触发 a b gnd(地)可以随便接,只要24v线不要搞错就可以
1. web中 io没配置对
2. ab反了 有乱码日志
3. 烧录多次固件有时候就这样 没日志 彻底断电再插
4. 485坏了 没日志

#### PCF8575 说明
https://github.com/RobTillaart/PCF8575
- 只支持单纯的io输入输出（1 或者 0）
- 支持2.5v~5.5v(板子上使用了AMS1117-3.3)
- 焊接背后【vcc-vdd】后(vcc和两个vdd引脚相通)
- 如果给vcc电压是3.3v或者5v 推荐【短接背后焊点】这样可以不经过【AMS1117】

##### 多个的话
0x20 (默认) 项目需要的其他三个按照下面进行配置就可以了

两个io模块以上需要修改 需要在背后进行短接 接法如下

| I2C 总线地址 | A2  | A1 | A0 |
|---|---|---|---|
| 0x20 不需要动默认就是 | GND | GND | GND |
| 0x21 | GND | GND | VCC |
| 0x22 | GND | VCC | GND |
| 0x23 | GND | VCC | VCC |
| 0x24 | VCC | GND | GND |
| 0x25 | VCC | GND | VCC |
| 0x26 | VCC | VCC | GND |
| 0x27 | VCC | VCC | VCC |

#### DERV8833（黑色） 说明
- 支持3v~10v 背后短接焊点 EEP ULT都可以不接（板子上的灯似乎无法关闭）
- EEP 默认高电平 低电平为睡眠模式(目前不知道 短接背后焊点 有什么用，默认是不短接的，让EEP低电平可以睡眠)
- ULT 默认高电平 为保护输出(过热或电流过大输出低电平)

## 有关于市面上的 BMCU 项目
- 【Top ams】【天枢TTC DMS】【Ams Lite Mini 485】 （价格便宜 手动制作难度低（以后不用了,零件还可以拿来做其他的））
- 【孔明】【怪兽】【BMCU pro】【NeMCU】 （pcb贴片 价格贵 手动制作难度高）

[130电机和370区别 https://b23.tv/GiIful5](https://b23.tv/GiIful5)

n20电机声音比tt(130)电机小一点，所以力也小一点（不推荐）

### 天枢TTC
之前使用此方案的，可以很方便迁移到本项目（只需要加 一个esp32 ）
- 功能: 【RP2024(无联网功能)】【微动】【tt电机】【n20电机】【屏幕控制】
- 群: 981655616
- [教程 https://my.feishu.cn/wiki/N4bXwJpWUirYBFkMr81cw0umn72](https://my.feishu.cn/wiki/N4bXwJpWUirYBFkMr81cw0umn72)
- [仓库 https://github.com/hu504011383/Tianshu](https://github.com/hu504011383/Tianshu)
- [tt模型 https://makerworld.com.cn/models/1418429](https://makerworld.com.cn/models/1418429)
- [TTC模型 https://makerworld.com.cn/models/2226484](https://makerworld.com.cn/models/2226484)

### Top ams
之前使用此方案的，可以沿用上述局域网换料方式，或增加 TTL 转 RS485 模块后改用有线 BambuBus
- 功能: 【esp32】【微动】【tt电机】【n20电机】【mqtt（局域网）方案（使用这个手机就不能发送模型打印了!!!）】
- 群: 882091399
- [教程 https://docs.qq.com/doc/DVkZIR0NtYUtsenB6](https://docs.qq.com/doc/DVkZIR0NtYUtsenB6)
- [仓库 https://github.com/nccrrv/Top-AMS](https://github.com/nccrrv/Top-AMS)
- [tt模型 https://makerworld.com.cn/models/1418429](https://makerworld.com.cn/models/1418429)

### Ams Lite Mini 485
比较旧了，具体的没了解
[教程 https://docs.qq.com/doc/DVm9tRkhkSXF1ZGZi](https://docs.qq.com/doc/DVm9tRkhkSXF1ZGZi)

### 孔明(主板使用ttl烧录)
- 功能: 【霍尔】【双微动】【370电机】
- 群 981889040
- [教程 https://b23.tv/zsuv8dt](https://b23.tv/zsuv8dt)

### 怪兽(比孔明的主板多了typec烧录(340芯片)(烧录更简单))
- 功能: 【霍尔】【双微动】【370电机】
- 群 1025731130
- [教程](https://b23.tv/F88rm5g)
- 26-10-17: 配件包价格 185(塑料)

### BMCU pro
- 功能: 【霍尔】【双微动】【370电机】【回卷】
- 群 735647789
- [教程 https://www.yuque.com/yuqueyonghu-yxa2f7/uv47x9](https://www.yuque.com/yuqueyonghu-yxa2f7/uv47x9)

### NeMCU
- 功能: 【web页面】【esp32】【全霍尔】【370电机】
- 群 851019565
- [组装教程 https://www.bilibili.com/video/BV1mV4n6MELF](https://www.bilibili.com/video/BV1mV4n6MELF)
- [模型地址 https://makerworld.com.cn/zh/models/3193216](https://makerworld.com.cn/zh/models/3193216)

### ap-ams
- 功能: 【打印机中齿轮不咬合，需要两个电机实现】【tt电机】
- [仓库: https://github.com/applenana/AP-AMS](https://github.com/applenana/AP-AMS)
- [组装教程 https://b23.tv/9hSzVES](https://b23.tv/9hSzVES)
- [模型地址 https://makerworld.com.cn/models/166504](https://makerworld.com.cn/models/166504)

### 波兰固件（原始项目）
[仓库](https://github.com/jarczakpawel/BMCU-C-PJARCZAK)

#### 和 BMCU-esp(本项目) 的区别
本项目基于【天枢TTC】
然后 天枢TTC 似乎是基于 BMCU-C-PJARCZAK 的 V9 PJarczak 2026/2/24 07:04 修改而来

### 其他
#### 最新版本支持（第一次打印有效）
https://github.com/Le-Maxime/BMCU-U
https://github.com/jarczakpawel/BMCU-Flasher

欢迎补充内容