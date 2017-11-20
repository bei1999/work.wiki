## 什么是 Android 8.0？

Android 8.0 是全新版本，它优化了电源及性能，并提供了多种全新方式来扩展您的应用。

*  通知渠道
*  画中画
*  自动填充
*  自适应图标

## 针对 Android 8.0 开发应用
### 更新构建配置

`android {`

  `compileSdkVersion 'android-O'`

  `buildToolsVersion '26.0.0-rc2'`

  `defaultConfig {`

    targetSdkVersion 'O'

  `}`

  `...`

`}`

`dependencies {`

  `compile 'com.android.support:appcompat-v7:26.0.0-beta1'`

`}`

`// REQUIRED: Google's new Maven repo is required for the latest`

`// support library that is compatible with Android 8.0`

`repositories {`

    maven {

        url 'https://maven.google.com'

    }

`}`


### 从清单文件中移除广播接收器
 由于 Android 8.0 引入了新的广播接收器限制，因此您应该移除所有为隐式广播 Intent 注册的广播接收器。将它们留在原位并不会在构建时或运行时令应用失效，但当应用运行在 Android 8.0 上时它们不起任何作用。

显式广播 Intent（只有您的应用可以响应的 Intent）在 Android 8.0 上仍以相同方式工作。

### 后台服务限制
在 Android 8.0 之前，创建前台服务的方式通常是先创建一个后台服务，然后将该服务推到前台。

Android 8.0 有一项复杂功能；系统不允许后台应用创建后台服务。 因此，Android 8.0 引入了一种全新的方法，即 Context.startForegroundService()，以在前台启动新服务。

在系统创建服务后，应用有五秒的时间来调用该服务的 startForeground() 方法以显示新服务的用户可见通知。

如果应用在此时间限制内未调用 startForeground()，则系统将停止服务并声明此应用为 ANR。

## 测试 Android 8.0 应用

![android 0 test](http://o8ra1yomr.bkt.clouddn.com/android%200%20test.png)

## 影响面向android O 8.0 应用：

1. 后台限制 

* startService() 将抛出 IllegalStateException 

* 限制在AndroidManifest.xml中注册接收隐式广播，如ACTION_PACKAGE_REPLACED ，但也有些例外如ACTION_BOOT_COMPLETED，ACTION_LOCALE_CHANGED（所有例外参考文末连接）。（注意此部分限制都是只针对targetSdkVersion为android O，或者编译的SDK为android O及以上的的，低于的则不受影响）

2. 隐私相关变化 

* 获取系统属性net.dns1、net.dns2、net.dns3 和 net.dns4不再可用 

* 不再支持 Build.SERIAL，而改为 Build.getSerial()

3. 本地库变化 
在Android O上强制要求Segment不能同时具备写和可执行，如数据段不可执行，代码段不可写。

4. ContentProvider的变更通知 
调用 ContentResolver.notifyChange()和registerContentObserver(Uri, boolean, ContentObserver) 实现通知和监听某些Uri上的变化，在Android O上则要求uri对应的ContentProvider要正确定义，但是没有定义会有怎样的问题并没有提及

5. 应用快捷方式变化 
以com.android.launcher.action.INSTALL_SHORTCUT广播方式创建快捷方式不再有效，而要使用 ShortcutManager的 requestPinShortcut()方法。

6. 其他 
Alter Window的显示，集合排序方法的变化和获取用户帐号权限变化等。
