Filter expressions can be used to filter a similarity search for specific metadata. The original documentation for this
can be found [here](https://docs.spring.io/spring-ai/reference/api/vectordbs.html#_filter_string). The grammar can be
found [here](https://github.com/spring-projects/spring-ai/blob/1.0.x/spring-ai-vector-store/src/main/resources/antlr4/org/springframework/ai/vectorstore/filter/antlr4/Filters.g4).

# Filter String

A filter expression is always passed to the server as a single string. If you are filtering a list of movies, this
string can look like this:

```
country == 'UK' AND year > 2020 OR genre IN ['comedy', 'documentary', 'drama']
```

This filter requires the movie to be from the United Kingdom and be made after 2020. The genre must be either
comedy, documentary, or drama.

As seen above, a filter expression consists of expressions concatenated with `AND` or `OR`. Each expression has the
name of the property to check on the left and a value on the right. Additionally, parenthesis can be used to group
expressions.

```
country == 'UK' AND (year > 2020 OR genre IN ['comedy', 'documentary', 'drama'])
```

# Metadata Keys

Expression always use a metadata key on the left to check the content of. There is a predefined set of keys allowed
here. This set is provided via the `/system/info` endpoint. Currently, the following keys are allowed.

| Metadata Key | SearchResult Field |
|--------------|--------------------|
| `file_name`  | `fileName`         |
| `file_id`    | `fileId`           |
| `title`      | `title`            |
| `url`        | `url`              |

Metadata provided as additional properties upon indexing, are returned directly at the root of the search result.
However, these keys have to be prefixed with `additional_properties.`. So, if metadata with the key `foo` has been
provided upon indexing, a filter for this property looks as follows.

```
additional_properties.foo == 'bar'
```

# Operands

| Name           | Example                              |
|----------------|--------------------------------------|
| Equals         | `foo == 'bar'`                       |
| Not Equals     | `foo != 'bar'`                       |
| Greater Than   | `foo > 42`                           |
| Less Than      | `foo < 42`                           |
| Greater Equals | `foo >= 42`                          |
| Less Equals    | `foo >= 42`                          |
| In List        | `foo IN ['bar', 'baz']`              |
| Not in List    | `foo NIN ['bar', 'baz']`             |
| Not            | `NOT (foo == 'bar' OR baz == 'qux')` |

# Data Types

Numbers are just written as numbers.

Strings have to be surrounded with single quotes (`'`).

Lists are surrounded with brackets (`[]`) and items are separated with commas (`,`).

Booleans are either `true` or `false`.
