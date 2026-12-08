---
name: x
description: Open and read the X (formerly Twitter) app on Android and iPhone. Use when the task involves reading posts, a profile, replies, likes or reposts, searching X, or checking trends, and to handle the sign-in screen X shows when no one is signed in.
keywords: [x, twitter, tweet, post, repost, retweet, reply, like, profile, followers, timeline, trends, search x]
platform: [android, ios]
app_package: com.twitter.android
bundle_id: com.atebits.Tweetie2
---

# X

## Opening
- Open it with `device_openApp({app: "com.twitter.android"})` on Android or `device_openApp({app: "com.atebits.Tweetie2"})` on iPhone.
- On the first launch X may ask for notification permission. Tap Don't allow.

## Signed out, there is no public feed
When no one is signed in, X opens on a welcome screen with "See what's happening" and sign-in options only:
- a Google button and an email button, both icons with no text label,
- a "Continue with Phone" button,
- a "Login with username" bar at the bottom, with Terms, Privacy Policy and Cookie Use links.

If the task needs X and you see this screen, stop and ask the person to sign in. Never pick a sign-in option or type a phone number, email, username, code or password yourself.

## Signed in
- The home timeline has two tabs at the top, For you and Following. The bottom bar holds Home, Search, notifications, messages and more. Pick tabs by label or icon description, not position.
- To search, open Search, type the query and press Enter. Results split into tabs such as Top, Latest, People and Media.
- A post shows the display name, the @handle, the time, the text and media, and a row with the reply, repost, like and view counts. Tap the post text to open it with its replies.
- A profile shows the name, @handle, bio, the Following and Followers counts, Follow, and tabs for Posts, Replies and Media. A pinned post comes first.

## Do not act for the person
- Never post, reply, repost, quote, like, bookmark, follow, block or send a message unless the task asks.
- Never start a Premium subscription. Close its offers with the X or "Not now".
- A post with a sensitive content warning: stop and ask the person before revealing it.

## Before reporting
Report each value with the @handle and the start of the post it came from, and the counts as the screen shows them (for example 12.4K).
