Messenger Bot Library has been designed for python3+ only. It will not support for Python2. Now, I have to state somethings before I start writing the documentation.

First of all, I have written this package in my free time because I had to write too many chatbots for the Messenger Platform. And it was tedious to write the same payloads every time. Copy/Paste is a very bad practice. Hence, I have written it. Since I am the only developer/maintainer of this project, there's bound to have some issues/errors on this project. If you face any issues and errors in production, I feel your pain and suffering brother. I am extremely sorry about it. Will you be kind enough to [open an issue about it here](https://github.com/p1r-a-t3/FB_Bot/issues/new/choose)? 

Secondly, if you want some new features, please feel free to [open a feature request](https://github.com/p1r-a-t3/FB_Bot/issues/new/choose) too. I will try to accommodate it in the package.

Finally, the logging has been handled using python's standard logging library. In addition, the log messages will print out on the terminal as well. The following information will not be logged ever. 
1. Facebook user ID. Either sender or recipient(s).
2. Your reply payload or text messages or URLs.

Only validation error messages will be logged and printed out on the terminal.

## Documentation:

To keep things simple, each and every function of this package have the same name as the Facebook Messenger platform. Each function also has the URL to the same documentation from Facebook.

1. [Utility Functions](https://github.com/p1r-a-t3/Messenger-Bot-Library/wiki/Utility-Functions):
> * [Typing On](https://github.com/p1r-a-t3/Messenger-Bot-Library/wiki/Utility-Functions#typing-on)
> * [Marked Seen](https://github.com/p1r-a-t3/Messenger-Bot-Library/wiki/Utility-Functions#marked-seen)
2. [Basic Messaging](https://github.com/p1r-a-t3/Messenger-Bot-Library/wiki/Basic-Messaging):
> * [Echo Back](https://github.com/p1r-a-t3/Messenger-Bot-Library/wiki/Basic-Messaging#echo-back)
3. Templates:
> * [Button Template](https://github.com/p1r-a-t3/Messenger-Bot-Library/wiki/Button-Template)
> * [Generic Template](https://github.com/p1r-a-t3/Messenger-Bot-Library/wiki/Generic-Template)
> * [Quick Reply Template](https://github.com/p1r-a-t3/Messenger-Bot-Library/wiki/Quick-Reply-Template)
> * ~~List Template~~ (Deprecated)
4. Buttons:
> * [Postback Button](https://github.com/p1r-a-t3/Messenger-Bot-Library/wiki/Postback-Button)
> * [URL Button](https://github.com/p1r-a-t3/Messenger-Bot-Library/wiki/URL-Button)
> * [Call Button](https://github.com/p1r-a-t3/Messenger-Bot-Library/wiki/Call-Button)