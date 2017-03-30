# How to migrate?

This new version contains quite a few changes, as it now integrates the [Bot Connector API](https://man.recast.ai). All the tools you need to create a bot, from connecting it to channels like Messenger or Slack to leverage the information contained in your user's input, are now one *npm install* away! 🤖

The SDK now reflects the architecture of [Recast.AI](https://recast.ai), with two different clients: *request* and *connect*.

## Request

This client contains everything previously available in the **recastai** SDK.

Before, you used to instantiate it like that:
```php
<?php

require 'vendor/autoload.php';

use RecastAI\Client;

$client = new Client(YOUR_TOKEN, YOUR_LANGUAGE);
```

Now you have to do:
```php
<?php
require 'vendor/autoload.php';

use RecastAI\Client;

$request = Client::Request('YOUR_TOKEN');
```

We have also changed the name of some methods, so they are more friendly and reflect best what they do:

| Before          | Now 🚀       |
| --------------- | ------------ |
| textRequest     | analyseText  |
| fileRequest     | analyseFile  |
| textConverse    | converseText |

Check [here]() if you want more details on the **request** API, and [here]() if you're more interested in the **converse** API.

## Connect

This client is a wrapper around the [Bot Connector API](https://man.recast.ai).
It allows you to connect your bot to any channels you want, from Messenger to Slack or Kik.

For more details, see the [Receive and send messages](https://github.com/RecastAI/SDK-PHP/wiki/03--Receive-and-send-messages) page.
