Next.js 를 사용하면서 파일을 수정하면 개발환경 라이브 서버에 반영되기까지 어마어마하게 느리다는걸 느꼇습니다.

이를 해결하기위해 구글링한 결과 아직 실험단계인 turbo팩에 대해서 알게되었습니다.

turbo팩을 적용하는 방법은 package.json 의 script를 아래와 같이 수정해주면 됩니다.
```
"scripts": {
    "dev": "next dev",
    "fast": "next dev --turbo",
    "build": "next build",
    "start": "next start",
    "lint": "next lint",
    "postinstall": "prisma generate"
},

```

이후 서버를 실행할때 npm run dev 대신

```
npm run fast
```

커맨드를 통해 실행하면 훨씬 쾌적해진 dev 서버 환경을 경험할수 있습니다.

<a href="https://nextjs.org/docs/app/api-reference/next-config-js/turbo">
  Next.js 오피셜 사이트 TurboPack 설명
  </a>