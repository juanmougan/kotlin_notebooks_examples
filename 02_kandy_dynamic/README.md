# Example 2: Kandy and a REST API

This example demonstrate how to use the [Ktor HTTP Client](https://github.com/Kotlin/kotlin-notebook-integrations/blob/master/integrations/http-util/README.md) to get data from a REST API, then use Kandy to plot something.

## Sanity check

Might be clever to test if the API is alive

```shell
curl http://universities.hipolabs.com/search\?country\=argentina\&name\=jujuy | jq . 
```

## Resources used

Get the data from a REST endpoint: https://blog.jetbrains.com/idea/2025/04/how-to-use-kotlin-notebooks-for-productive-development/


### TODO next investigate this GEO stuff: https://kotlin.github.io/kandy/examples.html#examples-geo
