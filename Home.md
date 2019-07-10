systrace

1，systrace的前期准备
4.1以上
root
Android SDK Tools 20
python环境

2，systrace.py抓取systrace信息
systrace.py位于项目中external/chromium-trace目录下。
使用方法：
systrace.py [options] [category1 [category2 ...]]
options为命令参数
-a <package_name>：这个选项可以开启指定包名App中自定义Trace Label的Trace功能。也就是说，如果你在代码中使用了`Trace.beginSection("tag")`, `Trace.endSection`；默认情况下，你的这些代码是不会生效的，因此，这个选项一定要开启！
-t N：用来指定Trace运行的时间，取决于你需要分析过程的时间；还是那句话，在需要的时候尽可能缩小时间；当然，绝对不要把时间设的太短导致你操作没完Trace就跑完了，这样会出现`Did not finish` 的标签，分析数据就基本无效了。
-l：这个用来列出你分析的那个手机系统支持的Trace模块；也就是上面命令中 `[category1]`能使用的部分；不同版本的系统能支持的模块是不同的，一般来说，高版本的支持的模块更多。
-o FILE：指定trace数据文件的输出路径，如果不指定就是当前目录的`trace.html`。
category为系统模块。

例：
python systrace.py -h 查看帮助
python systrace.py frep workp idle input mmc app irp camera audio -o mytrace.html -b 10240 -t 10

python systrace.py参数简单说明:
参数名	意义
-h,--help	帮助信息
-o <FILE>	保存的文件名
-t N,--time=N	多少秒内的数据，默认为5秒，以当前时间点往后倒N个时间
-b N,--buf-size=N	单位为千字节,限制数据大小
-k <KFUNCS> --ktrace=<KFUNCS>	追踪特殊的方法
-l,--list-categories	设置追踪的标签
-a <APP_NAME>,--app=<APP_NAME>	包名
--from-file=<FROM_FILE>	创建报告的来源trace文件
-e <DEVICE_SERIAL>,--serial=<DEVICE_SERIAL>	设备号

其中常见系统模块标签可选项如下:
标签名	意义
gfx			Graphics
input		Input
view			View
webview		Webview
vm			Window Manager
am			Activity Manager
sm			Sync Manager
audio		Audio
video		Video
camera		Camera
hal			Hardware Modules
app			Applicatin
res			Resource Loading
dalvik		Dalvik VM
rs			RenderScript
bionic		Bionic C Library
power		Power Management
sched		Cpu Scheduling
irq IRQ		Events
freq			Cpu Frequency
membus		Memory Bus Utilization
idle			Cpu Idle
disk			Disk input and output
mmc		eMMC commands
load			Cpu Load
sync			Synchronization Manager
workq		Kernel Workqueues
memreliaim	Kernel Memory Reclaim
regulators	Voltage and Current Regulators
binder_driver	Binder IPC

(也可以用eclipse或Android Studio中的DDMS抓取systrace）

3,systrace信息分析
google浏览器中输入chrome://tracing/，然后upload上html。

操作按键解释：
w			放大
s			缩小
a			左移
d			右移
f			放大当前选定区域
m			标记当前选定区域
v			高亮VSync
g			切换是否显示60HZ的网络线
0			恢复trace到初状态，这里的是数字0，
h			切换是否显示详情
	搜索关键字
enter		显示搜索结果，可用← →定位搜索结果

模式切换
select mode：双击已选定区域能将所有相同的快高亮选中（数字1）；
pan mode：拖动平移视图（数字2）；
zoom mode：通过上/下拖动鼠标来实现放大/缩小功能（数字3）；
timing mode：拖动来创建或移动时间窗口线（数字4）；
可通过按数字1，2，3，4，切换鼠标模式。
 
a，Frame
每个应用都有一行专门显示frame，每一帧就显示为圆圈，正常绘制是1秒60帧，大约一帧16.6毫秒，在这个值以下是正常颜色绿色，如果超过它就会变成红色、黄色。非绿色的都说明有问题。这时需要通过’w’键放大那一帧，然后按‘m’键高亮，进一步分析问题。

b,Alert
Systrace能自动分析trace中的事件，并能自动高亮性能问题作为一个Alerts，Alerts信息揭示了原因和优化方向。
比如对于丢帧是，点击黄色或红色的Frames圆点便会有相关的提示信息；另外，在systrace的最右上方，有一个Alerts tab可以展开，这里记录着所有的的警告提示信息。


