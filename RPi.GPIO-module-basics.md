### 一.导入模块
    import RPi.GPIO as GPIO
### 二.管脚编号
编号方式有两种，一种是BOARD，即按照开发板实际的管脚顺序进行编号，从左到右，从上到下，一次为1~40.

    GPIO.setmode(GPIO.BOARD)

另一种编号方式为BCM，即按照寄存器编号：

    GPIO.setmode(GPIO.BCM)

通过下面的命令可查询管脚编号方式：将返回GPIO.BOARD, GPIO.BCM or None

    mode=GPIO.getmode()

### 三.关闭警告

    GPIO.setwarnings(False)

### 四.设置管脚

    GPIO.setup(channel, GPIO.IN) #设置为输入
    GPIO.setup(channel, GPIO.OUT) #设置为输出
    GPIO.setup(channel, GPIO.OUT, initial=GPIO.HIGH) #初始化为高电平

#### 使用列表一次设置多个管脚

    chan_list = [11,12] 
    GPIO.setup(chan_list, GPIO.OUT) #一次设置多个管脚

#### 设置输入输出

    GPIO.input(channel)  #return either 0 / GPIO.LOW / False or 1 / GPIO.HIGH / True
    GPIO.output(channel, state)  #State can be 0 / GPIO.LOW / False or 1 / GPIO.HIGH / True.

#### 输出多个管脚

    chan_list = [11,12]                             # also works with tuples
    GPIO.output(chan_list, GPIO.LOW)                # sets all to GPIO.LOW
    GPIO.output(chan_list, (GPIO.HIGH, GPIO.LOW))   # sets first HIGH and second LOW

### 五.清除管脚电平
在程序退出时要清楚管脚的电平，否则下次运行时任为上次程序退出时的电平

    GPIO.cleanup()  #程序退出时清除所有电平状态
    GPIO.cleanup(channel)  #清除单个管脚的电平
    GPIO.cleanup( (channel1, channel2) )  #清除一组电平
    GPIO.cleanup( [channel1, channel2] )

### 六.查看开发板的信息和 RPi.GPIO的版本信息

    GPIO.RPI_INFO
    GPIO.RPI_INFO['P1_REVISION']
    GPIO.VERSION    #To discover the version of RPi.GPIO:
