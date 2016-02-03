# Dweet

## API

### POST /dweet/for/{thing}

Create a dweet for a thing

```json
{
  "this": "succeeded",
  "by": "dweeting",
  "the": "dweet",
  "with": {
    "thing": "ololo",
    "created": "2016-02-03T19:26:39.499Z",
    "content": {
      "this": {
        "key": "value2"
      }
    }
  }
}
```

### GET /get/dweets/for/{thing}

Read all of the saved dweets (up to last 500) for a thing.

```json
{
  "this": "succeeded",
  "by": "getting",
  "the": "dweets",
  "with": [
    {
      "thing": "ololo",
      "created": "2016-02-03T19:26:39.499Z",
      "content": {
        "this": {
          "key": "value2"
        }
      }
    },
    {
      "thing": "ololo",
      "created": "2016-02-03T19:26:37.343Z",
      "content": {
        "this": {
          "key": "value1"
        }
      }
    }
  ]
}
```