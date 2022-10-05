## 패키지 관리
통상적으로 javascript 패키지 관리를 도와주는 패키지 매니저는 npm과 yarn classic 이 있습니다.
npm의 문제를 해결하기 위해서 나온것이 yarn classic(yarn v1) 이고, 이들의 유령 의존성 및 여러가지 문제를 해결하기 위해서 나온것이 yarn berry(yarn v2) 입니다.
본 츠누봇 관리자 페이지에서는 yarn berry를 패키지 매니저로 채택하여 사용하고 있습니다. 
다른 패키지 매니저 도구가 아닌 yarn berry를 채택한 이유는 하기와 같습니다.

- node_modules로부터 우리를 구원하여, zero install 기술을 사용할 수 있고 결과적으로 CI & CD 시간을 대폭 감소시켜줍니다.
- 협업간의 yarn install 작업이 불필요합니다.
- 협업간의 각자 네트워크에서 패키지를 다운로드 받는 것이 아닌, 모두 동일한 .zip 파일을 이용하여 개발을 진행합니다.

yarn berry로 프로젝트를 진행하며, 주의점은 하기와 같습니다.

- vscode 사용시 에디터의 typescript version을 workspace의 버젼과 맞춰줘야합니다.

![image](https://user-images.githubusercontent.com/69495129/194080147-baf3434a-9266-428c-abc7-3365ef9f625b.png)

![image](https://user-images.githubusercontent.com/69495129/194080209-30f2f63c-2840-4792-982d-a68f9fa20844.png)

- 패키지 설치는 다음과 같은 방법으로 진행합니다.

`패키지 설치`

```txt
yarn add [설치하고 싶은 패키지 명]
```

`패키지 설치 (develop용)`

```txt
yarn add -D [설치하고 싶은 패키지 명]
```

`패키지 삭제`

```txt
yarn remove [설치하고 싶은 패키지 명]
```