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