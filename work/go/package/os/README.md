import os

// 二进制写文件

err = os.WriteFile("out.bin", pout, 0644)  // pout是 byte[]类型