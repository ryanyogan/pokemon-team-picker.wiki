### Items we will breifly talk about, I encourage you to read up on these for Wendsdays class :)
---
* Persisted Quieres
	* Look these up
	* Read this for the next 5 minutes
		* https://dev-blog.apollodata.com/persisted-graphql-queries-with-apollo-client-119fd7e6bba5
	* Can you think of a reason why a persisted query would be advantageous?
	* Where would you use one in your project?
* Subscriptions on the server
	* Why do we need them?
	* Can you think of a fun Project that uses Subscriptions?
* Testing beyond our basic Jest test
	* Unit testing is “okay”
	* E2E testing is 100% more effective when testing the schemas
		* Make your resolvers simple,
		* All resolvers should have NO IMPORTS!!!! Make it easy to test, ala functional
		* “Extract Method” your resolvers into modules, keep the surface area of the resolvers very very minimal,
* Context!
	* Use context for everything
		* It will make life fun
		* It will make testing super fun
		* Nested resolvers, and batching need this!
* DataLoaders
	* Why?
	* Let’s take a peek
	* What problem do they solve?
* Schema Stiching
	* How does it work?
	* Why was it made?
		* Thanks Amazon!
* Apollo Engine
	* Tracing
	* Apollo’s Client Methodology
		* Edge caching
		* Per request caching
	* Advanced Optics
		* Think New Relic x1000000
		* Performance Tracing
		* How long does a resolver take?
		* Very easy to configure these days,
			* Was a nightmare before
 

#graphql-class