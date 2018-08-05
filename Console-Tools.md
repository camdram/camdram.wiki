The following tools can be run using:

`php app/console [command]`

## camdram:admins
Without any additional arguments it lists all active administrator accounts

Pass `--grant 1234` or `--grant user@domain.com` to grant access to a new user (by user ID or e-mail address respectively). Pass `--revoke 1234` or `--revoke user@domain.com` to revoke access. Multiple `--grant`s and `--revoke`s can be passed on the same command line.

## camdram:assets:download
Download minified JS/CSS files from https://development.camdram.net. Useful for development purposes to avoid having to install NodeJS to get a working checkout.

## camdram:entities:social-news
Pulls in the latest news from Twitter for societies and venues with a linked Twitter account. Runs every 15 minutes on a cron job on Tiberius.

## camdram:unauthorised-shows:email
Sends a reminder e-mail to the admins of any unauthorised shows. Runs once per day on Tiberius.

## camdram:people:remove-orphaned
Remove people who are not "mapped" to another user and have zero roles