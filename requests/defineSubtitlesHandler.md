# Subtitles Request

The client requests subtitles by calling the addon's subtitles endpoint.

---

## Request URL Format

```
{baseUrl}/subtitles/{type}/{id}.json
{baseUrl}/subtitles/{type}/{id}/{extra}.json
```

**Examples:**
```
# Movie (basic)
https://addon.example.com/subtitles/movie/tt1234567.json

# Movie (with extras for hash-based matching)
https://addon.example.com/subtitles/movie/tt1234567/videoHash=abc123&videoSize=2147483648&filename=Movie.mkv.json

# Series episode (season 2, episode 5)
https://addon.example.com/subtitles/series/tt1234567:2:5.json
```

---

## Request Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `type` | string | Content type: `movie` or `series`. |
| `id` | string | Movie/series ID (e.g., "tt1234567"). |

---

## Extra Parameters (Optional)

When available from the stream's `behaviorHints`, the client appends additional parameters to help identify correct subtitles. These are querystring-encoded in the URL path segment.

| Parameter | Type | Description |
|-----------|------|-------------|
| `videoHash` | string | OpenSubtitles hash of the video file. |
| `videoSize` | string | File size in bytes (as string). |
| `filename` | string | Original video filename. |

---

## ID Format

| Type | Format | Example |
|------|--------|---------|
| Movie | `{id}` | `tt1234567` |
| Series | `{id}:{season}:{episode}` | `tt1234567:2:5` |

---

## Supported Content Types

| Type | Description |
|------|-------------|
| `movie` | Feature films |
| `series` | TV series episodes |

---

## Expected Response

The addon must return a JSON object with a `subtitles` array:

```json
{
    "subtitles": [
        {
            "id": "1",
            "url": "https://example.com/subs/en.srt",
            "lang": "eng"
        }
    ]
}
```

See [Subtitles Response](../responses/subtitles.md) for the full subtitles object specification.

---

*Document validated against codebase on 2026-01-20.*
