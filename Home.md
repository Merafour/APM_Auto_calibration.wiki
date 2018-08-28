Welcome to the APM_Auto_calibration wiki!

开发环境： Qt；

语言：C++；

板卡：树莓派3b+；

校准方式：六面校准加速度计；

电机：42式两相四线步进电机；

归零：使用红外传感器检测水平与垂直方向零位，校准误差取决于安装误差；

校准：解压出pilot目录，拷贝到树莓派的"/boot"目录，即"/boot/pilot",第一次配置请在树莓派上执行 pilot目录下的 "first.sh"脚本，以将程序设置为开机启动，要切换到LCD显示请执行 "lcd_show.sh"脚本。pilot目录下的pilot即为校准程序，使用从[Releases](https://github.com/Merafour/APM_Auto_calibration/releases)下载的最新的 pilot 程序替换，最新的程序支持微调校准机械零位，并支持使用关机键长按关机。配置好了之后按下校准开关程序自动校准，叫准过程中只要不出错可以不使用显示器，直接通过LED观察校准结果，校准完成自动归零。

GPIO资源分配请看[motor_obj.cpp](https://github.com/Merafour/APM_Auto_calibration/blob/master/motor_obj.cpp)与[backthread.cpp](https://github.com/Merafour/APM_Auto_calibration/blob/master/backthread.cpp)的初始化部分。
