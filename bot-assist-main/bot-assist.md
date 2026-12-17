---
description: Discord bot for managing LSPD staff roles.
---

# Bot-Assist

Bot-Assist assigns roles to LSPD staff members on the organization's Discord server.

### Purpose

The bot simplifies server access management. Staff members receive roles that correspond to their status or department.

### What the bot does

* Assigns roles to members of the LSPD Discord server.
* Helps keep the role structure up to date.
* Reduces the amount of manual work required from administrators.

### Commands

#### `/clear`

Clears messages in the current channel. Specify how many messages to delete — from `1` to `500`.

{% hint style="warning" %}
Before running the command, make sure you are clearing the correct channel.
{% endhint %}

#### `/settings`

Opens the interactive server settings panel. Use it to configure how Bot-Assist works on your Discord server.

#### `/setup`

Opens the initial Bot-Assist setup window. Use it to configure the bot and roles on your Discord server.

#### `/rr`

Removes the specified roles from a selected user. Use this command to remove one or more roles that should no longer be assigned to the member.

#### `/rr_ban`

Blocks a selected user from submitting applications for roles. Use this command to prevent a member from submitting role requests through Bot-Assist.

#### `/rr_unban`

Lifts the selected user's block on submitting role applications. After the restriction is lifted, the user can submit role requests through Bot-Assist again.

### Who this documentation is for

This documentation is intended for Discord server administrators and LSPD staff members.
