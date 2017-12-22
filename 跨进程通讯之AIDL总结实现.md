## 前言
Linux中传统的跨进程通讯方式又很多，比如socket、信号量、管道、内存共享、消息队列，Android 是基于Linux,Android 系统设计了一个新的通讯机制，socket开销大，管道和队列拷贝次数多，而且Binder 考虑到的传输的安全性，但Binder 机制很庞大，google android 人员考虑到了这些情况，提供了一个简便的跨进程方式，应用开发者编写Binder Service 提供了AIDL,全程Android Interface Description Language,即Android接口描述语言，下面通过一个之前工作中的下载服务独立进程例子模拟下这个过程。
## 实现
android 系统中 Binder 跨进程通讯机制，下面是通过aidl方式实现，代码如下：
```java
/**
 * author : lzb
 * e-mail : 
 * time   : 2017/12/22
 * desc   : download interface
 * version: 1.0
 */
public interface IDownload {

    boolean start();

    boolean onPause();

    boolean onStop();

}

/**
 * author : lzb
 * e-mail : 
 * time   : 2017/12/22
 * desc   :
 * version: 1.0
 */
public class DownloadBinder extends Binder implements IDownload {
    @Override
    public boolean start() {
        return true;

    }

    @Override
    public boolean onPause() {
        return true;

    }

    @Override
    public boolean onStop() {
        return true;

    }
}

/**
 * author : lzb
 * e-mail : 
 * time   : 2017/12/22
 * desc   : 构建下载服务
 * version: 1.0
 */
public class DownloadService extends Service{
    @Nullable
    @Override
    public IBinder onBind(Intent intent) {
        return new DownloadBinder();
    }
}

/**
 * author : lzb
 * e-mail : 
 * time   : 2017/12/22
 * desc   : test
 * version: 1.0
 */
public class DownloadTestActivity extends Activity {

    @Bind(R.id.startBt)
    Button startBt;
    @Bind(R.id.pauserBt)
    Button pauserBt;
    @Bind(R.id.stopBt)
    Button stopBt;
    @Bind(R.id.stateTv)
    TextView stateTv;
    private DownloadBinder downloadBinder;

    @Override
    protected void onCreate(@Nullable Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_download);
        ButterKnife.bind(this);

        ServiceConnection connection = new ServiceConnection() {
            @Override
            public void onServiceConnected(ComponentName name, IBinder service) {
                downloadBinder = (DownloadBinder) service;
            }

            @Override
            public void onServiceDisconnected(ComponentName name) {

            }
        };

        Intent intent = new Intent(DownloadTestActivity.this,DownloadService.class);

        bindService(intent, connection, BIND_AUTO_CREATE);

    }

    @OnClick({R.id.startBt, R.id.pauserBt, R.id.stopBt})
    public void onViewClicked(View view) {
        switch (view.getId()) {
            case R.id.startBt:
                stateTv.setText("download start :"+downloadBinder.start());
                break;
            case R.id.pauserBt:
                stateTv.setText("download pause :"+downloadBinder.onPause());
                break;
            case R.id.stopBt:
                stateTv.setText("download stop :"+downloadBinder.onStop());

                break;
        }
    }
}

```
上面的下载服务在一个进程中运行，若分离此下载进行如下：
```xml
 <service android:name=".download.DownloadService"
          android:process="com.bei.download"
 />
```
上面的程序会报错
```java  
java.lang.ClassCastException: android.os.BinderProxy cannot be cast to com.bei.test.download.DownloadBinder
	at com.bei.test.download.DownloadTestActivity$1.onServiceConnected(DownloadTestActivity.java:48)
	at android.app.LoadedApk$ServiceDispatcher.doConnected(LoadedApk.java:1453)
	at android.app.LoadedApk$ServiceDispatcher$RunConnection.run(LoadedApk.java:1481)
	at android.os.Handler.handleCallback(Handler.java:751)
	at android.os.Handler.dispatchMessage(Handler.java:95)
	at android.os.Looper.loop(Looper.java:154)
	at android.app.ActivityThread.main(ActivityThread.java:6119)
	at java.lang.reflect.Method.invoke(Native Method)
	at com.android.internal.os.ZygoteInit$MethodAndArgsCaller.run(ZygoteInit.java:886)
	at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:776)
```
提示不能进行类关系的转化，因为他们现在不在同一个进程中了。
项目右键创建下载对应aidl 接口，as会在main/main/aidl/xxxpackage/*.aidl 生成对于的aidl文件，修改这个文件里面的接口方法如下：
```java
// IDownloadAIDL.aidl
package com.bei.test.download;

// Declare any non-default types here with import statements

interface IDownloadAIDL {

     boolean start();
    
     boolean onPause();
    
     boolean onStop();
}
```
DownloadBinder 类修改继承子上面的aidl 接口
```java
/**
 * author : lzb
 * e-mail : 
 * time   : 2017/12/22
 * desc   :
 * version: 1.0
 */
