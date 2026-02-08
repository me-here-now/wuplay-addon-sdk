# Stream Request

The client requests streams by calling the addon's stream endpoint.

---

## Request URL Format

```
{baseUrl}/stream/{type}/{id}.json
```

**Examples:**
```
# Movie
https://addon.example.com/stream/movie/tt1234567.json

# Series episode (season 2, episode 5)
https://addon.example.com/stream/series/tt1234567:2:5.json
```

---

## Request Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `type` | string | Content type: `movie` or `series`. |
| `id` | string | Movie/series ID (see ID Format below). |

---

## ID Format

| Type | Format | Example |
|------|--------|---------|
| Movie | `{id}` | `tt1234567` |
| Series | `{id}:{season}:{episode}` | `tt1234567:2:5` |

**Notes:**
- Season and episode are 1-indexed integers
- The colon (`:`) separator is used for series

---

## Supported Content Types

| Type | Description |
|------|-------------|
| `movie` | Feature films |
| `series` | TV series episodes |

---

## Expected Response

The addon must return a JSON object with a `streams` array:

```json
{
    "streams": [
        {
            "name": "1080p",
            "description": "WEB-DL | AAC | 2.1 GB",
            "url": "https://example.com/stream/video.mp4",
            "behaviorHints": {
                "bingeGroup": "example-addon"
            }
        }
    ]
}
```

See [Stream Response](../responses/stream.md) for the full stream object specification.

---

*Document validated against codebase on 2026-01-20.*
