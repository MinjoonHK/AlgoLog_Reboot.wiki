## 📌설명

알고리즘 풀이 업로드를 위해 마크다운 형식의 업로드가 필요하였습니다.<br/> 이를 구현하기 richTextEditor 라이브러리를 사용하였습니다.<br/>
하지만 텍스트 에디터는 글 작성시에만 마크다운 문법이 적용될뿐 정작 포스팅 되었을때는 <br/>마크다운 형식이 적용되지 않았습니다.<br/>
포스팅 되었을때 사용자가 작성한 마크다운 문법 그대로를 보여주기 위해 <br/>remark-fgm, react-markdown 라이브러리를 사용하였습니다.<br/> 다양한 플러그인을 통하여 코드블럭 내부의 구문강조(Syntax Highilighting) 및 <br/>HTML문법, 숫자, 테이블등 사용자 선택의 폭을 넓혔습니다.


### 🎨이미지
<details>
<summary>포스팅-Java</summary>

![image](https://github.com/MinjoonHK/AlgoLog_Reboot/assets/108560916/1c1ab17b-8d15-448b-b654-f39c5033a01d)

</details>

<details>
<summary>포스팅-Python</summary>

![image](https://github.com/MinjoonHK/AlgoLog_Reboot/assets/108560916/345bed30-02cc-46f1-ad49-73d9dc4fc5f9)

</details>

<details>
<summary>포스팅-js</summary>

![image](https://github.com/MinjoonHK/AlgoLog_Reboot/assets/108560916/db1ae35f-9bc5-4911-97e7-59fc8b13d7bd)

</details>

<details>
<summary>글쓰기</summary>

![image](https://github.com/MinjoonHK/AlgoLog_Reboot/assets/108560916/9e770214-b198-4c6e-a0ce-270a8fb62b78)

</details>



### 💻Code
<details>
<summary>richTextEditor.tsx</summary>

```tsx
import { MDEditorProps } from "@uiw/react-md-editor";
import dynamic from "next/dynamic";
import "@uiw/react-md-editor/markdown-editor.css";
import "@uiw/react-markdown-preview/markdown.css";

const MDEditor = dynamic<MDEditorProps>(() => import("@uiw/react-md-editor"), {
  ssr: false,
});

export type EditorProps = MDEditorProps;

export const Editor = ({ ...rest }: MDEditorProps) => {
  return <MDEditor {...rest} />;
};


```

</details>


<details>
<summary>markDownContent.tsx</summary>

```tsx
"use client";

import React from "react";
import MarkDown from "react-markdown";
import remarkGfm from "remark-gfm";
import rehypeRaw from "rehype-raw";
import remarkMath from "remark-math";
import rehypeKatex from "rehype-katex";
import "katex/dist/katex.min.css";
import { Prism as SyntaxHighlighter } from "react-syntax-highlighter";
import { dracula } from "react-syntax-highlighter/dist/esm/styles/prism";

const markDownComponents: object = {
  code(props) {
    const { children, className, node, ...rest } = props;
    const match = /language-(\w+)/.exec(className || "");
    return match ? (
      <SyntaxHighlighter
        {...rest}
        PreTag="div"
        children={String(children).replace(/\n$/, "")}
        language={match[1]}
        style={dracula}
      />
    ) : (
      <code {...rest} className={className}>
        {children}
      </code>
    );
  },
};

export default function MarkDownPost(props) {
  return (
    <div>
      <MarkDown
        components={markDownComponents}
        rehypePlugins={[rehypeRaw, rehypeKatex]}
        remarkPlugins={[remarkGfm, remarkMath]}
        children={props.result}
      ></MarkDown>
    </div>
  );
}

```

</details>