## 前言
项目中涉及到直播流，项目开发之初用了一款老外付费提供的播放器jwplayer，在实际的使用过程中发现了一些问题，这真是一段不堪回首的往事🙈，当然我下面会说明这点。

## 关于jwplayer
既然我花钱了，为什么还是存在一些问题呢？？？
首先，jwplayer 主推网页端播放器，客户端其实就是对网页播放器的一层包装，常规的一些播放等的操作其实洗洗琢磨还是可以使用的，然而我们有非常强大的产品同学希望对播放器的皮肤文字按钮等深度定制，经过各种邮件和分析，有些已经解决，有些成了历史问题。。
有没有可能我们重新花钱去找一家公司？替我们完成所有的开发工作，并且扫清所有bug呢？

不用着急回答上面的疑问，我们先了解下一些基础知识

## CPU 架构
CPU架构是CPU厂商给属于同一系列的CPU产品定的一个规范，主要目的是为了区分不同类型CPU的重要标示。目前市面上的CPU分类主要分有两大阵营，一个是intel、AMD为首的复杂指令集CPU，另一个是以IBM、ARM为首的精简指令集CPU。两个不同品牌的CPU，其产品的架构也不相同，例如，Intel、AMD的CPU是X86架构的，而IBM公司的CPU是PowerPC架构，ARM公司是ARM架构。

上面说了pc端的cpu架构情况，Android 系统目前支持 ARMv5、ARMv7、ARMv8、 x86 、x86_64、MIPS 以及 MIPS64 共七种 CPU 架构，也就是说除此之外其他 CPU 架构的硬件并不能运行 Android 系统。

## 交叉编译
在某个平台上，编译另一种平台的可执行程序，就是交叉编译，比如在 x86 平台上，编译 arm 平台的可执行程序，这也是 Android 端使用最多的交叉编译类型。

在交叉编译时，由于主机与目标的体系架构、环境不同，所以交叉编译比本地编译复杂很多，需要一些工具来解决主机与目标不同特性的问题，这些工具构成的工具集就叫做交叉编译链。

## NDK
Android NDK 是在SDK前面又加上了“原生”二字，即Native Development Kit，因此又被Google称为“NDK”

## JNI
JNI是Java Native Interface的缩写，它提供了若干的API实现了Java和其他语言的通信（主要是C&C++）

##  FFmpeg 简介

 FFmpeg是一套可以用来记录、转换数字音频、视频，并能将其转化为流的开源计算机程序。它包括了领先的音/视频编码库libavcodec等。
* libavformat：用于各种音视频封装格式的生成和解析，包括获取解码所需信息以生成解码上下文结构
* 和读取音视频帧等功能；
* libavcodec：用于各种类型声音/图像编解码；
* libavutil：包含一些公共的工具函数；
* libswscale：用于视频场景比例缩放、色彩映射转换；
* libpostproc：用于后期效果处理；
* ffmpeg：该项目提供的一个工具，可用于格式转换、解码或电视卡即时编码等；
* ffsever：一个 HTTP 多媒体即时广播串流服务器；
* ffplay：是一个简单的播放器，使用ffmpeg 库解析和解码，通过SDL显示；

ffmpeg是一个国外著名的开源项目，当然站在巨人的肩膀上，你就会飞！😄由于FFmpeg是在LGPL/GPL协议下发布的（如果使用了其中一些使用GPL协议发布的模块则必须使用GPL协议），任何人都可以自由使用，但必须严格遵守LGPL/GPL协议。有很多播放软件都使用了FFmpeg的代码，但它们并没有遵守LGPL/GPL协议，没有公开任何源代码。于是被官方加入了耻辱黑名单，比如暴风影音、QQ影音等。

## android 平台编译ffmpeg
上面提到的了android 手机多种cpu架构，ffmpeg是一个处理视频的复杂操作开源项目。那么基于ffmpeg编解码，从0到1做个播放器有需要做哪些工作？
1. 编译 FFmpeg
2. 新建jni编写对应的C/C++调用FFmpeg编译生成的so库
3. ndk build 将该 C/C++ 文件编译成动态链接库，根据需求生成指定cpu架构so库
5. android 工程加载so动态库
6. 播放器的框架编写
7. 播放器的ui控制编写
8. 产品需求的开发修改

