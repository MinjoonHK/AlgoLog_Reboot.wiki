## 📌설명

항상 jwt 방식으로 로그인을 구현해왔었는데 Next.js 프로젝트를 진행하며 NextAuth 라는 라이브러리에 대해 알게되어 이번 프로젝트에 적용해 보았습니다.<br/> NextAuth 라이브러리는 jwt,session,그리고 다양한 웹사이트의 oAtuh 기능을 제공하는 <br/>강력한 라이브러리 입니다.<br/> 이 프로젝트에서는 jwt 방식 로그인과 네이버, 구글, 깃헙의 oAuth 기능을 추가하였습니다. 주의해야할 점은 NextAuth 를 사용할 경우 baseURL 이 localhost:3000 으로 지정되어있어 배포후 oAuth 사용시 localhost 로 리다이렉트 되어 오류가 발생할수 있습니다.<br/> 이를 해결하기 위해 <a href="https://next-auth.js.org/configuration/options">NextAUTH 공식문서</a>에서 추천하는 방법인 .env 환경변수 설정 파일에 관련 설정을 추가하여 문제를 해결할수 있었습니다.

### 🎨이미지
<details>
<summary>로그인</summary>

![algolog_login](https://github.com/MinjoonHK/Management_system/assets/108560916/1f004ad3-1402-4667-b172-553104b1c79c)

</details>

<details>
<summary>회원가입</summary>

![algolog_signin](https://github.com/MinjoonHK/Management_system/assets/108560916/fba8f10d-04b7-48f5-aee0-a47a8f753adf)

</details>


#### 💻Code
<details>
<summary>[...nextauth].ts</summary>

```ts
import NextAuth from "next-auth";
import GoogleProvider from "next-auth/providers/google";
import GithubProvider from "next-auth/providers/github";
import NaverProvider from "next-auth/providers/naver";
import { MongoDBAdapter } from "@next-auth/mongodb-adapter";
import CredentialsProvider from "next-auth/providers/credentials";
import connectDB from "@/database/db";
import bcrypt from "bcrypt";

const {
  GITHUB_CLIENT_ID,
  GITHUB_CLIENT_SECRET,
  GOOGLE_CLIENT_ID,
  GOOGLE_CLIENT_SECRET,
  NAVER_CLIENT_ID,
  NAVER_CLIENT_SECRET,
  NEXTAUTH_SECRET,
} = process.env;

export const authOptions: any = {
  /**oAuth 옵션들 */
  providers: [
    GithubProvider({
      clientId: GITHUB_CLIENT_ID || "",
      clientSecret: GITHUB_CLIENT_SECRET || "",
    }),
    GoogleProvider({
      clientId: GOOGLE_CLIENT_ID || "",
      clientSecret: GOOGLE_CLIENT_SECRET || "",
    }),
    NaverProvider({
      clientId: NAVER_CLIENT_ID || "",
      clientSecret: NAVER_CLIENT_SECRET || "",
    }),

    CredentialsProvider({
      name: "Credentials",

      credentials: {
        email: {
          label: "useremail",
          type: "text",
        },
        password: { label: "Password", type: "password" },
      },

      async authorize(credentials) {
        let db = (await connectDB).db("algolog");
        if (credentials != undefined) {
          let user = await db
            .collection("users")
            .findOne({ email: credentials.email });
          if (!user) {
            return null;
          }
          const pwcheck = await bcrypt.compare(
            credentials.password,
            user.password
          );
          if (!pwcheck) {
            console.log("비밀번호가 틀렸습니다");
            return null;
          }
          return user;
        }
      },
    }),
  ],

  session: {
    strategy: "jwt",
    maxAge: 30 * 24 * 60 * 60, //30일
  },

  /** 로그인후 리다이렉트 */
  callbacks: {
    async redirect({ url, baseUrl }) {
      if (url.startsWith("/")) return `${baseUrl}${url}`;
      else if (new URL(url).origin === baseUrl) return url;
      return baseUrl;
    },

    jwt: async ({ token, user }) => {
      if (user) {
        token.user = {};
        token.user.name = user.name;
        token.user.email = user.email;
      }
      return token;
    },

    session: async ({ session, token }) => {
      session.user = token.user;
      return session;
    },
    async signIn() {
      const isAllowedToSignIn = true;
      if (isAllowedToSignIn) {
        return true;
      } else {
        return false;
      }
    },
  },
  pages: {
    signIn: "/auth/login",
  },

  /** 유저정보 자동저장 */
  adapter: MongoDBAdapter(connectDB),
  secret: NEXTAUTH_SECRET,
};

export default NextAuth(authOptions);



```

</details>

<details>
<summary>회원가입</summary>

```ts
import connectDB from "@/database/db";
import bcrypt from "bcrypt";

export default async function handler(req, res) {
  const db = (await connectDB).db("algolog");
  if (req.method == "POST") {
    let hashedPassword = await bcrypt.hash(req.body.password, 10);
    let insertUserInfo = {
      ...req.body,
      name: req.body.username,
      password: hashedPassword,
      createdAt: new Date(),
      exitedAt: null,
    };

    const checkUserExist = await db
      .collection("users")
      .findOne({ email: req.body.email });
    if (checkUserExist) {
      return res
        .status(400)
        .json({ message: "이미 가입한 이메일입니다", code: "4001" });
    }

    const result = await db.collection("users").insertOne(insertUserInfo);
    if (result) {
      return res
        .status(200)
        .json({ message: "회원가입이 완료되었습니다", code: "4000" });
    }
  }
}

```

</details>


<details>
<summary>.env NEXTAUTH_URL 추가</summary>

```
NEXTAUTH_URL = 홈페이지 URL
```

</details>
