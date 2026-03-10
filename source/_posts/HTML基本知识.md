---
title: HTML基本知识
date: 2026-02-02 21:39:04
categories: 前端
---


## 排版标签：

### 段落标签<p>

p是一个文本级标签，p里面只能放文字、图片、表单元素。

其中表单元素：input框，button按钮，selecte下拉菜单等

> 但是p标签里面可以包含a标签
![20260203105125](https://cdn.jsdelivr.net/gh/lian-zhao-8848/image/img/20260203105125.png)
### 水平线标签<hr/>

### div和span标签

> 其中div标签独占一行


![20260203105148](https://cdn.jsdelivr.net/gh/lian-zhao-8848/image/img/20260203105148.png)

div是容器级标签，div盒子嘛，块级block

span是文本级标签，和p一样也是只能放文字、图片、表单元素，行内inline

> 这俩的区别就div啥都能写，span是有限制的，如上。

### a标签

> 虽然说是a标签是文本级标签，但是也可以包含div盒子，让整个区域都变成可点击的。

#### 锚链接

```HTML
<a href="" name="自己取名字"></a>
//使用这种方式可以实现底部返回的效果
<a href="#自己取名字"></a>//#符号一定要写
```

#### title属性：鼠标悬停会显示对应的文字

![20260203105217](https://cdn.jsdelivr.net/gh/lian-zhao-8848/image/img/20260203105217.png)

### 图片标签img：

```HTML
<img src="图片的URL" />
```

图片相对路径:

./和../分别表示当前目录和上一级目录

> 如果记不清的话，就两个都试一遍，html不支持和vue一样的@任意跳转

### ul嵌套li的无序标签

> 其中对于原点无序标签的样式可以这样设置：

![20260203105240](https://cdn.jsdelivr.net/gh/lian-zhao-8848/image/img/20260203105240.png)

对于li：是一个容器级标签什么都可以放

### 定义列表`<dl>`

![20260203105300](https://cdn.jsdelivr.net/gh/lian-zhao-8848/image/img/20260203105300.png)

> dd是描述dt的，t是title，d是description

### table标签单元格：

> 其中<tr>表示行，<td>表示表单单元格

> 单元格的合并

![20260203105316](https://cdn.jsdelivr.net/gh/lian-zhao-8848/image/img/20260203105316.png)

### `<input>`：输入标签（文本框）

- 属性可以是：

1. password密码类型（最常用）
2. radio单选按钮
3. checkbox多选按钮
4. checked是默认选中状态
5. submit默认value为提交
6. reset是重置按钮

### `<select>`标签里面的每一项用`<option>`表示

```HTML
<select size="3">
//里面不能直接写元素
  <option value="432">4</option>  这里面value值是给后端看的，而标签里面的值，这里面就是4，是页面真实现实的数据
</select>
```

### label标签

```HTML
<input type="radio" name="sex" id="nan" /> <label for="nan">男</label>
<input type="radio" name="sex" id="nv"  /> <label for="nv">女</label>
```

### H5中新增标签：

- `<section>` 表示区块
- `<article>` 表示文章。如文章、评论、帖子、博客
- `<header>` 表示页眉
- `<footer>` 表示页脚
- `<nav>` 表示导航
- `<aside>` 表示侧边栏。如文章的侧栏
- `<figure>` 表示媒介内容分组。

> 对于这几个属性，之前都是添加class类名，然后通过.header属性进行访问的，但是对于这些属性，可以在使用的同时添加class属性或者是id属性，进行灵活控制

#### em斜体标签

## 其他：

### `<datalist>` 数据列表：

```HTML
  <input type="text" list="myData">
  
  <datalist id="myData">
    <option>本科</option>
    <option>研究生</option>
    <option>不明</option>
  </datalist>
```

### 表单属性

- `placeholder` 占位符（提示文字）（这种背景效果）

![20260203105345](https://cdn.jsdelivr.net/gh/lian-zhao-8848/image/img/20260203105345.png)

- `autofocus` 自动获取焦点

> 进入界面自动聚焦某个框

- `multiple` 文件上传多选或多个邮箱地址  如果不加的话，每次只能上传一个图片或者文件

### 自定义属性：data-

![20260203105401](https://cdn.jsdelivr.net/gh/lian-zhao-8848/image/img/20260203105401.png)

 在 JS 中访问时，不需要写 `data-` 前缀。如果是 `data-product-name`，在 JS 中会自动转为驼峰命名 `dataset.productName`

### 拖拽元素：

首先要给元素绑定：draggable="true"属性

#### 拖拽元素的事件监听：（应用于拖拽元素）

- `ondragstart`当拖拽开始时调用
- `ondragleave` 当鼠标离开拖拽元素时调用
- `ondragend` 当拖拽结束时调用
- `ondrag` 整个拖拽过程都会调用

#### 目标元素的事件监听：（应用于目标元素）

- `ondragenter` 当拖拽元素进入时调用
- `ondragover` 当拖拽元素停留在目标元素上时，就会连续一直触发（不管拖拽元素此时是移动还是不动的状态）
- `ondrop` 当在目标元素上松开鼠标时调用
- `ondragleave` 当鼠标离开目标元素时调用

**必须在** `dragover` 事件中调用 `e.preventDefault()`阻止默认行为才可以。++



---
{% note blue 'fas fa-link' flat %}
**参考资料**
* qianguyihao:  https://github.com/qianguyihao
* Web 教程:  https://github.com/qianguyihao/Web
{% endnote %}


