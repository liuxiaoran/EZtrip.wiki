###android端规范
1. 结构
  1. 第一层目录按照功能分包；
2. 命名
  1. 每个类的打的Log的Tag 都是自己的类名，（如果不是请在调试完提交之前删除）
  2. drawable中图片名以下划线连接，并且开头的名称为应用到的模块的功能名,如果定义控件样式则紧跟控件类型
  3. layout 中布局名以下划线连接，并且开头的名称为模块功能名，其次为activity/fragment/dialog/**，后面的名称自定
  4. manifest、res中values dimens等文件 中一个模块的东西写一起，并且前后用注释划分
  5. id、（控件变量名） 命名为模块功能名_自定义_btn/tv/et/***
3. 代码
  1. 每个函数最好用标准注释头写注释 
  2. 代码提交之前格式化，不要有大量的无用代码注释
  
4. style
 1. 对于button 等的控件建议在style中写出，之后相应控件直接通过style=引用
5. dimens
 1. 字体大小引用dimens，不要随意写
6. 复用第三方库
 1. http通讯使用'com.loopj.android:android-async-http:1.4.+' 异步通讯
  [http://loopj.com/android-async-http/](http://loopj.com/android-async-http/)  
[https://github.com/loopj/android-async-http](https://github.com/loopj/android-async-http)
 2. 百度地图
 3. 聚合数据
 4. sharesdk
 5. mikepenz/AboutLibraries   
    Button : https://github.com/hoang8f/android-flat-button 
 6. 图片加载 [http://square.github.io/picasso/](http://square.github.io/picasso/)
 7. dialog : [https://github.com/afollestad/material-dialogs](https://github.com/afollestad/material-dialogs)
 8. matrial design : [https://github.com/navasmdc/MaterialDesignLibrary#dialog](https://github.com/navasmdc/MaterialDesignLibrary#dialog)
 9. android iconfy :[http://joanzapata.com/android-iconify/](http://joanzapata.com/android-iconify/)
            [https://github.com/JoanZapata/android-iconify](https://github.com/JoanZapata/android-iconify)
 10. android StickyListHeaders [https://github.com/emilsjolander/StickyListHeaders]
        
  
