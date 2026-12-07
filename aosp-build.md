
1. 通过 PRODUCT_PACKAGES 将模块加入最终系统镜像
```
PRODUCT_PACKAGES += \
    SystemUI

有以下产品配置：
device/vendor/product/device.mk
device/vendor/product/product.mk
vendor/vendor_name/config/product_config.mk

搜索这些配置文件, 执行命令
grep -RnE 'SystemUI|PRODUCT_PACKAGES' \
    device/ vendor/ product/ build/make/target/product/ \
    --include="*.mk"

重点关注：
PRODUCT_PACKAGES += SystemUI
PRODUCT_PACKAGES -= SystemUI
PRODUCT_PACKAGES_REMOVE += SystemUI

还需要检查是否存在以下情况：
- inherit-product 继承了其他产品配置。
- 某个公共配置间接引入了 SystemUI。
- 某个设备配置替换了原有 SystemUI。
- 使用了 android_app_import 导入预编译 SystemUI APK。
- 通过 required 或 LOCAL_REQUIRED_MODULES 间接引入。

```

2. 使用 Android 构建系统的 pathmod 确认源码目录
```
source build/envsetup.sh

lunch <你的产品名称>-<release类型>-userdebug

# 刷新模块信息（已有且最新时不必重复）
refreshmod    # pathmod 不是简单地搜索源码目录，而是查询构建系统生成的 module-info.json 信息。

# 查询 SystemUI 模块的源码目录
pathmod SystemUI  #模块定义的源码目录
outmod SystemUI	 #模块生成及安装的产物位置
```

3. 检查编译过程中的实际源码和 APK 产物
```
# Android 17 使用 Soong 构建 SystemUI，其相关编译中间产物通常位于：
out/soong/.intermediates/

# 例如：
out/soong/.intermediates/
    frameworks/base/packages/SystemUI/
        SystemUI/
            android_common/

# 执行
find out/soong/.intermediates/ \
    -path '*SystemUI*' \
    -name '*.apk'

# 单独编译
m SystemUI -j$(nproc)
```

4. 从真实设备反向验证
```
adb shell pm path com.android.systemui
# 输出
package:/system_ext/priv-app/SystemUI/SystemUI.apk

# 查询
adb shell dumpsys package com.android.systemui \
    | grep -E 'codePath|versionCode|versionName'
# 输出
codePath=/system_ext/priv-app/SystemUI
```

5. 总结
```
# 确认当前编译产品
source build/envsetup.sh
lunch <product>-<release>-userdebug
echo $TARGET_PRODUCT

# 检查两个目录的模块定义
grep -nE 'name:|LOCAL_PACKAGE_NAME' \
  packages/apps/SystemUI/Android.bp \
  frameworks/base/packages/SystemUI/Android.bp

# 检查最终产品配置
build/soong/soong_ui.bash \
  --dumpvar-mode PRODUCT_PACKAGES \
  | tr ' ' '\n' | grep SystemUI

# 查询模块实际源码目录
refreshmod
pathmod SystemUI

# 查询最终安装产物
outmod SystemUI

# 设备验证
adb shell pm path com.android.systemui
adb shell dumpsys package com.android.systemui

```

