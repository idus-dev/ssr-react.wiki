``` json
"scripts": {
    "lint": "eslint src",
    "lint:fix": "eslint src --fix",
    "webpack:dev": "rm -rf ./dev && webpack -w --mode development --config webpack.config.js",
    "production": "NODE_ENV=production node scripts/start.js",
    "development": "npm run webpack:dev & NODE_ENV=development babel-node scripts/start.js",
    "build": "rm -rf ./build && webpack --config webpack.prod.js",
    "docker:build": "docker build --rm -t idus/ssr-react .",
    "docker:start": "docker run --rm -it -p 80:8080 idus/ssr-react",
    "docker": "npm run docker:build && npm run docker:start"
},
```

## `scripts/start.js`

- `development` & `production` 스크립트를 보면 node로 start.js 라는 파일을 실행시킴.
- 위 스크립트 파일에서, 환경에 따라 필요한 기능을 제어 할수있음.

## `npm run lint` & `npm run lint:fix`

- eslint 설정을 통해 코드 컨벤션 체크
- `lint:fix` 간단한 컨벤션 수정을 자동으로 해줌 ()
- 코드베이스가 커지면 --cache 옵션 고려할수있음. (캐쉬파일 깃에서 트래킹 해야함)

## `npm run webpack:dev`

`./dev` 경로 개발 번들 생성 하는 스크립트

## `npm run build`

`./build` 경로에 프로덕션 번들 생성 하는 스크립트

## `npm run development` & `npm run production`

생성된 번들을 노드 환경에서 실행 하는 스크립트


## `npm run docker`

- 로컬에서 프로덕션 테스트하는 npm script입니다. (프로덕션에선 사용 안함)\
- `npm run docker` 로 이미지 생성 & 컨테이너 실행 합니다.\
- 도커이미지 빌드시 오류 및 컨테이너 실행시 문제있나 확인하기 위해 로컬에서 한번 테스트 함.\
- 자세한 설정은 `Dockerfile` 참고

## `npm run docker:build` - 도커 이미지 빌드

프로덕션 환경과 동일하게 테스트를 위해 도커 이미지를 생성함.
`idus/ssr-react` 는 생성될 이미지명이라서, 프로젝트별로 변경 해줘야함.

## `npm run docker:start` - 컨테이너 실행

npm script 에 하드코딩으로 포트매핑이 되어있는데, 로컬 환경 및 프로덕션 환경의 포트가 변경되면, 위 스크립트 같이 수정해야함.

``` bash
# 컨테이너 실행
docker run --rm -it -p 80:8080 idus/ssr-react
```

- `-p` 포트 매핑 옵션
- `80:8080` = `브라우져에서 접속할 포트` : `앱의 프로덕션 환경 포트`
- 프로덕션 환경 포트는 `.env.production` 파일에서 변경 할수있음.
- default port는 `3000` : `scripts/start.js`에 하드코딩 되어있음.
