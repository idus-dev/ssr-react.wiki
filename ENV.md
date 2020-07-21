> dockerfile \
> 프로덕션에서 사용할 도커 이미지 빌드 파일.

``` bash
FROM node:dubnium-alpine

# 환경 변수 주입 예
ENV SECRET=production_secret

# Create app directory
WORKDIR /usr/src/app

# Install app dependencies
COPY package*.json ./
RUN npm install --silent

# 프로덕션 번들 생성 (클라이언트)
## 프로젝트 복사
COPY . .
## npm build script 실행
RUN npm run --silent build

EXPOSE 8080
CMD [ "npm", "run", "production" ]
```

## dockerfile `ENV` 주입을 사용 못하는 이유

- 현재는 `.env` 파일에 클라이언트 번들에 사용할 환경 변수를 넣어 사용 중
- `dockerfile` 에서 `ENV`를 선언하고, 이미지 빌드단계에서 사용도 가능함.
- 빌드된 도커 이미지로 컨테이너를 실행시킬때 환경 변수 주입이 가능함.
- 서버환경에선, `process.env` 에서, 컨테이너 실행시 주입되는 환경변수를 가져올수있음.
- 클라이언트 번들 내 환경변수를 넘기는 시점은 `npm run build` 빌드단계 이며, 환경 변수는 이미지 빌드 단계에서 고정됨. (컨테이너 실행시 주입하는 환경변수에 영향을 받지 못함)

## `.env` 파일

- 각 프로젝트 환경별, `.env.local` & `.env.production` 파일로 노드환경 환경변수를 설정함.
- 개발과 프로덕션 환경은 분리가 되어있지만, `stage` 환경의 변수들이 프로덕션 환경과 다르다면, 배포 할 브랜치의 `.env.production` 파일을 수정해서 변경사항을 해당 브랜치에 남겨둬야함.

## client bundle 내 env

- 클라이언트 번들 내 `ENV`들은 webpack 에서 번들 빌드 타임에, `.env.local` 또는 `.env.production` 을 주입해 사용하며, 클라이언트 코드에서 `process.env.CONST_NAME` 으로 사용할수 있다.
- 도커 환경에선, webpack 번들 빌드를 도커 이미지 빌드단계에 한다.
