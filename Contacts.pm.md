# Description
Encapsulates work with bot contacts list.

# API
#### `new(api): object`
Returns module instance.
* `api` - Telegram bot [API object](https://github.com/Robertof/perl-www-telegram-botapi).

#### `add(user_id, contact): undef`
Adds user to contact list.
* `user_id` - Telegram user id.
* `contact` - Telegram [contact object](https://core.telegram.org/bots/api#contact).

#### `fullname(user_id): string`
Returns user full name by id (first name + last name).
* `user_id` - Telegram user id.

#### `send(chat_id, user_id): undef`
Sends contact of `user_id` to chat `chat_id`. If contact of `user_id` is not defined does nothing.
* `chat_id` - Telegram user id.
* `user_id` - Telegram user id.

# Tests
No tests.