The Call Button can be used to initiate a phone call. This button can be used with the Button and Generic Templates. The call button dials a phone number when tapped. The phone number should be in the format +<COUNTRY_CODE><PHONE_NUMBER>, e.g. +15105559999.

The call button is supported for use with the following:

* Generic template
* Button template
* Media template
* ~~List template~~ (Deprecated)

## How to use it

### Parameters
create_call_button takes two parameters - 
* title = Title is required. It can't be None or an empty string. It also has a 20 characters limit.
* phone_number = Phone number must be in this format, +<COUNTRY_CODE><PHONE_NUMBER>, e.g. +15105559999. Phone number is validated with [phonenumbers python library](https://pypi.org/project/phonenumbers/)

### Code Preview
```
from messenger_bot.buttons.button_generator import Button
btn = Button()
call_button_payload = btn.create_call_button(title="call me", phone_number="+15105559999") 
print(call_button_payload) 
{'type': 'phone_number', 'title': 'call me', 'payload': '+15105559999'}
```

