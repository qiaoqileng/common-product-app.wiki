## 二维码生成组件

### 使用方法
```
<view class="bg-white-radius flex-center u-flex" style="width: 300rpx;height: 300rpx;">
    <tkiQrcode ref="qrcode" :val="url" :show="false" :size="280" @result="getImg"/>
    <image class="qr-img" :src="result"></image>
</view>
```
逻辑：
-   使用`self.$refs.qrcode._makeCode()`来生成二维码图片
-   `getImg`方法获取生成的二维码图片
-   使用`image`标签展示