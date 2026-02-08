# Catalog Request

The client requests catalog content by calling the addon's catalog endpoint.

---

## Request URL Format

```
{baseUrl}/catalog/{type}/{id}.json
{baseUrl}/catalog/{type}/{id}/{extraArgs}.json
```

**Examples:**
```
# Basic catalog request
https://addon.example.com/catalog/movie/top.json

# With search query
https://addon.example.com/catalog/movie/top/search=matrix.json

# With genre filter
https://addon.example.com/catalog/series/top/genre=Action.json

# With pagination
https://addon.example.com/catalog/movie/top/skip=100.json

# Combined extras
https://addon.example.com/catalog/movie/top/genre=Comedy&skip=50.json
```

---

## Request Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `type` | string | Content type: `movie` or `series`. |
| `id` | string | Catalog identifier from the manifest. |
| `extra` | object | Additional parameters (see Extra Properties). |

---

## Extra Properties

| Property | Type | Description |
|----------|------|-------------|
| `search` | string | Search query string. |
| `genre` | string | Filter by genre. |
| `skip` | number | Number of items to skip for pagination. |

---

## Supported Content Types

| Type | Description |
|------|-------------|
| `movie` | Feature films |
| `series` | TV series with episodes |

---

## Expected Response

The addon must return a JSON object with a `metas` array:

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