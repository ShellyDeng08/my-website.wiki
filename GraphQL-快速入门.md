# 前言
本文重点介绍：
1. GraphQL概念和核心特性
2. GraphQL和Restful API区别
3. 使用Apollo server和Apollo client库实现一个简单的应用

你需要提前具备的知识点包括：
1. Node.js基础
2. React基础
GraphQL官网文档：https://graphql.org/learn/
# GraphQL是什么？
GraphQL是一种为API设计的查询语言和运行时，用于在客户端和服务器之间有效地传输数据。它让前端开发者可以精确地指定他们需要从服务器获取哪些数据，而无需依赖由后端预设的固定数据结构。

从这段话里面看出，GraphQL包含了两部分：一是前端需要实现请求GraphQL Server的功能，二是搭建一个GraphQL Server用于请求数据库或API，经过处理后返回到前端。
而前后端都需要遵循GraphQL语法，这些语法就是GraphQL的核心规范。
GraphQL发展到今天也比较成熟了，前端和后端都有很多框架，且支持多种语言。目前最流行的前端GraphQL框架是JavaScript的Apollo Client，服务端GraphQL框架是Node.js的Apollo Server.

Apollo client: https://www.apollographql.com/docs/react/data/queries

Apollo server: https://www.apollographql.com/docs/apollo-server/getting-started
# GraphQL核心规范
GraphQL 的核心规范包含以下关键部分，这些部分共同定义了 GraphQL 的行为、结构和操作方式：
1. 查询语言（Query Language）
GraphQL 规范定义了一种丰富的查询语言，用于编写查询（用于获取数据）和变更（用于修改数据）。这种语言非常灵活，允许客户端精确地指定他们想要获取的数据的结构。
2. 模式和类型系统（Schema and Type System）
GraphQL 使用强类型系统，要求定义一个模式（Schema），其中描述了 API 中所有可能的类型和每个类型上可用的字段。这包括基本数据类型（如 String、Int、Boolean 等）和复杂类型（如对象、枚举、接口）。
3. 解析器（Resolvers）
GraphQL 规范描述了如何通过解析器函数来实现 API 模式中定义的字段。每个字段都有一个关联的解析器，用于获取该字段的数据。
4. 查询执行（Execution）
规范定义了查询如何被执行。当一个 GraphQL 请求被接收时，它会被解析和验证，然后执行相应的解析器函数来获取数据。
5. 错误处理（Error Handling）
GraphQL 规范中包含了错误处理的指导原则。如果在查询执行过程中遇到错误，错误应该如何被报告和处理。
6. 内省系统（Introspection System）
GraphQL 支持内省，允许客户端查询 GraphQL 服务器支持的模式。这是 GraphQL 自描述性的一个关键特性，允许工具和客户端动态地探索和理解 GraphQL API。
7. 验证（Validation）
规范定义了如何验证查询是否符合定义的模式。这确保了发送到服务器的所有查询都是有效的，并符合服务器的模式定义。
8. 订阅（Subscriptions）
对于支持实时数据的应用，GraphQL 规范包括订阅，这是一种允许客户端订阅特定事件并在这些事件发生时接收数据的机制。
# GraphQL Server
实现 GraphQL 规范的服务器端技术，处理客户端的 GraphQL 请求。很多语言都有编写GraphQL Server的框架，比如JavaScript(Node.js)的Apollo Server，Python的Graphene，Golang的gqlgen，Java的GraphQL Java等等。

GraphQL Server需要实现：
- 设计和定义GraphQL模式（Schema），它包括了所有可查询和可变更的数据类型、字段和关系。
- 实现解析器（Resolvers），这些是负责处理查询和变更请求，并返回相应数据的函数。
- 确保数据的安全性和验证逻辑，处理错误和异常。