简单的说这个叫ffmpeg 的东西能处理视频的编解码，视频的一些处理工作，但我们需要的是一个播放器，播放器，而不是一个什么c，c＋＋的开发工具！如果我们花费大量的时间去从底层开始封装到使用，这样产品童鞋已疯！于是开始调研市面上的成品与半成品播放器。

## 调研
1. Vitamio

Vitamio是Android平台视音频播放组件，支持播放几乎格式的视频以及主流网络视频流（http/rtsp/mms等）
注：Vitamio 源自美拍一个做播放器的team，目前开发team解散了，无法联系合作。

2. VLC 

VLC 底层基于ffmpeg ios平台支持比较好，android 平台支持比较简陋，给出了android 一个集成的例子

3. ijkplayer

ijkplayer是b站开源的超级好用的视频播放器喔。ijkplayer Android和ios都可用，还支持多种视频的硬解码。底层编解码基于FFmpeg 的ffplay实现，国内各大直播平台很多基于它进行定制开发。

4. JiaoZiVideoPlayer

JiaoZiVideoPlayer 属于个人开发者项目，中文名节操视频播放器，基于android videoview实现的视频播放框架，可切换播放器引擎Ijkplayer Exoplayer Vitamio等。联系不到作者有版权问题。

5. GSYVideoPlayer

基于IJKPlayer，实现了多功能的视频播放器,开源项目有参考JiaoZiVideoPlayer部分代码，但后来做的扩展功能更丰富和强大
6. 阿里云播放器

联系客服，只做云服务，他们得播放器主要是以短视频录制，发布和直播使用

7. 网易云播放器

主要做云服务，卖的是浏览，播放器只是一个简易版本

8. 爱奇艺播放器

主要做云服务，卖的是浏览，播放器只是一个简易版本

9. 七牛播放器

封装的IJKPlayer 也是一个简易版本 需要二次开发，成本较高

10. 腾讯云播放器

主要做云服务，卖的是浏览，播放器只是一个简易版本

11. 美拍项目播放器

自己做了播放器相关集成，这块代码属于商业机密，无法合作。

12. 熊猫直播项目播放器

封装的IJKPlayer，cto答复没有这方面的合作业务。

13. 外包合作team

由于项目本身评估并不大，并且需要真正做过直播相关的项目团队，
*  联系熊猫直播的单独开发人员进行合作，由于熊猫直播基于ijkplayer二次封装只支持http，https需要重新编译动态库，并且熊猫直播对于底层的优化属于商业机密，某些开发者无法获取，所以失去了一些核心优化代码。暂时搁置。

## 总结
市面上做直播的平台如斗鱼，熊猫直播，美拍直播等都是内部team基于ijkplayer 继续的二次封装开发，比较大型的百度t5播放器，七牛云播放器等出于商业化考虑需要配合云服务使用，不能符合我们的需求。综上所述，目前的方案暂定尝试GSYVideoPlayer与VLC播放器通过进行开发，项目部分集成进行一个灰度测试比较使用的情况，时间充裕还是要基于IJKPlayer进行自己的播放器开发与维护。

## 参考
[CPU架构](https://baike.baidu.com/item/%E5%A4%84%E7%90%86%E5%99%A8%E6%9E%B6%E6%9E%84/8535061?fr=aladdin)

[FFmpeg官网](http://ffmpeg.org/)

[Vitamio官网](http://vitamio.org)

[VLC的android 集成项目地址](https://code.videolan.org/videolan/vlc-android)

[ijkplayer的github地址](https://github.com/Bilibili/ijkplayer)

[节操视频播放器地址](https://github.com/lipangit/JiaoZiVideoPlayer)

[GSYVideoPlayer github地址](https://github.com/CarGuo/GSYVideoPlayer)