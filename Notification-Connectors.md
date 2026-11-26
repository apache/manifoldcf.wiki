# Notification Connectors

> **End-User & Connector Documentation:** [End-User Guide](End-User-Guide) · [Included Connectors](Included-Connectors) · [Repository Connectors](Repository-Connectors) · [Output Connectors](Output-Connectors) · [Transformation Connectors](Transformation-Connectors) · [Authority Connectors](Authority-Connectors) · [User Mapping Connectors](User-Mapping-Connectors) · [Notification Connectors](Notification-Connectors)

## Contents

- [Slack Notifications](#slack-notifications)
- [Rocket.Chat Notifications](#rocketchat-notifications)

---

## Slack Notifications

The Slack notification connection allows you to send job notifications to a Slack channel. The connection type uses the Slack Incoming WebHook API in order to deliver messages to Slack.

A Slack notification connection has only one special tab on the notification connection editing screen: the "Slack WebHook" tab. The "Slack WebHook" tab looks like this:

![Slack Notification Connection, Slack WebHook tab](images/en_US/slack-configure-slack-webhook.PNG)
*Slack Notification Connection, Slack WebHook tab*

When you configure a job to use a notification connection of the Slack notification type, an additional tab "Message" is presented.

The "Messages" tab looks like this:

![Slack Notification Job, Message tab](images/en_US/slack-job-message.PNG)
*Slack Notification Job, Message tab*

This tab allows you to set the notification messages for the different job statuses. The "Channel" specifies the name of the Slack channel, where the message will be sent to. If no channel is defined, the message is sent to the default channel of the Slack Incoming WebHook.

The "Message" supports Markdown formatting. Refer to the [Slack Custom Integrations](https://api.slack.com/custom-integrations) documentation for more information.

## Rocket.Chat Notifications

The Rocket.Chat notification connection allows you to send job notifications to a Rocket.Chat channel. The connection type uses the Rocket.Chat REST API to post messages.

A Rocket.Chat notification connection has only one special tab on the notification connection editing screen: the "Rocket.Chat REST API" tab. The tab looks like this:

![Rocket.Chat Notification Connection, Rocket.Chat REST API tab](images/en_US/rocketchat-configure-restapi.PNG)
*Rocket.Chat Notification Connection, Rocket.Chat REST API tab*

Enter the server URL of your Rocket.Chat instance and the user credentials here. The user field takes either the username or the email address of your Rocket.Chat user. Fill out the proxy fields if you need to connect to your Rocket.Chat through an http proxy.

When you configure a job to use a notification connection of the Rocket.Chat notification type, an additional tab "Rocket.Chat Notifications" is presented.

The tab looks like this:

![Rocket.Chat Notification Job, Notification tab](images/en_US/rocketchat-job-notifications.PNG)
*Rocket.Chat Notification Job, Notification tab*

This tab allows you to set the notification messages for the different job statuses. The tab begins with a section for global settings, followed by multiple sections for each notification type. The default channel defines the channel, to which the messages are posted. You can customize the appearance of the posted message with the alias, emoji and avatar fields.

The "Channel" field in the second section allows you to override the default channel for the corresponding notification type. If no channel is defined, the message is sent to the specified default channel.

The "Message" field holds the actual message that will be posted to Rocket.Chat. The field supports Markdown for formatting the message. Refer to the [Rocket.Chat](https://docs.rocket.chat) documentation for detailed information.

## Email Notification Connection

In addition to **Slack** and **Rocket.Chat**, Apache ManifoldCF ships an **Email Notification Connector** (`org.apache.manifoldcf.crawler.notifications.email.EmailConnector`, module `connectors/email`) that sends SMTP email alerts on job completion, errors, or interruptions.

- **Server Tab:** Configure SMTP **Host Name** (required), **Port**, optional **Username** / **Password**, and arbitrary JavaMail SMTP properties (such as `mail.smtp.starttls.enable`, `mail.smtp.auth`).
- **Job Notification Tabs:** Configure sender (`From`), recipients (`To`), subject, and body templates for job finished, error aborted, manual abort, manual pause, schedule pause, or restart events.
