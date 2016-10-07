An instance of the Entity class is instantiated either by the Conversation or the Response constructors.

# Attributes

Each of the following methods corresponds to a Entity attribute

| Attributes  | Description                                                   |
| ----------- |:--------------------------------------------------------------|
| name        | String: the name of the entity                                |
| raw         | String: the raw value extracted from the input                |
| confidence  | Float: the detection score between 0 and 1 excluded           |

In addition to those methods, more attributes are generated depending of the nature of the entity.
The full list can be found there: [man.recast.ai](https://man.recast.ai/#list-of-entities)

```javascript
// With the textConverse method
<?php
$res = $client->textConverse(YOUR_TEXT);

$location = $res->get('location');
var_dump($reply->raw);
?>

// With the textRequest method
<?php
$res = $client->textRequest(YOUR_TEXT);

$location = $res->get('location');
var_dump($reply->value);
?>

// With the fileRequest method
<?php
$res = $client->fileRequest(YOUR_TEXT);

$location = $res->get('location');
var_dump($reply->value);
?>
```