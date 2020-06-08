Basic Messaging basically consists of - 

1. **Echo Back** - which I say when I send a text message to a user. 
2. **Quick Reply** - Quick Reply is a message reply template.

## Echo Back

Echo back is the basic function to reply in the **text** at this moment. In future, it may support attachment sending. 

### How to work with it

```
from messenger_bot.utility.util import MessengerUtility
utility = MessengerUtility()
basic_text_payload = utility.basic_text_reply_payload(user_id="1234", message="Hello World")
```

Function parameters constraints:

1. user_id:
2. message: message can't be None or contain more 2000 characters. Then the basic_text_reply_payload function will return None. 

A generic echo back payload would look like this - 

```
{
  'recipient': 
    {
     'id': '1234'
    }, 
    'message': 
    { 
      'text': 'Hello World'
    }
}
```

