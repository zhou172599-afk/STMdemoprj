核心功能

1.TIM+ADC+DMA自动化44kHZ接收接收数据；

2\.将接收的数据去掉ADC偏置后输入到FFT算法；

3\.将处理的振幅数组绘制成柱子显示在屏幕上；

TIM+ADC+DMA自动化就是初始化联动；

Spectrum\_Init();//初始化FFT函数和LCD初始化（软件模拟spi）；

&nbsp;	|

collect\_datafun();//启动定时器和DMA转运；

&nbsp;	|

Processing\_datafun（）；//数据处理函数，FFT算法处理数据，绘制柱子；





