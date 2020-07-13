# HooksSSR

- 첫 페이지 로드 시 ssr이 적용된 라우트라면,
- 렌더링 전에 해당 페이지에서 필요한 데이터를 서버에서 미리 가져옴. (initialState & initialData)
- `hydration` 후, 클라이언트단 컴포넌트는 초기 스테이트 데이터를 요청 하는데, 이미 서버에서 해당 데이터를 가져 왔기때문에, 컴포넌트 마운트시 중복으로 요청됨.
- 서버에서 렌더링이 됬는지, 확인 할 글로벌 스테이트(ssr reducer)를 활용해서, 서버렌더링이 된 페이지면, 마운트시 발생하는 요청을 막음.

## useEffectSSR(fn, []): 커스텀 훅

> 컴포넌트 마운트시, 서버에서 내려온 데이터 가있는지 확인하고, 마운트시 발생하는 데이터 요청을 막는 용도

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

> 서버렌더시, 초기 데이터는 window객체에 추가되어 내려온다. \
> 해당 데이터를 컴포넌트 마운트 전에 컴포넌트 초기데이터를 넣어주는 용도의 함수.

### staticContext

- `react-router` 에서 서버렌더시 사용되는 컴포넌트이며, `<StaticRouter/>` 의 `context` prop 이다
- ssr이 적용된 라우트로 접근시, `<StaticRouter/>`에서 해당 페이지에 필요한 데이터를 `context` prop 으로 넘겨, 클라이언트가 로드 됬을때 `react-router`의 `staticContext` prop으로 데이터를 컴포넌트에서 받을수있다.
- 클라이언트 라우팅으로 해당 컴포넌트가 마운트 되면, `context`는 빈값이며, `default prop`으로 초기 데이터를 세팅한다.

``` js
const [localData, setLocalData] = useState(
    getInitalState(staticContext, 'key')
);
```
