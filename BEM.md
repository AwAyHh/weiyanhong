### BEM

1.什么是BEM命名规范

BEM是指：块（block）、元素（element）、修饰符（modifier）的简写，

-（中划线）：仅作为连接字符使用，表示某个块或者子元素的多个单词之间的链接符号。
__（双下划线）：用来链接块与块的子元素
--（双中线）：用来链接块元素与修饰符



2.基本组成部分
**Block**: 一个独立的、可重用的组件，通常由一个或多个元素组成，并且有一个命名空间作为标识符。通常以单个单词命名，使用连字符分割单词，如 header、footer、navigation 等。
**Element**: 组成 Block 的子部分（一般为块的子元素），不能独立存在，必须隶属于某个块。元素的命名使用两个下划线与块名分隔，例如 header 中的 logo 或 navigation 中的 list item。
**Modifier**: 表示 Block 或 Element 的状态或外观变化，以单个单词或多个单词组成，例如：red、size、disabled。

3.类名结构
**Block** 类名以单个词组成，例如 .header。
**Element** 类名以 Block 名称加上两个下划线（ __ )加上 Element 名称组成，例如 .header__logo。
**Modifier** 类名以 Block 或 Element 名称加上两个连字符（--）加上 Modifier 名称组成，例如

```
 menu--horizontal、.header--dark 或 .header__logo--small等。
```

项目列表例子：

```
<style>
    .project-list{}
    .project-list__item{}
    .project-list__item--red{}
    .project-list__item--green{}
</style>

<div class="project-list">
    <div class="project-list__item"></div>
    <div class="project-list__item--red"></div>
    <div class="project-list__item--green"></div>
</div>

```

