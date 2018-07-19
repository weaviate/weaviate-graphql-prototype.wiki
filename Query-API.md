In this section, some example queries will be clarified. A full schema definition can be found HERE or at the GraphiQL IDE when you are running the prototype at `http://localhost:8081/graphql`.

##### Fetch Things in a converted way on a local Weaviate instance
Fetch information about all Things from a specified class.
In this case all airports will be returned, with information about properties references to cities and countries nested in these Things. Note that when the property refers to a class (like `InCity` and `InCountry`), these fields start with a capital (although this is not the case in the original schema where all property names start with small letters). These fields are filled with an object mentioning the Class as an object like `...on <Class> {<property>}`.

``` graphql
{
  Local{
    ConvertedFetch{
      Things{
        Airport{
          code
          name
          InCity{
            ...on City{
              name
              population
              coordinates
              isCapital
              InCountry{
                ...on Country{
                  name
                  population
                }
              }
            }
          }
        }
      }
    }
  }
}
```

##### Fetch Things in a converted way on a local Weaviate instance with filters
The query below returns information about all airports which lie in a city with a population bigger than 1,000,000, AND which also lies in the Netherlands. Filters for the converted fetch always contain a `path` and a `value`. The path always starts with `Actions` or `Things`, and then follows the path of classes and properties to the last property to which value the result should be equal to. `value` is always a string or `null`. Possible filters are:
- EQ (equality)
- NEQ (not equal)
- IE (inequality): Where the value should always be a string, with a comparson operator followed by a number. Possible comparison operators:
    - `>` (bigger than)
    - `=>` or `>=` (bigger than or equal to)
    - `<` (smaller than)
    - `=<` or `<=` (smaller than or equal to)

``` graphql
{
  Local{
    ConvertedFetch(_filter:{
      EQ: [{
        path: ["Things", "Airport", "inCity", "City", "inCountry", "Country", "name"],
        value: "Netherlands"
      }],
      IE: [{
        path: ["Things", "Airport", "inCity", "City", "population"],
        value: ">1000000"
      }]
    }){
      Things{
        Airport{
          code
          name
          InCity{
            ...on City{
              name
              population
              coordinates
              isCapital
              InCountry{
                ...on Country{
                  name
                  population
                }
              }
            }
          }
        }
      }
    }
  }
}
```

##### Fetch Things in a converted way on a local Weaviate instance with arbitratry AND an OR filters
Filter combinators `OR` and `AND` can be used to create an arbitrary logical combination of filter conditions. When multiple filters are written, but no `OR` or `AND` operator is specified, the filters will be applied and solved as an `AND` combination. 
The query below returns all cities where either (at least one of the followinf conditions should hold):
- The population is between 1,000,000 and 10,000,000
- The city is a capital

``` graphql
{
  Local{
    ConvertedFetch(_filter:{
      OR: {
        AND: {
          EQ: [{
            path: ["Things", "City", "population"],
            value: ">1000000"
          }],
          IE: [{
            path: ["Things", "City", "population"],
            value: "<10000000"
          }]
        },
        EQ: [{
          path: ["Things", "City", "isCapital"],
          value: "true"
        }]
      }
    }){
      Things{
        City{
        name
        population
        coordinates
        isCapital
      }
    }
  }
}
```

##### Query generic meta data of Thing or Action classes
Generic meta data about classes and its properties can be queried. This does not count for individial nodes.
The query below returns metadata of the nodes in the class `City`.

``` graphql
{
  Local{
    MetaFetch{
      Generics{
        Things{
          City{
            meta {  # meta info about all things in class
              counter  # how many nodes in total
              pointing{
                to  # how many nodes the nodes are pointing to in total (references)
                from  # from how many nodes the nodes are referenced in total
              }
            }
            name{  # string property
              type  # the datatype of the property
              counter  # how many nodes with this property filled in
              topOccurrences{
                value  # show the most common property values of the nodes
                occurs  # how often does this property value occur
              }
            }
            population{  # integer or number property
              type
              lowest  # lowest integer or number value 
              highest  #  highest integer or number value 
              average  #  average integer or number value of the nodes in the class
              counter 
              sum  # sum of values of the nodes in the class
            }
            isCapital{  # boolean property
              type
              totalTrue  # how many times the boolean property values is true in total
              percentageTrue  # the percentage of true values in total
              counter
            }
            inCountry{  # class reference property
              type
              counter
              pointing{
                to
                from
              }
            }
          }
        }
      }
    }
  }
}
```

The same filters as the converted fetch can be used to filter the data. The following query returns the meta data of all cities of the Netherlands. 

``` graphql
{
  Local{
    MetaFetch{
      Generics(_filters:{
        EQ: [{
          path: ["Things", "City", "inCountry", "Country", "name"],
          value: "Netherlands"
        }]
      }){
        Things{
          City{
            meta {  # meta info about all things in class
              counter
              pointing{
                to
                from
              }
            }
            name{  # string property
              type
              counter
              topOccurrences(_maxArray){
                value
                occurs
              }
            }
            population{  # integer or number property
              type
              lowest
              highest
              average
              counter
              sum
            }
            isCapital{  # boolean property
              type
              totalTrue
              percentageTrue
              counter
            }
            inCountry{  # class reference property
              type
              counter
              pointing{
                to
                from
              }
            }
          }
        }
      }
    }
  }
}
```

##### Pagination
Pagination allows to request a certain amount of Things or Actions at one query. The arguments `_limit` and `_skip` can be combined in the query for classes of Things and Actions, where
- `_limit` is an integer with the maximum amount of returned nodes.
- `_skip` is an integer representing how many nodes should be skipped in the returned data.

``` graphql
{
  Local{
    ConvertedFetch{
      Things{
        City(_limit:10, _skip:2){
          name
          population
          coordinates
          isCapital
      }
    }
  }
}
```