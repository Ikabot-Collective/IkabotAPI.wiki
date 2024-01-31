## Blackbox token
### `GET /token`
This route returns a valid Blackbox token.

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
This route decrypts a captcha associated with piracy-related actions based on the provided image in the request data.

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
This route decrypts a lobby captcha using an image of text and an image of icons.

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
The response for the lobby captcha decryption is an integer, which can be 0, 1, 2, or 3.