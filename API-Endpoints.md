## Blackbox token
### `GET /token`
This endpoint returns a valid Blackbox token.

### Example Request:
```bash
curl -X GET http://api.com/token
```

#### Example Response:
```json
"JVqc1fosb5TG-E2h5Ak7bZLEBq0SN...Jes7_NFmMzQIzWIv1vstcN5TvytQhck"
```

## Pirate Captcha Decryption
### `POST /decaptcha/pirate`
This endpoint decrypts a captcha associated with piracy-related actions based on the provided image in the request data.

### Request Parameters:
- `image`: The image of the captcha to be decrypted.

### Example Request:
```bash
curl -X POST -H "Content-Type: multipart/form-data" -F "image=@path/to/your/image.png" http://api.com/decaptcha/pirate
```

#### Example Response:
```json
"QKB24JC"
```

## Lobby Captcha Decryption
### `POST /decaptcha/lobby`
This endpoint decrypts a lobby captcha using an image of text and an image of icons.

### Request Parameters:
- `text_image`: The image containing the text of the captcha instruction.
- `icons_image`: The image containing the icons of the captcha.

### Example Request:
```bash
curl -X POST -H "Content-Type: multipart/form-data" -F "text_image=@path/to/text/image.png" -F "icons_image=@path/to/icons/image.png" http://api.com/decaptcha/lobby
```

#### Example Response:
```json
0
```

## Deprecated Endpoint
### `POST /ikagod/ikabot`
This endpoint is deprecated and combines the functionality of Pirate Captcha and Lobby Captcha. The data should be provided as either `upload_file` to solve a Pirate Captcha or `text_image` and `drag_icons` to solve a Lobby Captcha.

#### Request Parameters:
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