public class DownloadBinder extends IDownloadAIDL.Stub {
    @Override
    public boolean start() {
        return true;

    }

    @Override
    public boolean onPause() {
        return true;

    }

    @Override
    public boolean onStop() {
        return true;

    }
}
```
DownloadService 不变，只是修改继承关系搞定了对服务端的修改，客户端仅是serviceconnection对象的onServiceConnected方法中获取Binder 的方式不同，即通过aidl 获取Binder
```java
 @Override
 public void onServiceConnected(ComponentName name, IBinder service) {
//    downloadBinder = (DownloadBinder) service;
      mIDownloadAIDL = IDownloadAIDL.Stub.asInterface(service); //修改成通过aidl 接口获取binder
 }
```
通过aidl 的Stub.asInterface获取一个IDownloadAIDL，通过IDownloadAIDL调用服务端的DownloadBinder对应的函数方法，客户端代码如下：
```java
/**
 * author : lzb
 * e-mail :
 * time   : 2017/12/22
 * desc   : test
 * version: 1.0
 */
public class DownloadTestActivity extends Activity {

    @Bind(R.id.startBt)
    Button startBt;
    @Bind(R.id.pauserBt)
    Button pauserBt;
    @Bind(R.id.stopBt)
    Button stopBt;
    @Bind(R.id.stateTv)
    TextView stateTv;
    private DownloadBinder downloadBinder;
    private IDownloadAIDL mIDownloadAIDL;
    private ServiceConnection mServiceConnection;

    @Override
    protected void onCreate(@Nullable Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_download);
        ButterKnife.bind(this);

        //downloadBinder = (DownloadBinder) service;
        mServiceConnection = new ServiceConnection() {
            @Override
            public void onServiceConnected(ComponentName name, IBinder service) {
//                downloadBinder = (DownloadBinder) service;
                mIDownloadAIDL = IDownloadAIDL.Stub.asInterface(service); //修改成通过aidl 接口获取binder
            }

            @Override
            public void onServiceDisconnected(ComponentName name) {

            }
        };

        Intent intent = new Intent(DownloadTestActivity.this,DownloadService.class);

        bindService(intent, mServiceConnection, BIND_AUTO_CREATE);

    }

    @OnClick({R.id.startBt, R.id.pauserBt, R.id.stopBt})
    public void onViewClicked(View view) {
        switch (view.getId()) {
            case R.id.startBt:
//                stateTv.setText("download start :"+downloadBinder.start());
                try {
                    stateTv.setText("download start :"+mIDownloadAIDL.start());//aidl 调用start（）
                } catch (RemoteException e) {
                    e.printStackTrace();
                }
                break;
            case R.id.pauserBt:
//                stateTv.setText("download pause :"+downloadBinder.onPause());
                try {
                    stateTv.setText("download pause :"+mIDownloadAIDL.onPause());//aidl 调用start（）
                } catch (RemoteException e) {
                    e.printStackTrace();
                }
                break;
            case R.id.stopBt:
//                stateTv.setText("download stop :"+downloadBinder.onStop());
                try {
                    stateTv.setText("download stop :"+mIDownloadAIDL.onStop());//aidl 调用start（）
                } catch (RemoteException e) {
                    e.printStackTrace();
                }

                break;
        }
    }

    @Override
    protected void onDestroy() {
        super.onDestroy();
        unbindService(mServiceConnection);
    }
}
```
## 总结
从上面的例子可以看出，服务端与客户端以及接口的定义运用了代理模式，利用android 的binder 封装的aidl ，用户并不关系底层的Binder Driver 等的复杂实现，自动化生成AIDL接口文件，用户修改对应的需要通讯的函数方法，在service 连接获取binder修改成通过aidl ,而aidl 再去调用具体的binder 操作，很大程度上简化了android 的跨进城实现难度。
