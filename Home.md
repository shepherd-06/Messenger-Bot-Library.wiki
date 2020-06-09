```
██████   █████  ███████ ███████ ███    ███ ███████ ███    ██ ████████ 
██   ██ ██   ██ ██      ██      ████  ████ ██      ████   ██    ██    
██████  ███████ ███████ █████   ██ ████ ██ █████   ██ ██  ██    ██    
██   ██ ██   ██      ██ ██      ██  ██  ██ ██      ██  ██ ██    ██    
██████  ██   ██ ███████ ███████ ██      ██ ███████ ██   ████    ██    
                                                                                                                                         
```

# Messenger Bot Library

Messenger Bot Library (formerly known as bizarro) is a python library for Facebook Messenger Bot. Its basic task is to help developers creating payloads for Facebook Messenger Bot.
Facebook has different templates and buttons for its Messenger Platform. However, it's extremely tedious to write payload every time. This library is here to help you build a bot without worrying about the payload. All you need to do is send the necessary inputs and this library will return the appropriate payload for you.


## How to Install

It's a PyPI package (**https://pypi.org/project/bizarro/**). So

`pip install bizarro`

## Current support

Right now, bizarro has support for the following 

1) [Echo Back (Simple text reply)](https://github.com/p1r-a-t3/Messenger-Bot-Library/wiki/Basic-Messaging#echo-back)
2) [Typing On](https://github.com/p1r-a-t3/Messenger-Bot-Library/wiki/Utility-Functions#typing-on)
3) [Marked Seen](https://github.com/p1r-a-t3/Messenger-Bot-Library/wiki/Utility-Functions#marked-seen)
4) Button
    1) [Postback Button](https://github.com/p1r-a-t3/Messenger-Bot-Library/wiki/Postback-Button)
    2) [URL Button](https://github.com/p1r-a-t3/Messenger-Bot-Library/wiki/URL-Button)
    3) [Call Button](https://github.com/p1r-a-t3/Messenger-Bot-Library/wiki/Call-Button)
5) Template
    1) [Button Template](https://github.com/p1r-a-t3/Messenger-Bot-Library/wiki/Button-Template)
    2) [Generic Template](https://github.com/p1r-a-t3/Messenger-Bot-Library/wiki/Generic-Template)
    3) [Quick Reply Template](https://github.com/p1r-a-t3/Messenger-Bot-Library/wiki/Quick-Reply-Template)
    4) ~~List Template~~ ([List Template was deprecated on July 29, 2019](https://developers.facebook.com/docs/messenger-platform/send-messages/template/list/))

Attachment sending is not enabled in any other buttons or template right now. They will be rolled out in upcoming versions.

## Future Support

There is **no ETA** when these functions will be available! 

1. Template
> * Media Template
> * Receipt Template
> * Airline Boarding Pass Template
> * Airline Check-in Template
> * Airline Itenary Template
> * Airline Update Template

2. Button
> * Log In Button
> * Log Out Button