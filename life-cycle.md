#### react每种情况下对应的生命周期

- ##### 第一次加载初始化代码的情况

![first load life cycle](https://github.com/xiaohesong/ums/blob/master/assets/init.png)

- ##### 父组件re-render导致子组件重新渲染

![](https://github.com/xiaohesong/ums/blob/master/assets/parent-change-child.png)

- ##### 组件自身state改变(this.setState)

![](https://github.com/xiaohesong/ums/blob/master/assets/change-by-self-state.png)

- ##### 组件通过forceUpdate导致re-rendering 

![](https://github.com/xiaohesong/ums/blob/master/assets/change-by-forceUpdate.png)

> 值得注意的是，很多will生命周期将被废弃。

##### 链接
- [模拟这些生命周期](https://reactarmory.com/guides/lifecycle-simulators)

- 本文[生命周期参考](https://medium.com/@baphemot/understanding-reactjs-component-life-cycle-823a640b3e8d)