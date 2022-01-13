
### 配置项
| 值          | 类型   | 备注                          |
| ----------- | ------ | ----------------------------- |
| option      | object | 表单个性化配置项              |
| form        | object | 表单form                      |
| originArray | array  | 表单原始list,需要联动显隐必传 |

## option可选值(公共属性)
| 值            | 类型           | 备注                                                                                                             |
| ------------- | -------------- | ---------------------------------------------------------------------------------------------------------------- |
| label         | string         | 表单标题                                                                                                         |
| type          | string         | 表单组件类型                                                                                                     |
| key           | string         | 表单key                                                                                                          |
| right         | boolean        | 右侧组件对齐方式,默认left左对齐                                                                                  |
| content       | string         | 显示内容                                                                                                         |
| value         | any            | 值，大部分情况和content一致，字典项未id                                                                          |
| labelPosition | string         | top，left（默认）                                                                                                |
| rules         | array\<object> | 校验规则具体可参照[uview文档](https://www.uviewui.com/components/form.html#%E9%AA%8C%E8%AF%81%E8%A7%84%E5%88%99) |

## option.type可选值
| 值       | 说明              |
| -------- | ----------------- |
| text     | 默认值,仅展现使用 |
| edit     | 输入框，input     |
| textarea | 多行输入框        |
| button   | 按钮              |
| select   | 当选select        |
|mutil-select|多选select|
| attach   | 附件上传        |

## option.type等于input特有参数
| 值        | 类型   | 备注                    |
| --------- | ------ | ----------------------- |
| type2     | string | 输入类型，同input的type |
| maxlength | number | 最大输入长度            |

## option.type等于button特有参数
| 值    | 类型     | 备注                     |
| ----- | -------- | ------------------------ |
| click | function | 点击事件，type需为button |

## option.type等于select特有参数
| 值              | 类型           | 备注                                                                                                                                                                 |
| --------------- | -------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| fetchApi        | promise        | 获取数据的promise，会赋值到array                                                                                                                                     |
| fetchParams     | object         | fetchApi的参数                                                                                                                                                       |
| array           | array\<object> | select时的数据源                                                                                                                                                     |
| arrayDisplayKey | string         | select时展现的key，默认`name`                                                                                                                                        |
| arrayValueKey   | string         | select时需提交的key，默认`id`                                                                                                                                        |
| followUpKeys    | array\<object> | 联动组件内容更改，格式参照`[{'linkageKey':'组件的key',dataKey:'data的key'},{'linkageHiddenKey':'需要动态显隐的组件key',judgeFun(select){return 布尔值,true为隐藏}}]` |

## option.type等于attach特有参数
| 值    | 类型     | 备注                     |
| ----- | -------- | ------------------------ |
| click | function | 点击事件，type需为button |

## option.type等于mutil-select特有参数
| 值              | 类型           | 备注                                                                                                                                                                                                                                               |
| --------------- | -------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| fetchApi        | promise        | 获取数据的promise，会赋值到array                                                                                                                                                                                                                   |
| fetchParams     | object         | fetchApi的参数                                                                                                                                                                                                                                     |
| array           | array\<object> | select时的数据源                                                                                                                                                                                                                                   |
| arrayDisplayKey | string         | select时展现的key，默认`name`                                                                                                                                                                                                                      |
| arrayValueKey   | string         | select时需提交的key，默认`id`                                                                                                                                                                                                                      |
| followUpKeys    | array\<object> | 联动组件内容更改，格式参照`[{'linkageKey':'linkage',dataKey:'idcardNumber'},{'linkageHiddenKey':'linkageHidden',judgeFun(select){return select && select.find(item=>item.id===1)}},{'linkageKey':'select',linkageText(result){return result[0]}}]` |
| separation      | string         | 提交的数组参数join的分隔符                                                                                                                                                                                                                         |

## followUpKeys参数说明
### 值为linkageKey时
| 值          | 类型     | 说明                                            |
| ----------- | -------- | ----------------------------------------------- |
| linkageKey  | string   | 需要联动组件的key                               |
| dataKey     | string   | 仅适用select单选，取值方式为`selected[datakey]` |
| linkageText | function | `mutil-select`和`select`都适用，取值方法        |
<br/>

### 值为linkageHiddenKey时

| 值               | 类型     | 说明                                                                                           |
| ---------------- | -------- | ---------------------------------------------------------------------------------------------- |
| linkageHiddenKey | string   | 需要联动**显隐**组件的key                                                                      |
| judgeFun         | function | `mutil-select`和`select`都适用，根据selected返回boolean赋值给hidden（true为隐藏，false为显示） |