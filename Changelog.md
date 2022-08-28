# Changelog

## v1.19.0
### New Features

![neutralino-win_x64_pa2boqXF1x](https://user-images.githubusercontent.com/5610674/187094349-c47f8bfa-1d3c-4cda-b25d-15966ae4d763.png)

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

🎥[Watch Video](https://user-images.githubusercontent.com/5610674/187094204-64b5b0d1-a233-4452-a825-e39bbe6864c6.mp4)

### Fixes
- Fix instant giveaway Twitch chat messages showing usernames incorrectly

## v1.20.1
### Fixes
- Fix manual announcement not sending messages

## v1.21.0 - v1.22.0
### New Features

![neutralino-win_x64_jkO6PnsL59](https://user-images.githubusercontent.com/5610674/187094355-fe7d32d2-bfb9-429f-a6ba-72cd80af3ed2.png)

- Add optional timer bell
  - Plays a chime sound when timer ends, controlled by the bell icon on the timer control
- Add basic discord settings, see video for demo
  - Expand discord settings with mentions, and messages for giveaway timer start/end/cancel

![Discord_D3u6XLUD8J](https://user-images.githubusercontent.com/5610674/187094478-c2fb511d-a0a1-4519-9c8d-e2700a0b7f15.png)

🎥[Watch Video](https://user-images.githubusercontent.com/5610674/187094180-8a8ce859-e977-436c-a5ec-9afb8547de9d.mp4)

## v1.23.0
### Fixes
- Chat connection reliability improved

## v1.24.0
### New Features
- Changes the app icons, so as to not reuse my Twitch Plays app

## v1.25.0
### New Features

![neutralino-win_x64_UHNaQx0QhD](https://user-images.githubusercontent.com/5610674/187094368-26d9b51e-a9b4-4040-98d2-a910d5ea2b74.png)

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

![neutralino-win_x64_cBCen1oQ2i](https://user-images.githubusercontent.com/5610674/187094375-e40798dd-f9f1-4149-ab65-23af83c822c1.png)

- Upgraded underlying tooling, to enable auto updating
  - **Downside:** The impact of this is now Windows SmartScan picks us up - saying it doesn't recognise the app, that needs to be clicked past

## v2.1.0 - v2.4.0
### New Features

![neutralino-win_x64_IXKLfgZG2r](https://user-images.githubusercontent.com/5610674/187094382-1ae41f1a-c24a-45d0-8cf7-5c3ff708d264.png)

- Move OBS alert settings to their own page
  - Added the ability to have custom alert themes with a custom image
  - Added alert previews
- Add timer based giveaway status alerts
  - These have their own page, and so need a separate browser source to the winner alerts, which you can find a button to copy on the new OBS page
  - Alert that shows chat command while timer is active, and that the giveaway is over while the timer is ended and not cancelled
  - Has Guild Wars 2 and Custom themes

![obs64_jXumni2DH5](https://user-images.githubusercontent.com/5610674/187094554-37fa9398-75eb-4044-b063-fc44fc0fab2d.png)
![obs64_DhHMrUFQHq](https://user-images.githubusercontent.com/5610674/187094555-ae4b1e47-a1b6-41f8-862d-9aadd403d6f5.png)
![obs64_p4KttRziLn](https://user-images.githubusercontent.com/5610674/187094558-e36334a0-c295-458d-86ac-e8014198fbe7.png)
![obs64_U7jVaLes6z](https://user-images.githubusercontent.com/5610674/187094583-f33b80b4-38cf-4a19-98cd-d4ddb844f3f0.png)

## v2.5.0
### New Features

![neutralino-win_x64_1UJW9xbu12](https://user-images.githubusercontent.com/5610674/187094385-7f0aaee8-1ed9-4986-9f3e-243ae8b6714a.png)

- Better follower/subscriber information stats page
  - Now you can open the Twitch information at the bottom of the main page, to view graphs over time of your follower/sub counts
- Reduced wait time between collections to 3 minutes from 5 minutes