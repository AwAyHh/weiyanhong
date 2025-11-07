一、基本概念
当元素不设置 display: flex 时，子元素默认独占一行，不进行排列。
设置 display: flex 后，元素成为弹性容器，子元素（弹性项）会沿主轴排列。



二、核心属性

1. 主轴方向（flex-direction）定义弹性容器的主轴方向
  row（默认）：水平方向，从左到右排列
  row-reverse：水平方向，从右到左排列
  column：垂直方向，从上到下排列
  column-reverse：垂直方向，从下到上排列

  代码：

  .container {  

  display: flex;  

  flex-direction: row; /* 设置主轴为水平方向（默认值） */ 

  }

2. 换行设置（flex-wrap）控制弹性项在主轴方向排不下时是否换行：
nowrap（默认）：不换行，可能压缩弹性项
wrap：换行，新行在下方
wrap-reverse：反向换行，新行在上方

3. 主轴对齐方式（justify-content）设置弹性项在主轴方向的排列方式（以水平主轴为例）：
flex-start：左对齐（默认）
flex-end：右对齐
center：居中对齐
space-between：两端对齐，弹性项之间间隔相等
space-around：弹性项两侧间隔相等（相邻项间距为两侧间距之和）
baseline：沿第一行文本的基线对齐
4. 交叉轴对齐方式（单行，align-items）
  当弹性项仅占一行时，设置在交叉轴方向的对齐方式（以水平主轴为例，交叉轴为垂直方向）：
  stretch（默认）：弹性项自动撑满交叉轴高度
  flex-start：靠顶部对齐
  flex-end：靠底部对齐
  center：垂直居中对齐
  baseline：沿第一行文本的基线对齐
5. 交叉轴对齐方式（多行，align-content）
  当弹性项换行形成多行时，设置多行在交叉轴方向的排列方式（以水平主轴为例）：
  stretch（默认）：多行平分交叉轴空间
  flex-start：所有行靠顶部排列
  flex-end：所有行靠底部排列
  center：所有行垂直居中排列
  space-between：第一行靠顶部，最后一行靠底部，中间行均匀分布
  space-around：每行上下间隔相等（相邻行间距为行与容器边缘间距的 2 倍）