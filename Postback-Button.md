The postback button sends a messaging_postbacks event to your webhook with the string set in the payload property. This allows you to take arbitrary actions when the button is tapped. For example, you might display a list of products, then send the product ID in the postback to your webhook, where it can be used to query your database and return the product details as a structured message.

The postback button is supported for use with the following:

* Persistent menu
* Generic template
* Button template
* Media template
* ~~List Template~~ (Deprecated)

## How to work
postback_button requires two parameters - 
* title = Title is required. It can't be None or an empty string. It has 20 characters limit.
* payload = This data will be sent back to your webhook. 1000 character limit.

### Code Preview
```
from messenger_bot.buttons.button_generator import Button
btn = Button()
postback_button_payload = btn.create_postback_button(title="postback button", payload="a unique payload string")
print(postback_button_payload)
>>> {'type': 'postback', 'title': 'postback button', 'payload': 'a unique payload string'}
```