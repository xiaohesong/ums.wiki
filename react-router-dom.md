在路由这块折腾了将近一天.由之前的一个小问题衍生到后面的无解之感的崎岖之路.

我现在对路由的一句概括就是:
  ### 路由就是代表着对应的组件

这么说,或多或少会有些歧义,但是大概的作用也是差不多这样了.

路由用的是[`react-router-dom`](https://github.com/ReactTraining/react-router/tree/master/packages/react-router-dom),[这里有多种路由选择,但是最好对号入座.](https://github.com/ReactTraining/react-router).

ps: [react-router和react-router-dom的区别](https://github.com/ReactTraining/react-router/issues/4648)

- 布局

这个有点像`Rails`框架的布局.`body`里`yield`各个页面.
`react`的路由,就相当于各个页面需要被`yield`进来,但是不同的是:
  ### 这里不能以组件的方式加载, 在`Menu`里只能手写,否则`Link`不过去.

- [路由介绍](https://medium.com/@pshrmn/a-simple-react-router-v4-tutorial-7f23ff27adf)

- Route

`<Route>`的`path`对应`<Link>`的`to`

### [route3和route4的路由布局](https://css-tricks.com/react-router-4/)