Apollo Server本地启动界面，非常容易调试
![image](https://github.com/ShellyDeng08/my-website/assets/149735476/9d2d9575-77d0-422b-a105-04d39ae65a0c)

## Schema
模式(Schema)是一组GraphQL类型的集合，描述了数据的结构和可用的操作, 查询(Query)和变更(Mutation), 举个例子：
```
const typeDefs = `#graphql
    type Query {
        users: [User]
    }
    type User {
        id: ID!
        name: String!
        email: String
        address: String
    }
`
```
这里在字符串前面用#graphql是让编辑器可以识别graphQL语法。
我们定义了一个类型叫做User，它包含两个类型为字符串的字段name和email
这里还有个特殊的类型Query，前面我们提到了Schema包含Query和Mutation，其实就指这个Query, 在绝大多数实际应用中，Query 类型是必须的，因为它定义了客户端如何从服务器检索数据。没有Query类型的GraphQL服务将无法响应数据读取请求，这在大多数应用场景中是不实用的。
也就是你所有的需要被客户端检索到的数据类型都要放在Query中，同理，如果客户端有变更操作，那需要被客户端修改的数据类型要放在Mutation中。
注意，在这里定义的类型是要包含完整的数据结构字段的，以便提供完整的查询功能，具体需要哪些字段，由前端的查询语法决定。Apollo Server提供了一个可视化的操作界面帮助我们搭建GraphQL Server以及实时查看结果，类似于postman。后面我们会看到。
## Resolver
解析器是一系列函数，用于解析模式中的类型或字段的值。换句话说，解析器为将GraphQL操作（查询或变更）转换为数据提供了指令。它们负责获取并返回与模式中指定的各个类型和字段相对应的数据。每个解析器函数与模式中的特定字段相关联。对应上面的schema，我们的resolvers函数可能是这样的：
```
const resolvers = {
    Query: {
        async users() {
            try {
                const res = await fetch('https://jsonplaceholder.typicode.com/users')
                if(!res.ok) {
                    throw new Error(`HTTP error! Status: ${res.status}`);
                }
                return res.json()
                
            } catch (error) {
                console.log(error)
                return []
            }
            
        }
    }
}
```
同样的，这里也有一个Query，它的作用是为schema中定义的每个查询提供具体的逻辑。这些解析器决定了当执行特定查询时如何获取和返回数据。
后面我会通过一个简单的应用来说明这两部分如何工作。
# GraphQL Client
GraphQL 客户端主要用于帮助开发者在前端应用中方便地构造查询、发送请求到 GraphQL 服务器，并处理响应。不同的客户端库提供了不同的功能，包括缓存管理、查询优化、错误处理等。GraphQL客户端框架也有非常多选择，比如适用于React的Apollo Client，Relay等等，适用于Vue的Vue Apollo，如果你使用了AWS，AWS Amplify也是一个不错的选择。
GraphQL Client需要实现：
- 根据后端定义的GraphQL模式，编写GraphQL查询（Query）和变更（Mutation）来获取或修改数据。
- 使用GraphQL客户端工具（如Apollo Client或Relay）来发送请求、管理本地缓存和处理服务器响应。
- 根据获取的数据，构建和更新用户界面。
以一个React应用为例，我们现在想要请求前面的users列表数据：
```
import { gql } from '@apollo/client'

export const GET_USERS = gql`
    query getUsers {
        users {
            id
            name
        }
    }
`
```
注意这里的字段只能小于等于sever schema里面定义的字段，否则会直接报400错误。
![image](https://github.com/ShellyDeng08/my-website/assets/149735476/c6cc808f-bab5-4d39-89ef-6bdc3f797646)

# 一个简单的应用
## 配置GraphQL Server
安装：
```
npm install graphql @apollo/server --save
```
启动脚本package.json：
```
  "scripts": {
    "start": "node index.js"
  },
```
创建index.js:
```
import { ApolloServer } from '@apollo/server'
import { startStandaloneServer } from '@apollo/server/standalone'

const typeDefs = `#graphql
    type Query {
        users: [User]
    }
    type User {
        id: ID!
        name: String!
        email: String
        address: String
    }
`

const resolvers = {
    Query: {
        async users() {
            try {
                const res = await fetch('https://jsonplaceholder.typicode.com/users')
                if(!res.ok) {
                    throw new Error(`HTTP error! Status: ${res.status}`);
                }
                return res.json()
                
            } catch (error) {
                console.log(error)
                return []
            }
        }
    }
}

// ApolloServer实例化
const server = new ApolloServer({
    typeDefs,
    resolvers
})

// 启动Apollo Server
const { url } = await startStandaloneServer(server, {
    listen: {port: 4000},
    cors: {
        origin: 'http://localhost:3000',
    }
})

console.log(`🚀  Server ready at: ${url}`)
```
运行服务器：
```
npm run start
```
打开http://localhost:4000/ 即可查看，ApolloServer提供了一个友好的调试界面，可以在这里模拟前端请求接口，配置各种筛选条件等等。

源码：https://github.com/ShellyDeng08/graphql-server-example
## 配置GraphQL Client 
这里我创建的是react应用
使用create-react-app命令初始化应用：
```
npx create-react-app my-app

npm install graphql @apollo/client --save
```
初始化ApolloClient：src/apollo/client.js
```
import { ApolloClient, InMemoryCache } from '@apollo/client'

const client = new ApolloClient({
    // 配置要请求的服务器地址
    uri: 'http://localhost:4000',
    cache: new InMemoryCache()
})

export default client;
```
在组件中配置Apollo provider: src/App.js

```
import { ApolloProvider } from '@apollo/client'
import apolloClient from './apollo/client'
import UserInfo from './userInfo'

function App() {
  return (
    <ApolloProvider client={apolloClient}>
      <UserInfo />
    </ApolloProvider>
    
  );
}

export default App;
```
创建query文件，指定要获取的信息+字段：src/apollo/query.js
```
import { gql } from '@apollo/client'

export const GET_USERS = gql`
    query getUsers {
        users {
            id
            name
        }
    }
`
```
在组件中调用接口并展示数据：src/userInfo.jsx
```
import React from 'react'
import { useQuery } from '@apollo/client'
import { GET_USERS } from './apollo/query'

const UserInfo = () => {
    const { loading, error, data } = useQuery(GET_USERS)
    if (loading) return <p>Loading...</p>;
    if (error) return <p>Error :(</p>;
    return data.users.map(({ id, name }) => (
        <div key={id}>
          <p>{name}</p>
        </div>
    ));
}

export default UserInfo
```
启动应用：
```
npm start
```
源码：https://github.com/ShellyDeng08/graphql-client-example
# GraphQL VS Restful API
1. 数据获取方式：
  - GraphQL：允许客户端准确地指定需要哪些数据，避免过度或不足的数据传输。客户端可以在单次请求中获取多个资源，以及资源的特定子集。
  - RESTful API：通常为每种资源定义一个端点（URL），客户端需要发送多个请求来获取不同资源或资源的不同部分。
2. 灵活性和效率：
  - GraphQL：由于客户端可以精确指定所需的数据，GraphQL 可以减少需要传输的数据量，提高效率，特别是在复杂的系统或移动设备上。
  - RESTful API：可能导致数据的过度获取，因为每个端点返回固定的数据结构，客户端可能只需要其中的一部分数据。
3. 缓存：
  - GraphQL：由于 GraphQL 使用单个端点，传统的基于 URL 的缓存机制不太适用。因此，实现高效的缓存策略可能更复杂。
  - RESTful API：易于利用标准的 HTTP 缓存机制，因为每个资源通常都有一个唯一的 URL。
4. 错误处理：
  - GraphQL：可以在同一个响应中返回多个错误，每个错误指向请求中导致错误的特定部分。
  - RESTful API：通常使用 HTTP 状态码来指示整个请求的成功或失败。
5. API 版本管理：
  - GraphQL：由于客户端可以请求它们需要的确切数据，所以通常不需要版本化 API。可以逐步添加或废弃字段而不影响现有查询。
  - RESTful API：通常需要通过版本号或其他机制来管理不同版本的 API，特别是在添加新的特性或修改现有数据结构时。
# 参考资料
youtube视频课程：https://www.youtube.com/watch?v=2wWNslOgfhU&list=RDCMUCW5YeuERMmlnqo4oq8vwUpg&index=3