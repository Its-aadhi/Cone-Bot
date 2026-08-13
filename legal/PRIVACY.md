# Privacy Policy for Cone

**Last updated: 13 August 2026**

This policy explains what data the Cone Discord application ("Cone", "the bot",
"we") collects, why, and how to have it removed.

Contact: **[YOUR CONTACT EMAIL]**
Support server: **[YOUR SUPPORT SERVER INVITE]**

---

## Summary

Cone does **not** read, store, or process the content of your messages. It
operates without Discord's Message Content, Server Members, and Presence
privileged intents, so message text is never transmitted to it in the first
place.

Cone stores the minimum data needed to provide levelling, moderation records,
and server protection — mostly numeric Discord IDs and counters.

---

## 1. What we collect

### 1.1 Server configuration

Stored when a server administrator changes a setting:

- Server (guild) ID
- Channel IDs you designate for moderation logs, level-up announcements, and
  security alerts
- Role IDs you configure as level rewards or as anti-nuke exemptions
- Your chosen feature toggles and numeric thresholds

### 1.2 Levelling data

Stored when levelling is enabled and a member sends a message:

- Server ID and user ID
- Accumulated XP total
- A count of messages that earned XP
- The timestamp of the most recent XP award

**We do not store what you wrote.** Cone receives message events without content
and records only that a message occurred, so XP can be awarded.

### 1.3 Moderation records

Stored when a moderator issues a warning via `/warn`:

- Server ID, the warned user's ID, and the issuing moderator's ID
- **The reason text typed by the moderator.** This is free-form text written by a
  human moderator and may contain whatever they choose to write.
- The timestamp

### 1.4 Security event log

Stored when the automated protection systems act on someone:

- Server ID and the affected user's ID
- The type of event (anti-nuke or heat), the action taken, and the timestamp
- A short description of what triggered it

**Important disclosure:** when Discord's AutoMod blocks a message, Discord
reports the matched term to Cone. If that triggers a punishment, Cone stores an
excerpt of **up to 40 characters** of that matched term in the security log, so
moderators can see why someone was actioned. This excerpt is the only
circumstance in which any fragment of message text is ever retained, and it
exists only for content Discord itself flagged as violating a rule the server's
administrators configured.

### 1.5 What we never collect

- The content of ordinary messages
- Direct messages between users
- Voice data
- Email addresses, IP addresses, payment information, or real-world identity
- Your presence, online status, or activity
- Attachments, images, or files

---

## 2. Why we collect it

Data is used **solely to provide the bot's features** to the server it was
collected in:

| Data | Purpose |
|---|---|
| Server configuration | Make the bot behave as your administrators configured |
| Levelling data | Calculate ranks, leaderboards, and role rewards |
| Warnings | Give moderators a history for consistent enforcement |
| Security events | Let administrators audit automated actions |

We do not use your data for advertising, profiling, or training machine learning
models. We do not sell it.

---

## 3. Who we share it with

**Nobody.** Cone's data is not sold, rented, or shared with third parties.

Data is visible to moderators and administrators **of the server it belongs to**,
through commands such as `/warnings list`, `/security log`, and `/leaderboard`.
Data is scoped per-server: one server can never see another's records.

The bot is hosted on infrastructure operated by the bot owner. Disclosure may
occur if required by law.

---

## 4. How long we keep it

- **Levelling, warnings, configuration, and security events** are kept while the
  bot remains in your server.
- **When Cone is removed from a server, all of that server's data is deleted
  automatically and immediately.** This is enforced in code, not by policy alone.
- Heat scores used by the automated moderation system exist only in memory,
  decay to zero within minutes, and are erased whenever the bot restarts.

---

## 5. Your rights and how to exercise them

**Deletion.** You may request deletion of your data at any time:

- **Remove the bot** from your server — all of that server's data is erased
  automatically.
- **Server administrators** can erase all levelling data with
  `/config reset-levels confirm:true`.
- **Moderators** can erase an individual's warnings with
  `/warnings clear user:@you`.
- **For anything else**, contact us at the address above with your Discord user
  ID. We will action deletion requests within 30 days.

**Access.** Contact us with your Discord user ID and we will tell you what is
stored about you.

**Correction.** Contact us if you believe stored data is inaccurate.

If you are in a jurisdiction granting rights under the GDPR, UK GDPR, or CCPA,
those rights are honoured through the same contact route.

---

## 6. Security

Data is stored in a database accessible only to the bot owner. Access is limited
to what is required to operate and maintain the service. No system is perfectly
secure, and we cannot guarantee absolute security.

---

## 7. Children

Cone is not directed at children. In line with Discord's Terms of Service, you
must be at least **13 years old** — or the minimum digital consent age in your
country, whichever is higher — to use Discord and therefore Cone. If we learn we
hold data from someone below that age, we will delete it.

---

## 8. Changes to this policy

We may update this policy. Material changes will be announced in the support
server, and the "Last updated" date above will change. Continued use after a
change constitutes acceptance.

---

## 9. Contact

Questions, deletion requests, or complaints:

- **Email:** [YOUR CONTACT EMAIL]
- **Support server:** [YOUR SUPPORT SERVER INVITE]
