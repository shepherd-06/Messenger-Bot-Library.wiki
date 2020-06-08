Basic Messaging consists of - 

1. **Echo Back** - which I say when I send a text message to a user. 
2. **Quick Reply** - Quick Reply is a message reply template.

## Echo Back

Echo back is the basic function to reply in the **text** at this moment. In the future, it may support attachment sending. 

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

## Quick Replies

Quick replies provide a way to present a set of up to **13 buttons in-conversation** that contains a title and optional image and appear prominently above the composer. You can also use quick replies to request a person's location, email address, and phone number.

When a quick reply is tapped, the buttons are dismissed, and the title of the tapped button is posted to the conversation as a message. A messages event will be sent to your webhook that contains the button title and an optional payload.

Reference: [URL](https://developers.facebook.com/docs/messenger-platform/send-messages/quick-replies/)

### How to create Quick Replies payload

Quick Replies payload creation needs two steps. In the first step, we need to create quick replies options. There has to be a minimum of 2 and a maximum of 13 buttons (options) in each quick replies. Quick Replies template needs these buttons to send in a list, so you would have to save each button's payload into a list. Quick replies have lots of constraints and all of them are given in detail below.

#### Step 1

```
from messenger_bot.template.template_quick_reply import QuickReply
q_reply = QuickReply(user_id="1234")
quick_replies_element = list()
element = q_reply.quick_reply_create(content_type="text", title_text="First Element", 
                                         payload = "custom_data_1", image_url = "https://example.com/")
quick_replies_element.append(element)
```

##### Explanation: 
quick_reply_create functions take four parameters, content_type, title_text, payload and image_url.

1. content_type = content_type declares the type of this quick_reply_element. It could be **text, user_phone_number and user_email**. 
> **text**: Sends a text button

> **user_phone_number**: Sends a button allowing the recipient to send the phone number associated with their account.

> **user_email**: Sends a button allowing the recipient to send the email associated with their account.

2. title_text = Title text is required, if the content_type is text. It has 20 characters limit. This title text is the button text.

3. payload = Required if content_type is text. The payload is a custom data set by you, which will be returned to you using **messenger_postback** to let you know about the user's reply. It has a 1000 character limit. It has to be unique for every quick_replies element. Otherwise, every option will return the same output.

4. image_url = **Optional** if title_text is not empty. URL of an image to display on the quick reply button for text quick replies. Image should be a minimum of 24px x 24px. Larger images will be automatically cropped and resized.
**Required** if the title_text is an empty string.

#### Step 2
Now, we will add the elements we have created in step 1 in the quick_reply payload. All the elements we need are stored in a list, we will pass that list along with a title in the quick_reply function.

```
from messenger_bot.template.template_quick_reply import QuickReply   
quick_reply_payload = q_reply.quick_reply(title="Title text of the quick reply", payload= quick_reply_elements)
```

##### Explanation: 
quick_reply function takes two parameter, title and payload.

1. title = Non-empty title message sent with the quick_reply elements.
2. payload = list of buttons/options that are to be displayed with quick_reply options.

#### Complete Setup
So, the complete code is given below - 

```
from messenger_bot.template.template_quick_reply import QuickReply
q_reply = QuickReply(user_id="1234")
quick_reply_elements = list()

element = q_reply.quick_reply_create(content_type="text", title_text="First Element", payload = "custom_data_1", image_url = "https://example.com/")
quick_reply_elements.append(element)

element = q_reply.quick_reply_create(content_type="text", title_text="Second Element", payload = "custom_data_2", image_url = "https://example.com/")
quick_reply_elements.append(element)                                                                               

quick_reply_payload = q_reply.quick_reply(title="Title text of the quick reply", payload= quick_reply_elements)
```

The final payload for quick_reply may look like this - 

```
{
  "recipient":{
    "id":"<PSID>"
  },
  "messaging_type": "RESPONSE",
  "message":{
    "text": "Pick a color:",
    "quick_replies":[
      {
        "content_type":"text",
        "title":"Red",
        "payload":"<POSTBACK_PAYLOAD>",
        "image_url":"http://example.com/img/red.png"
      },{
        "content_type":"text",
        "title":"Green",
        "payload":"<POSTBACK_PAYLOAD>",
        "image_url":"http://example.com/img/green.png"
      }
    ]
  }
}
``` 
