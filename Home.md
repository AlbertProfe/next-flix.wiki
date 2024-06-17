# Project Overview

- Create a **NextJS** project
- Connect server **NextJS** to mongoDB
- `server NextJS` publish `API movies`
- `client NextJS` consumes `API movies`

# Tech stack

- MongoDB Atlas ([sign up](https://www.mongodb.com/cloud/atlas/signup)).
- A Vercel account ([sign up](https://vercel.com/)).
- NodeJS 18+ (npm and npx)
- NexJS 14 (Pages Router vs. App Router)
- [Sample Mflix Dataset](https://www.mongodb.com/docs/atlas/sample-data/sample-mflix/)


**References**

NextJS:

- [Start building with Next.js](https://nextjs.org/learn)
- [Integrate MongoDB & Next.js App](https://www.mongodb.com/developer/languages/javascript/nextjs-with-mongodb/)


# Tree-folder

![image](https://github.com/AlbertProfe/next-flix/assets/20115148/b4db9ca4-b9df-41d5-8fc1-25605a020387)


A basic Next.js project structure for a tree folder project with MongoDB integration would include the following directories:

1. `.next`: This is a generated folder that contains the build output of your Next.js application.
2. `lib`: This folder is used to store utility functions and classes that can be reused across your application.
3. `pages`: This is the core of Next.js. Each file inside this directory is treated as a route. For example, `pages/index.js` maps to the `/` route.
4. `pages/api`: This directory allows you to create API routes. Each file inside this directory exports a default function that will be treated as a serverless function.
5. `node_modules`: This folder contains all the project dependencies installed via npm.
6. `public`: This directory contains static files that you want to be served directly by the server.
7. `types`: This folder is used to store TypeScript definition files (with MongoDB & `mongodb.d.ts` file): here to define the types for your MongoDB models.


# NextJS

> [!NOTE]
> Next.js is a React-based framework for building modern web applications. The framework adds a lot of powerful features — such as server-side rendering, automatic code splitting, and incremental static regeneration — that make it easy to build, scalable, and production-ready apps.

## Features NextJS 


**Hot Code Reloading**: Next.js reloads the page when it detects any change saved to disk.

**Automatic Routing**: Any URL is mapped to the filesystem, to files put in the pages folder, and you don't need any configuration (you have customization options).

**Single File Components**: Using styled-jsx, completely integrated as built by the same team, it's trivial to add styles scoped to the component.

**Server Rendering**: You can render React components on the server side, before sending the HTML to the client.

**Automatic Code Splitting**: Pages are rendered with just the libraries and JavaScript that they need, no more. Instead of generating one single JavaScript file containing all the app code, the app is broken up automatically by Next.js in several different resources.

**Prefetching**: The Link component, used to link together different pages, supports a prefetch prop which automatically prefetches page resources (including code missing due to code splitting) in the background.

## Create project

```js
npx create-next-app --example with-mongodb mflix
cd mflix
npm install
npm run dev
```


# MongoDB

## Mongo connection

> Remember to provide app access to mongoDB by **DatabaseAcces and Network Access**

we'll find an `env.local.example` file. Let's rename this file to **env.local** and open it.
This file contains one property that we'll need to fill out: `MONGODB_URI=<<<<<<<<`.

```xml
user: albert
password: 1111
appId: 0b8fdd
db: sample_mflix
appName: ClusterTest
````

> MONGODB_URI=mongodb+srv://albert:1111@clustertest.0b8fdd.mongodb.net/sample_mflix?retryWrites=true&w=majority&appName=ClusterTest

##

# Code

## API call function

within pages/api/ create **movies.tsx**

`pages/api/movies.tsx`

```jsx
import clientPromise from "../../lib/mongodb";
import { NextApiRequest, NextApiResponse } from 'next';

export default async (req: NextApiRequest, res: NextApiResponse) => {
    try {
        const client = await clientPromise;
        const db = client.db("sample_mflix");
        const movies = await db
            .collection("movies")
            .find({})
            .sort({ metacritic: -1 })
            .limit(10)
            .toArray();
        res.json(movies);
    } catch (e) {
        console.error(e);
    }
}
```

within pages/api/ create **comments.tsx**

`pages/api/comments.tsx`

```jsx
import clientPromise from "../../lib/mongodb";
import { NextApiRequest, NextApiResponse } from 'next';

export default async (req: NextApiRequest, res: NextApiResponse) => {
    try {
        const client = await clientPromise;
        const db = client.db("sample_mflix");
        const comments = await db
            .collection("comments")
            .find({})
            .sort({ date: -1})
            .limit(10)
            .toArray();
        res.json(comments);
    } catch (e) {
        console.error(e);
    }
}
```


# Output


`http://localhost:3000/`

![image](https://github.com/AlbertProfe/next-flix/assets/20115148/79a0c751-034c-4e8b-921b-8b5a34de0a1a)


`http://localhost:3000/api/movies`

![image](https://github.com/AlbertProfe/next-flix/assets/20115148/9e4bc7ee-78bf-4751-bb17-ddce08c1918f)




