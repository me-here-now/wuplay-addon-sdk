# Meta Request

The client requests full metadata by calling the addon's meta endpoint.

---

## Request URL Format

```
{baseUrl}/meta/{type}/{id}.json
```

**Examples:**
```
# Movie
https://addon.example.com/meta/movie/tt1234567.json

# Series
https://addon.example.com/meta/series/tt1234567.json
```

---

## Request Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `type` | string | Content type: `movie` or `series`. |
| `id` | string | Movie/series ID (e.g., "tt1234567"). |

---

## Supported Content Types

| Type | Description |
|------|-------------|
| `movie` | Feature films |
| `series` | TV series with episodes |

---

## Expected Response

The addon must return a JSON object with a `meta` object:

```json
{
    "meta": {
        "id": "tt1234567",
        "type": "movie",
        "name": "Example Movie",
        "poster": "https://example.com/poster.jpg",
        "background": "https://example.com/background.jpg",
        "description": "A brief description of the movie.",
        "releaseInfo": "2024",
        "genres": ["Action", "Drama"],
        "imdbRating": "8.5",
        "runtime": "120 min",
    }
}
```

See [Meta Response](../responses/meta.md) for the full meta object specification.

---

*Document validated against codebase on 2026-01-20.*
