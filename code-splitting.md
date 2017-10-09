- [import方式,可参考这个](https://serverless-stack.com/chapters/code-splitting-in-create-react-app.html)

  [import jianshu](http://www.jianshu.com/p/547aa7b92d8c)

  `import`需要webpack2以上版本.

- [require ensure参考这里](http://react-china.org/t/webpack-react-router/10123/2)

  `require ensure`的`webpack`版本最好2以前的. `require.ensure`需要配合`getComponent`使用.`react-router v4`已经移除了对于`getComponent`的支持.所以说`react-router v4`以前的`code splitting`是以`require.ensure`为主.

  #### Note: [官方推荐 import方式#webpack 2](https://facebook.github.io/react/blog/2017/05/18/whats-new-in-create-react-app.html)

- [create-react-app项目升级](https://github.com/facebookincubator/create-react-app/blob/master/packages/react-scripts/template/README.md#updating-to-new-releases)

- [cra-code-splitting-self](https://github.com/facebookincubator/create-react-app/blob/master/packages/react-scripts/template/README.md#code-splitting)