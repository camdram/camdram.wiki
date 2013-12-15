The following tools can be run using:

`php app/console [command]`

## camdram:init
Performs the data migrations necessary to get a working Camdram after migrating a v1 database. Performs a subset of the commands below (external-users:generate, entities:slugs, time-periods:update, shows:dates)

## camdram:external-users:generate
Automatically creates 'external users' for users based on their registered e-mail address. E.g. if Fred's registered e-mail address is fred.smith@gmail.com, it'll create a Google 'external_user' so that he can log in using his Google Account using OAuth. Recognises Raven, Google and Facebook email addresses.

## camdram:users:people-map
Tries to map users to people by comparing their names. Some will be linked automatically; for others it will display some information and ask you to confirm.

## camdram:people:merge
Attempts to de-duplicate the people table. Automatically merges rows that use the 'map_to' column, and attempts to merge others based on similar names, prompting when it's unsure.

## camdram:people:remove-redundant
Deletes rows from the people table which are not linked to any shows

## camdram:entities:auto-social
Attempts to link venues and societies to their Facebook pages/Twitter accounts using the relevant search APIs. It's rather over-eager at the moment at links some venues/societies to the wrong pages.

## camdram:time-periods:update
Populates the acts_time_periods and acts_week_names tables with Cambridge term dates and week numbers. Called 'update' because it used to pull in an ical file. Now it automatically generates term dates up to 2030 based on knowledge of how term dates work)

## camdram:shows:dates
Camdram v2 adds a 'start_at' and 'end_at' fields to shows to ease searching for shows by date. These fields (and therefore this command) may be removed at some point as I have a feeling the fields aren't used that often.

## camdram:entities:social-news
Currently broken. Pulls in the latest news from Facebook/Twitter for societies and venues with a Facebook/Twitter id saved. The idea is that this command will eventually run on a cron job.

## camdram:venues:location
Uses the Google places API to automatically populate the lat/long of venues based on their name. The search is constrained to only return places in Cambridge. Like auto-social above, it produces a good starting point but there are some false matches and the results need tweaking afterwards.