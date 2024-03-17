로그인 구현을 도와주는 Next.js 라이브러리인 NextAauth 를 사용하여 oAuth 기능을 구현하였습니다.![](https://velog.velcdn.com/images/minjunchina/post/4aaf787d-b72c-423b-bb9b-d75f307f9587/image.png)


하지만 배포후 로그인이 정상적으로 동작하지 않아 확인해 보니 localhost:3000으로 요청을 보내는것을 확인할수 있었습니다.

이는 NextAuth 의 Default Base URL 이 Next.js 의 기본 포트번호인 localhost:3000 으로 되어있어서 그렇다는걸 알수 있었습니다.

이를 해결하기 위해선 BaseURL 을 정의해주면 됩니다.

.env 파일에서 (혹은 .env폴더를 생성후)

```
NEXTAUTH_URL = 배포주소

```

를 정의해주면 baseURL 이 바뀌는것을 확인할수 있습니다.

<a href="https://next-auth.js.org/configuration/options">NextAUTH 공식문서</a>
