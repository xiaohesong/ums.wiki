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

##### 2018.9.21追加
目前版本已经基本废弃了一些方法，很多`will`的被废弃.
- `componentWillReceiveProps` => `static getDerivedStateFromProps`
  被这个静态方法代替，与之前不同的是，`componentWillReceiveProps`只在`props`改变的时候才会调用，即父组件改变`state`.
现在则是每次改变`props`或者`state`都会导致触发，在`render`之前`scu`之后，`scu`阻止`render`也会触发这个静态方法。[但是可能并不需要用到这个静态方法](https://reactjs.org/blog/2018/06/07/you-probably-dont-need-derived-state.html#when-to-use-derived-state)

- `getSnapshotBeforeUpdate`
  这个用的也是不多，只是在更新之前获取dom而已，比如一些聊天界面之类的。

- `componentDidUpdate `
  更新之后调用这个方法，如果在里面进行`setState`需要进行条件判断，否则会死循环。另外，如果`scu`是`false`，那么这个组件不会被调用。

[其他具体细节可以参考官网](https://reactjs.org/docs/react-component.html#the-component-lifecycle)
