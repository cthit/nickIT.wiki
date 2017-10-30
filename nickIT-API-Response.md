## Endpoints

### /search/nick/\<query\> - (GET)

#### Query
```
[
  "string",
  "string",
  ...
]
```

#### Response
```
{
  "nick_list": [
    {
      "nick": "string",
      "uid": "string"
    },
    ...
  ]
}
```
----
### /stats/\<query\> - (GET)

#### Query
The query consists of a list of `uid`s.
```
[
  "string",
  "string",
  ...
]
```

#### Response
```
{
  "errors": ["string"],
  "stats": {
      "total_people": integer,
      "nuts": integer,
      "legumes": integer,
      "vegetarian": integer,
      "vegan": integer,
      "lactose": integer,
      "other": integer,
      "undefined": integer,
      ...
    },
  "allergies": [
    {
      "nick": "string",
      "uid": "string",
      "allergies": [
        "string",
        "string",
        ...
      ]
    },
    ...
  ]
}
```