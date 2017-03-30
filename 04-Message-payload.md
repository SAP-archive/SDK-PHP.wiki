This page references all the messages formats you can send with the Connect API.

Buttons can either be:
* **postback**: the basic type, once the button is tapped, the value is sent as a payload incoming message.
* **web_url**: when this button is tapped, the Url in the value field is loaded.
* **phone_number**: when this button is tapped, the phone number in the value field is called

You can find more information [here](https://man.recast.ai).

## Text message:

```php
<?php
(object)[
  "type" => "text",
  "content" => "MY_TEXT"
]
```

## Quick Replies:

```php
<?php
(object)[
  "type" => "quickReplies",
  "content" => (object)[
    "title" => "TITLE",
    "buttons" => [
      (object)[
        "title" => "BUTTON_TITLE",
        "value" => "BUTTON_VALUE"
      ]
    ]
  ]
]
```

## Cards:

```php
<?php
(object)[
  "type" => "card",
  "content" => (object)[
    "title" => "CARD_TITLE",
    "subtitle" => "CARD_SUBTITLE",
    "imageUrl" => "IMAGE_URL",
    "buttons" => [
      (object)[
        "title" => "BUTTON_TITLE",
        "type" => "BUTTON_TYPE", // See Facebook Messenger button formats
        "value" => "BUTTON_VALUE"
      ]
    ]
  ]
]
```

## Pictures:

```php
<?php
(object)[
  "type" => "picture",
  "content" => "IMAGE_URL"
]
```

## Videos:

```php
<?php
(object)[
  "type" => "video",
  "content" => "VIDEO_URL"
]
```
