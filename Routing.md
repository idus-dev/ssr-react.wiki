# 라우트 설정

> `react-router` 를 기반으로 서버렌더링을 구현해서, 주요 SSR 기능들은 리액트 라우터의 커스텀 prop으로 추가됩니다. \
> 모든 Route 컴포넌트는 App.js 에서 정의 합니다.

## 라우터 등록

`<Route/>` 컴포넌트는

- 클라이언트 라우팅만 하는 라우트 컴포넌트
- 서버 렌더링이 필요한 라우트 컴포넌트

로 분류 합니다.

``` js
// ssrRoutes - Serverside Rendering 이 필요한 라우트 설정
import ssrRoutes from '../server/ssrRoutes';

const App = () => {
    ...

    return (
        <>
            <Switch>
                {/* 일반 Route 컴포넌트 */}
                <Route path="/" exact component={Main} />

                {/* 서버 렌더링이 필요한 Route 컴포넌트 */}
                {ssrRoutes.map(({ path, exact, component: C, ...rest }) => (
                    <Route
                        key={path}
                        path={path}
                        exact={exact}
                        render={props => <C {...props} {...rest} />}
                    />
                ))}

                {/* 일반 Route 컴포넌트 */}
                <Route render={props => <NoMatch {...props} />} />
            </Switch>
        </>
    );
};


```

## ssrRoutes

> 서버렌더링이 필요한 `<Route/>` 컴포넌트의 설정 파일입니다. \
> src/server/ssrRoutes.js

### 서버렌더링 관련 추가된 props

- `initialState`: 글로벌 스테이트(store) 데이터를 담을 객체
- `initialData`: 로컬 스테이트 데이터를 담을 객체

### API

``` js
{
    //react-router props
    path: '/todos',
    exact: true,
    component: Todos,

    // ssr 관련 추가된 props
    initialState: {
        reducerName: () => promise(),
        // dynamic routes
        reducerName2: id => promise(id)
    },
    initialData: {
        key1: () => promise(),
        key2: () => promise()
    }
}
```

### 예제

``` js

import Todos from '../client/pages/Todos';
import Page from '../client/pages/Page';

import api from '../client/api';

const ssrRoutes = [
    {
        path: '/todos',
        exact: true,
        component: Todos,
        // 초기 렌더링시 필요한 스토어 데이터
        initialState: {
             // reducer name : action api
            todos: () => api.todos.list()
        }
    },
    {
        // 다이나믹 라우트 예제
        path: '/todos/:id',
        exact: true,
        component: Page,
        // 렌더링 전에 필요한 가져와야할 초기 데이터
        initialData: {
            todo: id => {
                return api.todos.detail(id);
            }
        },

        // 초기 렌더링시 필요한 스토어 데이터
        initialState: {
            // reducer name : action api
            todos: () => api.todos.list()
        }
    }
];

export default ssrRoutes;

```
