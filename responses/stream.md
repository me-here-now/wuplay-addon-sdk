# Stream Object

The stream object represents a single playable source returned by the `/stream/{type}/{id}.json` endpoint.

---

## Stream Source

| Property | Type | Description |
|----------|------|-------------|
| `url` | string | Direct HTTP(S) URL to a video stream. |

---

## Additional Properties

| Property | Type | Description |
|----------|------|-------------|
| `name` | string | Name of the stream; usually used for stream quality. |
| `description` | string | Description of the stream. |

---

## behaviorHints Object

Optional hints that modify client behavior.

| Property | Type | Description |
|----------|------|-------------|
| `bingeGroup` | string | If defined, sets the stream group for binge watching. |
| `filename` | string | Video filename - passed to subtitle addons. |
| `videoHash` | string | OpenSubtitles hash - passed to subtitle addons. |
| `videoSize` | number | File size in bytes - passed to subtitle addons. |

---

## Example Stream Object

```json
{
    "name": "1080p",
    "description": "WEB-DL | AAC | 2.1 GB",
    "url": "https://example.com/stream/video.mp4",
    "behaviorHints": {
        "bingeGroup": "example-addon"
    }
}
```

---

*Document validated against codebase on 2026-01-20.*