Message templates offer a way for you to offer a richer in-conversation experience than standard text messages by integrating buttons, images, lists, and more alongside text a single message. Templates can be used for many purposes, such as displaying product information, asking the message recipient to choose from a pre-determined set of options, and showing search results.

# Button Template

The button template allows you to send a structured message that includes text and buttons. The button template sends a text message with up to **three attached buttons**. This template is useful for offering the message recipient options to choose from, such as pre-determined responses to a question, or actions to take.
Reference: [Check here](https://developers.facebook.com/docs/messenger-platform/reference/templates/button)

## How to work with Button Template

Button template has the option to add any of the [available buttons](https://developers.facebook.com/docs/messenger-platform/send-messages/buttons) as options. However, currently, this package supports three buttons only. They are URL Button, Postback Button, and Call Button. This example will not show the detailed structure of how to implement a button. There is a separate section on button implementation here.

```
from messenger_bot.template.template_button import ButtonTemplate
btn_template = ButtonTemplate(facebook_user_id="1234")
buttons = [{'webview_height_ratio': 'full', 'url': 'https://google.com', 'title': 'URL Button', 'type': 'web_url'}, {'webview_height_ratio': 'full', 'url': 'https://facebook.com', 'title': 'URL Button 2', 'type': 'web_url'}]

btn_template_payload = btn_template.button_template(title_text="Hello World", buttons=buttons)
```

I did not show the how to create an URL button here. I just simply generate one. Button Template is the easiest one and it comes handy very often.

### Parameter restriction

* **title** = Title can't be None or an empty string. It supports UTF-8-encoded text of up to 640 characters. The Text will appear above the buttons.

* **buttons** = Minimum 1 and maximum of 3 buttons are supported. 