You can use the [Recast.AI](https://recast.ai) API to bring your bot to life !

Once you have created your bot on the [platform](https://recast.ai) and built your conversation flow in the 'build' tab of your bot's page, you can use this SDK to make it interact with the world.

# Usage

Start by instantiating a [Client](https://github.com/RecastAI/SDK-NodeJS/wiki/Class-Client) instance, as showed in [this page](https://github.com/RecastAI/SDK-NodeJS/wiki/Class-Client).

```php
<?php
use client\Client;

$client = new Client(YOUR_TOKEN, YOUR_LANGUAGE);
?>
```

## Converse

You can then interact with it using the textConverse method, as follows:


```php
<?php
$res = $client->textConverse(YOUR_TEXT);

$reply = $res->reply();
var_dump($reply);
?>
```

### Conversation Token

Each time you want to start a new conversation, just call textConverse without the optional conversationToken parameter. In the response, you'll receive a new conversationToken, corresponding to a fresh new conversation.

Then, you can pass it to the following textConverse calls to continue the previously started conversation and benefit from the informations already extracted.


```php
<?php
$res = $client->textConverse(YOUR_TEXT, YOUR_CONVERSATION_TOKEN);

$location = $res->getMemory('location');
?>
```

### Action

In the response you get from calling textConverse, you can access action objects as follows:


```php
<?php
$res = $client->textConverse(YOUR_TEXT);

$action = $res->action();
$actions = $res->nextActions();

if ($action && $action->done) {
?>
```

An action is a wrapper around the intent detected, and contains, along with a slug and a reply, a boolean called 'done' that you can use to check if the current action is complete or not (if there's a missing knowledge for example).

### Memory management

Each conversation has an attribute - called 'memory' - used to store the knowledges extracted from the input it receives.
For example, if your user starts the conversation by telling his name, and you need it later in the conversation, you don't need to ask it him again, it will be stored in the 'memory' object.

The Conversation class provides a lot more attributes and methods - like static methods to help you manage the memory inside your conversations - documented [here](https://github.com/RecastAI/SDK-NodeJS/wiki/Class-Conversation).

You can also start a conversation with a default memory by passing it as an optional parameter to text_converse.

## Connect

Here is a list of our starter kits, to help you connect your bot to a channel:
* [Kik](https://github.com/RecastAI/bot-kik)
* [Slack](https://github.com/RecastAI/bot-slack)
* [Messenger](https://github.com/RecastAI/bot-messenger)
* [Microsoft Bot Connector](https://github.com/RecastAI/bot-microsoft-connector)

# More

For more information, do not hesitate to dive deeper in the documentation, you'll find the full specs of each classes with attributes and methods detailed.

You can also look at the code as it is commented ;-)