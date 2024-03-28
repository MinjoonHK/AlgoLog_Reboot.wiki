## 📌설명

ChatGPT API 를 사용하여 알고리즘 풀이를 반례와 함께 답변하는 AI 챗봇을 구현하였습니다. <br/>
기존의 채팅 방식 대신 조금더 알고리즘 풀이에 맞게 답변을 얻기 위해 Fine-Tuning 을 통해 원하는 답변을 구현했습니다. <br/>
서버에서 답변을 응답받아 이전에 사용한 MarkDown 형식을 적용하여 화면을 구성하였습니다


### 🎨이미지
<details>
<summary>챗봇 이미지</summary>

![algolog_ai](https://github.com/MinjoonHK/AlgoLog_Reboot/assets/108560916/89dcb9aa-ece6-4dda-ad38-b71a603d929d)

</details>


#### 💻Code
<details>
<summary>gpt.ts</summary>

```ts
import OpenAI from "openai";

export default async (req, res) => {
  const openai = new OpenAI({
    apiKey: process.env.NEXT_PUBLIC_OPEN_API,
  });

  if (req.method === "POST") {
    const response = await openai.chat.completions.create({
      model: "gpt-3.5-turbo",
      messages: [
        {
          // 시스템 fine tuning
          role: "system",
          content: `you are korean assistant for solving algorithm solutions, 
              so you need to answer every question in korean,
              you need to provide the solution for questions and show one possible counter example. do not start with sure!`,
        },
        {
          // 유저 인풋
          role: "user",
          content: req.body.message,
        },
      ],
      temperature: 0,
      max_tokens: 1024,
      top_p: 1,
      frequency_penalty: 0,
      presence_penalty: 0,
    });

    if (response) {
      return res.status(200).json({ response: response, status: "success" });
    }
  }
};


```

</details>


<details>
<summary>textForm.tsx (Front)</summary>

```tsx
"use client";

import MarkDown from "./markDownForm";
import { Button, Card, Form, Input } from "antd";
import axios from "axios";
import { useState } from "react";

function TextForm() {
  const [content, setContent] = useState("");
  const [form] = Form.useForm();

  const onFinish = async ({ message }) => {
    try {
      let res = await axios.post("/api/gpt/gpt", { message });
      if (res.data.status === "success") {
        form.resetFields();
        setContent(res.data.response.choices[0].message.content);
      } else {
        console.log("failed to send message");
      }
    } catch (error) {
      console.log(error);
    }
  };

  return (
    <div>
      <Form onFinish={onFinish} form={form}>
        <Form.Item name="message">
          <Input.TextArea
            rows={6}
            placeholder="정답이 궁금한 문제를 입력하세요. 반례와 함께 알려드릴게요!"
          />
        </Form.Item>
        <Form.Item>
          <div style={{ display: "flext", justifyContent: "right" }}>
            <Button
              htmlType="submit"
              style={{
                width: "10%",
                backgroundColor: "rgb(135,97,225)",
                color: "white",
                border: "none",
              }}
            >
              Submit
            </Button>
          </div>
        </Form.Item>
      </Form>

      <Card
        style={{
          border: "transparent",
          display: content == "" ? "none" : "block",
        }}
      >
        <MarkDown result={content} />
      </Card>
    </div>
  );
}

export default TextForm;


```

</details>