# Vision #

## Use case ##

When PSC members start up the ED Market Connector, they should see a list of missions submitted by PSC member factions. The system, the distance to that system from current location, mission name and/or short description is visible in a list view.

## Technical analysis ##

Ideally, EDMC plugin will be able to pull mission info from Inara once the Coalitions and API are implemented.
Until than, the project will use it's own mission database implemented via MySQL and made accessible via an API written in PHP.

### API ###

Once the plugin launches, it logs-in to the API and receives an access token. Then it can request the mission data and receive it in JSON format.
For the access token I believe simple UUID is sufficient. Upon any request the API will compare the received token with the token info in the database and fail unauthorized requests.
Any star system info will be referenced from EDSM. This should allow the plugin to calculate easily the distance between current location and systems with registered mission.

### Admin Interface ###
As a part of this project wee need to build a very simple web based interface for admin access. At least a basic mission editor needs to be provided. Obviously, it needs to be secured as well.