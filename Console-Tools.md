The following tools can be run using:

`php app/console [command]`

## camdram:people:remove-redundant
Deletes rows from the people table which are not linked to any shows

## camdram:entities:auto-social
Attempts to link venues and societies to their Facebook pages/Twitter accounts using the relevant search APIs. It's rather over-eager at the moment at links some venues/societies to the wrong pages.

## camdram:time-periods:update
Populates the acts_time_periods and acts_week_names tables with Cambridge term dates and week numbers. Called 'update' because it used to pull in an ical file. Now it automatically generates term dates up to 2030 based on knowledge of how term dates work)

## camdram:entities:social-news
Pulls in the latest news from Facebook/Twitter for societies and venues with a Facebook/Twitter id saved. The idea is that this command will eventually run on a cron job.