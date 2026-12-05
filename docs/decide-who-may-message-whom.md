---
title: Decide who may message whom
weight: 20
description: Apply your site's rules to private messages, and let people ignore each other.
doc_type: how-to
---

You end up with private messages that follow your rules, such as members who switched messages off or suspended accounts, and with ignore lists that block messages both ways.

## Before you start

- `filagora/filagora-messages` installed.
- A package or application with a service provider.

## Steps

1. Implement `MessagingPolicy` with your rules. The default allows everyone:

   ```php
   use Filagora\Messages\Contracts\MessagingPolicy;
   use Illuminate\Contracts\Auth\Authenticatable;

   final class SiteMessagingPolicy implements MessagingPolicy
   {
       public function canMessage(Authenticatable $sender, Authenticatable $recipient): bool
       {
           return $recipient->accepts_messages && ! $recipient->is_suspended;
       }
   }
   ```

2. Bind it in your service provider:

   ```php
   use Filagora\Messages\Contracts\MessagingPolicy;

   $this->app->bind(MessagingPolicy::class, SiteMessagingPolicy::class);
   ```

   A send or reply that your policy refuses throws `MessageRefused` with the reason `not_allowed`, and `blocked` names the recipients concerned.

3. Let people ignore each other with `IgnoredUsers`:

   ```php
   use Filagora\Messages\Services\IgnoredUsers;

   $ignored = app(IgnoredUsers::class);

   $ignored->ignore($me, $them);
   $ignored->unignore($me, $them);
   ```

   When either person ignores the other, private messages between them are blocked both ways. This is checked on every send and reply, and messages already in a mailbox stay readable. `isIgnoring()` and `isIgnoredBy()` answer for one direction, and `isBlockedBetween()` for either.

4. Leave blocked people out of your recipient search:

   ```php
   $excluded = app(IgnoredUsers::class)->blockedIdsFor($me);

   $candidates = \App\Models\User::query()->whereNotIn('id', $excluded)->where('name', 'like', "%{$term}%")->get();
   ```

5. React to a change if you need to. `UserIgnored` and `UserUnignored` fire when a list changes.

## Check it worked

Sending to someone who ignores you throws `MessageRefused` and nothing is delivered. After they unignore you, the same send goes through.

## Related

- [Send and read private messages](/docs/packages/messages/send-and-read-private-messages/)
- [Messages package reference](/docs/packages/messages/)
