Next.js 어플리케이션을 AWS의 Elastic Beanstalk 를 이용하여 배포하고 페이지를 새로고침 하였더니

```
Application error: a client-side exception has occurred 
(see the browser console for more information).
```

오류를 만났습니다.

이 오류의 원인은 다양할수 있습니다. 하지만 제 경우에는 페이지에 데이터 로딩시 아무런 로딩 페이지를 보여주지 않아서 발생한 
오류 였습니다.

이를 해결하기 위해 루트 디렉토리인 /app 폴더에 loading.tsx 를 따로 정의해줘서 데이터 로딩시 보여줄 로딩페이지를 정의하였습니다.

이후 정상적으로 작동하는걸 확인할수 있었습니다.

#### 💻 Code

<details>

<summary>loading.tsx</summary>

```tsx
import { Spin } from "antd";

export default function Loading() {
  return (
    <div
      style={{
        display: "flex",
        justifyContent: "center",
        alignItems: "center",
        width: "100vw",
        height: "100vh",
      }}
    >
      <Spin size="large" />
    </div>
  );
}

```

</details>