# This wiki page is under construction!
# Introduction
## Where can I find the APIs?
The official FGAnalyst APIs are stationed at `https://cloudseeker.xyz/api/cv2/`.
## API responses
### Response format
FGAnalyst's APIs return data in JSON format (`application/json`).
### The `xstatus` value
All API responses will have a `xstatus` value. This value indicates if the request was successful and if any precautions should be taken. The xstatus value can either be:
- `success` - the request was successfully processed
- `successWithPrecautions` - the request was successfully processed, but precautions need to be taken. Look into the `notice` value for more info.
- `error` - the request was unsuccessfully processed. Requests with this value will also have an `error` and `errorCode` value