# # ROS
تثبيت نظام روز على نظام تشغيل اوبنتو installing ROS Noetic on last Ubuntu 20.04 OS
بعد تثبيت نظام تشغيل اوبنتو 20.04 virtualbox يجب تثبيت آخر إصدار من نظام 

##  نقوم بفتح الترمينال terminal
 
Alt/Ctrl/T

##  نكتب الكود التالي:
 
wget -c https://raw.githubusercontent.com/qboticslabs/ros_install_noetic/master/ros_install_noetic.sh && chmod +x ./ros_install_noetic.sh &&./ros_install_noetic.sh

 ## ثم enter

##  enterسيطلب منا كلمة مرور الحساب ندخلها لكنها لن تظهر ونضغط
##  
##   1ثم enter ننتظر بعض الوقت حتى يتوقف التحميل نضغط

##  full-deskt سيتم تثبيت

##  بعد انتهاء التثبيت نقوم باستعراض النسخة

## للتأكد من أن التثبيت تم نكتب الكود التالي:
##  
 rosversion -d 


 noetic تشير لنجاح التثبيت
