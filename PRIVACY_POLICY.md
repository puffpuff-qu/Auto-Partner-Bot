# Auto Partner Bot Privacy Notice

Last updated: December 24, 2026

This notice explains the information Auto Partner Bot uses to run its advertising, voting, and Premium features.

## Information the bot stores

- **Account details:** your Discord user ID, username, command activity, rules acceptance, and language preference.
- **Server listings:** server IDs, names, icons, member counts, invites, descriptions, tags, content labels, NSFW advertisement preferences, selected channels, and setup details.
- **Advertising records:** placements, cooldowns, delivery reports, saved automatic advertising, schedules, banners, and reminder settings.
- **Voting records:** verified votes, vote-perk expiry, and weekly contest scores. Listing sites send the information needed to identify and verify a vote.
- **Giveaway records:** voluntary entries, delivery receipts that prevent repeated invitations, winner decisions, and awarded Premium time. Entry lists are removed after a giveaway finishes.
- **Premium records:** subscription and entitlement status, purchase identifiers, access periods, and staff grants. Discord handles Store checkout.
- **Spotlight records:** purchase identifiers, buyer account ID, selected server, advertisement draft, and delivery status and results.
- **Support and moderation records:** support requests, removal feedback, server activity, restrictions, and staff logs.

## How the information is used

The bot uses these records to deliver ads, manage access, prevent duplicate votes and cooldown abuse, run the weekly contest, save your preferences, and resolve support issues.

Your server listing appears in partner channels. Leaderboards and contest announcements can display your Discord account or server information. Staff can access records used for support and moderation.

The bot uses Discord to send messages and MongoDB to store records. Voting providers verify votes. Welcome screens use built-in translations. Other responses may use Google Translate, in which case their message text is sent to that service. Do not put sensitive personal information in advertisements or feedback.

## Retention

Records remain while they support the bot's features or account history. Delivery reports are retained for 35 days. Voting perks expire after the configured access period, and old vote and contest records are cleaned up during maintenance.

Published Discord messages and staff logs have a separate lifecycle from your personal bot profile. Deleting your profile does not remove every message the bot has already posted.

## Delete your personal bot data

Use `/privacy deletemydata` in Discord and confirm with **Delete My Data**. It removes:

- Your tracked bot profile, command record, preferences, and rules acceptance.
- Your saved automatic advertising, personal reminders, and Premium banner settings you configured.
- Your voting records, weekly vote scores, personal advertising statistics, and delivery reports.
- Your open giveaway entries and giveaway invitation history. Completed winner records and expired rewards are anonymized; an opaque duplicate-award key is retained to prevent a prize being claimed again. A draw already in progress may retain its snapshot until it finishes; active Premium reward records remain until expiry.
- Your saved announcement-read records and incoming-ad preferences you configured.
- Your historical payment-ticket records, stored Premium logs, and expired access records. Your contributions to other historical ticket transcripts are anonymized and their content is cleared.
- Personal identifiers in saved server-removal feedback and installation records. Stored Premium subscription purchase records are anonymized while retaining entitlement-revocation protection.

Shared server listings, already published Discord messages and logs, Spotlight purchase and delivery records, active Premium access, and moderation restrictions remain. Discord retains its own billing records. Stored advertisement receipts keep the server and message details needed for cleanup, but your advertiser ID and username are replaced with a deleted-user label. Deletion does not cancel a Discord subscription. Manage your subscription through Discord.

After deletion, setup, voting, and advertising require rules acceptance again. If you use the bot afterward, new activity can create new records. Future verified votes can create new vote records too. Deletion does not bypass server cooldowns or moderation restrictions.

## Contact

For questions about stored records or deletion, contact the team in the [Support Server](https://discord.gg/dmnw66HHmK). You can also read the [Bot Rules](RULES.md).
