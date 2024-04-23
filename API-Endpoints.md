## Blackbox token

### `GET /v1/token`
This endpoint returns a valid Blackbox token. It requires the `user_agent` parameter, which must match one from a predefined list of user agents supported by Ikabot. Using a supported user agent ensures the token's compatibility with the client’s browser and system and prevents temporary account lockouts.

### Request Parameters:
- `user_agent`: A string representing the client's browser and operating system. This string must be one of the supported user agents defined by Ikabot.

#### Example Request:
```bash
curl -X GET "http://api.com/v1/token?user_agent=Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/123.0.0.0 Safari/537.36"
```

#### Example Response (json):
```json
"JVqc1fosb5TG-E2h5Ak7bZLEBq0SN...Jes7_NFmMzQIzWIv1vstcN5TvytQhck"
```

***

## Pirate Captcha Decryption
### `POST /v1/decaptcha/pirate`
This endpoint decrypts a captcha associated with piracy-related actions based on the provided image in the request data.

### Request Parameters:
- `image`: The image of the captcha to be decrypted.

#### Example Request:
```bash
curl -X POST -H "Content-Type: multipart/form-data" -F "image=@path/to/your/image.png" http://api.com/v1/decaptcha/pirate
```

#### Example Response (json):
```json
"QKB24JC"
```

***

## Lobby Captcha Decryption
### `POST /v1/decaptcha/lobby`
This endpoint decrypts a lobby captcha using an image of text and an image of icons.

### Request Parameters:
- `text_image`: The image containing the text of the captcha instruction.
- `icons_image`: The image containing the icons of the captcha.

#### Example Request:
```bash
curl -X POST -H "Content-Type: multipart/form-data" -F "text_image=@path/to/text/image.png" -F "icons_image=@path/to/icons/image.png" http://api.com/v1/decaptcha/lobby
```

#### Example Response (json):
```json
0
```

***

## Deprecated Endpoints
### `POST /ikagod/ikabot`
This endpoint is deprecated and combines the functionality of Pirate Captcha and Lobby Captcha. The data should be provided as either `upload_file` to solve a Pirate Captcha or `text_image` and `drag_icons` to solve a Lobby Captcha.

### Request Parameters:
- For Pirate Captcha:
  - `upload_file`: The file to be uploaded for solving the captcha.

- For Lobby Captcha:
  - `text_image`: The image containing the text of the captcha instruction.
  - `drag_icons`: The image containing the icons of the captcha.

#### Example Request (Pirate Captcha):
```bash
curl -X POST -H "Content-Type: multipart/form-data" -F "upload_file=@path/to/your/file.txt" http://api.com/ikagod/ikabot
```

#### Example Request (Lobby Captcha):
```bash
curl -X POST -H "Content-Type: multipart/form-data" -F "text_image=@path/to/text/image.png" -F "drag_icons=@path/to/icons/image.png" http://api.com/ikagod/ikabot
```

#### Example Response:
- The response for Pirate Captcha is a plain text (e.g., `QKB24JC`).
- The response for Lobby Captcha is a plain text (e.g., `0`, `1`, `2`, or `3`).

### `GET /token`
This endpoint returns a valid Blackbox token using a random user agent. This endpoint is deprecated because using a random user agent increases the risk of temporary account lockouts.

#### Example Request:
```bash
curl -X GET http://api.com/token
```

#### Example Response (json):
```json
"JVqc1fosb5TG-E2h5Ak7bZLEBq0SN...Jes7_NFmMzQIzWIv1vstcN5TvytQhck"
```