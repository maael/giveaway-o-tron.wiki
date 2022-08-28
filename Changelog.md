# Changelog

## v1.19.0
### New Features
- Improved setup page styling
- Improved first time setup / follower/sub collection stats
  - They now live as progress bars and icons at the bottom of the page window, rather than toast notifications
- Add link to faq at https://giveaway-o-tron.mael.tech/guide#faq

## v1.20.0
### New Features
- Add manual announcement option on winners
- Add "Auto Announce" feature, enabled by default
  - If enabled, sends winner message/alert on drawing giveaway, otherwise it won't, and you need to manually announce them
  - The purpose of this is to allow filtering out winners before viewers see them, in the case of spammers/bots etc

https://user-images.githubusercontent.com/5610674/187094204-64b5b0d1-a233-4452-a825-e39bbe6864c6.mp4

### Fixes
- Fix instant giveaway Twitch chat messages showing usernames incorrectly

## v1.20.1
### Fixes
- Fix manual announcement not sending messages

## v1.21.0 - v1.22.0
### New Features
- Add optional timer bell
  - Plays a chime sound when timer ends, controlled by the bell icon on the timer control
- Add basic discord settings, see video for demo
  - Expand discord settings with mentions, and messages for giveaway timer start/end/cancel

https://user-images.githubusercontent.com/5610674/187094180-8a8ce859-e977-436c-a5ec-9afb8547de9d.mp4

## v1.23.0
### Fixes
- Chat connection reliability improved

## v1.24.0
### New Features
- Changes the app icons, so as to not reuse my Twitch Plays app

## v1.25.0
### New Features
- Add stats on Past Giveaways page
  - Includes counts of users, subs, followers, entries
- Allow limiting discord messages to when the timer giveaway is above a threshold
  - Purpose is so quick fire giveaways don't go to discord, but longer ones do
## Fixes
- Improved message cache
- Improved subscriber luck logic for instant giveaways
  - Previously sub luck wasn't included for instant giveaways that weren't follower only
- Improve chat bot rendering
  - Now will no longer go off the screen with many winners for giveaways

## v1.26.0 - v2.0.7
### New Features
- Upgraded underlying tooling, to enable auto updating
  - **Downside:** The impact of this is now Windows SmartScan picks us up - saying it doesn't recognise the app, that needs to be clicked past

## v2.1.0 - v2.4.0
### New Features
- Move OBS alert settings to their own page
  - Added the ability to have custom alert themes with a custom image
  - Added alert previews
- Add timer based giveaway status alerts
  - Alert that shows chat command while timer is active, and that the giveaway is over while the timer is ended and not cancelled
  - Has Guild Wars 2 and Custom themes

## v2.5.0
### New Features
- Better follower/subscriber information stats page
  - Now you can open the Twitch information at the bottom of the main page, to view graphs over time of your follower/sub counts