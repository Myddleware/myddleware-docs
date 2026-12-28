# Myddleware

[![GitHub release](https://img.shields.io/github/v/release/Myddleware/myddleware)](https://github.com/Myddleware/myddleware/releases)
[![License](https://img.shields.io/github/license/Myddleware/myddleware)](https://github.com/Myddleware/myddleware/blob/main/LICENSE)

Myddleware is a free and open-source platform that synchronises and migrates data between your applications: CRM, e-commerce, e-learning, databases...

You choose what to copy from one application to another in a web interface. Myddleware then does it automatically, keeps the history of each transfer and tells you what went wrong.

This documentation is for **version 4.5**.

## Upgrade to 4.5

!> You already use Myddleware? Read the [upgrade guide](upgrade.md) before you change anything. It covers every version since 3.1, and the usual upgrade command isn't enough for this version.

## Where to start

| You want to... | Read |
|----------------|------|
| Install Myddleware | [Requirements](requirements.md), then [Installation](installation.md) |
| Upgrade an existing version | [Upgrade guide](upgrade.md) |
| See the changes of this version | [What's new in 4.5](whats_new.md) |
| Create your first synchronisation | [Basic usage](basic_usage.md) |
| Know if your application is supported | [Connectors](connectors.md) |
| Transform the data | [Formulas](formulas.md) |
| Link rules, automate actions, use webhooks | [Advanced usage](advanced_usage.md) |
| Run the rules automatically | [Scheduled tasks](cron_jobs.md) |
| Manage the users and the settings | [Administration](admin_tasks.md) |
| Control Myddleware from another application | [API](api.md) |
| Create a connector, add your own code | [Developer's guide](dev_guide.md) |

## Example

The rule below sends the users of Moodle to the contacts of SuiteCRM. Each target field receives one or more source fields, which can be transformed by a formula.

![Field mapping of a rule](images/basic_usage/rule/create_rule_moodle_email_fields.png)

## Get help

- Report a problem or suggest a feature: [GitHub issues](https://github.com/Myddleware/myddleware/issues)
- Watch the tutorials: [YouTube channel](https://www.youtube.com/channel/UCxI0ziSiRXXTqQ-XfFJr7-w)
- Professional support and Myddleware Premium: [contact us](https://www.myddleware.com/#contact)

Everyone can take part in the project: code, translations, connectors, documentation. See [Contribute](dev_guide.md?id=contribute).
