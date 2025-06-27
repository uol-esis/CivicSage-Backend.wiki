Filter expressions can be used to filter a similarity search for specific metadata. The original documentation for this
can be found [here](https://docs.spring.io/spring-ai/reference/api/vectordbs.html#_filter_string).

## Filter String

A filter expression is always passed to the server as a single string. If you are filtering a list of movies, this
string can look like this:

```
country == 'UK' AND year > 2020 OR genre IN ['comedy', 'documentary', 'drama']
```

This filter requires the movie to be from the United Kingdom and be made after 2020. The genre must be either
comedy, documentary, or drama.

WIP