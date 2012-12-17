Below is a list of all the APIs that can be used and details of how and where to get the API keys. Unfortunately, the API keys are hostname specific so have to be regenerated for each instance of the site.

## Facebook
* Go to https://developers.facebook.com/apps
* Click 'Create New App'
* Enter an app name and namespace
* Copy the 'App ID' and 'App Secret' into parameters.yml

## Twitter
* Go to https://dev.twitter.com/apps
* Click 'Create a new application'
* Fill in the details. There's no need to provide a callback URL
* On the app page, click 'Create my access token' at the bottom
* Copy 'Consumer key', 'Consumer secret', 'Access token', and 'Access token secret' to parameters.yml

## Google
* Go to https://code.google.com/apis/console/ and log in
* Click 'API Access'
* 'Create a(nother) client ID'
* Select 'Web application', enter the desired hostname
* Click 'Create Client ID', then 'Edit Settings'
* Change the 'Authorized Redirect URIs' to https://www.camdram.net/login/google (changing the hostname as appropriate)
* Copy the 'Client ID' and 'Client Secret' into parameters.yml

_More to follow_