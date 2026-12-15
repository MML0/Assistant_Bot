# Making images with GapGPT and MetisAI (for another project or session)

This is what the Bale bot learned about generating images with its two paid providers.
Hand this file to another Claude session or project and it can create images directly from the APIs.

## Keys: read from environment variables, never put them in a file

| Variable | What it is | Where to find it |
|---|---|---|
| `GAPGPT_API_KEY` | GapGPT key (starts with `sk-`) | gapgpt.ir/platform-v2 panel, or `gap_gpt.api_key` in the bot's live `config.php` |
| `METIS_API_KEY` | MetisAI key (starts with `tpsg-`) | MetisAI panel, or `gpt.api_key` in the bot's live `config.php` |

Set them in the shell before running anything:

```bash
export GAPGPT_API_KEY='sk-...'
export METIS_API_KEY='tpsg-...'
```

Rules for the session using this file:
- Never print, log, or commit the keys. Don't put them in a URL.
- Add any `.env` file that holds them to `.gitignore`.
- Each image costs real money on the account. Don't make test images in a loop.

## Providers

| | GapGPT (use first) | MetisAI (backup) |
|---|---|---|
| Base URL | `https://api.gapgpt.ir/v1` | `https://api.metisai.ir/openai/v1` |
| Image model | `gpt-image-2` | `gpt-image-1.5` |
| Endpoint | `POST /images/generations` | `POST /images/generations` |
| What comes back | `data[0].url`: a temporary link (on `s3.aimlapi.com`) you must download | `data[0].b64_json` or `data[0].url`; handle both |
| Typical time | about 10 s at low quality | similar |
| Reachable from | the bot's Iranian host (tested) | the bot's Iranian host only; from a Mac outside Iran it returned nothing |

- `api.gapgpt.app` is shut down. Only `api.gapgpt.ir` works; the keys didn't change.
- Both APIs follow the OpenAI format, with `Authorization: Bearer <key>` and a JSON body.

## Request body (the one the bot uses)

```json
{
  "model": "gpt-image-2",
  "prompt": "a small red apple on a white table",
  "n": 1,
  "size": "1024x1024",
  "quality": "low"
}
```

- Send `quality` (`low`, `medium`, `high`) only for `gpt-image-*` models. `low` is the cheapest.
- `size`: `1024x1024` is safe. Other sizes depend on the model.
- Prompts can be in Persian.

## curl (GapGPT)

```bash
curl -s https://api.gapgpt.ir/v1/images/generations \
  -H "Authorization: Bearer $GAPGPT_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"gpt-image-2","prompt":"a small red apple on a white table","n":1,"size":"1024x1024","quality":"low"}' \
  > answer.json
# Download the image from the link it returns (the link is temporary)
curl -s -o image.png "$(python3 -c 'import json;print(json.load(open("answer.json"))["data"][0]["url"])')"
```

## Python (GapGPT first, MetisAI as backup; standard library only)

```python
import base64, json, os, urllib.request

PROVIDERS = [
    ("gapgpt", "https://api.gapgpt.ir/v1", "gpt-image-2", "GAPGPT_API_KEY"),
    ("metis", "https://api.metisai.ir/openai/v1", "gpt-image-1.5", "METIS_API_KEY"),
]

def make_image(prompt, out_path="image.png", size="1024x1024", quality="low"):
    errors = []
    for name, base, model, env in PROVIDERS:
        key = os.environ.get(env)
        if not key:
            errors.append(f"{name}: {env} not set")
            continue
        body = {"model": model, "prompt": prompt, "n": 1, "size": size}
        if model.startswith("gpt-image"):
            body["quality"] = quality
        req = urllib.request.Request(
            base + "/images/generations", data=json.dumps(body).encode(),
            headers={"Authorization": "Bearer " + key, "Content-Type": "application/json"})
        try:
            with urllib.request.urlopen(req, timeout=120) as r:
                item = json.load(r)["data"][0]
            if item.get("b64_json"):
                data = base64.b64decode(item["b64_json"])
            else:
                with urllib.request.urlopen(item["url"], timeout=40) as r:
                    data = r.read()
            with open(out_path, "wb") as f:
                f.write(data)
            return name, model, out_path
        except Exception as e:  # HTTPError body has the provider's reason
            detail = e.read().decode()[:200] if hasattr(e, "read") else str(e)
            errors.append(f"{name} {model}: {detail}")
    raise RuntimeError("; ".join(errors))

if __name__ == "__main__":
    print(make_image("a small red apple on a white table"))
```

## PHP (same logic as the bot, `src/Media.php::generateImage`)

The bot posts the body above with Guzzle. On an HTTP error it tries the next provider. On success it reads `b64_json` if present, otherwise it downloads `url`. It also checks that the bytes really are an image before using them.

## Other things the same keys can do (tested from the bot's host)

| Task | GapGPT | MetisAI |
|---|---|---|
| Chat text, `POST /chat/completions` | ✅ `gpt-4.1-nano`, `gpt-4o-mini`, `gpt-5.4-nano`, `gpt-5.4-mini` | ✅ `gpt-4o-mini`, `gpt-5.4-nano`, `gpt-5.4-mini` (`gpt-4.1-nano` was shut down) |
| Understanding images: chat with an `image_url` part (a `data:image/png;base64,...` URL works) | ✅ `gpt-4o-mini` | ✅ `gpt-4o-mini` |
| Speech to text, `POST /audio/transcriptions` (multipart) | ✅ `whisper-1`, accepts OGG/M4A/WAV/MP3 | ⚠️ `gpt-transcribe` accepts **only real MP3**; `whisper-1` isn't offered |
| Wallet balance through the API | ❌ not available | ❌ returns 403 |

## Errors you may see

- `HTTP 400 "Audio file might be corrupted or unsupported"` (MetisAI): the file isn't MP3.
- `404 "argument schema for model ... is not found"` (MetisAI): MetisAI doesn't offer that model.
- An empty answer or a timeout from MetisAI: you are calling from outside Iran.
- DNS or connection errors to `api.gapgpt.app`: use `api.gapgpt.ir`.
