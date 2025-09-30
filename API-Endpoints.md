## Blackbox token

### `GET /v1/token`

This endpoint returns a valid Blackbox token.

* The `user_agent` parameter is **optional but strongly recommended**.
* If provided, it must match one from the predefined list of supported user agents (`SupportedUserAgents.json`).
* If omitted, a random supported user agent will be selected automatically.

⚠️ **Important:** Using a random `user_agent` may cause **temporary account lockouts** because the generated token might not match Ikabot’s expected client configuration. To ensure reliability, always provide the correct `user_agent` corresponding to your environment.

### Request Parameters:

* `user_agent` *(optional but recommended)*: A string representing the client's browser and operating system.

#### Example Request (with user_agent — recommended):

```bash
curl -X GET "http://api.com/v1/token?user_agent=Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/123.0.0.0 Safari/537.36"
```

#### Example Request (without user_agent — random fallback):

```bash
curl -X GET "http://api.com/v1/token"
```

#### Example Response (json):

```json
"JVqc1fosb5TG-E2h5Ak7bZLEBq0SN...Jes7_NFmMzQIzWIv1vstcN5TvytQhck"
```

---

## Pirate Captcha Decryption

### `POST /v1/decaptcha/pirate`

This endpoint decrypts a captcha associated with piracy-related actions based on the provided image in the request data.

### Request Parameters:

* `image`: The image of the captcha to be decrypted.

#### Example Request:

```bash
curl -X POST -H "Content-Type: multipart/form-data" -F "image=@path/to/your/image.png" http://api.com/v1/decaptcha/pirate
```

#### Example Response (json):

```json
"QKB24JC"
```

---

## Lobby Captcha Decryption

### `POST /v1/decaptcha/lobby`

This endpoint decrypts a lobby captcha using an image of text and an image of icons.

### Request Parameters:

* `text_image`: The image containing the text of the captcha instruction.
* `icons_image`: The image containing the icons of the captcha.

#### Example Request:

```bash
curl -X POST -H "Content-Type: multipart/form-data" -F "text_image=@path/to/text/image.png" -F "icons_image=@path/to/icons/image.png" http://api.com/v1/decaptcha/lobby
```

#### Example Response (json):

```json
0
```
