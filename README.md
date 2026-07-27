1、android16以后改bluedroid优先级
```
第1步：修改源码
bash
cd ~/rk3572_android16_0_express_sdk
vim packages/modules/Bluetooth/system/conf/bt_stack.conf
在文件末尾粘贴：

text
TRC_BTM=5
TRC_HCI=5
TRC_L2CAP=5
TRC_SMP=5
TRC_HID_HOST=5
VerboseLogging=true
SmpVerboseLogging=true
BtmVerboseLogging=true
L2capVerboseLogging=true
保存退出（:wq）

第2步：编译蓝牙APEX
bash
source build/envsetup.sh
lunch rk3572_express-userdebug
m com.android.bt
等5-10分钟编译完成

第3步：安装到设备
bash
adb install -r out/target/product/rk3572/system/apex/com.android.bt.apex
如果报错，换这种方式：

bash
adb root
adb remount
adb push out/target/product/rk3572/system/apex/com.android.bt.apex /system/apex/
第4步：重启生效
bash
adb reboot
```
2、rk3576 android16 wifi sdio降频到150M
```
--- a/arch/arm64/boot/dts/rockchip/rk3576.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rk3576.dtsi
@@ -3959,7 +3959,7 @@ sdio: mmc@2a320000 {
                power-domains = <&power RK3576_PD_SDGMAC>;
                resets = <&cru SRST_H_SDIO>;
                reset-names = "reset";
-               rockchip,use-v2-tuning;
+               //rockchip,use-v2-tuning;
                status = "disabled";
        };

--- a/drivers/mmc/host/dw_mmc.c
+++ b/drivers/mmc/host/dw_mmc.c
@@ -1882,7 +1882,6 @@ static void dw_mci_request_end(struct dw_mci *host, struct mmc_request *mrq)
     if (host->need_xfer_timer)
         del_timer(&host->xfer_timer);

-    host->slot->mrq = NULL;
     host->mrq = NULL;
     if (!list_empty(&host->queue)) {
         slot = list_entry(host->queue.next,
@@ -1894,6 +1893,7 @@ static void dw_mci_request_end(struct dw_mci *host, struct mmc_request *mrq)
         dw_mci_start_request(host, slot);
     } else {
         dev_vdbg(host->dev, "list empty\n");
+        host->slot->mrq = NULL;

         if (host->state == STATE_SENDING_CMD11)
             host->state = STATE_WAITING_CMD11_DONE;
```
3、AIC8800的驱动参考rk3576_android14_aic8800
```
需要外部加载usb驱动
```

4、android14 LE Extended Advertising Report Event发现不了

```
~/rk3576_android14.0_sdk/packages/modules/Bluetooth$ git diff
diff --git a/system/gd/hci/controller.cc b/system/gd/hci/controller.cc
index c08ecab9d5..f5a5128357 100644
--- a/system/gd/hci/controller.cc
+++ b/system/gd/hci/controller.cc
@@ -74,7 +74,7 @@ struct Controller::impl {
                                              std::move(features_promise)));
     features_future.wait();

-    le_set_event_mask(MaskLeEventMask(local_version_information_.hci_version_, kDefaultLeEventMask));
+    le_set_event_mask(MaskLeEventMask(local_version_information_.hci_version_, kDefaultLeEventMask)|0x1000);

     hci_->EnqueueCommand(ReadBufferSizeBuilder::Create(),
                          handler->BindOnceOn(this, &Controller::impl::read_buffer_size_complete_handler));
```

5、安卓9.0 A2DP SINK丢失回连补丁

```
典型场景 | Box/STB/车机：一边连手机收音乐（Sink），一边连蓝牙 音箱放本地音频（Source
安卓9.0 A2DP SINK丢失回连补丁如下。然后实现上也是不和A2DP source冲突的：
https://10.10.10.29/c/android/platform/packages/apps/Bluetooth/+/306741
https://10.10.10.29/c/android/platform/system/bt/+/303817

 Feature #638095: 【型号：S828E】【芯片：RK3576 】【Android16.0 SSI+Android14.0 GRF】希望SDK 可以支持蓝牙推歌的功能 已添加
```

6、android 14概率回连不上

```c
~/rk3576/sdk/packages/modules/Bluetooth$ git diff .
diff --git a/android/app/src/com/android/bluetooth/btservice/ActiveDeviceManager.java b/android/app/src/com/android/bluetooth/btservice/ActiveDeviceManager.java
index e97ca82340..c0d1aec344 100644
--- a/android/app/src/com/android/bluetooth/btservice/ActiveDeviceManager.java
+++ b/android/app/src/com/android/bluetooth/btservice/ActiveDeviceManager.java
@@ -1145,9 +1145,9 @@ class ActiveDeviceManager {
         if (DBG) {
             Log.d(TAG, "wiredAudioDeviceConnected");
         }
-        setA2dpActiveDevice(null, true);
-        setHfpActiveDevice(null);
-        setHearingAidActiveDevice(null, true);
-        setLeAudioActiveDevice(null, true);
+        //setA2dpActiveDevice(null, true);
+       // setHfpActiveDevice(null);
+       // setHearingAidActiveDevice(null, true);
+       // setLeAudioActiveDevice(null, true);
     }
 }
```

7、休眠需要走reset的流程

```
setprop persist.bt.power.down true

wifi设置->偏好设置->休眠期间保持wifi连接选择永不

有一个wifisleep的功能
WifiSleepController: onReceive, action=android.intent.action.SCREEN_OFF

没有跑这个中途掉电起来没有一个reset的流程
```



