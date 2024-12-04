# This wiki page is under construction!
# Introduction
## Where can I find the APIs?
The official FGAnalyst APIs are stationed at <https://cloudseeker.xyz/api/cv2/>.
## API responses
### Response format
FGAnalyst's APIs return data in JSON format (`application/json`).
### The `xstatus` value
All API responses will have a `xstatus` value. This value indicates if the request was successful and if any precautions should be taken. The xstatus value can either be:
- `success` - the request was successfully processed
- `successWithPrecautions` - the request was successfully processed, but precautions need to be taken. Look into the `notice` value for more info.
- `error` - the request was unsuccessfully processed. Requests with this value will also have an `error` and `errorCode` value
### The `environment` array
This array of information is included in most API responses, and it includes:
- `environment_id` - the Fall Guys environment ID
- `game_version` - the current Fall Guys game version
- `client_signature` - the current Fall Guys game client signature that is required to log into the FG servers
### The `locale` GET argument
FGAnalyst supports getting content in various locales provided by Fall Guys. Such locales include:
- English `en`
- Russian `ru`
- Spanish `es`
- Spanish (Latin America) `esl`
- Italian `it`
- French `fr`
- German `de`
- Japanese `jp`
- Chinese (Simplified) `zh`
- Chinese (Traditional) `zht`
- Korean `ko`
- Portugese (Brazil) `pt`
- Polish `pl`
### The `mobile` GET argument
If the `mobile` GET argument is set in any request, the APIs will return content from the special mobile content file.
**NOTE: This is temporarily disabled on the main FGAnalyst instance due to a server storage issue.**
### Response example
Here's an example of a response from the `/api/cv2/download-direct/` API:
```json
{
  "xstatus": "success",
  "locale": "en-US",
  "notice": "The Polish Fall Guys Twitter account tends to get freaky at night...",
  "download": "https://cloudseeker.xyz/api/cv2/download-direct/en/6b103e390a9ead2ae3e9160dc96913baa8f7ce36.json",
  "contentVersion": "6b103e390a9ead2ae3e9160dc96913baa8f7ce36",
  "environment": {
    "environment_id": "production",
    "game_version": "11.1.0",
    "client_signature": "BEF54FB2F5E5B5C3E2CDA245B54E31585EBB6500BBA130EDC98331659CB64E8E"
  },
  "debug": []
}
```
# `download-direct`
This API allows you to directly download the Fall Guys content file. It provides a link to a JSON file from which you can read the content.
## Example
Do I really need to provide an example here? Just scroll up...
## [Try it out for yourself!](https://cloudseeker.xyz/api/cv2/download-direct/)
# `show-selector`
This API endpoint provides you with the current and upcoming scheduled Shows (or so-called Games) in Fall Guys. It also includes a list of the shows available in Custom Games!
## [Try it out for yourself!](https://cloudseeker.xyz/api/cv2/show-selector/)
# `show-roundpools`
This API endpoint can provide the list of the rounds available in a Show (also called a Roundpool). Min/max player counts, variation probabilities and other constraints and info for Rounds are also included!
## REQUIRED GET argument: `roundpool`
The roundpool ID to get a roundpool from. Roundpool IDs MUST start with `levels_episode.` or else an error will be returned. You can find roundpools in the `levels_episode` section of the Fall Guys content file, or through the `show-selector` API endpoint.
## Optional GET argument: `custom`
If the `custom` GET argument is set to 1, then some values will be altered to display the values that a Custom Game would have.
## [Try it out for yourself using the Solos roundpool!](https://cloudseeker.xyz/api/cv2/show-roundpools/?roundpool=levels_episode.episode_s10_solo_show)
# `symphony-item-shop`
This API endpoint returns the Fall Guys Item Shop schedule. There are multiple sections, each with bundles and more data included with them.
## [Try it out for yourself!](https://cloudseeker.xyz/api/cv2/symphony-item-shop/)
# `newsfeed`
This API endpoint returns the Fall Guys in-game newsfeed and scheduled newsfeed slides.
## Example
```json
{
  "xstatus": "success",
  "newsfeeds": [
    {
      "starts_at": 1723809600,
      "ends_at": 1724839200,
      "header": "AVAILABLE NOW",
      "title": "Find your Fall",
      "message": "Join us in exploring the Blunderdome and help Silent measure the best-loved ways to fall. Tackle these challenges, earn rewards and find your favourite!",
      "ends_at_desc": "2nd September",
      "starts_at_desc": "",
      "image": "https://dlc-images-prod.fallguys-dev-tools.oncatapult.com/gamefuel-dlc-images/9f71c676-c5d0-4054-aed9-801bb399ca1c-high_res.jpeg",
      "deeplink": "deeplink.deeplink_live_event"
    },
    {
      "starts_at": 1724763600,
      "ends_at": 1725361200,
      "header": "LAST CHANCE",
      "title": "Fame Pass July '24",
      "message": "Our Fame Pass is almost over! You can't turn back the clock, so don't miss out! Unlock Fossil Topsy and Rexy Roar costumes, Show Bucks and so much more, before our next Fame Pass arrives.",
      "ends_at_desc": "2nd September",
      "starts_at_desc": "",
      "image": "https://dlc-images-prod.fallguys-dev-tools.oncatapult.com/gamefuel-dlc-images/cd383923-04ce-4e3f-8011-aa98b1b61780-high_res.jpeg",
      "deeplink": "deeplink.deeplink_season_pass_upsell"
    },
    {
      "starts_at": 1724162400,
      "ends_at": 1724493600,
      "header": "AVAILABLE NOW",
      "title": "Bomb-nanza!",
      "message": "Get ready for the BOOM! Brick-blasting icon Bomberman is in-store now!",
      "ends_at_desc": "26th August",
      "starts_at_desc": "",
      "image": "https://dlc-images-prod.fallguys-dev-tools.oncatapult.com/gamefuel-dlc-images/9a43b080-8a17-430a-adb1-ace008cfece4-high_res.jpeg",
      "deeplink": "deeplink.deeplink_symphony_store"
    },
    {
      "starts_at": 1723809600,
      "ends_at": 1725238800,
      "header": "AVAILABLE NOW",
      "title": "MOBILE LAUNCH",
      "message": "Download the Fall Guys mobile app on Android (worldwide) and iOS (European Union) and complete 5 Levels to unlock rewards in Fall Guys and Fortnite!",
      "ends_at_desc": "2nd November",
      "starts_at_desc": "",
      "image": "https://dlc-images-prod.fallguys-dev-tools.oncatapult.com/gamefuel-dlc-images/3a4a9333-6428-48d9-8b99-af36b6bd25e3-high_res.jpg",
      "deeplink": ""
    },
    {
      "starts_at": 1723809600,
      "ends_at": 1725238800,
      "header": "DOWNLOAD FALL GUYS ON MOBILE",
      "title": "MOBILE LAUNCH",
      "message": "Download the Fall Guys mobile app on Android (worldwide) and iOS (European Union) and complete 5 Levels to unlock rewards in Fall Guys and Fortnite!\\n\\nScan the QR code for more information.",
      "ends_at_desc": "2nd November",
      "starts_at_desc": "",
      "image": "https://dlc-images-prod.fallguys-dev-tools.oncatapult.com/gamefuel-dlc-images/bf92b302-0257-4697-8e9f-34f2b954d1d3-high_res.jpg",
      "deeplink": ""
    },
    {
      "starts_at": 1723809600,
      "ends_at": 1725238800,
      "header": "REWARDS EARNED",
      "title": "MOBILE LAUNCH",
      "message": "By completing 5 Levels on Mobile, you have unlocked the Holobean Costume for Fall Guys and the Yeetus Hammer Pickaxe for Fortnite!",
      "ends_at_desc": "2nd November",
      "starts_at_desc": "",
      "image": "https://dlc-images-prod.fallguys-dev-tools.oncatapult.com/gamefuel-dlc-images/24031c8f-3599-462f-be29-0120ad9422e0-high_res.jpg",
      "deeplink": ""
    },
    {
      "starts_at": 1724162400,
      "ends_at": 1724756340,
      "header": "AVAILABLE NOW",
      "title": "Bionic Barks",
      "message": "Round of a-paws! These cyborg canines are ruff and ready for action! In store along with 1000 x Show-Bucks right now!",
      "ends_at_desc": "",
      "starts_at_desc": "",
      "image": "https://dlc-images-prod.fallguys-dev-tools.oncatapult.com/gamefuel-dlc-images/2001e562-6fc7-4e82-b67c-67407176bb41-high_res.jpeg",
      "deeplink": "deeplink.deeplink_symphony_store"
    },
    {
      "starts_at": 1725199200,
      "ends_at": 1725447599,
      "header": "AVAILABLE NOW",
      "title": "Who Ya Gonna Call?",
      "message": "Ready to get slimed? These spook-tastic costumes are bustin' their way back into the store!",
      "ends_at_desc": "7th September",
      "starts_at_desc": "",
      "image": "https://dlc-images-prod.fallguys-dev-tools.oncatapult.com/gamefuel-dlc-images/59614dae-15cf-4954-babc-b43ff5466d1a-high_res.jpeg",
      "deeplink": "deeplink.deeplink_symphony_store"
    },
    {
      "starts_at": 1723989600,
      "ends_at": 1724580000,
      "header": "AVAILABLE NOW",
      "title": "Gamers Unite! ",
      "message": "Stream over to the store now for the fabulous Kizuna Ai Gamer outfit.",
      "ends_at_desc": "24th August",
      "starts_at_desc": "",
      "image": "https://dlc-images-prod.fallguys-dev-tools.oncatapult.com/gamefuel-dlc-images/d0e2bf10-5c34-4369-bd8b-7a2b0140f01f-high_res.jpeg",
      "deeplink": "deeplink.deeplink_symphony_store"
    },
    {
      "starts_at": 1724853600,
      "ends_at": 1725274799,
      "header": "AVAILABLE NOW",
      "title": "Turtle Power",
      "message": "Pass the pizza! Leo, Mikey, Donnie, and Raph are rising out of the sewers and into the store now!",
      "ends_at_desc": "3rd September",
      "starts_at_desc": "",
      "image": "https://dlc-images-prod.fallguys-dev-tools.oncatapult.com/gamefuel-dlc-images/03aef43f-22ff-4195-b7ad-b1b39a46d0cf-high_res.jpeg",
      "deeplink": "deeplink.deeplink_symphony_store"
    },
    {
      "starts_at": 1724248800,
      "ends_at": 1724669999,
      "header": "AVAILABLE NOW",
      "title": "The Champion Collection",
      "message": "Deck out your Fall Guy in style with Champion gear, in-store now!",
      "ends_at_desc": "3rd September",
      "starts_at_desc": "",
      "image": "https://dlc-images-prod.fallguys-dev-tools.oncatapult.com/gamefuel-dlc-images/f06c0505-59e4-4405-89a6-39085393a7ff-high_res.jpeg",
      "deeplink": "deeplink.deeplink_symphony_store"
    },
    {
      "starts_at": 1724421600,
      "ends_at": 1724669940,
      "header": "AVAILABLE NOW",
      "title": "Best Day Ever!",
      "message": "Drop on the deck and flop like a fish - Bikini Bottom's best pals (and Mr. Krabs) are in the store now!",
      "ends_at_desc": "25th August",
      "starts_at_desc": "",
      "image": "https://dlc-images-prod.fallguys-dev-tools.oncatapult.com/gamefuel-dlc-images/f47c54b5-d2a1-4af3-bae0-9b5933554267-high_res.jpeg",
      "deeplink": "deeplink.deeplink_symphony_store"
    }
  ],
  "contentVersion": "6b103e390a9ead2ae3e9160dc96913baa8f7ce36",
  "notice": "The Pyramoid from the other side of the Planetarium says hi to the Fall Guy!",
  "environment": {
    "environment_id": "production",
    "game_version": "11.1.0",
    "client_signature": "BEF54FB2F5E5B5C3E2CDA245B54E31585EBB6500BBA130EDC98331659CB64E8E"
  },
  "debug": []
}
```
## [Try it out for yourself!](https://cloudseeker.xyz/api/cv2/newsfeed/)
# `creative`
Get detailed information (including stuff not displayed in-game like dislikes) about a Creative level using a sharecode using this endpoint.
## REQUIRED GET argument: `share_code`
The share code for the level.
## Optional GET argument: `version`
The version number for a level. Yes, you can get past versions of Creative levels!
## Example
```json
{
  "xstatus": "success",
  "level_data": [
    {
      "share_code": "0000-0000-0000",
      "author": {
        "name_per_platform": {
          "eos": "User-07c41d4c0c"
        },
        "nickname_content_id": "Rookie",
        "nameplate_content_id": "nameplate_generic_003"
      },
      "version_metadata": {
        "version": 31,
        "status": "PublishedAndUnmoderated",
        "title": "Red Cheeseboard 1",
        "description": "",
        "creator_tags": [],
        "max_player_count": 12,
        "scene_url": "https://fallguys-prod-player-level.azureedge.net/assets/T1M5j7zjJJKfEYKzlXd5goO6Fi-JBkoOs1bCdoVXrzcu4JEYEH6dWec8lk8aE1BL.json",
        "thumb_url": null,
        "platform_id": "win",
        "last_modified_date": "2023-10-20T16:56:52.186Z",
        "game_mode_id": "GAMEMODE_GAUNTLET",
        "level_theme_id": "THEME_VANILLA",
        "client_version": "10.4.2",
        "config": {
          "qualification_percentage": 60,
          "time_limit_seconds": 240
        },
        "is_completed": true,
        "qualification_percent": 60
      },
      "stats": {
        "play_count": 10813,
        "likes": 1032,
        "dislikes": 439,
        "difficulty_tag": "Easy"
      },
      "images": {},
      "difficulty_tag": "Easy",
      "play_count": 10813
    }
  ],
  "contentVersion": "6b103e390a9ead2ae3e9160dc96913baa8f7ce36",
  "environment": {
    "environment_id": "production",
    "game_version": "11.1.0",
    "client_signature": "BEF54FB2F5E5B5C3E2CDA245B54E31585EBB6500BBA130EDC98331659CB64E8E"
  },
  "debug": {
    "thing": false
  },
  "notice": "The Polish Fall Guys Twitter account tends to get freaky at night..."
}
```
## [Try it out for yourself using sharecode 0000-0000-0000!](https://cloudseeker.xyz/api/cv2/creative/?share_code=0000-0000-0000)
# `creative-discovery`
This API endpoint returns a list of the Creative levels available in the Discovery tab, and quick information about them.
## [Try it out for yourself!](https://cloudseeker.xyz/api/cv2/creative-discovery/)
# `creative-explore`
This API endpoint returns a list of the Creative levels available in the Explore shows.
## WARNING!
Responses from this API endpoint take a considerably longer amount of time to arrive (usually around 10 seconds!) because it has to process and display approximately 1100 Creative levels in a JSON object. This also means that you need to expect considerably LARGE responses from this API!
## OPTIONAL GET Argument: `all_collections`
Unused Explore collections are no longer displayed by default, so if you want to see the unused collections too, then you can set this GET argument to `1`!
## [With that being considered, try it out for yourself!](https://cloudseeker.xyz/api/cv2/creative-explore/)
# `creative-random`
This API endpoint returns a random Fall Guys Creative sharecode from the FGAnalyst Creative index.
## Example
```json
{
  "xstatus": "success",
  "share_code": "0134-1156-4009",
  "debug": [],
  "notice": "Reminder that you can switch to dark mode in the settings menu..."
}
```
## [Try it out for yourself!](https://cloudseeker.xyz/api/cv2/creative-random/)