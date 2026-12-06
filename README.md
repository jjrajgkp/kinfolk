# Kinfolk

A responsive family and friends messaging MVP, built with plain HTML, CSS and JavaScript. Open `index.html` in a browser or serve this folder with any static file server.

## Included

- Responsive conversation dashboard with seeded sample conversations and a mobile conversation drawer.
- Local conversation search, private chat creation from the sample contact list, group creation, and adding group members.
- Message sending, replies, reactions, deletion of your own messages, pin and mute controls, invite link copying, and light/dark themes.
- Conversation state and theme preference persist in browser `localStorage`; a service worker caches the app shell for offline opening.

## Current scope

This is a front-end MVP. It does not provide real account registration, secure authentication, shared multi-user synchronization, server-enforced group roles, push delivery, or file storage. Those require a backend. The sample people and messages are local demo data. Do not use this prototype for private or sensitive communication.

## Production path

Use one backend such as Supabase or Firebase for authentication, relational/document data, realtime updates, and private media storage. Enforce membership and administrator permissions in database policies or server functions. Before deployment, add tested authorization rules, rate limits, account recovery, backups, error monitoring, and HTTPS hosting. The current service worker only caches the static app shell; add an offline message queue and sync policy for offline writes.
