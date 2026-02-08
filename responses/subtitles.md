# Subtitles Object

The subtitles object represents a single subtitle track returned by the `/subtitles/{type}/{id}.json` endpoint.

---

## Properties

| Property | Type | Description |
|----------|------|-------------|
| `id` | string | Unique identifier for the subtitle. |
| `url` | string | URL to the subtitle file. |
| `lang` | string | Language code for the subtitle (ISO 639-2). |

---

## Example Subtitles Response

```json
{
    "subtitles": [
        {
            "id": "1",
            "url": "https://example.com/subs/en.srt",
            "lang": "eng"
        },
        {
            "id": "2",
            "url": "https://example.com/subs/es.srt",
            "lang": "spa"
        }
    ]
}
```

---

*Document validated against codebase on 2026-01-20.*
