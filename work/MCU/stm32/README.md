vscode上搞定一切（安装STM32CubeIDE for Visual Studio Code插件，插件里能跳转到stm32cubeMX（可视化配置&生成芯片初始化代码的工具））

所以整个流程是：
（1.1）stm32cubeMX里创建对应芯片的工程（后缀是.ioc文件，内容是明文的配置）；
Project Manager配置：project location配置根目录，无需带项目名；structure选basic（头文件和c文件分离）；IDE选择Cmake
（1.2）基础配置；system core，GPIO可以配置普通输出引脚（可视化芯片图可以单击引脚设置为GPIO_Output，详细编辑里可以设置用户自定义标签-生成的代码就作为宏定义）；SYS，Debug设置为SWD；Connectivity，可以配置USART串口波特率；
（1.3）时钟配置里，如果没有报错就不动；可以用内部晶振HSI，外部晶振是HSE；
（1.4）点击生成代码（首次生成建议初始化git以便后续跟踪变更）（代码里会有注释标明的用户代码区块，如果后续调整引脚设置可以重新生成代码，用户代码区块不会被覆盖，所以可以放心原地重新生成，CMakeLists.txt的话根目录的只有第一次会生成，其他目录的每次都会覆盖，所以用户要改CMakeLists.txt只能改根目录的）
（2.1）vscode打开这个目录，首次打开需要在stm32插件里触发setup，模式选debug；（注意各种弹窗提示只管stm32插件触发的，不用管其他插件触发的），会生成build/Debug目录；
（2.2）然后在cmake插件里build，生成elf文件
（3.1）发起烧录+调试，安装cortex-debug插件，下载openOCD（https://github.com/xpack-dev-tools/openocd-xpack/releases）；
（3.2）vscode的debug插件里配置launch.json：(其中liveWatch表示可以在cortex live watch里实时刷新查看变量-不过最好是全局变量，preLaunchTask表示每次debug前会自动调用一次cmakebuild)

```
{
	"version": "0.2.0",
	"configurations": [
		{
			"cwd": "${workspaceRoot}",
			"executable": "build/Debug/${workspaceFolderBasename}.elf",
			"name": "Debug with OpenOCD",
			"request": "launch",
			"type": "cortex-debug",
			"servertype": "openocd",
			"configFiles": [
				"interface/cmsis-dap.cfg",
				"target/stm32l4x.cfg"
			],
			"serverpath": "C:/Program Files/xpack-openocd-0.12.0-7-win32-x64/xpack-openocd-0.12.0-7/bin/openocd.exe",
			"searchDir": [
				"C:/Program Files/xpack-openocd-0.12.0-7-win32-x64/xpack-openocd-0.12.0-7/openocd/scripts"
			],
			"runToEntryPoint": "main",
			"showDevDebugOutput": "raw",
			"gdbPath": "C:/Users/23889/AppData/Local/stm32cube/bundles/gnu-tools-for-stm32/14.3.1+st.2/bin/arm-none-eabi-gdb.exe",
			"preLaunchTask": "CMake: clean rebuild",
			"liveWatch": {
				"enabled": true
			}
		}
	]
}
```



https://www.bilibili.com/video/BV1dzmsBUESe/?spm_id_from=333.788.videopod.sections&vd_source=1ef9bea1dabc59f46a582d9b2170f58d

https://www.bilibili.com/video/BV1bv4y1R7dp/?spm_id_from=333.788.video.desc.click&vd_source=1ef9bea1dabc59f46a582d9b2170f58d




https://www.st.com.cn/resource/en/reference_manual/rm0394-stm32l41xxx42xxx43xxx44xxx45xxx46xxx-advanced-armbased-32bit-mcus-stmicroelectronics.pdf





## 注意事项
- 断电不能设置太多，硬件断点好像只支持4/6个，不然会报错；
- 烧录报错也可以kill一下openocd/gdb等进程