The Local query design is redesigned. This is an overview of the changes. 

Local
- The filters are redesigned ([issue](https://github.com/creativesoftwarefdn/weaviate/issues/441), [documentation](https://github.com/bobvanluijt/weaviate-graphql-prototype/wiki/Filter-design-pattern-for-Local-queries))
- Naming ([issue](https://github.com/bobvanluijt/weaviate-graphql-prototype/issues/22), [documentation](https://github.com/bobvanluijt/weaviate-graphql-prototype/wiki/Query-structure))
  - 'MetaFetch' is renamed to 'GetMeta'
  - 'ConvertedFetch' is renamed to 'Get'
  - The underscores are removed from the arguments 
  - 'MetaFetch' has no longer the subfield 'Generics', but goes directly to 'Things' and 'Actions'
  - 'counter' in 'MetaFetch' is now 'count'
- 'pointer' in the MetaFetches is (maybe temporarily) removed
- New documentation on: https://github.com/bobvanluijt/weaviate-graphql-prototype/wiki/Website:-GraphQL-Local

Network
- The Network query design, inspired by [this issue](https://github.com/bobvanluijt/weaviate-graphql-prototype/issues/21), but actual design differs a lot. Take a look at https://github.com/bobvanluijt/weaviate-graphql-prototype/wiki/Website:-GraphQL-Network for the documentation. There are no mocked results implemented yet.