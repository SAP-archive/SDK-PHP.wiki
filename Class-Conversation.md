# Instantiation

An instance of Conversation is generated after a call to the textConverse client method.

If you need more information on how to use it, check [this page](https://github.com/RecastAI/SDK-NodeJS/wiki/Build-your-bot).

# Attributes

An instance of the Conversation class provides each of the following attributes:

| Attributes        | Type                                                |
| -----------       | :---------------------------------------------------|
| raw               | String: the raw unparsed json response              |
| uuid              | String: the universal unique id of the api call     |
| source            | String: the user input                              |
| replies           | Array[String]: all the replies                      |
| action            | Object: the action of the conversation              |
| next_actions      | Array[Object]: the next actions of the conversation |
| memory            | Object: the memory of the conversation              |
| entities          | Array[Entity]: the array of entities                |
| intents           | Array[Object]: all the matched intents              |
| conversationToken | String: the conversation token                      |
| language          | String: the language of the input                   |
| timestamp         | String: the timestamp at the end of the processing  |
| status            | String: the status of the response                  |

# Methods

## Get the first reply

| Method        | Params | Return                    |
| ------------- |:------:| :-------------------------|
| reply()       |        | String: the first reply   |

```php
$res = $client->textConverse(YOUR_TEXT);

$reply = $res->reply();
```

## Get the first next action

| Method        | Params | Return                        |
| ------------- |:------:| :---------------------------- |
| next_action() |        | String: the first next action |

```php
$res = $client->textConverse(YOUR_TEXT);

$action = $res->next_action();
```

## Join all the replies

| Method          | Params         | Return                            |
| --------------- |:--------------:| :---------------------------------|
| joinedReplies() | sep: String    | String: the replies concatenated  |

If there is no sep parameter provided, the replies will be joined with a space.

```php
$res = $client->textConverse(YOUR_TEXT);

$replyJoinedBySpace = $res->joinedReplies();

$replyJoinedByNewLine = $res->joinedReplies('\n')
```

## Get the memory

| Method          | Params         | Return                           |
| --------------- |:--------------:| :-------------------------------------|
| getMemory()     | key: String    | object: the memory of the conversation                |

If there is no key parameter provided, the entire memory is returned

```php
$res = $client->textConverse(YOUR_TEXT);

$city = $res->memory('city');

if (city->value === 'Paris') {
 // Do your code
}

```

# Static methods

The Conversation class provides three static methods

## Set the memory

setMemory(token, conversation_token, { key: { attribute: value } })

This method allows you to modify the memory of a conversation.
Please note that you can only set the value that has an existing key in the conversation on the platform.

```php
$obj = (Object) [
  'Location' => (Object) [
    'value' => 'Paris',
  ],
]
Conversation::setMemory(YOUR_TOKEN, YOUR_CONVERSATION_TOKEN, $obj)

```

## Reset the memory

resetMemory(token, conversation_token, key)

This method allows you to reset a specific field in the memory of a conversation.

```php
// Example to reset the city object in memory
Conversation::resetMemory(YOUR_TOKEN, YOUR_CONVERSATION_TOKEN, 'city')

// Example to reset the whole memory
Conversation::setMemory(YOUR_TOKEN, YOUR_CONVERSATION_TOKEN)

```

## Reset the conversation

resetConversation(token, conversation_token)

This method allows you to reset the entire conversation, from its memory to its action already done.

```php

// Reset the conversation
Conversation::resetConversation(YOUR_TOKEN, YOUR_CONVERSATION_TOKEN)


```
