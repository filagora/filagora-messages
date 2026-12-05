---
title: Send and read private messages
weight: 10
description: Send, reply to and open private conversations, and manage a person's mailbox, from your own pages.
doc_type: how-to
---

You end up with pages of your own that send private messages, show a person's conversations and manage their folders, with refusals handled cleanly.

## Before you start

- `filagora/filagora-messages` installed, with its migrations run or adopted.
- Signed-in users. Each method takes the person acting as an `Authenticatable`.

## Steps

1. Send a message to one or more people, which starts a conversation:

   ```php
   use Filagora\Messages\Services\Messages;

   $messages = app(Messages::class);

   $conversation = $messages->send($sender, [$recipient], 'Subject', 'Body in **markdown**');
   ```

2. Reply to a conversation:

   ```php
   $message = $messages->reply($recipient, $conversation, 'Thanks');
   ```

3. Open a conversation for a person, which marks their copy read:

   ```php
   $messages->open($recipient, $conversation);
   ```

4. Handle a refusal. Anything the package will not do throws `MessageRefused` with a `reason`, and `blocked` names the recipients who may not be messaged:

   ```php
   use Filagora\Messages\Exceptions\MessageRefused;

   try {
       $messages->send($sender, $recipients, $subject, $body);
   } catch (MessageRefused $e) {
       return back()->withErrors(['recipients' => __('messages.refused.'.$e->reason->value)]);
   }
   ```

   The reasons include `no_recipients`, `too_many_recipients`, `not_allowed`, `not_a_participant`, `empty_body` and `empty_subject`. A new conversation may go to at most `limits.recipients` people: 10 by default, and `0` for no limit.

5. Manage the mailbox with `Mailbox`:

   ```php
   use Filagora\Messages\Services\Mailbox;

   $mailbox = app(Mailbox::class);

   $mailbox->unreadCount($user);
   $mailbox->trash($user, [$conversation->id]);
   $mailbox->restore($user, [$conversation->id]);
   $mailbox->createFolder($user, 'Projects');
   $mailbox->move($user, [$conversation->id], $folder);
   ```

   `markRead()`, `markUnread()`, `delete()` and `emptyTrash()` are there too. Each takes the person and a list of conversation ids.

## Check it worked

The recipient's mailbox shows the conversation as unread, `unreadCount()` goes up by one, and opening it marks it read. Trashing moves it to the Trash folder and restoring brings it back.

## Related

- [Decide who may message whom](/docs/packages/messages/decide-who-may-message-whom/)
- [Notify recipients and clean up](/docs/packages/messages/notify-recipients-and-clean-up/)
- [Messages package reference](/docs/packages/messages/)
