### 一.上/下拉电阻
当一个引脚没有接任何东西时，它将保持**浮动**，即它的电平状态是不确定的！为了避免这种情况，使用一个上拉或者下拉电阻，用这种方法，输入默认是置高电平，在硬件上可能使用上/下拉电阻，一个10K的电阻式是必须的在输入引脚和3.3V(上拉)或者0V（下拉）之间。RPi.GPIO模块也可以在软件上通过配置Broadcom SOC达到同样的效果：

```py
GPIO.setup(channel, GPIO.IN, pull_up_down=GPIO.PUD_UP)
  # or
GPIO.setup(channel, GPIO.IN, pull_up_down=GPIO.PUD_DOWN)
```

### 二.检测输入
```py
if GPIO.input(channel):
    print('Input was HIGH')
else:
    print('Input was LOW')
```

通过使用循环来等待一个按键按下
```py
while GPIO.input(channel) == GPIO.LOW:
    time.sleep(0.01)  # wait 10 ms to give CPU chance to do other things
```

### 三.中断和边缘检测
一个电信号从低电平到高电平（上升沿）或者从高电平到低电平（下降沿）的变化状态是一个边界状态，通常，我们更关心输入的变化状态而不是它的值，这个改变状态是一个事件。
为了避免当你的程序正在做其他的事而错一个按键按下的事件，有两种方法去避免这种情况：
* wait_for_edge()  函数
* event_detected() 函数
* 一个线程回调函数当一个边沿信号被检测到

#### 1.wait_for_edge() 函数
这个函数是为了避免你的程序跑偏直到检测到一个边缘信号，比如上面的例子可以写成：

    GPIO.wait_for_edge(channel, GPIO.RISING)

注意你可以检测到类型为GPIO.RISING, GPIO.FALLING or GPIO.BOTH的变化信号。如果你仅仅想等待一个确定的时间，你可以使用超时参数：
```py
# wait for up to 5 seconds for a rising edge (timeout is in milliseconds)
channel = GPIO.wait_for_edge(channel, GPIO_RISING, timeout=5000)
if channel is None:
    print('Timeout occurred')
else:
    print('Edge detected on channel', channel)
```

#### 2.event_detected() 函数
这个函数是用在有其它进程的循环中，但是与轮询不同，它不会错过输入信号的改变当CPU忙于处理其它事情时
```py
GPIO.add_event_detect(channel, GPIO.RISING)  # add rising edge detection on a channel
do_something()
if GPIO.event_detected(channel):
    print('Button pressed')
```
注意你可以检测GPIO.RISING, GPIO.FALLING or GPIO.BOTH这几类信号。

#### 3.线程回调
RPi.GPIO运行第二个线程作为回调函数，这意味着回掉函数可以和你的主程序一起运行，直接返回一个边界，比如：
```py
def my_callback(channel):
    print('This is a edge event callback function!')
    print('Edge detected on channel %s'%channel)
    print('This is run in a different thread to your main program')
GPIO.add_event_detect(channel, GPIO.RISING, callback=my_callback)  # add rising edge detection on a channel
...the rest of your program...
```
如果你想要更多的回调函数
```py
def my_callback_one(channel):
    print('Callback one')

def my_callback_two(channel):
    print('Callback two')

GPIO.add_event_detect(channel, GPIO.RISING)
GPIO.add_event_callback(channel, my_callback_one)
GPIO.add_event_callback(channel, my_callback_two)
```
注意：回调函数是循序运行，不是同时发生的，这是因为这里只有一个线程被回调函数使用，被定义的每个回调函数按照顺序运行。

### 四.开关防反跳
你可能注意到回调函数对于每一次按键按下被超过一次的调用，这是**开关反弹**的结果，这里有两种方法处理反弹：

* 开关加一个0.1uF的电容
* 软件消抖
* 上面二者的结合

对于软件消抖，加一个bouncetime= parameter的参数在你指明了回调函数的地方，Bouncetime 参数应该是在毫秒的范围内，比如：
```py
# add rising edge detection on a channel, ignoring further edges for 200ms for switch bounce handling
GPIO.add_event_detect(channel, GPIO.RISING, callback=my_callback, bouncetime=200)
```
or

    GPIO.add_event_callback(channel, my_callback, bouncetime=200)

### 五.消除事件检测
可能你的程序不希望去检测边缘事件，它是可能的使用下面的语句去停止他们：

    GPIO.remove_event_detect(channel)


