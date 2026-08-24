
# Definition 定义

It enables industrial equipment from different manufacturers (such as PLCs, sensors) to communicate and exchange data with each other.

# Modbus Register 寄存器

It's a Data Address Mapping Modbus Point List . This data point list defines how system data item is mapped to its specific address/

# Modbus Slave & NetAssist 通信

如果在Modbus Slave 把4号位置的 0x0000 改成 0x0001 然后用NetAssist发送指令去读取它。

1. 发送指令
	00 00                 00 00             00 06                     01                   03 
	请求流水号         协议标识符     后续数据长度(6)     设备地址        功能码 (03读 holding registers / 06写 holding registers)
	00 04                                          00 01
	起始寄存器地址 (0x0004)          读取寄存器数量

接收响应
00 00 00 00 00 05 01 03 02    **00 01** 真实读到的数据


# ESS 和 输送线寄存器通信


-conveyor -code 3 
-node -id 6 -writeAddress 0x000A -default direction 100 
	-reader -type BARCODE -address 0x0006 quantity 5 

PERMIT 允许放箱
BARCODE 箱子条形码
FLAG 料箱到达


 假设有A12345, NetAssist 需要去 Modbus 读
 1. 首先去 https://www.qqxiuzi.cn/bianma/ascii.htm  转换ASCII码变成1进制
 2. 然后 0x0006 代表 modbus slave 第六号位修改后面五位的value。
 3. 00 00 00 00 00 06 01 05 00 03 
	 1. 注意中间的 05 不是 06 因为 modbus 的开始是0
	 2. 一个字符比如 ('A',  '0') 是一个字节，但是是两个16进制字符 




 

