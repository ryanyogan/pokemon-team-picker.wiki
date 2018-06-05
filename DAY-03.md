### Day 03
---
> Leafs, Nodes, oh my!


#### Notes:
Day 03 notes are in progress; we are gearing up for something big, "the whole picture," so I want to nail down some awesome documentation for you.  The docs will be a "cheat sheet" that may be helpful for the long-haul!

#### Your homework, Ethan, should you choose to accept:

###### More Queries?!?!
A concept I have been driving home is that everything revolves around a Query language, making a Mutation on the server is still a Query, your resolver simply mutates data versus simply retrieving it...

###### We changed the API endpoint!
We are using real pokemon data now, if you load up your “GraphQL Playground” and enter the following URL `https://pokemon-server.ryanyogan.com/graphql` the Docs are going to look different… Can you get your app to work again pointing to that URL? Explore the data, think about what would need to change if anything?

Curious about Nested type? Please take a peek at this simple server: `https://github.com/ryanyogan/graphql-pokemon-server` read the notes in the `pokemon.resolvers.js` file, all functions :)

Notice how we have "Damage," and we lost "weaknesses." Can you find a way to show a Pokemon weakness now? It is time to start doing some data exploration in the GraphiQL / GraphQL Playground, really see what kind of data we have...  

This data is now all stored in MongoDB, and this is going to allow us to perform some neat tricks!  [Here is what the data looks like behind the scenes.](https://github.com/ryanyogan/pokemon-team-picker/issues/10)

##### Hints!

You may alias a Query

Example
```
query {
  getAllPokemons {
    id
    name
  }
}
```
That query will yield us the following results:
```
{
  "data": {
    "getAllPokemons": [  # Hmm, do we really want our response to come back as "getAllPokemons?"
      {
        "id": "5b15ced61342cb07b735e069",
        "name": "Caterpie"
      },
    ]
  }
}
```

**Let's alias!**

```
query {
  pokemons: getAllPokemons {  # Pay attention to the "pokemons: " <-- That is our alias
    id
    name
  }
}
```
That query will yield us the following results:
```
{
  "data": {
    "pokemons": [  # Yay! That makes more sense to me :)
      {
        "id": "5b15ced61342cb07b735e069",
        "name": "Caterpie"
      },
    ]
  }
}
```