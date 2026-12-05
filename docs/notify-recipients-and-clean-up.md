---
title: Notify recipients and clean up
weight: 30
description: Choose how people hear about new messages, and schedule the removal of trashed conversations and their files.
doc_type: how-to
---

You end up with new messages announced the way you choose, and with old trash removed on a schedule, including any files your site attached.

## Before you start

- `filagora/filagora-messages` installed.
- Your scheduler running.

## Steps

1. Decide who sends the notification. By default a new message is emailed to its recipients. To notify through your own channels, such as a bell or push, switch the email off in `config/filagora-messages.php`:

   ```php
   'mail' => ['enabled' => false],
   ```

2. Listen for the event. `MessageReceived` carries the message and the people it is for: everyone in the conversation except the sender, and only those who have not removed it:

   ```php
   use Filagora\Messages\Events\MessageReceived;
   use Illuminate\Support\Facades\Event;

   Event::listen(MessageReceived::class, function (MessageReceived $event) {
       // notify the people the message is for
   });
   ```

   Ask the notifications package's `canDeliver()` first, if you use it, so people's choices are respected.

3. Schedule the clean-up of trash:

   ```php
   Schedule::command('filagora:messages:purge-trashed')->daily();
   ```

   It removes copies trashed more than `trash.retention_days` ago, then conversations nobody keeps. Add `--days=` to override the window for one run, and `--dry-run` to see what would be removed first.

4. Remove what you attached. Just before a conversation that every participant has removed is deleted, `ConversationsPurging` fires, so you can delete uploaded files or search entries you attached to it:

   ```php
   use Filagora\Messages\Events\ConversationsPurging;

   Event::listen(ConversationsPurging::class, function (ConversationsPurging $event) {
       // remove what your site attached to these conversations
   });
   ```

5. Link attachments if forums was installed after messages. Run this once:

   ```bash
   php artisan filagora:messages:link-attachments
   ```

## Check it worked

Send a message and see your listener run, or the email arrive. Run `php artisan filagora:messages:purge-trashed --dry-run` and read what it would remove.

## Related

- [Send and read private messages](/docs/packages/messages/send-and-read-private-messages/)
- [Messages package reference](/docs/packages/messages/)
