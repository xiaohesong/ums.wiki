- `npm install antd --save`
### [不暴露配置接口的法子](https://ant.design/docs/react/use-with-create-react-app-cn)

### 旧版本的方法(eject)
- `yarn run eject`(how to use yarn? [this issue](https://github.com/xiaohesong/react_blog/wiki/Start-up-app))

- `npm install babel-plugin-import --save` (or use yarn -> `yarn add babel-plugin-import --save-dev`)

-  
  ```js
  // find "  loader: 'babel'  " in the webpack.config.dev.js, add ant plugins

    test: /\.(js|jsx)$/,
        include: paths.appSrc,
        loader: 'babel',
        query: {
          plugins: [
                    ['import', [{ libraryName: "antd", style: 'css' }]],
                  ],
          // This is a feature of `babel-loader` for webpack (not Babel itself).
          // It enables caching results in ./node_modules/.cache/babel-loader/
          // directory for faster rebuilds.
          cacheDirectory: true
        }
  ```

5. restart you app by `npm start`