If you want to do functions that can't call with a command, then you must create a Rave Function. Rave Functions are modules that you can call only with callback queries. 
To tell RaveGen that a module is a Rave Function, you must write @RaveFunction decorator:

```python
from ravegen import *

@RaveGen
@RaveFunction
def funcTest(message, num):
    num = int(num)
    for _ in range(0,num):
        message += 'O'
    return message
```
You can call a Rave Function through a button with a [Rave Function query](https://github.com/ChrisChV/RaveGen-Telegram-bot-generator/wiki/RaveGen:-Menus#rave-function-queries).
