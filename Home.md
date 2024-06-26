# Project Overview

- Create a **NextJS** project
- Connect server **NextJS** to mongoDB
- `server NextJS` publish `API movies`
- `client NextJS` consumes `API movies`
- client/server side rendering and data fetching

# Tech stack

- MongoDB Atlas ([sign up](https://www.mongodb.com/cloud/atlas/signup)).
- A Vercel account ([sign up](https://vercel.com/)).
- NodeJS 18+ (npm and npx)
- NexJS 14 (Pages Router vs. App Router, [upgrading Pages to Router](https://nextjs.org/docs/pages/building-your-application/upgrading/app-router-migration)) ```"version": "14.2.3"```
- [Sample Mflix Dataset](https://www.mongodb.com/docs/atlas/sample-data/sample-mflix/)
- <mark>`pages` routing (not app/route)</mark>

![image](https://github.com/AlbertProfe/next-flix/assets/20115148/337445c7-d6e4-4fdc-a581-bde2703f060d)

**References**

NextJS:

- [NextJS docs](https://nextjs.org/docs)
- [Start building with Next.js](https://nextjs.org/learn)
- [Integrate MongoDB & Next.js App](https://www.mongodb.com/developer/languages/javascript/nextjs-with-mongodb/)
- [Build an Inventory Management System Using MongoDB Atlas](https://www.mongodb.com/developer/products/atlas/build-inventory-management-system-using-mongodb-atlas/)
- [Create a Twitter Clone using Next.js, MongoDB, Auth0, & Deploy to Vercel](https://www.mongodb.com/developer/videos/create-a-twitter-clone-using-next-js--mongodb--auth0-----deploy-to-vercel/)


# Tree-folder

Initial state (api):

![image](https://github.com/AlbertProfe/next-flix/assets/20115148/b4db9ca4-b9df-41d5-8fc1-25605a020387)

Server/Client approach

![image](https://github.com/AlbertProfe/next-flix/assets/20115148/57b5cfb7-2dfd-4943-98b6-11dc6c744a72)

Final state (data fetching from client):

![image](https://github.com/AlbertProfe/next-flix/assets/20115148/88095da7-be94-4ec9-a7cf-8fa170ed9df1)

A basic Next.js project structure for a tree folder project with MongoDB integration would include the following directories:

1. `.next`: This is a generated folder that contains the build output of your Next.js application.
2. `lib`: This folder is used to store utility functions and classes that can be reused across your application.
3. `pages`: This is the core of Next.js. Each file inside this directory is treated as a route. For example, `pages/index.js` maps to the `/` route.
4. `pages/api`: This directory allows you to create API routes. Each file inside this directory exports a default function that will be treated as a serverless function.
5. `node_modules`: This folder contains all the project dependencies installed via npm.
6. `public`: This directory contains static files that you want to be served directly by the server.
7. `types`: This folder is used to store TypeScript definition files (with MongoDB & `mongodb.d.ts` file): here to define the types for your MongoDB models.


![image](https://github.com/AlbertProfe/next-flix/assets/20115148/54dd903f-570a-4afa-97cf-fb5e486d68de)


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

## Pages

Before Next.js 13, the [Pages Router](https://nextjs.org/docs/pages) was the main way to create routes in Next.js.

It used an **intuitive file-system router to map each file to a route**. The Pages Router is still supported in newer versions of Next.js, but we recommend migrating to the new [App Router](https://nextjs.org/docs/app) to leverage React's latest features.

## Create a project

```js
//npx create-next-app --example with-mongodb mflix
//cd mflix
npx create-next-app --example with-mongodb next-flix
cd next-flix
npm install
npm run dev
```


# MongoDB

## Mongo connection

> Remember to provide app access to mongoDB by **DatabaseAcces and Network Access**

we'll find an `env.local.example` file. Let's rename this file to **env.local** and open it.
This file contains one property that we'll need to fill out: `MONGODB_URI=<<<<<<<<`.

> [!IMPORTANT]
> credentials are placeholders

```xml
user: albert
password: 1111
appId: 0b8fdd
db: sample_mflix
appName: ClusterTest
````

> MONGODB_URI=mongodb+srv://albert:1111@clustertest.0b8fdd.mongodb.net/sample_mflix?retryWrites=true&w=majority&appName=ClusterTest

## MongoDB client

<details>
    <summary>lib/mongodb.ts MongoDB client</summary>

````js
import { MongoClient, ServerApiVersion } from "mongodb";

if (!process.env.MONGODB_URI) {
  throw new Error('Invalid/Missing environment variable: "MONGODB_URI"');
}

const uri = process.env.MONGODB_URI;
const options = {
  serverApi: {
    version: ServerApiVersion.v1,
    strict: true,
    deprecationErrors: true,
  },
};

let client;
let clientPromise: Promise<MongoClient>;

if (process.env.NODE_ENV === "development") {
  // In development mode, use a global variable so that the value
  // is preserved across module reloads caused by HMR (Hot Module Replacement).
  let globalWithMongo = global as typeof globalThis & {
    _mongoClientPromise?: Promise<MongoClient>;
  };

  if (!globalWithMongo._mongoClientPromise) {
    client = new MongoClient(uri, options);
    globalWithMongo._mongoClientPromise = client.connect();
  }
  clientPromise = globalWithMongo._mongoClientPromise;
} else {
  // In production mode, it's best to not use a global variable.
  client = new MongoClient(uri, options);
  clientPromise = client.connect();
}

// Export a module-scoped MongoClient promise. By doing this in a
// separate module, the client can be shared across functions.
export default clientPromise;





````
</details>

## Document `movie`

```js
{"_id":{"$oid":"573a1390f29313caabcd5293"},"plot":"Young Pauline is left a lot of money when her wealthy uncle dies. However, her uncle's secretary has been named as her guardian until she marries, at which time she will officially take ...","genres":["Action"],"runtime":{"$numberInt":"199"},"cast":["Pearl White","Crane Wilbur","Paul Panzer","Edward Josè"],"num_mflix_comments":{"$numberInt":"0"},"poster":"https://m.media-amazon.com/images/M/MV5BMzgxODk1Mzk2Ml5BMl5BanBnXkFtZTgwMDg0NzkwMjE@._V1_SY1000_SX677_AL_.jpg","title":"The Perils of Pauline","fullplot":"Young Pauline is left a lot of money when her wealthy uncle dies. However, her uncle's secretary has been named as her guardian until she marries, at which time she will officially take possession of her inheritance. Meanwhile, her \"guardian\" and his confederates constantly come up with schemes to get rid of Pauline so that he can get his hands on the money himself.","languages":["English"],"released":{"$date":{"$numberLong":"-1760227200000"}},"directors":["Louis J. Gasnier","Donald MacKenzie"],"writers":["Charles W. Goddard (screenplay)","Basil Dickey (screenplay)","Charles W. Goddard (novel)","George B. Seitz","Bertram Millhauser"],"awards":{"wins":{"$numberInt":"1"},"nominations":{"$numberInt":"0"},"text":"1 win."},"lastupdated":"2015-09-12 00:01:18.647000000","year":{"$numberInt":"1914"},"imdb":{"rating":{"$numberDouble":"7.6"},"votes":{"$numberInt":"744"},"id":{"$numberInt":"4465"}},"countries":["USA"],"type":"movie","tomatoes":{"viewer":{"rating":{"$numberDouble":"2.8"},"numReviews":{"$numberInt":"9"}},"production":"Pathè Frères","lastUpdated":{"$date":{"$numberLong":"1441993579000"}}}}
```
![image](https://github.com/AlbertProfe/next-flix/assets/20115148/187b76eb-65a2-47e3-8f48-af6c4da896f9)


# Data Fetching strategies/tools 

1. API call function: [API Route](https://nextjs.org/docs/pages/building-your-application/routing/api-routes)
2. Code Execution at Server and Client: [getServerSideProps()](https://nextjs.org/docs/pages/building-your-application/data-fetching/get-server-side-props)
3. Next.js static generation (Server Side Rendering): [getStaticProps()](https://nextjs.org/docs/pages/building-your-application/data-fetching/get-static-props)
4. [Client Side Fetching](https://nextjs.org/docs/pages/building-your-application/data-fetching/client-side)


- [4 commits](https://github.com/AlbertProfe/next-flix/commits/master/), each one for approach. The fifth commit is just for update `index.tsx.`

| Date | Commit Message | Approach | Commit Hash |
|------|----------------|----------|-------------|
| Jun 16, 2024 | first commit | API call function: API Route | [c8111bc](https://github.com/AlbertProfe/next-flix/tree/8111bcf460ddf6a23f90f4854fde92c280fb2a8f) |
| Jun 18, 2024 | getServerSideProps strategy | Code Execution at Server and Client: getServerSideProps() | [9169535](https://github.com/AlbertProfe/next-flix/tree/9169535654ee01393767fd24fefd503347c01ca7) |
| Jun 21, 2024 | static movies | Next.js static generation (Server Side Rendering): getStaticProps() | [58dd5a6](https://github.com/AlbertProfe/next-flix/tree/58dd5a63a8195c9cc12eb8937ec6783c184620cf) |
| Jun 23, 2024 | Client Side Data Fetching | Client Side Fetching | [3644947x](https://github.com/AlbertProfe/next-flix/tree/364494797808c3516929a63c6eaa9cc3549df728) |

## API call function

`Next.js` uses the **server API to handle backend logic**, such as database queries, within the framework. 

The server API handles a GET request to fetch the top 10 movies from a `MongoDB` `collection`. Here's how it works:

1. The `clientPromise` retrieves the `MongoDB` client.
2. The client connects to the "sample_mflix" database.
3. A query is made to the `movies` collection, sorting by the `metacritic` score and limiting the results to 10.
4. The results are sent as a `JSON` response **to the client.**

This server-side API provides secure and efficient **data fetching.**


> within pages/api/ create **movies.tsx**

`pages/api/movies.tsx`


<details>
    <summary>pages/api/Movies.tsx api</summary>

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

</details>

> within pages/api/ create **comments.tsx**

`pages/api/comments.tsx`


<details>
    <summary>pages/api/Comments.tsx api</summary>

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
</details>

## Code Execution at Server and Client

- [Data Fetching](https://nextjs.org/docs/pages/building-your-application/data-fetching)
- [getServerSideProps()](https://nextjs.org/docs/pages/building-your-application/data-fetching/get-server-side-props)

> [!NOTE]
> In Next.js with TypeScript (TSX), `interfaces` define **the structure of data objects, ensuring type safety**.

For example, `interface` `Movie` describes a **movie object**, while `interface` `MoviesProps` specifies a component `prop` holding an array of `movies`. This prevents type errors and enhances code readability and maintainability.

<details>
    <summary>pages/Movies.tsx server & render</summary>

````js
import clientPromise from "../lib/mongodb";
import { GetServerSideProps } from 'next';


interface Movie {
   _id: string;
   title: string;
   metacritic: number;
   plot: string;
}


interface MoviesProps {
   movies: Movie[];
}


const Movies: React.FC<MoviesProps> = ({ movies }) => {
   return (
       <div>
           <h1>Top 20 Movies of All Time</h1>
           <p>
               <small>(According to Metacritic)</small>
           </p>
           <ul>
               {movies.map((movie) => (
                   <li key={movie._id}>
                       <h2>{movie.title}</h2>
                       <h3>{movie.metacritic}</h3>
                       <p>{movie.plot}</p>
                   </li>
               ))}
           </ul>
       </div>
   );
};


export default Movies;


export const getServerSideProps: GetServerSideProps = async () => {
   try {
       const client = await clientPromise;
       const db = client.db("sample_mflix");
       const movies = await db
           .collection("movies")
           .find({})
           .sort({ metacritic: -1 })
           .limit(20)
           .toArray();
       return {
           props: { movies: JSON.parse(JSON.stringify(movies)) },
       };
   } catch (e) {
       console.error(e);
       return { props: { movies: [] } };
   }
};
````
</details>

The code can be divided into two parts based on **where they are executed:**

**Server-side Execution**:

- The `getServerSideProps()` function is executed **on the server side**.
- This function is a special Next.js function that runs** on the server for every request** and is used to **fetch data before rendering the page**.
- It fetches the necessary data from the MongoDB database and passes it to the React component as **[props](https://hevodata.com/learn/next-js-mongodb-connection/).**
- The server-side code is responsible for connecting to the `MongoDB` database, fetching the top 10 movies based on their metacritic score, and passing the fetched movies as props to the `Movies` [component](https://hevodata.com/learn/next-js-mongodb-connection/).

**Client-side Execution:**
- The `Movies` component, which renders the list of movies, is executed **on the client side**.
- This component receives the movie data **as props from the server** and renders it in the [browser](https://hevodata.com/learn/next-js-mongodb-connection/).


> The `getServerSideProps()` function is executed on the server side because it needs to fetch data from the MongoDB database before the page is rendered. This ensures that the page is pre-populated with the necessary data when it is served to the client. On the other hand, the Movies component is executed on the client side because it is responsible for rendering the fetched movie data in the user's browser.

The `clientPromise` is used to establish a connection to the MongoDB database. It is imported from the lib/mongodb module and is awaited to get the client instance, which is then used to [interact with the database](https://hevodata.com/learn/next-js-mongodb-connection/).

## Server side static generation

- [Data Fetching](https://nextjs.org/docs/pages/building-your-application/data-fetching)
- [getStaticProps()](https://nextjs.org/docs/pages/building-your-application/data-fetching/get-static-props)

> This approach fetches and renders the top 1000 movies on the server side using Next.js.

**Server-side rendering (SSR) happens at the server level, sending fully-formed HTML to the client.**

This approach:

- improves SEO, as search engines can index the content more easily.
- It also enhances performance by reducing the initial load time, as the client doesn't need to process JavaScript to render the page.

The `getStaticProps` function **connects to MongoDB, retrieves movie data, and passes it to the Top component for rendering**. The component then displays the movies as a list with their titles, Metacritic scores, and plots.

<details>
    <summary>pages/movies-static.tsx server & render</summary>

````js
import { ObjectId } from "mongodb";
import clientPromise from "../lib/mongodb";
import { GetStaticProps } from "next";


interface Movie {
   _id: ObjectId;
   title: string;
   metacritic: number;
   plot: string;
}


interface TopProps {
   movies: Movie[];
}


export default function Top({ movies }: TopProps) {
   return (
       <div>
           <h1>Top 1000 Movies of All Time</h1>
           <p>
               <small>(According to Metacritic)</small>
           </p>
           <ul>
               {movies.map((movie) => (
                   <li key={movie._id.toString()}>
                       <h2>{movie.title}</h2>
                       <h3>{movie.metacritic}</h3>
                       <p>{movie.plot}</p>
                   </li>
               ))}
           </ul>
       </div>
   );
}


export const getStaticProps: GetStaticProps<TopProps> = async () => {
   try {
       const client = await clientPromise;


       const db = client.db("sample_mflix");


       const movies = await db
           .collection("movies")
           .find({})
           .sort({ metacritic: -1 })
           .limit(1000)
           .toArray();


       return {
           props: { movies: JSON.parse(JSON.stringify(movies)) },
       };
   } catch (e) {
       console.error(e);
       return {
           props: { movies: [] },
       };
   }
};

````
</details>


## Client Side Fetching

The **Client Side Fetching** approach is the React classical fetching data technique for the client-side seen in other [labs](https://github.com/AlbertProfe/Chat/wiki).

This client component does the following:

1. It defines a `Movie` interface to type the movie data.
2. It uses the `useState` hook to manage the state of the movies, loading status, and any potential errors.
3. It uses the `useEffect` hook to fetch the data from the `/api/movies` endpoint when the component loads.
4. It handles loading and error states.
5. Once the data is loaded, it renders the list of movies according to the specified format.


<details>
    <summary>pages/movies-client.tsx server & render</summary>

````js
import { useState, useEffect } from 'react';

interface Movie {
  _id: string;
  title: string;
  metacritic: number;
  plot: string;
}

export default function MoviesClient() {
  const [movies, setMovies] = useState<Movie[]>([]);
  const [isLoading, setIsLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    fetch('/api/movies')
      .then(response => {
        if (!response.ok) {
          throw new Error('Failed to fetch data');
        }
        return response.json();
      })
      .then(data => {
        setMovies(data);
        setIsLoading(false);
      })
      .catch(error => {
        setError(error.message);
        setIsLoading(false);
      });
  }, []);

  if (isLoading) return <div>Loading...</div>;
  if (error) return <div>Error: {error}</div>;

  return (
    <div>
      <h1>Top 10 Movies of All Time</h1>
      <p>
        <small>(According to Metacritic)</small>
      </p>
      <ul>
        {movies.map((movie) => (
          <li key={movie._id}>
            <h2>{movie.title}</h2>
            <h3>Metacritic Score: {movie.metacritic}</h3>
            <p>{movie.plot}</p>
          </li>
        ))}
      </ul>
    </div>
  );
}
````
</details>

# Output


`http://localhost:3000/`

![image](https://github.com/AlbertProfe/next-flix/assets/20115148/79a0c751-034c-4e8b-921b-8b5a34de0a1a)


`http://localhost:3000/api/movies`

![image](https://github.com/AlbertProfe/next-flix/assets/20115148/9e4bc7ee-78bf-4751-bb17-ddce08c1918f)

`http://localhost:3000/`

![image](https://github.com/AlbertProfe/next-flix/assets/20115148/72ec0401-a579-4401-846a-e69c66fbc9b0)

`http://localhost:3000/movies`

![image](https://github.com/AlbertProfe/next-flix/assets/20115148/5c6ce9d3-e672-4a9f-9589-f05abc199944)

`http://localhost:3000/movies-static`

![image](https://github.com/AlbertProfe/next-flix/assets/20115148/efdea96a-96b6-4c51-b319-8418dcb5e287)

`http://localhost:3000/movies-client`

![image](https://github.com/AlbertProfe/next-flix/assets/20115148/0553a3be-d205-4f7c-bbd9-ca7a546ef05c)

`http://localhost:3000/`

![image](https://github.com/AlbertProfe/next-flix/assets/20115148/c4f78678-01fb-4bee-9753-b7cda51bcad2)
