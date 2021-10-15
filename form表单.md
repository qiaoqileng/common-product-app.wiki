
### 配置项
| 值     | 类型   | 备注             |
| ------ | ------ | ---------------- |
| option | object | 表单个性化配置项 |
| form   | object | 表单form         |

## option可选值(公共属性)
| 值            | 类型    | 备注                                    |
| ------------- | ------- | --------------------------------------- |
| label         | string  | 表单标题                                |
| type          | string  | 表单组件类型                            |
| key           | string  | 表单key                                 |
| right         | boolean | 右侧组件对齐方式,默认left左对齐         |
| content       | string  | 显示内容                                |
| value         | any     | 值，大部分情况和content一致，字典项未id |
| labelPosition | string  | top，left（默认）                       |

| rules         | array\<object> | 校验规则具体可参照[uview文档](https://www.uviewui.com/components/form.html#%E9%AA%8C%E8%AF%81%E8%A7%84%E5%88%99) |

## option.type可选值
| 值       | 说明              |
| -------- | ----------------- |
| text     | 默认值,仅展现使用 |
| edit     | 输入框，input     |
| textarea | 多行输入框        |
| button   | 按钮              |
| select   | 当选select        |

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
| 值              | 类型           | 备注                         |
| --------------- | -------------- | ---------------------------- |
| array           | array\<object> | select时的数据源             |
| arrayDisplayKey | string         | select时展现的key，默认`name` |
| arrayValueKey   | string         | select时需提交的key，默认`id` |
|followUpKeys|array\<object>|联动组件内容更改(目前只支持文本内容)，格式参照`[{'linkageKey':'组件的key',dataKey:'data的key'}]`|