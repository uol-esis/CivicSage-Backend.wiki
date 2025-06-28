Filter expressions can be used to filter a similarity search for specific metadata. The original documentation for this
can be found [here](https://docs.spring.io/spring-ai/reference/api/vectordbs.html#_filter_string). The grammar can be found [here](https://github.com/spring-projects/spring-ai/blob/1.0.x/spring-ai-vector-store/src/main/resources/antlr4/org/springframework/ai/vectorstore/filter/antlr4/Filters.g4).

# Filter String

A filter expression is always passed to the server as a single string. If you are filtering a list of movies, this
string can look like this:

```
country == 'UK' AND year > 2020 OR genre IN ['comedy', 'documentary', 'drama']
```

This filter requires the movie to be from the United Kingdom and be made after 2020. The genre must be either
comedy, documentary, or drama.

As seen above, a filter expression consists of checks concatenated with `AND` or `OR`. Each of the checks has the name of the property to check on the left and a value on the right. Additionally, parenthesis can be used to group expressions.

```
country == 'UK' AND year > 2020 OR (genre IN ['comedy', 'documentary', 'drama'])
```

# Metadata Keys



# Operands

WIP