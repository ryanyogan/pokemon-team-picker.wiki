### Day 04 -- Day 05 Prep
---
> I never create an entire course up-front, as I have found the class often trends towards a direction of further interest.  We have hit that point, you have asked about servers. I hear you, we are going to refactor and rebuild our server together.  

#### Why are we doing this?
I believe once the basics of the Query language were hit on time and time again, you have taken that knowledge and ran with it, yet the curiosity is driving you insane on how all of this works on the server.  We are going to hit on some advanced topics server side.

#### Topics we are going to hit on if you would like to read up this evening
_Note: After this class, you will be able to not only build out a Team page, however you are going to have the knowledge on how to start prepping your Pokemon for battle.  There are many ways, we will design the Schema to the classes liking, we own it!_

###### Topics
* Recap of how Schemas always must resolve to either a Scalar or Custom type, the client to server-side flow.
* [GraphQL Yoga, a fantastic abstraction for a powerful server!](https://github.com/prismagraphql/graphql-yoga)
* [Subscriptions... Yes, let's have fun!](https://github.com/apollographql/graphql-subscriptions)
* Mutations
* Batching, you may send multiple queries over one HTTP request.
* Query Fragments, no reason to repeat yourself!
* The AST that rules them all, it isn't magic, its our performance savior!
* Nested Resolvers, why?! What do they do, well they resolve nested schemas!  In a very, very performant manner!
* Advanced Schemas (How do we create dynamic, clean, non-repetitive schema definitions?
  * Schema Enum Types
  * Schema Interfaces (Oh yeah!)
  * Schema Unions (Think of this as a dynamic join, want to yield search results back from multiple custom types?
  * Unions versus Interfaces, when to use which tool, what is the small difference?
* Performance!!!!!!
  * Resolver, and Nested Resolver optimizations
  * Server-side caching, and GraphQL caching!
  * [The infamous DataLoader](https://github.com/facebook/dataloader)
    * Get ready to see some "crazy awesome," enhancements made here, this is how we avoid the fun N^2 lookups!
  * Resolver Optimization -- We will use something similar to Extract Method if you are familiar with SOLID
  * Writing tests ... with Jest!  No more Mocha and Chai on the server, Jest makes our life easier!

* Drum Roll!!!
  * [Schema Stitching (we will combine API's](https://www.apollographql.com/docs/graphql-tools/schema-stitching.html)
  * [Want to get rolling really fast?  We will enable Prisma's DB service, forget the DB, let the Schema build one for you!](https://www.prisma.io/)

### What can I do to prepare for the class on Wed?

* Read up a little bit on Prisma.io  -- I know I said avoid https://howtographql.com. However this portion has been updated (FINALLY!) https://www.howtographql.com/graphql-js/0-introduction/  If you have time to do anything this evening, see how far you can get into that fun little tutorial!

* Come ready to work in small groups, I will be going over a topic, you will have a 5 - 10 minutes to attempt a little exercise in class.  

* Please try and hold questions outside of the scope of the task at hand for a down moment, some things may be answered for you once you see the code in practice.


