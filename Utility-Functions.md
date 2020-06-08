# Utility Functions

In this package, Utility functions are those which uses as helping hand. There are two primary functions, **Typing on** and **Marked seen**. Now, these functions create a payload. I did not want to send the payload by myself since Messenger Platform as different API versions and everyone uses a different one.

## Typing On
Typing on creates a typing-on indicator on the messenger platform. The function takes the waiting period as a parameter. However, if any messages are sent in between the waiting timeframe, the typing-on icon will disappear. The typing-on indicator will stay on hovering for 30 seconds max. 

[Reference] is here. (https://developers.facebook.com/docs/messenger-platform/send-messages/sender-actions)

### How to create a payload for **Typing On**:

```
from messenger_bot.utility.util import MessengerUtility
utility = MessengerUtility()
typing_on_payload = utility.typing_on(user_id="1234", waiting_period=2)
```

Here user_id is Facebook user's ID. T**his user ID is unique** to each page and can only be obtained when a user chats with the bot. By default, the **waiting period is given 1.5 seconds**.


Now, I just have to send the _typing_on_payload_ to the messenger platform using Facebook's Graph API URL and Page Access Token.

## Marked Seen

Marked Seen functions marked the last message as seen so that the user does not feel ignored.

[Reference] is here. (https://developers.facebook.com/docs/messenger-platform/send-messages/sender-actions)

### How to create a payload for **Marked Seen**:

```
from messenger_bot.utility.util import MessengerUtility
utility = MessengerUtility()
marked_seen_payload = utility.marked_seen(user_id="1234")
```

## Miscellaneous Functions

There are some miscellaneous helping functions stored in the MessengerUtility class. They are for URL verification and HTTPS URL verification. The difference between these two functions is, URL Verification verifies both HTTP and HTTPS URL while the HTTPS URL verification function only verifies HTTPS URL. The result comes in boolean format.

 ```
from messenger_bot.utility.util import MessengerUtility
utility = MessengerUtility()
url_validate = utility.url_validation("http://example.com")
https_url_validate = utility.https_url_validation("https://example.com")
```

