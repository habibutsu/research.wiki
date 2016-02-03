# Carnival

## API

http://docs.carnival.io/docs

### Notifications

Send push notifications to segments of your users.

https://api.carnivalmobile.com/v3/notifications

```bash
curl -X POST -u BUNDLE_ID:API_KEY \
  -H "Content-type: application/json" \
  -H 'Accept: application/json' https://api.carnivalmobile.com/v3/notifications -d '{
  "notification": {
    "to": [
        { "name": "tags", "criteria": ["tag1"]},
        { "name": "custom.string.mykey", "criteria": ["tag2"]},
        { "name": "user_id", "criteria": [1234]},
        { "audience" : "55961e0741646178d0010010" }
    ],
    "payload": {
      "alert": "This is a push notification test",
      "badge": 1,
      "sound": "Default.caf",
      "any_key": "any_value" //Arbitary keys/values.
    }
  }
}'
```

### Devices

Updates a device with tags and/or custom attributes

**Examples**

```bash
# Custom Attribute - Date Type
curl -X PUT -u BUNDLE_ID:API_KEY -d '{"device":{"custom" : {"my_date" : { "value" : "2012-04-23T18:25", "type" : "date"}}}}' -H "Content-Type: application/json" -H 'Accept: application/json' https://api.carnivalmobile.com/v3/devices/DEVICE_ID
```
**Result Format**

```json
{
    "device": {
        "token": "",
        "time_zone": "Pacific/Auckland",
        "locale": "en_US",
        "tags": [
            "my amazing tag"
        ],
        "registered_at": "2015-08-28T01:45:35.309Z",
        "os_version": "8.3",
        "os_name": "iPhone OS",
        "hardware_name": "iPhone",
        "hardware_version": "iPhone6,2",
        "app_version": "2.1",
        "badge": 0,
        "group": 6,
        "id": "ABCD1234",
        "custom": {
            "my_key": {
                "value": "custom attribute value",
                "type": "string"
            }
        }
    }
}
```