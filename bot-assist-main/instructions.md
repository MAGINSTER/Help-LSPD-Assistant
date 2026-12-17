---
description: Instructions for using Bot-Assist.
---

# Instructions

### Requesting a role

Bot-Assist lets users request one or more roles through the **Role Management** panel.

{% stepper %}
{% step %}
#### Open the roles panel

Go to the channel containing the Bot-Assist **Role Management** message.
{% endstep %}

{% step %}
#### Select roles

Open the list and select the roles you need. You can select one or more roles.
{% endstep %}

{% step %}
#### Submit the request

Confirm your selection. Moderators will review the request and assign the roles.
{% endstep %}
{% endstepper %}

### What a request looks like

After a request is submitted, Bot-Assist posts it for moderators. It contains:

* the user and their nickname;
* the roles requested;
* the actions available to the moderator.

A moderator can approve or reject the request. They can also delete the message and request the user's statistics.

### Rejecting a request

When rejecting a request, select a reason from the list or enter your own. The user will see the selected reason.

The following reasons are available:

* Unable to identify the server.
* The screenshot is cropped.
* The player is not a member of the organization.
* The request is for a different faction.
* Invalid NickName.
* Invalid rank.
* The screenshot date is outdated.
* Custom reason.

After rejection, Bot-Assist sends a notification containing the moderator, user, nickname, and reason for rejection.

### Checking statistics

Click **User Statistics** in the request. Bot-Assist will post a statistics request message.

The message includes the user, their nickname, and the moderator who requested the check. Only moderators can see this message.

#### User response

After receiving the request, open the character's in-game statistics and take a screenshot. Reply to the moderator's request with that screenshot.

The screenshot must show the character's nickname and the main statistics window.

### Deleting a request from the logs

When a request is deleted, Bot-Assist creates a log entry. It contains the request ID and the administrator who deleted the message.

If statistics were requested for that request, the bot also records that the statistics request was cleared.

### Resetting request limits

Use the `/reset_user` command to reset the request limit for a selected user.

Bot-Assist confirms how many limits were reset. The user can then submit a new request.

### Removing a role

Click **Remove Role** in the role management panel. Then select the role to remove.

{% hint style="info" %}
Roles are assigned after approval by moderators.
{% endhint %}
