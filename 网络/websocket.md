## WebSocket
### 相关类文件
初始化类: `common-product-app/uview-ui/libs/websocket/index.js`

挂载类: `common-product-app/uview-ui/index.js`

### 使用方法
websocket已在`main.js`中挂载在`this.$u`上，可使用`this.$u.webSocket`调用相关方法

### 方法

<table>
    <tr>
        <th>方法</th>
        <th>参数</th>
        <th>描述</th>
    <tr>
    <tr>
        <td rowspan="6">get/post</td>
        <td>url</td>
        <td>websocket链接，ws:或wss:</td>
    <tr>
    <tr>
        <td>params</td>
        <td>参数</td>
    </tr>
    <tr>
        <td>header</td>
        <td>header</td>
    </tr>
    <tr>
        <td>onmessage</td>
        <td>方法类型，互相通信时的回调</td>
    </tr>
    <tr>
        <td>onerror</td>
        <td>方法类型，通信错误时的回调</td>
    </tr>
    <tr>
        <td>send</td>
        <td>msg</td>
        <td>string类型，发送消息</td>
    </tr>
    <tr>
        <td>close</td>
        <td>void</td>
        <td>关闭websocket</td>
    </tr>
</table>
