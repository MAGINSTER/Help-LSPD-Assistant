---
description: Discord bot for managing LSPD staff roles.
---

# Bot-Assist

## Bot-Assist

Bot-Assist assigns roles to LSPD staff on the organization's Discord server.

### Purpose

The bot simplifies access management on the server. Staff members receive roles that correspond to their status or department.

### What the bot does

* Assigns roles to members of the LSPD Discord server.
* Helps keep the role structure up to date.
* Reduces the administration team's manual workload.

### Commands

#### `/clear`

Deletes messages in the current channel.

Specify the number of messages to delete — from `1` to `500`.

{% hint style="warning" %}
Before running the command, make sure you have selected the correct channel.
{% endhint %}

#### `/settings`

Opens the interactive server settings panel.

Use the panel to configure Bot-Assist on your Discord server.

#### `/setup`

Opens the initial Bot-Assist setup window.

Use it to configure the bot and roles on your Discord server.

#### `/rr`

Removes the selected roles from a specified user.

Use this command to remove one or more roles that the user should no longer have.

#### `/rr_ban`

Blocks a specified user from submitting applications for roles through Bot-Assist.

Use this command when you need to prevent a user from sending role applications.

#### `/rr_unban`

Lifts the restriction on submitting role applications.

After being unblocked, the user can submit applications for roles through Bot-Assist again.

### Who this documentation is for

This documentation is intended for Discord server administrators and LSPD staff members.
