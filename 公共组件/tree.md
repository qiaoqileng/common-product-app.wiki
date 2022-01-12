## tree
### 属性方法
|属性/方法|类型|默认值|说明|
|-|-|-|-|
|tree-data|Array|undefined|展示的数据|
|nodeKey|string|undefined|每个树节点用来作为唯一标识的属性，整棵树应该是唯一的|
|defaultCheckedKeys|array|undefined|默认勾选的节点的 key 的数组|
|defaultExpandedKeys|array|undefined|默认展开的节点的 key 的数组|
|ready|boolean|true|自主控制loading加载，避免数据还没获取到的空档出现“暂无数据”字样|
|emptyText|string|暂无数据|内容为空的时候展示的文本|
|showMoreText|string|点击加载更多|更多提示文本|
|rightText|string||右侧展示的文本|
|renderAfterExpand|boolean|true|是否在第一次展开某个树节点后才渲染其子节点|
|checkStrictly|boolean|false|在显示复选框的情况下，是否严格的遵循父子不互相关联的做法|
|defaultExpandAll|boolean|false|是否默认展开所有节点|
|toggleExpendAll|boolean|false|切换全部展开、全部折叠|
|isExpendCurrentNodeTree|boolean|false|是否展开当前节点下的所有子节点|
|expandOnClickNode|boolean|true|是否在点击节点的时候展开或者收缩节点， 默认值为 true，如果为 false，则只有点箭头图标的时候才会展开或者收缩节点|
|expandOnCheckNode|boolean|true|选中的时候展开节点|
|checkOnClickNode|boolean|false|是否在点击节点的时候选中节点，默认值为 false，即只有在点击复选框时才会选中节点|
|checkDescendants|boolean|false|//todo|
|autoExpandParent|boolean|true|展开子节点的时候是否自动展开父节点|
|expandCurrentNodeParent|boolean|false|是否展开当前节点的父节点|
|currentNodeKey|string\|number|undefined|当前选中的节点|
|checkOnlyLeaf|boolean|false|是否最后一层叶子节点才显示单选/多选框|
|checkOnlyIndex|boolean|false|是否某一个节点才显示单选/多选框，配合`checkIndex`|
|checkIndex|number|1|是否某一个节点才显示单选/多选框，配合`checkOnlyIndex`|
|showCheckbox|boolean|false|节点是否可被选择|
|showRadio|boolean|false|节点单选|
|lazy|boolean|false|是否懒加载子节点，需与 `load` 方法结合使用|
|highlightCurrent|boolean|false|是否高亮当前选中节点|
|load|function|undefined|加载子树数据的方法，仅当 `lazy` 属性为true 时生效|
|leafNodeClick|function|undefined|叶子节点点击事件|
|rightTextClick|function|undefined|节点右侧点击事件|
|filterNodeMethod|function|undefined|对树节点进行筛选时执行的方法，返回 true 表示这个节点可以显示，返回 false 则表示这个节点会被隐藏|
|childVisibleForFilterNode|boolean|false|搜索时是否展示匹配项的所有子节点|
|accordion|boolean|false|是否每次只打开一个同级树节点展开|
|indent|number|18|相邻级节点间的水平缩进，单位为`像素`|
|iconClass|string||自定义树节点的展开图标|
|showNodeIcon|boolean|false|是否显示节点图标，如果配置为true,需要配置props中对应的图标属性名称|
|defaultNodeIcon|string|[默认图标](https://img-cdn-qiniu.dcloud.net.cn/uniapp/doc/github.svg)|当节点图标显示出错时，显示的默认图标|
|isInjectParentInNode|boolean|false|如果数据量较大，建议不要在node节点中添加parent属性，会造成性能损耗|
|props|Object\|Function|{children:'children',label:'label',disabled:'disabled'}|配置选项, 可以自定义`tree-data`中参数的属性值|

### tree-data 格式

|属性|类型|说明|
|-|-|-|
|label|string|节点展示名称|
|children|array|子节点集合|
|disabled|boolean|是否禁用|