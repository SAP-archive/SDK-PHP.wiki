You can use the [Recast.AI](https://recast.ai) API to analyse your text or your audio file, and extract useful informations from it.

# Usage

Start by instantiating a [Client](https://github.com/RecastAI/SDK-PHP/wiki/Class-Client) instance, as showed on [this page](https://github.com/RecastAI/SDK-PHP/wiki/Class-Client).

```php
<?php
require './vendor/recastai/sdk-php/src/client.php';

$client = new client\Client(YOUR_TOKEN, YOUR_LANGUAGE);
?>
```

## Text analyse

Use the textRequest method of the client, and after a call to our API, we will return to you a [Response](https://github.com/RecastAI/SDK-PHP/wiki/Class-Response) object containing the enriched entities extracted from your text, the intents detected and some more useful informations (a comprehensive list can be found [here](https://github.com/RecastAI/SDK-PHP/wiki/Class-Response)).

Please note that the length of the text is limited to 256 chars by call.

```php
<?php
$res = $client->textRequest(YOUR_TEXT);

$intent = $res->intent();
$location = $res->all('location');
?>
```

## Audio analyse

Use the fileRequest method of the client, and after a call to our API, we will return to you a [Response](https://github.com/RecastAI/SDK-PHP/wiki/Class-Response) object containing the enriched entities extracted from your audio file, the intents detected and some more useful informations (a comprehensive list can be found [here](https://github.com/RecastAI/SDK-PHP/wiki/Class-Response)).

Please note that the length of the audio is limited to 10 seconds by call.

```php
<?php
$res = $client->fileRequest(YOUR_FILE);

$intent = $res->intent();
$location = $res->all('location');
?>
```

# More

For more information, do not hesitate to dive deeper in the documentation, you'll find the full specs of each classes with attributes and methods detailed.
You can also look at the code as it is commented ;-)