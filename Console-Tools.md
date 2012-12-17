The following tools can be run using:

`php app/console [command]`

## camdram:users:identities
Automatically create identities for users based on their registered e-mail address. E.g. if Fred's registered e-mail address is fred.smith@gmail.com, it'll create a Google account identity so that he can log in using his Google Account using OAuth. Recognises Raven, Google, Yahoo, Windows Live, Facebook and Twitter

## camdram:users:people-map
Tries to map users to people by comparing their names. Some will be linked automatically; for others it will display some information and ask you to confirm.

## camdram:people:merge
Attempts to de-duplicate the people table. Automatically merges rows that use the 'map_to' column, and attempts to merge others based on similar names, prompting when it's unsure.

## camdram:people:remove-redundant
Deletes rows from the people table which are not linked to any shows

## camdram:groups:auto-create
Attempts to create ACL groups based on existing societies. Needs finishing off

## camdram:entities:auto-social
Attempts to link venues and societies to their Facebook pages/Twitter accounts using the relevant APIs. Needs tweaking.