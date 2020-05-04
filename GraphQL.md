## Introduction: What is GraphQL?

>GraphQL is a query language for APIs and a runtime for fulfilling those queries with your existing data. GraphQL provides a complete and understandable description of the data in your API, gives clients the power to ask for exactly what they need and nothing more, makes it easier to evolve APIs over time, and enables powerful developer tools. - [GraphQL](https://graphql.org/)

In short, GraphQL provides an alternate way to design APIs. It differs from REST in that all the data you are requesting is sent in one request, and all of the data requested is given to you as a response. Additionally, GraphQL is strongly typed, which means you know exactly what kind of data you are going to receive.

If this sounds interesting and you'd like to know more, check out [the official GraphQL website](https://graphql.org/). This wiki page details how to use the SlothPixel GraphQL api endpoint.

## SlothPixel's GraphQL Endpoint

SlothPixel exposes a GraphQL endpoint at `/api/graphql`. This is the only endpoint that support GraphQL. 

