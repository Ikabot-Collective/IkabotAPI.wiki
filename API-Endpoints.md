## Blackbox token

### `GET /v1/token`

This endpoint returns a valid Blackbox token generated with a browser context aligned with Ikabot's default login configuration.

By default, the token is generated with:

* `locale`: `en-GB`
* `timezone_id`: `Europe/London`

### Request Parameters:

* `user_agent` *(optional but strongly recommended)*: The browser user-agent used to generate the token.
* `locale` *(optional)*: Browser locale used by Playwright. Defaults to `en-GB`.
* `timezone_id` *(optional)*: Browser timezone used by Playwright. Defaults to `Europe/London`.

**Important:** The `user_agent` should match the client that will use the token. If omitted, the API may select a random supported user-agent, which can make the token less consistent with Ikabot's login request.

#### Example Request (recommended):

```bash
curl -X GET "http://api.com/v1/token?user_agent=Mozilla/5.0%20(Windows%20NT%2010.0;%20Win64;%20x64)%20AppleWebKit/537.36%20(KHTML,%20like%20Gecko)%20Chrome/123.0.0.0%20Safari/537.36&locale=en-GB&timezone_id=Europe/London"
```

#### Example Request (without parameters - fallback):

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
