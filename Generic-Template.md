Message templates offer a way for you to offer a richer in-conversation experience than standard text messages by integrating buttons, images, lists, and more alongside text a single message. Templates can be used for many purposes, such as displaying product information, asking the message recipient to choose from a pre-determined set of options, and showing search results.

# Generic Template
The generic template is a simple structured message that includes a title, subtitle, image, and up to three buttons. You may also specify a default_action object that sets a URL that will be opened in the Messenger webview when the template is tapped.

## How to work with Generic Template

Generic Template payload creation is a little tricky and it can be broken down into two steps. Before I explain the steps, I am gonna state the reason behind it. A generic template can be 1 - 13 elements horizontally scrollable list. There would 1 - 10 tiles on the screen. Each tile would need a title, subtitle, a picture (optional), 1 - 3 buttons (optional). Every element (tile) of a generic template could be different. However, it's recommended that they have similar UI to provide symmetry to a user. 

### Steps
1. Create a Generic Template Element - In this step, we are going to create the tiles/elements of the generic template. A maximum of 10 elements is supported. This means this step can repeat 10 times.
2. Create the Generic Template Payload - In this step, we will create the original payload. We would need to store the elements created in the previous step on a list. 

### Code Preview
Code preview is broken in those steps for easier implementation details.

#### Step 1

```
from messenger_bot.template.template_generic import GenericTemplate
gen_template = GenericTemplate(facebook_user_id='1234')

buttons = [{'url': 'https://google.com', 'type': 'web_url', 'title': 'URL Button', 'webview_height_ratio': 'full'}, {'url': 'https://facebook.com', 'type': 'web_url', 'title': 'URL Button 2', 'webview_height_ratio': 'full'}]
elements = list()

element_1 = gen_template.create_single_generic_elements(title = "Element 1", subtitle = "Subtitle 1", buttons = buttons)
element_2 = gen_template.create_single_generic_elements(title = "Element 2", subtitle = "Subtitle 2", buttons = buttons)

elements.append(element_1)
elements.append(element_2)
```

I have added two elements on the elements list and I have omitted the button creation steps from here for simplicity. There are some optional parameters available for a generic template element as well. 

#### Parameter Details

* title = Title can't be None or an empty string. A maximum of 80 characters is supported. 
* subtitle (Optional) = A maximum of 80 characters is supported.
* image_url (Optional) = Image will be shown on the banner on top of the title text. 
* default_action (Optional) = The default action executed when the template is tapped. Accepts the same properties as the URL button except for a title.
* buttons (Optional) = An array of buttons to append to the template. A maximum of 3 buttons per element is supported. Currently, this package supports three types of buttons, URL button, Postback button, and Call button.

#### Step 2

```
generic_template_payload = gen_template.generic_template(elements=elements)
```

Pretty much that's the only thing left to do on Step 2. However, there are some more options available on this step. 

#### Parameter Details

* elements = An array of element objects that describe instances of the generic template to be sent. Specifying multiple elements will send a horizontally scrollable carousel of templates. A maximum of 10 elements is supported.
* image_aspect_ratio (Optional) = The aspect ratio used to render images specified by element.image_url. Must be horizontal (1.91:1) or square (1:1). Defaults to horizontal. By default, horizontal aspect ration has been setup.
* ~~shareable (Optional) = By default, this has been set to False. This option has been deprecated. It won't be added on the payload of the template.~~

#### Complete Code

```
from messenger_bot.template.template_generic import GenericTemplate
gen_template = GenericTemplate(facebook_user_id='1234')

buttons = [{'url': 'https://google.com', 'type': 'web_url', 'title': 'URL Button', 'webview_height_ratio': 'full'}, {'url': 'https://facebook.com', 'type': 'web_url', 'title': 'URL Button 2', 'webview_height_ratio': 'full'}]
elements = list()

element_1 = gen_template.create_single_generic_elements(title = "Element 1", subtitle = "Subtitle 1", buttons = buttons)
element_2 = gen_template.create_single_generic_elements(title = "Element 2", subtitle = "Subtitle 2", buttons = buttons)

elements.append(element_1)
elements.append(element_2)

generic_template_payload = gen_template.generic_template(elements=elements)
```


