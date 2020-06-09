The URL Button opens a web page in the Messenger webview. This allows you to enrich the conversation with a web-based experience, where you have the full development flexibility of the web. For example, you might display a product summary in-conversation, then use the URL button to open the full product page on your website.

## Supported Usage
The URL button is supported for use with the following:

1. Persistent menu
2. Generic template
3. Button template
4. Media template
5. ~~List Template~~ ([List Template was deprecated on July 29, 2019](https://developers.facebook.com/docs/messenger-platform/send-messages/template/list/))

Moreover, a URL button payload is similar to default_action mentioned in Generic Template. The only difference between these two payloads are, URL button has a title while the default_action payload doesn't have one. So, I used the same function for both cases. You would have to check this out. 

### Domain Whitelisting
To display a webpage with the Messenger Extensions SDK enabled in the Messenger webview you must whitelist the domain, including sub-domain, in the whitelisted_domains property of your bot's Messenger Profile. This ensures that only **trusted domains** have access to user information available via SDK functions.

For more information on whitelisting domains, see the [whitelisted_domains reference](https://developers.facebook.com/docs/messenger-platform/reference/messenger-profile-api/domain-whitelisting)

## How to use it

### Parameters 

```
create_url_button(self, title: str, 
                        url: str,
                        webview_height_ratio: str = "full",
                        messenger_extensions: bool = False,
                        fallback_url: str = '',
                        webview_share_button: str = 'hide',
                        is_default_action: bool = False)
```

* title = title of the button. It has a 20 characters limit.
* URL = This URL is opened in a mobile browser when the button is tapped. **Must use HTTPS protocol** if messenger_extensions is true
* webview_height_ratio (Optional) = Height of the Webview. Valid values: compact, tall, full. Defaults to full.
* messenger_extension (Optional) =  Must be true if using Messenger Extensions.
* fallback_url (Optional) = The URL to use on clients that don't support Messenger Extensions. If this is not defined, the URL will be used as the fallback. It may only be specified **if messenger_extensions is true**.
* webview_share_button (Optional) = Set to hide to disable the share button in the Webview (for sensitive info). This does not affect any shares initiated by the developer using Extensions.
* is_default_action = Defaults to False. Use this option if you are creating a default_action dictionary for a template. If is_default_action is set to True, title will be set to an empty string.

### Implementation

#### Creating a basic URL button

```
from messenger_bot.buttons.button_generator import Button
btn = Button()
basic_url_button_payload = btn.create_url_button(title="basic url button", url = "http://example.com")
print(basic_url_button_payload)
>>> {'title': 'basic url button', 'type': 'web_url', 'url': 'http://example.com', 'webview_height_ratio': 'full'}
```

#### Creating a URL button with messenger_extension is set True
if the messenger_extension is set True, then this button will try to open the URL in Messenger-webview. Messenger requires the URL to be in HTTPS format. Moreover, messenger extension also requires a fallback_url. This fallback URL has to be added in domain_whitelist. The details on how to add URL on domain-whitelist are given above.

```
from messenger_bot.buttons.button_generator import Button
btn = Button()
messenger_extension_payload = btn.create_url_button(title="messenger_extension_btn", url = "https://images.google.com", fallback_url = "https://google.com")
print(messenger_extension_payload)
>>> {'title': 'messenger_extension_btn', 'type': 'web_url', 'url': 'https://images.google.com', 'webview_height_ratio': 'full'}
```

#### Creating a default_action button
Default action option is used in templates mostly

```
from messenger_bot.buttons.button_generator import Button
btn = Button()
default_action_payload = btn.create_url_button(title="default_action", url = "https://google.com", is_default_action=True)
print(default_action_payload)                                                                                      >>> {'type': 'web_url', 'url': 'https://google.com', 'webview_height_ratio': 'full'}
```

The title has been omitted in default_action payload. The default action also supports messenger extension. The payload is similar to above, except title is not required.