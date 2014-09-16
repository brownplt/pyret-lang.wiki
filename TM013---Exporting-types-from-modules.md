
# Provide Format

```pyret
provide {
  id [:: Foo]: other-id, # export internal other-id as external id with (with type Foo)
  [public] data List<A>: List<A>, # public is implicit, and means variants are exposed
  private data SecretList<A>: List<A>, # private hides variants
  [public] type Foo: Number, # expose alias, implicit behaviour
  private type SecretFoo: Number, # hide what SecretFoo is
}
```

# File Format (JSON)

## Exported object:
```json
{
  "values": {
    "identifier": { // Type object

    }
  },
  "datatypes": {
    "List": { // Datatype object
      "params": [], // List of parameter objects
      "variants": {
        "link": {
          "type": "variant",
          "fields": [], // List of type members
          "with-fields": [] // List of type members
        },
        "empty": {
          "type": "singleton-variant",
          "with-fields": [] // List of type members
        }
      },
      "fields": [] // List of type members
    },
  },
  "aliases": {
    "aliasName": {
      "params": [],

    }
  }
}
```

## Types:

```json
{ // t-name
  "type": "t-name",
  "module-name": "string",
  "id": { // Name object

  }
}
```

```json
{ // t-var
  "type": "t-var",
  "id": { // Name object

  }
}
```

```json
{ // t-arrow
  "type": "t-arrow",
  "args": [] // List of type objects
  "ret": { // Type object

  }
}
```

```json
{ // t-app
  "type": "t-arrow",
  "onto": { // Type object (should be t-name)

  }
  "args": [] // Non-empty list of type objects
  "ret": { // Type object

  }
}
```

```json
{ // t-top
  "type": "t-top"
}
```

```json
{ // t-bot
  "type": "t-bot"
}
```

```json
{ // t-record
  "type": "t-record",
  "fields": [] // List of type members
}
```

```json
{ // t-forall
  "type": "t-forall",
  "fields": [], // List of type variables
  "onto": { // Type object

  }
}
```

## Type variables:

```json
{
  "id": { // Name object

  },
  "upperBound": { // Type object

  },
  "variance": "string" // Should be a string representing the variance
}
```

## Type members:

```json
{
  "fieldName": "string",
  "typ": { // Type object

  }
}
```
