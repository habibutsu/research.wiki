# Twilio

## Features

* MESSAGING (Send and receive global SMS, MMS and IP messages from any app, and ensure deliverability using intelligent delivery feature)
* VOICE & VIDEO

## API

https://www.twilio.com/docs/api/rest

### Messages

/2010-04-01/Accounts/{AccountSid}/Messages/{MessageSid}

Statuses:

* **accepted** - Twilio has received your API request to send a message with a Messaging Service and a From number is being dynamically selected. This is still the initial status when sending with a Messaging Service and the From parameter.
* **queued** - The API request to send a message was successful and the message is queued to be sent out. This is the initial status when you are not using a Messaging Service.
* **sending** - Twilio is in the process of dispatching your message to the nearest upstream carrier in the network.
* **sent** -The message was successfully accepted by the nearest upstream carrier.
* **receiving** - The inbound message has been received by Twilio and is currently being processed.
* **received** - On inbound messages only. The inbound message was received by one of your Twilio numbers.
* **delivered** - Twilio has received confirmation of message delivery from the upstream carrier, and, where available, the destination handset.
* **undelivered** - Twilio has received a delivery receipt indicating that the message was not delivered. This can happen for a number of reasons including carrier content filtering, availability of the destination handset, etc.
* **failed** - The message could not be sent. This can happen for various reasons including queue overflows, account suspensions and media errors (in the case of MMS). Twilio does not charge you for failed messages.

send_sms.py

```python
# Download the twilio-python library from http://twilio.com/docs/libraries
from twilio.rest import TwilioRestClient
 
# Find these values at https://twilio.com/user/account
account_sid = "ACXXXXXXXXXXXXXXXXX"
auth_token = "YYYYYYYYYYYYYYYYYY"
client = TwilioRestClient(account_sid, auth_token)
 
message = client.messages.create(to="+12316851234", from_="+15555555555",
                                     body="Hello there!")
```