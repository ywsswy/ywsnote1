vscode上搞定一切（安装STM32CubeIDE for Visual Studio Code插件，插件里能跳转到stm32cubeMX（可视化配置&生成芯片初始化代码的工具））

https://www.bilibili.com/video/BV1dzmsBUESe/?spm_id_from=333.788.videopod.sections&vd_source=1ef9bea1dabc59f46a582d9b2170f58d

https://www.bilibili.com/video/BV1bv4y1R7dp/?spm_id_from=333.788.video.desc.click&vd_source=1ef9bea1dabc59f46a582d9b2170f58d


# 常用串行通信接口
- 串口（UART/通用异步收发器）：设备之间传输数据的一种方式,TX发送，RX接收；需要双方约定波特率；常见工具：usb-ttl（CH340、CP2102、YD-link）（特定单片机通过特定boot模式可以支持串口的方式烧录程序，但是调试肯定是调试不了的）；属于全双工异步通信
- IIC/I2C：同步半双工，有SCL：同步时钟线；SDA：数据输入/输出线；
- SPI：全双工同步通信

# 其他概念
- TTL 电平：用 0V​ 表示逻辑“0”（低电平），用 3.3V 或 5V​ 表示逻辑“1”

# 常规的烧录 调试：
- SWD接口(serial wire debug)要2跟线：CLK、DIO
-- DAP-Link：一套调试器固件(调试器)，里面包含了CMSIS-DAP（是一种调试协议标准）；
-- ST-Link
-- J-Link：更贵一点，既支持SWD又支持JTAG
- JTAG接口：更老(要5跟线)
