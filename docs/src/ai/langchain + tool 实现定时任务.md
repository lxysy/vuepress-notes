---
title: langchain + tool 实现定时任务
date: 2026-10-23
categories:
  - AI
tags:
  - AI Runnable
---

![openclaw-cron](https://gcore.jsdelivr.net/gh/lxysy/vuepress-notes-assets@main/src/ai/img/openclaw-cron.webp)

定时任务是 Agent 常见功能

它会调用定时任务的 tool 设置一个提醒，并且你可以单独管理所有的提醒。

OpenClaw 当然也有定时任务功能。

OpenClaw 的定时任务有两种：

- 可以创建定时任务，传入文本，到时间会启动一个 Agent Loop 来执行
- 心跳机制定期主动做一些事情

到时间后跑一个 agent loop 循环调用 tool call 做事情

它并没有把定时任务封装成 tool，但是有执行命令的 tool，所以绕了一层，也是一样

##  具体实现

按照图中的流程实现：

用nest创建好项目，创建好一个AI module

![image-20261118170840008](https://gcore.jsdelivr.net/gh/lxysy/vuepress-notes-assets@main/src/ai/img/image-20261118170840008.png)

在AppModule 引入配置模块:

![image-20261118171444015](https://gcore.jsdelivr.net/gh/lxysy/vuepress-notes-assets@main/src/ai/img/image-20261118171444015.png)





cron-job-tool\src\ai\ai.module.ts

```ts
import { Module } from '@nestjs/common';
import { AiService } from './ai.service.js';
import { AiController } from './ai.controller.js';
import { ChatOpenAI } from '@langchain/openai';
import { ConfigService } from '@nestjs/config';

@Module({
  controllers: [AiController],
  providers: [AiService,
    {
      provide:'CHAT_MODEL',
      useFactory:(configService:ConfigService)=>{
        return new ChatOpenAI({
          model:configService.get('MODEL_NAME'),
          apiKey:configService.get('OPENAI_API_KEY'),
          configuration:{
            baseURL:configService.get('OPENAI_API_BASE_URL'),
          }
        });
      },
      inject:[ConfigService],
    }
  ],
})
export class AiModule {}
```

cron-job-tool\src\ai\ai.service.ts 中的流程如下：

![image-20261118172858837](https://gcore.jsdelivr.net/gh/lxysy/vuepress-notes-assets@main/src/ai/img/image-20261118172858837.png)



用 while(true) 循环，直到没有 tool call 就返回

否则调用 tool，返回的结果通过 ToolMessage 放到 messages 数组里

```ts
import { Inject, Injectable } from '@nestjs/common';
import { ChatOpenAI } from '@langchain/openai';
import {
  AIMessage,
  AIMessageChunk,
  BaseMessage,
  HumanMessage,
  SystemMessage,
  ToolMessage,
} from '@langchain/core/messages';
import { Runnable } from '@langchain/core/runnables';
import { tool } from '@langchain/core/tools';
import { z } from 'zod';

type User = {
  id: string;
  name: string;
  email: string;
  role: string;
};

const database: { users: Record<string, User> } = {
  users: {
    '001': { id: '001', name: '张三', email: 'zhangsan@example.com', role: 'admin' },
    '002': { id: '002', name: '李四', email: 'lisi@example.com', role: 'user' },
    '003': { id: '003', name: '王五', email: 'wangwu@example.com', role: 'user' },
  },
};

const queryUserArgsSchema = z.object({
  userId: z.string().describe('用户 ID，例如: 001, 002, 003'),
});

type QueryUserArgs = {
  userId: string;
};

const queryUserTool = tool(
  async ({ userId }: QueryUserArgs) => {
    const user = database.users[userId];

    if (!user) {
      return `用户 ID ${userId} 不存在。可用的 ID: 001, 002, 003`;
    }

    return `用户信息：\n- ID: ${user.id}\n- 姓名: ${user.name}\n- 邮箱: ${user.email}\n- 角色: ${user.role}`;
  },
  {
    name: 'query_user',
    description:
      '查询数据库中的用户信息。输入用户 ID，返回该用户的详细信息（姓名、邮箱、角色）。',
    schema: queryUserArgsSchema,
  },
);

@Injectable()
export class AiService {
  private readonly modelWithTools: Runnable<BaseMessage[], AIMessage>;

  constructor(@Inject('CHAT_MODEL')  model: ChatOpenAI) {
    this.modelWithTools = model.bindTools([queryUserTool]);
  }

  async runChain(query: string): Promise<string> {
    const messages: BaseMessage[] = [
      new SystemMessage(
        `你是一个智能助手，可以在需要时调用工具（如 query_user）来查询用户信息，再用结果回答用户的问题。`,
      ),
      new HumanMessage(query),
    ];

    while (true) {
      const aiMessage = await this.modelWithTools.invoke(messages);
      messages.push(aiMessage);

      const toolCalls = aiMessage.tool_calls ?? [];

      // 没有要调用的工具，直接把回答返回给调用方
      if (!toolCalls.length) {
        return aiMessage.content as string;
      }

      // 依次执行本轮需要调用的所有工具
      for (const toolCall of toolCalls) {
        const toolCallId = toolCall.id || '';
        const toolName = toolCall.name;

        if (toolName === 'query_user') {
          const args = queryUserArgsSchema.parse(toolCall.args);
          const result = await queryUserTool.invoke(args);

          messages.push(
            new ToolMessage({
              tool_call_id: toolCallId,
              name: toolName,
              content: result,
            }),
          );
        }
      }
    }
  }
}
```

然后添加路由

```ts
import { Controller, Get, Query } from '@nestjs/common';
import { AiService } from './ai.service.js';

@Controller('ai')
export class AiController {
  constructor(private readonly aiService: AiService) {}

  @Get('chat')
  async chat(@Query('query') query: string) {
    const answer = await this.aiService.runChain(query);
    return { answer };
  }
}
```

运行下：

![image-20261119111717339](https://gcore.jsdelivr.net/gh/lxysy/vuepress-notes-assets@main/src/ai/img/image-20261119111717339.png)

## 流式版本 

现在的 tool 太简单了，能不能 tool 里调用 service 呢？

比如 tool 里面调用 service 来做数据库增删改查？

和之前的 ChatModel 一样定义个 provider :

```ts
import { Module } from '@nestjs/common';
import { AiService } from './ai.service.js';
import { AiController } from './ai.controller.js';
import { ChatOpenAI } from '@langchain/openai';
import { ConfigService } from '@nestjs/config';
import { UserService } from './user.service.js';
import { tool } from '@langchain/core/tools';
import z from 'zod';

@Module({
  controllers: [AiController],
  providers: [
    UserService,
    AiService,
    {
      provide: 'CHAT_MODEL',
      useFactory: (configService: ConfigService) => {
        return new ChatOpenAI({
          model: configService.get('MODEL_NAME'),
          apiKey: configService.get('OPENAI_API_KEY'),
          configuration: {
            baseURL: configService.get('OPENAI_API_BASE_URL'),
          },
        });
      },
      inject: [ConfigService],
    },
    {
      provide: 'QUERY_USER_TOOL',
      useFactory: (userService: UserService) => {
        const queryUserArgsSchema = z.object({
          userId: z.string().describe('用户 ID，例如: 001, 002, 003'),
        });

        return tool(
          async ({ userId }: { userId: string }) => {
            const user = userService.findOne(userId);

            if (!user) {
              const availableIds = userService
                .findAll()
                .map((u) => u.id)
                .join(', ');

              return `用户 ID ${userId} 不存在。可用的 ID: ${availableIds}`;
            }

            return `用户信息：\n- ID: ${user.id}\n- 姓名: ${user.name}\n- 邮箱: ${user.email}\n- 角色: ${user.role}`;
          },
          {
            name: 'query_user',
            description:
              '查询数据库中的用户信息。输入用户 ID，返回该用户的详细信息（姓名、邮箱、角色）。',
            schema: queryUserArgsSchema,
          },
        );
      },
      inject: [UserService],
    },
  ],
})
export class AiModule {}
```



加一个 ai/user.service.ts

```ts
import { Injectable } from '@nestjs/common';

type User = {
  id: string;
  name: string;
  email: string;
  role: string;
};

@Injectable()
export class UserService {
  private readonly users = new Map<string, User>([
    [
      '001',
      { id: '001', name: '赵云', email: 'zhaoyun@example.com', role: 'admin' },
    ],
    [
      '002',
      {
        id: '002',
        name: '诸葛亮',
        email: 'zhugeliang@example.com',
        role: 'manager',
      },
    ],
    [
      '003',
      { id: '003', name: '关羽', email: 'guanyu@example.com', role: 'user' },
    ],
    [
      '004',
      { id: '004', name: '张飞', email: 'zhangfei@example.com', role: 'user' },
    ],
    [
      '005',
      { id: '005', name: '刘备', email: 'liubei@example.com', role: 'owner' },
    ],
    [
      '006',
      {
        id: '006',
        name: '黄忠',
        email: 'huangzhong@example.com',
        role: 'user',
      },
    ],
  ]);

  findAll(): User[] {
    return Array.from(this.users.values());
  }

  findOne(id: string): User | undefined {
    return this.users.get(id);
  }

  create(user: User): User {
    this.users.set(user.id, user);
    return user;
  }

  update(id: string, partial: Partial<Omit<User, 'id'>>): User | undefined {
    const existing = this.users.get(id);
    if (!existing) {
      return undefined;
    }

    const updated: User = {
      ...existing,
      ...partial,
      id: existing.id,
    };

    this.users.set(id, updated);
    return updated;
  }

  remove(id: string): boolean {
    return this.users.delete(id);
  }
}
```



AiService 里加个方法runChainStream：

```ts
import { Inject, Injectable } from '@nestjs/common';
import { ChatOpenAI } from '@langchain/openai';
import {
  AIMessage,
  AIMessageChunk,
  BaseMessage,
  HumanMessage,
  SystemMessage,
  ToolMessage,
} from '@langchain/core/messages';
import { Runnable } from '@langchain/core/runnables';
import { tool } from '@langchain/core/tools';
import { z } from 'zod';

// type User = {
//   id: string;
//   name: string;
//   email: string;
//   role: string;
// };

// const database: { users: Record<string, User> } = {
//   users: {
//     '001': { id: '001', name: '张三', email: 'zhangsan@example.com', role: 'admin' },
//     '002': { id: '002', name: '李四', email: 'lisi@example.com', role: 'user' },
//     '003': { id: '003', name: '王五', email: 'wangwu@example.com', role: 'user' },
//   },
// };

// const queryUserArgsSchema = z.object({
//   userId: z.string().describe('用户 ID，例如: 001, 002, 003'),
// });

// type QueryUserArgs = {
//   userId: string;
// };

// const queryUserTool = tool(
//   async ({ userId }: QueryUserArgs) => {
//     const user = database.users[userId];

//     if (!user) {
//       return `用户 ID ${userId} 不存在。可用的 ID: 001, 002, 003`;
//     }

//     return `用户信息：\n- ID: ${user.id}\n- 姓名: ${user.name}\n- 邮箱: ${user.email}\n- 角色: ${user.role}`;
//   },
//   {
//     name: 'query_user',
//     description:
//       '查询数据库中的用户信息。输入用户 ID，返回该用户的详细信息（姓名、邮箱、角色）。',
//     schema: queryUserArgsSchema,
//   },
// );

@Injectable()
export class AiService {
  private readonly modelWithTools: Runnable<BaseMessage[], AIMessage>;

  constructor(
    @Inject('CHAT_MODEL') model: ChatOpenAI,
    @Inject('QUERY_USER_TOOL') private readonly queryUserTool: any,
  ) {
    this.modelWithTools = model.bindTools([this.queryUserTool]);
  }

  async runChain(query: string): Promise<string> {
    const messages: BaseMessage[] = [
      new SystemMessage(
        `你是一个智能助手，可以在需要时调用工具（如 query_user）来查询用户信息，再用结果回答用户的问题。`,
      ),
      new HumanMessage(query),
    ];

    while (true) {
      const aiMessage = await this.modelWithTools.invoke(messages);
      messages.push(aiMessage);

      const toolCalls = aiMessage.tool_calls ?? [];

      // 没有要调用的工具，直接把回答返回给调用方
      if (!toolCalls.length) {
        return aiMessage.content as string;
      }

      // 依次执行本轮需要调用的所有工具
      for (const toolCall of toolCalls) {
        const toolCallId = toolCall.id || '';
        const toolName = toolCall.name;

        if (toolName === 'query_user') {
          // const args = queryUserArgsSchema.parse(toolCall.args);
          // const result = await queryUserTool.invoke(args);

          const result = await this.queryUserTool.invoke(toolCall.args);
          messages.push(
            new ToolMessage({
              tool_call_id: toolCallId,
              name: toolName,
              content: result,
            }),
          );
        }
      }
    }
  }

  async *runChainStream(query: string): AsyncIterable<string> {
    const messages: BaseMessage[] = [
      new SystemMessage(
        '你是一个智能助手，可以在需要时调用工具（如 query_user）来查询用户信息，再用结果回答用户的问题。',
      ),
      new HumanMessage(query),
    ];

    while (true) {
      // 一轮对话：先让模型思考并（可能）提出工具调用
      const stream = await this.modelWithTools.stream(messages);

      let fullAIMessage: AIMessageChunk | null = null;

      for await (const chunk of stream as AsyncIterable<AIMessageChunk>) {
        fullAIMessage = fullAIMessage ? fullAIMessage.concat(chunk) : chunk;

        // 只要 fullAIMessage 里一旦出现了任何工具调用的影子
        const isToolCalling = (fullAIMessage.tool_call_chunks?.length ?? 0) > 0;

        // 只有在确定不是工具调用时，才 yield content
        if (!isToolCalling && chunk.content) {
          yield chunk.content as string;
        }
      }

      if (!fullAIMessage) {
        return;
      }

      messages.push(fullAIMessage);

      const toolCalls = fullAIMessage.tool_calls ?? [];

      // 没有工具调用：说明这一轮就是最终回答，已经在上面的 for-await 中流完了，可以结束
      if (!toolCalls.length) {
        return;
      }

      // 有工具调用：本轮我们不再额外输出内容，而是执行工具，生成 ToolMessage，进入下一轮
      for (const toolCall of toolCalls) {
        const toolCallId = toolCall.id || '';
        const toolName = toolCall.name;

        if (toolName === 'query_user') {
          const result = await this.queryUserTool.invoke(toolCall.args);

          messages.push(
            new ToolMessage({
              tool_call_id: toolCallId,
              name: toolName,
              content: result,
            }),
          );
        }
      }
    }
  }
}
```

最后在控制器加入这个流式接口：
```ts
import { Controller, Get, MessageEvent, Query, Sse } from '@nestjs/common';
import { AiService } from './ai.service.js';
import { Observable, from } from 'rxjs';
import { map } from 'rxjs/operators';

@Controller('ai')
export class AiController {
  constructor(private readonly aiService: AiService) {}

  @Get('chat')
  async chat(@Query('query') query: string) {
    const answer = await this.aiService.runChain(query);
    return { answer };
  }

  @Sse('chat/stream')
  chatStream(@Query('query') query: string): Observable<MessageEvent> {
    const stream = this.aiService.runChainStream(query);

    return from(stream).pipe(
      map((chunk: any) => ({
        data: chunk,
      })),
    );
  }
}
```

访问后可以看是流式返回了：

![image-20261119165012809](https://gcore.jsdelivr.net/gh/lxysy/vuepress-notes-assets@main/src/ai/img/image-20261119165012809.png)

这样就实现的在tool里面去使用service

![image-20261119165438702](https://gcore.jsdelivr.net/gh/lxysy/vuepress-notes-assets@main/src/ai/img/image-20261119165438702.png)

## stmp服务发送邮件tool

接下来就可以实现各种tool，比如数据库增删改查、发送邮件的tool

先去拿授权码，然后安装依赖

```shell
pnpm install nodemailer @nestjs-modules/mailer
```

在cron-job-tool\src\app.module.ts引入

```ts
import { Module } from '@nestjs/common';
import { AppController } from './app.controller.js';
import { AppService } from './app.service.js';
import { AiModule } from './ai/ai.module.js';
import { ConfigModule, ConfigService } from '@nestjs/config';
import { MailerModule } from '@nestjs-modules/mailer';

@Module({
  imports: [
    ConfigModule.forRoot({
      isGlobal: true,
      envFilePath: '.env',
    }),
    AiModule,
    MailerModule.forRootAsync({
      inject: [ConfigService],
      useFactory: (configService: ConfigService) => ({
        transport: {
          host: configService.get<string>('MAIL_HOST'),
          port: Number(configService.get<string>('MAIL_PORT')),
          secure: configService.get<string>('MAIL_SECURE') === 'true',
          auth: {
            user: configService.get<string>('MAIL_USER'),
            pass: configService.get<string>('MAIL_PASS'),
          },
        },
        defaults: {
          from: configService.get<string>('MAIL_FROM'),
        },
      }),
    }),
  ],
  controllers: [AppController],
  providers: [AppService],
})
export class AppModule {}
```

在.env中加入配置

```js
MAIL_HOST=smtp.qq.com
MAIL_PORT=587
MAIL_SECURE=false
MAIL_USER=你的邮箱
MAIL_PASS=你的授权码
MAIL_FROM="No Reply" <你的邮箱>
```

这里优化下代码，我们把这些 tool 封装到service，写一个module统一管理这些service

![image-20261123104439607](https://gcore.jsdelivr.net/gh/lxysy/vuepress-notes-assets@main/src/ai/img/image-20261123104439607.png)

在 AiModule 导入这个tool module

![image-20261123104535746](https://gcore.jsdelivr.net/gh/lxysy/vuepress-notes-assets@main/src/ai/img/image-20261123104535746.png)

cron-job-tool\src\tool\send-mail-tool.service.ts

```ts
import { Inject, Injectable } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';
import { MailerService } from '@nestjs-modules/mailer';
import { tool } from '@langchain/core/tools';
import { z } from 'zod';

@Injectable()
export class SendMailToolService {
  readonly tool;

  @Inject(MailerService)
  private readonly mailerService: MailerService;

  @Inject(ConfigService)
  private readonly configService: ConfigService;

  constructor() {
    const sendMailArgsSchema = z.object({
      to: z.email().describe('收件人邮箱地址，例如：someone@example.com'),
      subject: z.string().describe('邮件主题'),
      text: z.string().optional().describe('纯文本内容，可选'),
      html: z.string().optional().describe('HTML 内容，可选'),
    });

    this.tool = tool(
      async ({
        to,
        subject,
        text,
        html,
      }: {
        to: string;
        subject: string;
        text?: string;
        html?: string;
      }) => {
        const fallbackFrom = this.configService.get<string>('MAIL_FROM');

        await this.mailerService.sendMail({
          to,
          subject,
          text: text ?? '（无文本内容）',
          html: html ?? `<p>${text ?? '（无 HTML 内容）'}</p>`,
          from: fallbackFrom,
        });

        return `邮件已发送到 ${to}，主题为「${subject}」`;
      },
      {
        name: 'send_mail',
        description:
          '发送电子邮件。需要提供收件人邮箱、主题，可选文本内容和 HTML 内容。',
        schema: sendMailArgsSchema,
      },
    );
  }
}
```

然后在cron-job-tool\src\ai\ai.service.ts 中注入并绑定这个tool：

![image-20261123104919193](https://gcore.jsdelivr.net/gh/lxysy/vuepress-notes-assets@main/src/ai/img/image-20261123104919193.png)

然后在调用tool的地方调用

![image-20261123105123801](https://gcore.jsdelivr.net/gh/lxysy/vuepress-notes-assets@main/src/ai/img/image-20261123105123801.png)

这样就可以通过自然语言调用这个发送邮件的tool了

runChainStream runChain 这个两个agent loop是一样的，只是输出方式不同，一样的修改

测试下：

![image-20261123111531030](https://gcore.jsdelivr.net/gh/lxysy/vuepress-notes-assets@main/src/ai/img/image-20261123111531030.png)

成功发送邮件，这样发送邮件的tool就跑通了



## 网络搜索tool

用[博查的 api](https://open.bochaai.com/)

去注册一个api key 放到 .env

然后去新建一个service管理

```ts
import { Inject, Injectable } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';
import { tool } from '@langchain/core/tools';
import { z } from 'zod';

@Injectable()
export class WebSearchToolService {
  readonly tool;

  @Inject(ConfigService)
  private readonly configService: ConfigService;

  constructor() {
    const webSearchArgsSchema = z.object({
      query: z
        .string()
        .min(1)
        .describe('搜索关键词，例如：公司年报、某个事件等'),
      count: z
        .number()
        .int()
        .min(1)
        .max(20)
        .optional()
        .describe('返回的搜索结果数量，默认 10 条'),
    });

    this.tool = tool(
      async ({ query, count }: { query: string; count?: number }) => {
        const apiKey = this.configService.get<string>('BOCHA_API_KEY');
        if (!apiKey) {
          return 'Bocha Web Search 的 API Key 未配置（环境变量 BOCHA_API_KEY），请先在服务端配置后再重试。';
        }

        const url = 'https://api.bochaai.com/v1/web-search';
        const body = {
          query,
          freshness: 'noLimit',
          summary: true,
          count: count ?? 10,
        };

        const response = await fetch(url, {
          method: 'POST',
          headers: {
            Authorization: `Bearer ${apiKey}`,
            'Content-Type': 'application/json',
          },
          body: JSON.stringify(body),
        });

        if (!response.ok) {
          const errorText = await response.text();
          return `搜索 API 请求失败，状态码: ${response.status}, 错误信息: ${errorText}`;
        }

        let json: any;
        try {
          json = await response.json();
        } catch (e) {
          return `搜索 API 请求失败，原因是：搜索结果解析失败 ${(e as Error).message}`;
        }

        try {
          if (json.code !== 200 || !json.data) {
            return `搜索 API 请求失败，原因是: ${json.msg ?? '未知错误'}`;
          }

          const webpages = json.data.webPages?.value ?? [];
          if (!webpages.length) {
            return '未找到相关结果。';
          }

          const formatted = webpages
            .map(
              (page: any, idx: number) =>
                `引用: ${idx + 1}
标题: ${page.name}
URL: ${page.url}
摘要: ${page.summary}
网站名称: ${page.siteName}
网站图标: ${page.siteIcon}
发布时间: ${page.dateLastCrawled}`,
            )
            .join('\n\n');

          return formatted;
        } catch (e) {
          return `搜索 API 请求失败，原因是：搜索结果解析失败 ${(e as Error).message}`;
        }
      },
      {
        name: 'web_search',
        description:
          '使用 Bocha Web Search API 搜索互联网网页。输入为搜索关键词（可选 count 指定结果数量），返回包含标题、URL、摘要、网站名称、图标和时间等信息的结果列表。',
        schema: webSearchArgsSchema,
      },
    );
  }
}
```

就是从配置文件拿到 apikey，通过 http 调用搜索接口，把结果格式化后给大模型

然后通过tool module来使用

 ![image-20261123112935444](https://gcore.jsdelivr.net/gh/lxysy/vuepress-notes-assets@main/src/ai/img/image-20261123112935444.png)

然后在AI service 中把tool绑定到大模型，且在agent loop中使用就可以了



让 ai 写一个html来测试流式返回：

```html
<!doctype html>
<html lang="zh-CN">
  <head>
    <meta charset="UTF-8" />
    <title>AI SSE Chat 测试</title>
    <style>
      * {
        box-sizing: border-box;
      }

      body {
        margin: 0;
        min-height: 100vh;
        font-family: system-ui, -apple-system, BlinkMacSystemFont, 'SF Pro Text',
          'Segoe UI', sans-serif;
        display: flex;
        align-items: center;
        justify-content: center;
        background: #f5f5f5;
        padding: 24px 16px;
      }

      .shell {
        width: 100%;
        max-width: 720px;
      }

      h1 {
        font-size: 20px;
        margin: 0 0 12px;
      }

      .card {
        background: #ffffff;
        border-radius: 10px;
        border: 1px solid #e5e7eb;
        box-shadow: 0 4px 12px rgba(15, 23, 42, 0.06);
        padding: 16px 18px 18px;
      }

      label {
        display: block;
        font-size: 13px;
        margin-bottom: 6px;
        color: #6b7280;
      }

      textarea {
        width: 100%;
        min-height: 80px;
        padding: 8px 10px;
        border-radius: 8px;
        border: 1px solid #d1d5db;
        resize: vertical;
        font-family: inherit;
        font-size: 14px;
        outline: none;
      }

      textarea::placeholder {
        color: #9ca3af;
      }

      textarea:focus {
        border-color: #3b82f6;
        box-shadow: 0 0 0 1px rgba(59, 130, 246, 0.3);
      }

      .controls {
        display: flex;
        align-items: center;
        margin-top: 10px;
        gap: 10px;
      }

      button {
        padding: 6px 14px;
        border-radius: 999px;
        border: 1px solid #2563eb;
        background: #3b82f6;
        color: #ffffff;
        font-size: 13px;
        cursor: pointer;
      }

      button:disabled {
        opacity: 0.7;
        cursor: not-allowed;
      }

      .status {
        font-size: 12px;
        color: #6b7280;
      }

      .output {
        margin-top: 16px;
        padding: 10px 10px;
        border-radius: 8px;
        background: #111827;
        color: #e5e7eb;
        font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas,
          'Liberation Mono', 'Courier New', monospace;
        white-space: pre-wrap;
        max-height: 360px;
        overflow-y: auto;
      }
    </style>
  </head>
  <body>
    <div class="shell">
      <div class="card">
        <h1>AI SSE Chat 测试</h1>
        <label for="query">输入你的问题：</label>
        <textarea
          id="query"
          placeholder="请输入要发送给 AI 的问题..."
        ></textarea>
        <div class="controls">
          <button id="sendBtn">开始对话（SSE）</button>
          <div class="status" id="status">状态：待机</div>
        </div>
        <div class="output" id="output"></div>
      </div>
    </div>

    <script>
      const sendBtn = document.getElementById('sendBtn');
      const queryInput = document.getElementById('query');
      const outputEl = document.getElementById('output');
      const statusEl = document.getElementById('status');

      let es = null;

      function closeEventSource() {
        if (es) {
          es.close();
          es = null;
        }

        sendBtn.disabled = false;
      }

      sendBtn.onclick = () => {
        const query = queryInput.value.trim();
        if (!query) {
          alert('请输入问题');
          return;
        }

        closeEventSource();
        outputEl.textContent = '';
        sendBtn.disabled = true;
        statusEl.textContent = '状态：连接中…';

        const url = `/ai/chat/stream?query=${encodeURIComponent(query)}`;
        es = new EventSource(url);

        es.onopen = () => {
          statusEl.textContent = '状态：已连接，流式接收中…';
        };

        es.onmessage = (event) => {
          // 后端每个 chunk 用 data 发过来
          outputEl.textContent += event.data;
        };

        es.onerror = () => {
          statusEl.textContent = '状态：连接结束或发生错误';
          closeEventSource();
        };
      };

      window.addEventListener('beforeunload', closeEventSource);
    </script>
  </body>
</html>
```

在 AppModule 中添加对静态文件的访问

![image-20261123144114867](https://gcore.jsdelivr.net/gh/lxysy/vuepress-notes-assets@main/src/ai/img/image-20261123144114867.png)

![image-20261123144058137](https://gcore.jsdelivr.net/gh/lxysy/vuepress-notes-assets@main/src/ai/img/image-20261123144058137.png)



这样网络搜索tool也跑通了

## 封装数据库增删改查

用 ORM 框架来操作数据库:

![image-20261123144842395](https://gcore.jsdelivr.net/gh/lxysy/vuepress-notes-assets@main/src/ai/img/image-20261123144842395.png)

ORM 是 Object Relational Mapping，对象关系映射，就是把对数据库表的操作转换为对对象的操作

这里我们用 TypeORM



跑一个mysql的docker容器

![image-20261204102054487](https://gcore.jsdelivr.net/gh/lxysy/vuepress-notes-assets@main/src/ai/img/image-20261204102054487.png)

连接到数据库并创建

![image-20261204102609039](https://gcore.jsdelivr.net/gh/lxysy/vuepress-notes-assets@main/src/ai/img/image-20261204102609039.png)

安装下 TypeORM 和 mysql 驱动包

```sh
pnpm add @nestjs/typeorm typeorm mysql2
```

在cron-job-tool\src\app.module.ts引入

![image-20261204111822010](https://gcore.jsdelivr.net/gh/lxysy/vuepress-notes-assets@main/src/ai/img/image-20261204111822010.png)

创建一个 users 模块：

![image-20261204103636691](https://gcore.jsdelivr.net/gh/lxysy/vuepress-notes-assets@main/src/ai/img/image-20261204103636691.png)

ORM 就是把 class 和数据库表对应

```ts
import {
  Column,
  CreateDateColumn,
  Entity,
  PrimaryGeneratedColumn,
  UpdateDateColumn,
} from 'typeorm';

@Entity()
export class User {
  @PrimaryGeneratedColumn()
  id: number;

  @Column({
    length: 50,
  })
  name: string;

  @Column({
    length: 50,
  })
  email: string;

  @CreateDateColumn({
    type: 'timestamp',
  })
  createdAt: Date;

  @UpdateDateColumn({
    type: 'timestamp',
  })
  updatedAt: Date;
}
```



通过 @Entity 标识这个 class 是 entity，然后添加 id、name、email、createdAt、updatedAt 字段在 

entities 数组这里引入

![image-20261204112153467](https://gcore.jsdelivr.net/gh/lxysy/vuepress-notes-assets@main/src/ai/img/image-20261204112153467.png)

这样 typeorm 就知道这是一个 entity，需要在数据库中创建对应的表。

我们开启了 synchronize 为 true，会在服务启动的时候自动建表。

并且开启了 logging 为 true，会打印 sql 语句

 跑一下服务：

```sh
pnpm run start:dev
```

![image-20261204112422547](https://gcore.jsdelivr.net/gh/lxysy/vuepress-notes-assets@main/src/ai/img/image-20261204112422547.png)

可以看到，TypeORM 根据 entites 自动创建了 user 表

数据库：
![image-20261204112644304](https://gcore.jsdelivr.net/gh/lxysy/vuepress-notes-assets@main/src/ai/img/image-20261204112644304.png)

之后我们对 entity 的操作就会转化为对对应的数据库表的 CRUD 的 sql

接下修改 UsersService 

```ts
// @nestjs/common：NestJS 核心包，提供依赖注入相关的装饰器
import { Inject, Injectable } from '@nestjs/common';
// DTO（Data Transfer Object）：描述「创建 / 更新用户」时接收的数据结构与校验规则
import { CreateUserDto } from './dto/create-user.dto.js';
import { UpdateUserDto } from './dto/update-user.dto.js';
// EntityManager：TypeORM 的通用数据库操作管理器，可直接传入实体类进行增删改查
import { EntityManager } from 'typeorm';
// User 实体：对应数据库中的用户表
import { User } from './entities/user.entity.js';

// @Injectable 装饰器：把该类注册为「可由 Nest 依赖注入容器管理的服务（provider）」
@Injectable()
export class UsersService {
  // @Inject(EntityManager)：从容器注入 TypeORM 的 EntityManager 实例
  // 这里不注入 Repository 而是注入 EntityManager，好处是不用为每个实体单独建仓库，直接传实体类即可操作
  @Inject(EntityManager)
  entityManager: EntityManager;

  // 新建用户：把 DTO 数据作为 User 实体保存入库
  // save() 会返回保存后的实体，其中包含数据库自动生成的主键 id 等字段
  create(createUserDto: CreateUserDto) {
    return this.entityManager.save(User, createUserDto);
  }

  // 查询所有用户：等价于 SELECT * FROM 用户表，返回 User 实体数组
  findAll() {
    return this.entityManager.find(User);
  }

  // 按主键查询单个用户：where: { id } 表示按 id 过滤，找不到时返回 null
  findOne(id: number) {
    return this.entityManager.findOne(User, { where: { id } });
  }

  // 按主键更新用户：update() 返回 UpdateResult（受影响行数等），而不是更新后的实体
  update(id: number, updateUserDto: UpdateUserDto) {
    return this.entityManager.update(User, id, updateUserDto);
  }

  // 按主键删除用户：delete() 返回 DeleteResult（受影响行数等）
  remove(id: number) {
    return this.entityManager.delete(User, id);
  }
}
```



改下cron-job-tool\src\users\dto\create-user.dto.ts 

这里 dto 是用来接收用户传过来的参数的

```TS
import { IsEmail, IsNotEmpty, MaxLength } from 'class-validator';

export class CreateUserDto {
  @IsNotEmpty()
  @MaxLength(50)
  name: string;

  @IsNotEmpty()
  @IsEmail()
  @MaxLength(50)
  email: string;
}
```

这里用到了 class-validator 来做参数校验

```ts
pnpm install class-validator
```

测试接口:

直接让ai生成对应的curl

```bash
# 1. 创建用户 —— POST /users
curl -X POST http://localhost:3000/users \
  -H "Content-Type: application/json" \
  -d '{"name":"张三","email":"zhangsan@example.com"}'

# 2. 查询所有用户 —— GET /users
curl -X GET http://localhost:3000/users

# 3. 查询单个用户 —— GET /users/:id
curl -X GET http://localhost:3000/users/1

# 4. 更新用户（部分字段）—— PATCH /users/:id
curl -X PATCH http://localhost:3000/users/1 \
  -H "Content-Type: application/json" \
  -d '{"name":"李四"}'

# 5. 删除用户 —— DELETE /users/:id
curl -X DELETE http://localhost:3000/users/1
```

![image-20261215145634102](https://gcore.jsdelivr.net/gh/lxysy/vuepress-notes-assets@main/src/ai/img/image-20261215145634102.png)

接下来封装成 tool，就可以自然语言来操作数据库了

导出这个 这样其他模块 import 这个模块后就可以注入这个 service。
在 AiModule 里 import 这个模块

```ts
import { Module } from '@nestjs/common';
import { UsersService } from './users.service.js';
import { UsersController } from './users.controller.js';

@Module({
  controllers: [UsersController],
  providers: [UsersService],
  exports: [UsersService],
})
export class UsersModule {}
```

然后在其他模块中注入这个模块

在 AiModule 里 import 这个模块

![image-20261215150340095](https://gcore.jsdelivr.net/gh/lxysy/vuepress-notes-assets@main/src/ai/img/image-20261215150340095.png)



重新整理下代码，我们把查询数据的能力也封装在Tool Module中来使用：

新建cron-job-tool\src\tool\db-users-crud-tool.service.ts

```ts
import { Inject, Injectable } from '@nestjs/common';
import { tool } from '@langchain/core/tools';
import { z } from 'zod';
import { UsersService } from '../users/users.service.js';

@Injectable()
export class DbUsersCrudToolService {
  readonly tool;

  @Inject(UsersService)
  private readonly usersService: UsersService;

  constructor() {
    const dbUsersCrudArgsSchema = z.object({
      action: z
        .enum(['create', 'list', 'get', 'update', 'delete'])
        .describe('要执行的操作：create、list、get、update、delete'),
      id: z
        .number()
        .int()
        .positive()
        .optional()
        .describe('用户 ID（get / update / delete 时需要）'),
      name: z
        .string()
        .min(1)
        .max(50)
        .optional()
        .describe('用户姓名（create 或 update 时可用）'),
      email: z
        .email()
        .max(50)
        .optional()
        .describe('用户邮箱（create 或 update 时可用）'),
    });

    this.tool = tool(
      async ({
        action,
        id,
        name,
        email,
      }: {
        action: 'create' | 'list' | 'get' | 'update' | 'delete';
        id?: number;
        name?: string;
        email?: string;
      }) => {
        switch (action) {
          case 'create': {
            if (!name || !email) {
              return '创建用户需要同时提供 name 和 email。';
            }
            const created = await this.usersService.create({ name, email });
            return `已创建用户：ID=${(created as any).id}，姓名=${(created as any).name}，邮箱=${(created as any).email}`;
          }
          case 'list': {
            const users = await this.usersService.findAll();
            if (!users.length) {
              return '数据库中还没有任何用户记录。';
            }
            const lines = users
              .map(
                (u: any) =>
                  `ID=${u.id}，姓名=${u.name}，邮箱=${u.email}，创建时间=${u.createdAt?.toISOString?.() ?? ''}`,
              )
              .join('\n');
            return `当前数据库 users 表中的用户列表：\n${lines}`;
          }
          case 'get': {
            if (!id) {
              return '查询单个用户需要提供 id。';
            }
            const user = await this.usersService.findOne(id);
            if (!user) {
              return `ID 为 ${id} 的用户在数据库中不存在。`;
            }
            const u: any = user;
            return `用户信息：ID=${u.id}，姓名=${u.name}，邮箱=${u.email}，创建时间=${u.createdAt?.toISOString?.() ?? ''}`;
          }
          case 'update': {
            if (!id) {
              return '更新用户需要提供 id。';
            }
            const payload: any = {};
            if (name !== undefined) payload.name = name;
            if (email !== undefined) payload.email = email;
            if (!Object.keys(payload).length) {
              return '未提供需要更新的字段（name 或 email），本次不执行更新。';
            }
            const existing = await this.usersService.findOne(id);
            if (!existing) {
              return `ID 为 ${id} 的用户在数据库中不存在。`;
            }
            await this.usersService.update(id, payload);
            const updated: any = await this.usersService.findOne(id);
            return `已更新用户：ID=${id}，姓名=${updated?.name}，邮箱=${updated?.email}`;
          }
          case 'delete': {
            if (!id) {
              return '删除用户需要提供 id。';
            }
            const existing: any = await this.usersService.findOne(id);
            if (!existing) {
              return `ID 为 ${id} 的用户在数据库中不存在，无需删除。`;
            }
            await this.usersService.remove(id);
            return `已删除用户：ID=${id}，姓名=${existing.name}，邮箱=${existing.email}`;
          }
          default:
            return `不支持的操作: ${action}`;
        }
      },
      {
        name: 'db_users_crud',
        description:
          '对数据库 users 表执行增删改查操作。通过 action 字段选择 create/list/get/update/delete，并按需提供 id、name、email 等参数。',
        schema: dbUsersCrudArgsSchema,
      },
    );
  }
}
```

然后在Tool Module中使用：

![image-20261215152204534](https://gcore.jsdelivr.net/gh/lxysy/vuepress-notes-assets@main/src/ai/img/image-20261215152204534.png)

只有被导出的 provider 才能被其他模块注入。这里导出了四个字符串 token，所以 `AiModule` import `ToolModule` 后，就能在 [ai.service.ts](vscode-webview://00tirqpivijkeevccub8cm2nirsjp6cdf8qlm02k6qktt68nep7h/cron-job-tool/src/ai/ai.service.ts) 里 `@Inject(...)` 拿到它们

然后在 AI Service 中使用

```ts
import { Inject, Injectable } from '@nestjs/common';
import { ChatOpenAI } from '@langchain/openai';
import {
  AIMessage,
  AIMessageChunk,
  BaseMessage,
  HumanMessage,
  SystemMessage,
  ToolMessage,
} from '@langchain/core/messages';
import { Runnable } from '@langchain/core/runnables';
import { tool } from '@langchain/core/tools';
import { z } from 'zod';

// type User = {
//   id: string;
//   name: string;
//   email: string;
//   role: string;
// };

// const database: { users: Record<string, User> } = {
//   users: {
//     '001': { id: '001', name: '张三', email: 'zhangsan@example.com', role: 'admin' },
//     '002': { id: '002', name: '李四', email: 'lisi@example.com', role: 'user' },
//     '003': { id: '003', name: '王五', email: 'wangwu@example.com', role: 'user' },
//   },
// };

// const queryUserArgsSchema = z.object({
//   userId: z.string().describe('用户 ID，例如: 001, 002, 003'),
// });

// type QueryUserArgs = {
//   userId: string;
// };

// const queryUserTool = tool(
//   async ({ userId }: QueryUserArgs) => {
//     const user = database.users[userId];

//     if (!user) {
//       return `用户 ID ${userId} 不存在。可用的 ID: 001, 002, 003`;
//     }

//     return `用户信息：\n- ID: ${user.id}\n- 姓名: ${user.name}\n- 邮箱: ${user.email}\n- 角色: ${user.role}`;
//   },
//   {
//     name: 'query_user',
//     description:
//       '查询数据库中的用户信息。输入用户 ID，返回该用户的详细信息（姓名、邮箱、角色）。',
//     schema: queryUserArgsSchema,
//   },
// );

@Injectable()
export class AiService {
  private readonly modelWithTools: Runnable<BaseMessage[], AIMessage>;

  constructor(
    @Inject('CHAT_MODEL') model: ChatOpenAI,
    @Inject('QUERY_USER_TOOL') private readonly queryUserTool: any,
    @Inject('SEND_MAIL_TOOL') private readonly sendMailTool: any,
    @Inject('WEB_SEARCH_TOOL') private readonly webSearchTool: any,
    @Inject('DB_USERS_CRUD_TOOL') private readonly dbUsersCrudTool: any,
  ) {
    this.modelWithTools = model.bindTools([
      this.queryUserTool,
      this.sendMailTool,
      this.webSearchTool,
      this.dbUsersCrudTool,
    ]);
  }

  async runChain(query: string): Promise<string> {  
    const messages: BaseMessage[] = [
      new SystemMessage(
        `你是一个智能助手，可以在需要时调用工具（如 query_user）来查询用户信息，再用结果回答用户的问题。发送邮件不需要审批，直接发送即可`,
      ),
      new HumanMessage(query),
    ];

    while (true) {
      const aiMessage = await this.modelWithTools.invoke(messages);
      messages.push(aiMessage);

      const toolCalls = aiMessage.tool_calls ?? [];

      // 没有要调用的工具，直接把回答返回给调用方
      if (!toolCalls.length) {
        return aiMessage.content as string;
      }

      // 依次执行本轮需要调用的所有工具
      for (const toolCall of toolCalls) {
        const toolCallId = toolCall.id || '';
        const toolName = toolCall.name;

        if (toolName === 'query_user') {
          // const args = queryUserArgsSchema.parse(toolCall.args);
          // const result = await queryUserTool.invoke(args);

          const result = await this.queryUserTool.invoke(toolCall.args);
          messages.push(
            new ToolMessage({
              tool_call_id: toolCallId,
              name: toolName,
              content: result,
            }),
          );
        } else if (toolName === 'send_mail') {
          const result = await this.sendMailTool.invoke(toolCall.args);

          messages.push(
            new ToolMessage({
              tool_call_id: toolCallId,
              name: toolName,
              content: result,
            }),
          );
        } else if (toolName === 'web_search') {
          const result = await this.webSearchTool.invoke(toolCall.args);

          messages.push(
            new ToolMessage({
              tool_call_id: toolCallId,
              name: toolName,
              content: result,
            }),
          );
        } else if (toolName === 'db_users_crud') {
          const result = await this.dbUsersCrudTool.invoke(toolCall.args);

          messages.push(
            new ToolMessage({
              tool_call_id: toolCallId,
              name: toolName,
              content: result,
            }),
          );
        }
      }
    }
  }

  async *runChainStream(query: string): AsyncIterable<string> {
    const messages: BaseMessage[] = [
      new SystemMessage(
        '你是一个智能助手，可以在需要时调用工具（如 query_user）来查询用户信息，再用结果回答用户的问题。发送邮件不需要审批，直接发送即可',
      ),
      new HumanMessage(query),
    ];

    while (true) {
      // 一轮对话：先让模型思考并（可能）提出工具调用
      const stream = await this.modelWithTools.stream(messages);

      let fullAIMessage: AIMessageChunk | null = null;

      for await (const chunk of stream as AsyncIterable<AIMessageChunk>) {
        fullAIMessage = fullAIMessage ? fullAIMessage.concat(chunk) : chunk;

        // 只要 fullAIMessage 里一旦出现了任何工具调用的影子
        const isToolCalling = (fullAIMessage.tool_call_chunks?.length ?? 0) > 0;

        // 只有在确定不是工具调用时，才 yield content
        if (!isToolCalling && chunk.content) {
          yield chunk.content as string;
        }
      }

      if (!fullAIMessage) {
        return;
      }

      messages.push(fullAIMessage);

      const toolCalls = fullAIMessage.tool_calls ?? [];

      // 没有工具调用：说明这一轮就是最终回答，已经在上面的 for-await 中流完了，可以结束
      if (!toolCalls.length) {
        return;
      }

      // 有工具调用：本轮我们不再额外输出内容，而是执行工具，生成 ToolMessage，进入下一轮
      for (const toolCall of toolCalls) {
        const toolCallId = toolCall.id || '';
        const toolName = toolCall.name;

        if (toolName === 'query_user') {
          const result = await this.queryUserTool.invoke(toolCall.args);

          messages.push(
            new ToolMessage({
              tool_call_id: toolCallId,
              name: toolName,
              content: result,
            }),
          );
        } else if (toolName === 'send_mail') {
          const result = await this.sendMailTool.invoke(toolCall.args);

          messages.push(
            new ToolMessage({
              tool_call_id: toolCallId,
              name: toolName,
              content: result,
            }),
          );
        } else if (toolName === 'web_search') {
          const result = await this.webSearchTool.invoke(toolCall.args);

          messages.push(
            new ToolMessage({
              tool_call_id: toolCallId,
              name: toolName,
              content: result,
            }),
          );
        } else if (toolName === 'db_users_crud') {
          const result = await this.dbUsersCrudTool.invoke(toolCall.args);

          messages.push(
            new ToolMessage({
              tool_call_id: toolCallId,
              name: toolName,
              content: result,
            }),
          );
        }
      }
    }
  }
}
```



封装了数据库增删改查的 tool，插入 action 和参数，执行对应的操作



启动服务测试下：

![image-20261215154355280](https://gcore.jsdelivr.net/gh/lxysy/vuepress-notes-assets@main/src/ai/img/image-20261215154355280.png)

![image-20261215154420733](https://gcore.jsdelivr.net/gh/lxysy/vuepress-notes-assets@main/src/ai/img/image-20261215154420733.png)

## 定时任务tool

定时任务一般是用 cron 做

| 字段                       | 允许值                  | 允许的特殊字符              |
| -------------------------- | ----------------------- | --------------------------- |
| 秒 Seconds（第 1 位）      | 0–59                    | `,` `-` `*` `/`             |
| 分 Minutes（第 2 位）      | 0–59                    | `,` `-` `*` `/`             |
| 小时 Hours（第 3 位）      | 0–23                    | `,` `-` `*` `/`             |
| 日 Day of month（第 4 位） | 1–31                    | `,` `-` `*` `?` `/` `L` `W` |
| 月 Month（第 5 位）        | 1–12 或 JAN–DEC         | `,` `-` `*` `/`             |
| 周 Day of week（第 6 位）  | 0–6（0=周日）或 SUN–SAT | `,` `-` `*` `?` `/` `L` `#` |
| 年 Year（第 7 位，可选）   | 留空或 1970–2099        | `,` `-` `*` `/`             |

几点补充说明：

- **蓝色字符**（`,` `-` `*` `/`）各实现通用；**橙色字符**（`?` `L` `W` `#`）是 Quartz 扩展，`node-cron` / Linux `crontab` 不支持。
- 5 位实现（crontab、node-cron 默认）**没有秒和年**，且只支持 `,` `-` `*` `/` 四个字符。
- `?` 只能用在"日"或"周"字段，Quartz 要求二者之一必须为 `?`，不能同时写具体值。
- `L` 在日字段表示月末、在周字段表示"最后一个周几"；`W` 是最近工作日；`#` 是"第几个周几"（如 `6#3`）。

细节较多，遇到再问AI

安装依赖

```shell
pnpm install cron @nestjs/schedule
```

导入定时任务模块

![image-20261216111954008](https://gcore.jsdelivr.net/gh/lxysy/vuepress-notes-assets@main/src/ai/img/image-20261216111954008.png)

首先我们要创建一个定时任务表来保存所有定时任务

这需要把定时任务持久化管理

创建job模块

```shell
nest g module job
nest g service job --no-spec
```

新建cron-job-tool\src\job\entities\job.entity.ts

```ts
import {
  Column,
  CreateDateColumn,
  Entity,
  PrimaryGeneratedColumn,
  UpdateDateColumn,
} from 'typeorm';

export type JobType = 'cron' | 'every' | 'at';

@Entity()
export class Job {
  @PrimaryGeneratedColumn('uuid')
  id: string;

  @Column({ type: 'text' })
  instruction: string;

  @Column({ type: 'varchar', length: 10, default: 'cron' })
  type: JobType;

  // cron 类型使用（Cron 表达式）
  @Column({ type: 'varchar', length: 100, nullable: true })
  cron: string | null;

  // every 类型使用（间隔毫秒）
  @Column({ type: 'int', nullable: true })
  everyMs: number | null;

  // at 类型使用（指定触发时间点）
  @Column({ type: 'timestamp', nullable: true })
  at: Date | null;

  @Column({ default: true })
  isEnabled: boolean;

  @Column({ type: 'timestamp', nullable: true })
  lastRun: Date | null;

  @CreateDateColumn({ type: 'timestamp' })
  createdAt: Date;

  @UpdateDateColumn({ type: 'timestamp' })
  updatedAt: Date;
}
```

id 作为定时任务的 id ，所以用 uuid 的字符串。  

instruction 是指令文本，比如“每天晚上 10 点提醒我写今日总结”，这个“写今日总结”就是指令文本 

type 我们也分了 cron、every、at 三种定时任务类型  

cron 保存 cron 表达式，everyMs 保存时间间隔，at 保存时间点  

isEnabled 是任务开启关闭状态  

注册下这个 Entity

![image-20261216113006030](https://gcore.jsdelivr.net/gh/lxysy/vuepress-notes-assets@main/src/ai/img/image-20261216113006030.png)

可以看到服务重启后，创建了job表

![image-20261216113116363](https://gcore.jsdelivr.net/gh/lxysy/vuepress-notes-assets@main/src/ai/img/image-20261216113116363.png)

然后继续 JobService

![JobService_架构与执行流程](https://gcore.jsdelivr.net/gh/lxysy/vuepress-notes-assets@main/src/ai/img/JobService_架构与执行流程.png)

这里我们把任务的执行放到 JobAgentService

cron-job-tool\src\job\job.service.ts

```ts
import {
  Inject,
  Injectable,
  Logger,
  NotFoundException,
  OnApplicationBootstrap,
} from '@nestjs/common';
import { SchedulerRegistry } from '@nestjs/schedule';
import { CronJob } from 'cron';
import { EntityManager } from 'typeorm';
import { Job } from './entities/job.entity.js';
import { JobAgentService } from '../ai/job-agent.service';

// JobService：定时任务的「数据库持久化 + 运行时调度」管理器
// 数据库（Job 表）记录任务的定义（类型、触发规则、提示词、是否启用），
// 运行时则把启用的任务注册到 @nestjs/schedule 的 SchedulerRegistry 里真正执行
@Injectable()
export class JobService implements OnApplicationBootstrap {
  // Logger：Nest 内置日志器，输出时带上下文 [JobService]
  private readonly logger = new Logger(JobService.name);

  // EntityManager：直接操作数据库，用来增删改查 Job 实体
  @Inject(EntityManager)
  private readonly entityManager: EntityManager;

  // SchedulerRegistry：Nest 调度器注册表，用来查询 / 添加 / 删除运行中的定时任务
  // 三种类型分别对应：cron -> CronJob、every -> setInterval、at -> setTimeout
  @Inject(SchedulerRegistry)
  private readonly schedulerRegistry: SchedulerRegistry;

  // JobAgentService：任务真正触发时，把 instruction 交给 AI Agent 执行
  @Inject(JobAgentService)
  private readonly jobAgentService: JobAgentService;

  // OnApplicationBootstrap 生命周期钩子：应用启动完成后自动执行一次
  // 作用：把数据库里标记为 isEnabled 的任务恢复到运行时（服务重启后不丢任务）
  async onApplicationBootstrap() {
    // 1. 从数据库查出所有已启用的任务
    const enabledJobs = await this.entityManager.find(Job, {
      where: { isEnabled: true },
    });
    // 2. 取出当前运行时中已经注册的任务名，避免重复注册（以 job.id 作为注册名）
    const cronJobs = this.schedulerRegistry.getCronJobs();
    const intervals = this.schedulerRegistry.getIntervals();
    const timeouts = this.schedulerRegistry.getTimeouts();

    // 3. 逐个恢复，已注册的跳过
    for (const job of enabledJobs) {
      const alreadyRegistered =
        (job.type === 'cron' && cronJobs.has(job.id)) ||
        (job.type === 'every' && intervals.includes(job.id)) ||
        (job.type === 'at' && timeouts.includes(job.id));
      if (alreadyRegistered) continue;

      await this.startRuntime(job);
    }
  }

  // 查询任务列表：返回数据库中的所有任务，并附加一个 running 字段表示运行时是否在调度
  // running 不是存库字段，而是每次查询时根据 SchedulerRegistry 现算出来的
  async listJobs() {
    const jobs = await this.entityManager.find(Job, {
      order: { createdAt: 'DESC' }, // 按创建时间倒序
    });

    const cronJobs = this.schedulerRegistry.getCronJobs();
    const intervalNames = this.schedulerRegistry.getIntervals();
    const timeoutNames = this.schedulerRegistry.getTimeouts();

    return jobs.map((job) => {
      const running =
        job.isEnabled &&
        ((job.type === 'cron' && cronJobs.has(job.id)) ||
          (job.type === 'every' && intervalNames.includes(job.id)) ||
          (job.type === 'at' && timeoutNames.includes(job.id)));

      return {
        ...job,
        running,
      };
    });
  }

  // 新建任务：先写数据库，若启用则立即注册到运行时
  // input 用联合类型按 task.type 区分三种任务必填字段：
  //   - cron：cron 表达式（如 "*/5 * * * *"）
  //   - every：间隔毫秒数
  //   - at：指定执行时间（只执行一次）
  async addJob(
    input:
      | {
          type: 'cron';
          instruction: string;
          cron: string;
          isEnabled?: boolean;
        }
      | {
          type: 'every';
          instruction: string;
          everyMs: number;
          isEnabled?: boolean;
        }
      | {
          type: 'at';
          instruction: string;
          at: Date;
          isEnabled?: boolean;
        },
  ) {
    // create() 只构造实体、不写库；save() 才会真正 INSERT 并返回带 id 的实体
    const entity = this.entityManager.create(Job, {
      instruction: input.instruction,
      type: input.type,
      cron: input.type === 'cron' ? input.cron : null,
      everyMs: input.type === 'every' ? input.everyMs : null,
      at: input.type === 'at' ? input.at : null,
      isEnabled: input.isEnabled ?? true, // 未传时默认启用
      lastRun: null,
    });

    const saved = await this.entityManager.save(Job, entity);

    // 启用状态的任务立刻注册到调度器
    if (saved.isEnabled) {
      await this.startRuntime(saved);
    }

    return saved;
  }

  // 启停任务：enabled 传了就设为指定值，没传则取反（切换）
  // 同时保持数据库状态和运行时调度一致
  async toggleJob(jobId: string, enabled?: boolean) {
    const job = await this.entityManager.findOne(Job, { where: { id: jobId } });
    if (!job) throw new NotFoundException(`Job not found: ${jobId}`);

    const nextEnabled = enabled ?? !job.isEnabled;
    if (job.isEnabled !== nextEnabled) {
      job.isEnabled = nextEnabled;
      await this.entityManager.save(Job, job);
    }

    if (job.isEnabled) {
      await this.startRuntime(job);
    } else {
      this.stopRuntime(job);
    }

    return job;
  }

  // 把任务注册到运行时调度器（以 job.id 作为注册名）
  // 每种类型内部都会先检查是否已注册，保证重复调用不会重复调度
  private async startRuntime(job: Job) {
    if (job.type === 'cron') {
      const cronJobs = this.schedulerRegistry.getCronJobs();
      const existing = cronJobs.get(job.id);
      if (existing) {
        existing.start();
        return;
      }

      // 未注册过：创建 CronJob 实例，登记到 registry 并启动
      const runtimeJob = this.createCronJob(job);
      this.schedulerRegistry.addCronJob(job.id, runtimeJob);
      runtimeJob.start();
      return;
    }

    // every 类型：用原生 setInterval 实现，由 SchedulerRegistry 托管其生命周期
    if (job.type === 'every') {
      const names = this.schedulerRegistry.getIntervals();
      if (names.includes(job.id)) return;

      if (typeof job.everyMs !== 'number' || job.everyMs <= 0) {
        throw new Error(`Invalid everyMs for job ${job.id}`);
      }

      // 每次触发：先记录 lastRun，再调用 AI Agent 执行 instruction
      // 用 try/catch 包住，避免某次 Agent 执行失败导致整个进程崩溃
      const ref = setInterval(async () => {
        this.logger.log(`run job ${job.id}, ${job.instruction}`);
        await this.entityManager.update(Job, job.id, { lastRun: new Date() });

        try {
          const result = await this.jobAgentService.runJob(job.instruction);
          this.logger.log(`[job ${job.id}] ${result}`);
        } catch (e) {
          this.logger.error(
            `job ${job.id} agent execution error: ${(e as Error).message}`,
          );
        }
      }, job.everyMs);

      this.schedulerRegistry.addInterval(job.id, ref);
      return;
    }

    // at 类型：一次性任务，用 setTimeout 延迟到指定时间执行
    if (job.type === 'at') {
      const names = this.schedulerRegistry.getTimeouts();
      if (names.includes(job.id)) return;

      if (!job.at) {
        throw new Error(`Invalid at for job ${job.id}`);
      }

      // 计算距离目标时间还有多少毫秒；用 Math.max(0, ...) 防止时间已过出现负数
      const delay = Math.max(0, job.at.getTime() - Date.now());
      const ref = setTimeout(async () => {
        this.logger.log(`run job ${job.id}, ${job.instruction}`);
        await this.entityManager.update(Job, job.id, {
          lastRun: new Date(),
          isEnabled: false, // at 类型只执行一次：执行完自动停用
        });

        try {
          const result = await this.jobAgentService.runJob(job.instruction);
          this.logger.log(`[job ${job.id}] ${result}`);
        } catch (e) {
          this.logger.error(
            `job ${job.id} agent execution error: ${(e as Error).message}`,
          );
        }

        // 执行完把自己从登记表里移除（超时任务已经结束，删掉避免残留）
        try {
          this.schedulerRegistry.deleteTimeout(job.id);
        } catch {
          // ignore
        }
      }, delay);

      this.schedulerRegistry.addTimeout(job.id, ref);
      return;
    }
  }

  // 停止运行时调度：只从调度器移除/停止，不改数据库的 isEnabled
  // （toggleJob 负责先改数据库，再调用这里）
  private stopRuntime(job: Job) {
    if (job.type === 'cron') {
      const cronJobs = this.schedulerRegistry.getCronJobs();
      const runtimeJob = cronJobs.get(job.id);
      if (runtimeJob) runtimeJob.stop();
      return;
    }

    if (job.type === 'every') {
      try {
        this.schedulerRegistry.deleteInterval(job.id);
      } catch {
        // ignore
      }
      return;
    }

    if (job.type === 'at') {
      try {
        this.schedulerRegistry.deleteTimeout(job.id);
      } catch {
        // ignore
      }
      return;
    }
  }

  // 用 cron 库创建一个 CronJob 实例，回调逻辑与 every 类型相同
  // 注意这里只创建、不启动；启动和登记由 startRuntime 负责
  private createCronJob(job: Job) {
    const cronExpr = job.cron ?? '';
    return new CronJob(cronExpr, async () => {
      this.logger.log(`run job ${job.id}, ${job.instruction}`);
      await this.entityManager.update(Job, job.id, { lastRun: new Date() });

      try {
        const result = await this.jobAgentService.runJob(job.instruction);
        this.logger.log(`[job ${job.id}] ${result}`);
      } catch (e) {
        this.logger.error(
          `job ${job.id} agent execution error: ${(e as Error).message}`,
        );
      }
    });
  }
}
```

我们看 JobAgentService，这也是一个agent loop

它是一个**精简版 Agent**。它和主对话 Agent `AiService` 结构几乎一样（拼 system prompt → `bindTools` → `while(true)` 调模型 → 执行 tool_calls → 回填 `ToolMessage`），区别在于：

- 入口不是用户聊天，而是 `runJob(instruction: string)`：接收一条自然语言任务说明（比如「给我发一封邮件说早上好」）
- 绑定的工具只有 4 个：`send_mail`、`web_search`、`db_users_crud`、`time_now`。**故意不含 `cron_job`**，避免定时任务执行时又去创建新的定时任务（递归）
- 由 [job.service.ts](vscode-webview://00tirqpivijkeevccub8cm2nirsjp6cdf8qlm02k6qktt68nep7h/src/job/job.service.ts) 在定时器到点时调用：cron/every/at 三种调度器的回调里都是 `await this.jobAgentService.runJob(job.instruction)`

一句话：**它是「到点之后替你把这条指令当成一次 AI 对话跑一遍」的执行器**，让存进数据库的 `instruction` 是自然语言而不是写死的代码，执行时模型自己决定用哪些工具。

cron-job-tool\src\ai\job-agent.service.ts

```ts
import { Inject, Injectable, Logger } from '@nestjs/common';
import { ChatOpenAI } from '@langchain/openai';
import {
  AIMessage,
  BaseMessage,
  HumanMessage,
  SystemMessage,
  ToolMessage,
} from '@langchain/core/messages';
import { Runnable } from '@langchain/core/runnables';

@Injectable()
export class JobAgentService {
  private readonly logger = new Logger(JobAgentService.name);
  private readonly modelWithTools: Runnable<BaseMessage[], AIMessage>;

  constructor(
    @Inject('CHAT_MODEL') model: ChatOpenAI,
    @Inject('SEND_MAIL_TOOL') private readonly sendMailTool: any,
    @Inject('WEB_SEARCH_TOOL') private readonly webSearchTool: any,
    @Inject('DB_USERS_CRUD_TOOL') private readonly dbUsersCrudTool: any,
    @Inject('TIME_NOW_TOOL') private readonly timeNowTool: any,
  ) {
    this.modelWithTools = model.bindTools([
      this.sendMailTool,
      this.webSearchTool,
      this.dbUsersCrudTool,
      this.timeNowTool,
    ]);
  }

  async runJob(instruction: string): Promise<string> {
    const messages: BaseMessage[] = [
      new SystemMessage(
        '你是一个用于执行后台任务的智能代理。你会根据给定的任务指令，必要时调用工具（如 db_users_crud、send_mail、web_search、time_now 等）来查询或改写数据，然后给出清晰的步骤和结果说明。',
      ),
      new HumanMessage(instruction),
    ];

    while (true) {
      const aiMessage = await this.modelWithTools.invoke(messages);
      messages.push(aiMessage);

      const toolCalls = aiMessage.tool_calls ?? [];

      if (!toolCalls.length) {
        return String(aiMessage.content ?? '');
      }

      for (const toolCall of toolCalls) {
        const toolCallId = toolCall.id || '';
        const toolName = toolCall.name;

        if (toolName === 'send_mail') {
          const result = await this.sendMailTool.invoke(toolCall.args);
          messages.push(
            new ToolMessage({
              tool_call_id: toolCallId,
              name: toolName,
              content: result,
            }),
          );
        } else if (toolName === 'web_search') {
          const result = await this.webSearchTool.invoke(toolCall.args);
          messages.push(
            new ToolMessage({
              tool_call_id: toolCallId,
              name: toolName,
              content: result,
            }),
          );
        } else if (toolName === 'db_users_crud') {
          const result = await this.dbUsersCrudTool.invoke(toolCall.args);
          messages.push(
            new ToolMessage({
              tool_call_id: toolCallId,
              name: toolName,
              content: result,
            }),
          );
        } else if (toolName === 'time_now') {
          const result = await this.timeNowTool.invoke({});
          messages.push(
            new ToolMessage({
              tool_call_id: toolCallId,
              name: toolName,
              content: JSON.stringify(result),
            }),
          );
        } else {
          this.logger.warn(`未知工具调用: ${toolName}`);
        }
      }
    }
  }
}
```

可以看到，我们这里新加了一个TIME_NOW_TOOL 的tool用来获取当前时间，不然大模型不知道当前时间

然后去cron-job-tool\src\tool\tool.module.ts 把 TimeNowToolService 这个token 注册导出

![image-20261216161040345](https://gcore.jsdelivr.net/gh/lxysy/vuepress-notes-assets@main/src/ai/img/image-20261216161040345.png)

消费方就是 [job-agent.service.ts](vscode-webview://00tirqpivijkeevccub8cm2nirsjp6cdf8qlm02k6qktt68nep7h/cron-job-tool/src/ai/job-agent.service.ts#L22)

```ts
@Inject('TIME_NOW_TOOL') private readonly timeNowTool: any,
```



然后去改cron-job-tool\src\job\job.module.ts

```ts
import { Module } from '@nestjs/common';
import { JobService } from './job.service.js';
import { JobAgentService } from '../ai/job-agent.service.js';
import { ToolModule } from '../tool/tool.module.js';   

@Module({
  imports: [ToolModule],  
  providers: [JobService,JobAgentService]
})
export class JobModule {}
```

到此为止 这个 cron 的agent loop就通了，服务正常启动

回顾最开始的流程

![openclaw-cron](https://gcore.jsdelivr.net/gh/lxysy/vuepress-notes-assets@main/src/ai/img/openclaw-cron.webp)

可以看到还需要一步

对话 loop 里要接入的是 「管理定时任务」的 tool（创建 / 列出 / 启停），不是 JobAgentService.runJob 本身。原因是：runJob 是任务到点后由 JobService 在后台触发的执行 agent，把它再包一层塞进对话 loop，会变成嵌套 agent，模型在对话里也用不上。真正缺的是让模型能说"帮我建个任务"的能力——即把 JobService 的三个方法暴露成 tool。

所以先导出 JobService

![image-20261216171231271](https://gcore.jsdelivr.net/gh/lxysy/vuepress-notes-assets@main/src/ai/img/image-20261216171231271.png)



新建一个cron-job-tool\src\tool\cron-job-tool.service.ts

```ts
import { Inject, Injectable } from '@nestjs/common';
import { tool } from '@langchain/core/tools';
import { z } from 'zod';
import { JobService } from '../job/job.service.js';

@Injectable()
export class CronJobToolService {
  readonly tool;

  @Inject(JobService)
  private readonly jobService: JobService;

  constructor() {
    const cronJobArgsSchema = z.object({
      action: z
        .enum(['list', 'add', 'toggle'])
        .describe('要执行的操作：list、add、toggle'),
      id: z.string().optional().describe('任务 ID（toggle 时需要）'),
      enabled: z
        .boolean()
        .optional()
        .describe('是否启用（toggle 可选；不传则自动取反）'),
      type: z
        .enum(['cron', 'every', 'at'])
        .optional()
        .describe(
          '任务类型（add 时需要）：cron（按 Cron 表达式循环执行）/ every（按固定间隔毫秒循环执行）/ at（在指定时间点执行一次，执行后自动停用）',
        ),
      instruction: z
        .string()
        .optional()
        .describe(
          '任务说明/指令（add 时需要）。要求：\n1) 从用户自然语言中去掉“什么时候执行”的定时部分后，保留纯粹要执行的任务内容。\n2) 必须是自然语言描述，不能是工具调用或代码（例如不能写 send_mail(...) / db_users_crud(...) / web_search(...)）。\n3) 不要擅自补全细节或改写成脚本。',
        ),
      cron: z
        .string()
        .optional()
        .describe('Cron 表达式（type=cron 时需要，例如 */5 * * * * *）'),
      everyMs: z
        .number()
        .int()
        .positive()
        .optional()
        .describe('固定间隔毫秒（type=every 时需要，例如 60000 表示每分钟执行一次）'),
      at: z
        .string()
        .optional()
        .describe(
          '指定触发时间点（type=at 时需要，ISO 字符串，例如 2026-03-18T12:34:56.000Z；到点执行一次后自动停用）',
        ),
    });

    this.tool = tool(
      async ({
        action,
        id,
        enabled,
        type,
        instruction,
        cron,
        everyMs,
        at,
      }: {
        action: 'list' | 'add' | 'toggle';
        id?: string;
        enabled?: boolean;
        type?: 'cron' | 'every' | 'at';
        instruction?: string;
        cron?: string;
        everyMs?: number;
        at?: string;
      }) => {
        switch (action) {
          case 'list': {
            const jobs = await this.jobService.listJobs();
            if (!jobs.length) return '当前没有任何定时任务。';
            const lines = jobs
              .map((j: any) => {
                return `id=${j.id} type=${j.type} enabled=${j.isEnabled} running=${j.running} cron=${j.cron ?? ''} everyMs=${j.everyMs ?? ''} at=${j.at instanceof Date ? j.at.toISOString() : j.at ?? ''} instruction=${j.instruction ?? ''}`;
              })
              .join('\n');
            return `当前定时任务列表（type 说明：cron=按表达式循环；every=按间隔循环；at=到点执行一次后自动停用）：\n${lines}`;
          }
          case 'add': {
            if (!type) return '新增任务需要提供 type（cron/every/at）。';
            if (!instruction) return '新增任务需要提供 instruction。';

            if (type === 'cron') {
              if (!cron) return 'type=cron 时需要提供 cron。';
              const created = await this.jobService.addJob({
                type,
                instruction,
                cron,
                isEnabled: true,
              });
              return `已新增定时任务：id=${(created as any).id} type=cron cron=${(created as any).cron} enabled=${(created as any).isEnabled}`;
            }

            if (type === 'every') {
              if (typeof everyMs !== 'number' || everyMs <= 0) {
                return 'type=every 时需要提供 everyMs（正整数，单位毫秒）。';
              }
              const created = await this.jobService.addJob({
                type,
                instruction,
                everyMs,
                isEnabled: true,
              });
              return `已新增定时任务：id=${(created as any).id} type=every everyMs=${(created as any).everyMs} enabled=${(created as any).isEnabled}`;
            }

            if (type === 'at') {
              if (!at) return 'type=at 时需要提供 at（ISO 时间字符串）。';
              const date = new Date(at);
              if (Number.isNaN(date.getTime())) {
                return 'type=at 的 at 不是合法的 ISO 时间字符串。';
              }
              const created = await this.jobService.addJob({
                type,
                instruction,
                at: date,
                isEnabled: true,
              });
              return `已新增定时任务：id=${(created as any).id} type=at at=${(created as any).at?.toISOString?.() ?? ''} enabled=${(created as any).isEnabled}`;
            }

            return `不支持的任务类型: ${type}`;
          }
          case 'toggle': {
            if (!id) return 'toggle 任务需要提供 id。';
            const updated = await this.jobService.toggleJob(id, enabled);
            return `已更新任务状态：id=${(updated as any).id} enabled=${(updated as any).isEnabled}`;
          }
          default:
            return `不支持的操作: ${action}`;
        }
      },
      {
        name: 'cron_job',
        description:
          '管理服务端定时任务（支持 list/add/toggle）。\n\n类型语义：\n- type=at：到指定时间点只执行一次，执行后自动停用。\n- type=every：按固定毫秒间隔循环执行。\n- type=cron：按 Cron 表达式循环执行。\n',
        schema: cronJobArgsSchema,
      },
    );
  }
}
```

然后去注册这个工具

![image-20261216172710488](https://gcore.jsdelivr.net/gh/lxysy/vuepress-notes-assets@main/src/ai/img/image-20261216172710488.png)

然后会发现一个循环依赖的报错：

![image-20261216172629256](https://gcore.jsdelivr.net/gh/lxysy/vuepress-notes-assets@main/src/ai/img/image-20261216172629256.png)

新增了 `src/tool/cron-job-tool.service.ts`，在 `ToolModule` 中注册，且它注入了 `JobService`（定义在 `JobModule`）。而 `JobModule` 已经导入了 `ToolModule`，于是形成模块级循环依赖：

```js
JobModule ──imports──> ToolModule ──需要──> JobService (在 JobModule 里)
```

Nest 的依赖查找是「当前模块 providers + 其 imports 导出的 providers」，不会反向查找导入自己的模块，所以 `ToolModule` 的上下文里看不到 `JobService`，启动时抛出 `UnknownDependenciesException`。

解决方法：
```ts
// job.module.ts
imports: [forwardRef(() => ToolModule)]

// tool.module.ts
imports: [UsersModule, forwardRef(() => JobModule)]
```

![image-20261225154116502](https://gcore.jsdelivr.net/gh/lxysy/vuepress-notes-assets@main/src/ai/img/image-20261225154116502.png)

可以看到在对话的loop里面还没有找到定时任务的工具，我们给加上，AIService已经导入了ToolMoudule,接下来把对应的工具绑定到模型：

![image-20261225154343766](https://gcore.jsdelivr.net/gh/lxysy/vuepress-notes-assets@main/src/ai/img/image-20261225154343766.png)

![image-20261225154528788](https://gcore.jsdelivr.net/gh/lxysy/vuepress-notes-assets@main/src/ai/img/image-20261225154528788.png)

然后在runChainStream中把对应的处理结果添加到上下文中去

![image-20261225155451795](https://gcore.jsdelivr.net/gh/lxysy/vuepress-notes-assets@main/src/ai/img/image-20261225155451795.png)

![image-20261225155509459](https://gcore.jsdelivr.net/gh/lxysy/vuepress-notes-assets@main/src/ai/img/image-20261225155509459.png)

![image-20261225155607809](https://gcore.jsdelivr.net/gh/lxysy/vuepress-notes-assets@main/src/ai/img/image-20261225155607809.png)

可以看到能正常设置固定时间点的定时任务

![image-20261225155755661](https://gcore.jsdelivr.net/gh/lxysy/vuepress-notes-assets@main/src/ai/img/image-20261225155755661.png)

数据库也有对应的定时任务



测试下cron的定时任务

![image-20261225160105474](https://gcore.jsdelivr.net/gh/lxysy/vuepress-notes-assets@main/src/ai/img/image-20261225160105474.png)

![image-20261225160135839](https://gcore.jsdelivr.net/gh/lxysy/vuepress-notes-assets@main/src/ai/img/image-20261225160135839.png)

测试下固定时间间隔的

![image-20261225160242872](https://gcore.jsdelivr.net/gh/lxysy/vuepress-notes-assets@main/src/ai/img/image-20261225160242872.png)

![image-20261225162110624](https://gcore.jsdelivr.net/gh/lxysy/vuepress-notes-assets@main/src/ai/img/image-20261225162110624.png)

这里有个问题，测试两次，模型都是判断为cron类型，我们改下工具说明，帮助模型判断类型

![image-20261225162301090](https://gcore.jsdelivr.net/gh/lxysy/vuepress-notes-assets@main/src/ai/img/image-20261225162301090.png)

![image-20261225162426144](https://gcore.jsdelivr.net/gh/lxysy/vuepress-notes-assets@main/src/ai/img/image-20261225162426144.png)

到此为止就走通了各种agent产品的定时任务功能了
