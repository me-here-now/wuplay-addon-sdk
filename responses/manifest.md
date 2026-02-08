# Manifest Object

The manifest object describes an addon's capabilities and is returned by the `/manifest.json` endpoint.

---

## Required Properties

| Property | Type | Description |
|----------|------|-------------|
| `id` | string | Unique addon identifier (e.g., "com.example.addon"). |
| `name` | string | Human-readable addon name. |
| `description` | string | Human-readable description. |
| `version` | string | Addon version in semver format. |
| `resources` | array | Resources supported by addon (see example manifest below). |
| `types` | array | Types supported by addon. Valid values are `movie` and `series`. |
---

## Catalogs

NOTE: Leave this an empty array ([]) if your addon does not provide the catalog resource.

| `catalogs` | array | Array of Catalog objects (see below). |

---

## Catalog Object

Each catalog represents a browseable content collection.

| Property | Type | Description |
|----------|------|-------------|
| `type` | string | Content type: `movie` or `series`. |
| `id` | string | Unique catalog identifier. |
| `name` | string | Display name for the catalog. |
| `extra` | array | Array of Extra objects for filtering (optional). |
| `genres` | array | Array of genre strings for filtering (optional). |
| `isSearch` | boolean | If true, catalog is used for search queries. |

---

## Extra Object

Defines filtering options for a catalog.

| Property | Type | Description |
|----------|------|-------------|
| `name` | string | Filter identifier (e.g., "genre", "search", "skip"). |
| `isRequired` | boolean | If true, filter must be provided in requests. |
| `options` | array | Array of strings, possible values for this property; this is useful for things like genres, where you need the user to select from a pre-set list of options (e.g. { name: "genre", options: ["Action", "Comedy", "Drama"] }); |

---

## Example Manifest

```json
{
    "id": "com.example.addon",
    "version": "1.0.0",
    "name": "Example Addon",
    "description": "Super awesome addon that does cool stuff",    
    "resources": [
        "stream",
        "catalog",
        {
        "name": "meta",
        "types": [
            "movie",
            "series"
        ],
        "idPrefixes": [
            "tt"
        ]
        },
        {
        "name": "subtitles",
        "types": [
            "movie",
            "series"
        ],
        "idPrefixes": [
            "tt"
        ]
        }
    ],
    "types": [
        "movie",
        "series"
    ],
    "catalogs": [
        {
            "type": "movie",
            "id": "top",
            "name": "Top Movies"
        },
        {
            "type": "movie",
            "id": "search",
            "name": "Search",
            "isSearch": true,
            "extra": [
                {
                    "name": "search",
                    "isRequired": true
                }
            ]
        },
        {
            "type": "movie",
            "id": "genre",
            "name": "By Genre",
            "extra": [
                {
                    "name": "genre",
                    "options": ["Action", "Comedy", "Drama"]
                },
                {
                    "name": "skip"
                }
            ]
        }
    ]
}
```

---

## Notes

- The client uses `isSearch: true` to identify search catalogs
- Genre filtering can use either `extra[].options` or the top-level `genres` array
- Catalogs with `extra[].isRequired: true` are excluded from the home screen and only appear in Discover/Search screens
- The `skip` extra is used for pagination

---

*Document validated against codebase on 2026-01-20.*
