- [redux入门使用](https://github.com/eyasliu/blog/issues/15)

- [redux的基本使用](https://github.com/brickspert/blog/issues/1#redux)

- [也许你并不需要使用redux,需要进行权衡与评估](https://medium.com/@dan_abramov/you-might-not-need-redux-be46360cf367)

- [redux相关异步插件介绍](http://www.10tiao.com/html/184/201704/2247485137/1.html)

- [抛弃thunk,拥抱saga](https://zhuanlan.zhihu.com/p/22405838) -- [medium thunk vs saga](https://hackernoon.com/moving-api-requests-to-redux-saga-21780f49cbc8)

- [react-redux获取用户消息](#react-redux)

- [thunk Vs saga](#thunkvssaga)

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



2017.11.13
### thunk vs saga
背景: 刚开始学习前端以及react.之前粗略的对比了下`thunk`以及`saga`.发现`thunk`与`saga`总体差不多,对我来说都够用,再考虑到学习成本,我还是选择使用了thunk. 但是使用thunk重构几个模块之后发现登录流程很麻烦,需要`promise`或者`async/wait`的支持才可以很好的完成登录流程,我的解决办法是在回调里调用(尝试过`async/promis`不可以,里面的步骤比较繁琐),这个很low逼,我也很不喜欢,以后维护起来会很吃力,所以决定切换到saga.

两者的对比,先从简单的获取数据说起(获取用户列表)
一: 大体相同的部分
```es6
...
import * as actions from '../actions/users
import {connect} from 'react-redux';
import { bindActionCreators } from 'redux'
class User extends React.Component {
  ...
  
}
const mapStateToProps = (state, ownProps) => ({
  users: state.users,
})

const mapDispatchToProps = dispatch => ({
    actions: bindActionCreators(actions, dispatch)
})

export default connect(
  mapStateToProps,
  mapDispatchToProps
)(User)
```
上面这部分就是大致相同的.

二: 不同点
- 配置不同
 saga的store配置如下

```es6
// ./configureStore.js
import {createStore, applyMiddleware} from 'redux';
import thunkMiddleware from 'redux-thunk';
import rootReducer from './reducers';

import createSagaMiddleware from 'redux-saga';
import rootSaga from './sagas';
const sagaMiddleware = createSagaMiddleware()
// let store = createStore(combineReducers);

export default function configureStore() {
    const store = createStore(
        rootReducer,
        applyMiddleware(sagaMiddleware)
    );

    sagaMiddleware.run(rootSaga)

    return store;
}
```
可以发现初始化的时候就去运行 saga.

我们来看看saga:

```es6
// ./sagas/index.js
import {watchFetchUsers} from './users';

function* rootSaga() {
  /*The saga is waiting for a action called LOAD_DASHBOARD to be activated */
  yield all(
    [
      fork(watchFetchUsers),
    ]
  )
}

export default rootSaga
```
我们来看看watchFetchUsers

```es6
import {put, takeEvery, call} from 'redux-saga/effects';
import {queryUsers} from './Api';
import * as actions from '../../actions/users';
import {GET_USER_REQUEST} from '../../constants/users/ActionTypes'

export function * watchFetchUsers() {
  yield takeEvery(GET_USER_REQUEST, getUsers)
}

export function* getUsers() {
  const data = yield call(queryUsers);
  yield put(actions.queryUsersSuccess(data.users));
}
```

```es6
// ./Api
import MyFetch from '../../tools/MyFetch'

export const queryUsers = () => {
  return MyFetch.get(`v1/users`);
};
```
可以发现,saga里有 `watchFetchUsers`和`getUsers`.我们在`rootSagas`里是有`fork`这个`watchFetchUsers`的.然后通过`watchFetchUsers`去触发`getUsers`. 那么如何触发`watchFetchUsers`呢?我们需要改变下用户的`actions`.

```es6
// actions/users/index.js
import * as types from constants/users/ActionTypes
export const getUserRequest = () => ({type: types.GET_USER_REQUEST})
```
现在我们有了这个`action`, 那么我们就可以去使用他发起一个请求.

```es6
// components/User.js

class User extends React.Component {
  ...
  componentDidMount() {
    this.props.actions.getUserRequest()
  }
}
```

这样子他就会去执行`getUserRequest`方法,这样就会被`watchFetchUsers`给监听到,再去通过`type`(GET_USER_REQUEST)去匹配`getUsers`方法.
再`getUsers`方法最后有 `yield put(actions.queryUsersSuccess(data.users));`这个`put`就是相当于thunk的`dispatch`.

写了一天之后给我的感觉就是: thunk需要你自己去匹配需要的动作,saga是写一个监听方法,他自己去分发对应的action.
或许我这样的写法是不规范的,但是我还是决定先切换到`saga`

#### 下面是一个关于登录发送短信倒计时的对比.

1. thunk
```es6
export const sendAuthCodeToPhone = (self, phone) => {
    return dispatch => {
      dispatch(sendCodeStart())
      MyFetch.post(`v1/verification_code`, {phone: phone}).then(data => {
        if(data.status === 200){
          dispatch(snedCodeSuccess())
          self.timer = setInterval(() => {
            dispatch(tick(self))
          }, 1000);
        }else {
          dispatch(snedCodeFail())
          message.error(data.message)
        }
      })
    }
}

const tick = (self) => {
  return dispatch => {
    let counter = self.props.login.count
    if (counter < 1) {
      clearInterval(self.timer)
      dispatch(timerStart())
    } else {
      dispatch(timerStop(counter))
    }
  }
}
```

2. saga

```es6
import { eventChannel, END } from 'redux-saga'
import {put, takeEvery, call, take, fork, takeLatest} from 'redux-saga/effects';

export function* sendCode(action) {
  let {self} = action
  const result = yield call(sendCodeToPhone, action)
  if(result.status === 200){
    yield put(actions.snedCodeSuccess())
    const timeChannel = yield call(tick, self)
    try {
      while (true) {
        // take(END) will cause the saga to terminate by jumping to the finally block
        let seconds = yield take(timeChannel)
        yield put(self.props.actions.timerStop(seconds))
      }
    } finally {
      yield put(self.props.actions.timerStart())
    }
  }else {
    yield put(actions.snedCodeFail())
    message.error(result.message)
  }
}

function tick(self) {
  return eventChannel(emitter => {
      const timer = setInterval( function() {
        let counter = self.props.login.count
        if (counter < 1) {
          emitter(END)
          clearInterval(timer)
        } else {
          emitter(counter)
        }
      }, 1000);

      return () => {
        clearInterval(timer)
      }
    }
  )
}
```