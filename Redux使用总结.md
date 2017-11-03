- [redux入门使用](https://github.com/eyasliu/blog/issues/15)

- [redux的基本使用](https://github.com/brickspert/blog/issues/1#redux)

- [也许你并不需要使用redux,需要进行权衡与评估](https://medium.com/@dan_abramov/you-might-not-need-redux-be46360cf367)

- [redux相关异步插件介绍](http://www.10tiao.com/html/184/201704/2247485137/1.html)

- [抛弃thunk,拥抱saga](https://zhuanlan.zhihu.com/p/22405838) -- [medium thunk vs saga](https://hackernoon.com/moving-api-requests-to-redux-saga-21780f49cbc8)

- [react-redux获取用户消息](#react-redux)

### react-redux
使用前得需要安装
```shell
npm i --save react-redux redux redux-thunk
```
1. 先创建actions
获取用户列表的相关操作.
```es6
// src/actions/users/index.js
import * as usersTypes from '../../constants/users/ActionTypes';

export const queryUsersSuccess = users => ({ type: usersTypes.QUERY_USERS_SUCCESS, users })

export const queryUsers = () => {
  return dispatch => {
    MyFetch.get(`v1/users`).then(data => {
      dispatch(queryUsersSuccess(data.users))
    })
  }
}
```

```es6
// MyFetch.js
import { message } from 'antd';
const API_URL = process.env.REACT_APP_DEV_API_URL
var Fetch = {
    get(path) {
        return new Promise((resolve, reject) => {
            fetch(`${API_URL}/${path}`, {
                headers: new Headers({
                    'token': localStorage.getItem("my-custom-token"),
                    'Accept': 'application/json',
                    'Content-Type': 'application/json',
                })
            }).then(res => {
                return handleStatus(res);
            })
                .then(json => {
                    resolve(json);
                })
                .catch(err => {
                    reject(err);
                });
        });
    },
    post(params) {},
    ...
}

function handleStatus(res) {
    let errors;
    switch (res.status) {
        case 200:
            return res.json();
        case 500:
            console.log("500错误");
            message.error('服务器内部错误', 5)
            errors = `${res.status}, ${res.statusText}`
            throw errors
        case 404:
            message.error("资源不存在", 5)
            errors = `${res.status}, ${res.statusText}`
            throw errors
        case 401:
            message.error("登录会话过期,请重新登录", 5)
            localStorage.removeItem("my-custom-token")
            window.location.href = '/login'
            break;
        case 403:
            message.error("无权限访问", 5)
            errors = `${res.status}, ${res.statusText}`
            throw errors
      default:
    }
}
```
2. 创建constants
```es6
// src/constants/users/ActionTypes.js
export const QUERY_USERS = 'QUERY_USERS'
export const QUERY_USERS_SUCCESS = "QUERY_USERS_SUCCESS"
```
3. 创建 reducers相关
```es6
// src/reducers/users.js
import {QUERY_USERS_SUCCESS} from "../constants/users/ActionTypes";

const initState = {
  users: []
}

export default function users(state = initState, action) {
    console.log("Welcome to reducer users");
    switch (action.type) {
        case QUERY_USERS_SUCCESS:
          return {
            ...state,
            users: action.users
          }
        default:
            return state
    }
}
```

```es6
// src/reducers/index.js
import { combineReducers } from 'redux'

//BASE API
import users from './users'

const rootReducer = combineReducers({
  users,
})

export default rootReducer

```
这里创建了相关的reducers.

4. 在根组件store
```es6
// src/index.js
import React from 'react';
import { Provider } from 'react-redux'
import configureStore from './configureStore';
import ReactDOM from 'react-dom';
import App from './App';
const store = configureStore()

ReactDOM.render(
  <Provider store={store}>
    <App />
  </Provider>,
  document.getElementById('root')
);
```

```es6
// src/configureStore.js
import {createStore, applyMiddleware} from 'redux';
import thunkMiddleware from 'redux-thunk';
import rootReducer from './reducers';

// let store = createStore(combineReducers);

export default function configureStore() {
    const store = createStore(
        rootReducer,
        applyMiddleware(thunkMiddleware)
    );

    return store;
}
```

5. connect
```es6
// src/components/User.js
import * as UserActions from '../../actions/users';
...
class User extends Component{
  componentDidMount(){
       this.props.actions.queryUsers();
  }
}

const mapStateToProps = state => ({
  company: state.companies,
	users: state.users //这个是reducers定义的
})

const mapDispatchToProps = dispatch => ({
    actions: bindActionCreators(UserActions, dispatch)
})

export default connect(
  mapStateToProps,
  mapDispatchToProps
)(Company)
```
这样就可以使用啦

action里的函数返回不是type,纠结症容易范, 想干掉.[想像这样的纯净](https://github.com/anhuiliujun/todo-react/blob/master/src/actions/index.js)

所以想尝试换一个.打算使用
- [redux-saga](https://hackernoon.com/moving-api-requests-to-redux-saga-21780f49cbc8)

- [功能完成参考](https://github.com/brickspert/blog/issues/1#redux)

- [类似的手法](http://www.thegreatcodeadventure.com/react-redux-tutorial-part-iii-async-redux/)