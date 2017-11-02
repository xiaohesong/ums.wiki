- [redux入门使用](https://github.com/eyasliu/blog/issues/15)

- [redux的基本使用](https://github.com/brickspert/blog/issues/1#redux)

- [也许你并不需要使用redux,需要进行权衡与评估](https://medium.com/@dan_abramov/you-might-not-need-redux-be46360cf367)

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
2. 创建constants
```es6
// src/constants/users/ActionTypes.js
export const QUERY_USERS = 'QUERY_USERS'
export const QUERY_USERS_SUCCESS = "QUERY_USERS_SUCCESS"
```
3. 创建 reducers相关
```es6
// src/reducers/users.js
import SkioFetch from '../tools/SkioFetch'
import {QUERY_USERS_SUCCESS} from "../constants/users/ActionTypes";

const initState = {
  cities: []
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