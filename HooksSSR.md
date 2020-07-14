# HooksSSR

- [리액트 라우터 서버렌더링 가이드 공식문서](https://reactrouter.com/web/guides/server-rendering)

## global `ssr` state

> 리덕스로 관리하는 글로벌 스테이트 \
> `src/client/store/reducers/ssr.js`

- 클라이언트 라우팅과 서버 라우팅을 구분하는 플래그
- 서버 렌더링시, 서버에선 해당 상태를 `true` 로 내려 줌. 앱이 활성화 된 시점엔 `false`
- `useEffectSSR()` 커스텀 훅 에서 `useEffect()` 실행 전에 플래그 체크 후 `false`로 변경 하는 `HYDRATED` 액션을 디스패치 함.

별도 글로벌 스테이트로 뺀 이유는 컴포넌트 마운트시, `useEffect`에서 발생하는 중복 요청을 막기위함. (이미 필요한 데이터를 서버에서 받아왔음)

## useEffectSSR(fn, []): 커스텀 훅

> 컴포넌트 마운트시, 서버에서 내려온 데이터 가있는지 확인하고, 마운트시 발생하는 데이터 요청을 막는 용도 \
> `src/client/hooks/useEffectSSR.js`

- `useEffect` 훅 과 동일하게 사용하면 된다.
- 리덕스 스토어에서, `ssr` 상태를 확인하고 (서버렌더 시 `true`), useEffect 내부에 선언된 함수는 ssr 상태에 따라 실행됩니다.
- 서버 렌더시 `ssr: true` 로 내려오고, `useEffectSSR` 실행 시 (클라이언트로 넘어옴) `false`로 변경 후 요청을 막습니다.

``` js
...
// react-reudx hooks
const dispatch = useDispatch();

// componentDidMount()
//
// 서버 렌더링시 아래 코드는 막힘
// 클라이언트 라우팅시 요청 함
useEffectSSR(() => {
    // 액션 디스패치
    // 글로벌 스테이트 데이터 요청
    dispatch(action.fetchTodos());
    // 또는
    // 로컬 컴포넌트 데이터 요청
    axios.get('/some/endpoint')
        .then(res => {
            setData(res)
        })
        .catch(err => {
            setError(err)
        });
}, []);
...

```

## getInitalState(staticContext, key)

> ssr 라우트 설정에서 `initialData`를 요청할때 사용한다. (`initialState`는 스토어에서 처리 함) \
> 컴포넌트의 이니셜 스테이트 데이터를 만들어주는 함수\
> `src/client/hooks/useEffectSSR.js`

- 컴포넌트의 이니셜 스테이트를 만들어주는 함수
- 서버에서 렌더 중일땐, `staticContext`를 사용해서,
- 클라이언트에서 hydration을 할땐, 컴포넌트의 스테이트를 `window.__INITIAL_DATA__` 또는 `window.__INITIAL_STATE__` 에서 가져와 초기화 함.

``` js
const [localData, setLocalData] = useState(
    getInitalState(staticContext, 'key')
);
```

### staticContext

> `react-router` 에서 서버렌더시 사용하는 컴포넌트이며, `<StaticRouter/>` 의 `context` prop 이다 \
> 자세한 내용은 [공식문서](https://reactrouter.com/web/api/StaticRouter) 확인.

로컬 컴포넌트 데이터 요청을 ssr로 할때, 라우트설정의 `initialData`의 반환된 데이터다.

> 라우트 설정

``` js
{
    path: '/todos/:id',
    exact: true,
    component: Page,
    initialData: {
        key1: id => {
            return api.todos.detail(id);
        },
        key2: () => api.todos.list(),
    }
}
```

> staticContext

``` js
staticContext: {
    key1: {...},
    key2: {...}
}
```

### key

staticContext 에서 가저올 데이터의 키
