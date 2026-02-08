# Meta Object

The meta object represents full content details returned by the `/meta/{type}/{id}.json` endpoint.

---

## Required Properties

| Property | Type | Description |
|----------|------|-------------|
| `id` | string | Movie/series ID (e.g., "tt1234567"). |
| `type` | string | Content type: `movie` or `series`. |
| `name` | string | Name of the content. |

---

## Optional Properties

| Property | Type | Description |
|----------|------|-------------|
| `poster` | string | URL to poster image. |
| `posterShape` | string | Poster aspect ratio: `square`, `poster`, `landscape`. |
| `background` | string | URL to background image for detail page. |
| `logo` | string | URL to logo image for detail page. |
| `description` | string | Brief description of the content. |
| `releaseInfo` | string | Year string (e.g., "2024", "2020-2024", "2020-"). |
| `genres` | array | Array of genre strings. |
| `imdbRating` | string | IMDb rating, 0.0 to 10.0. |
| `runtime` | string | Human-readable duration (e.g., "120 min"). |
| `cast` | array | Array of cast member names (strings). |
| `director` | array | Array of director names (strings). |
| `credits_cast` | array | Array of CastMember objects with full details. |
| `credits_crew` | array | Array of CrewMember objects with job details. |
| `trailers` | array | Array of Trailer objects. |
| `videos` | array | Array of Video objects (for series episodes). |
| `behaviorHints` | object | See behaviorHints Object below. |

---

## Video Object

Used for series episodes in the `videos` array.

| Property | Type | Description |
|----------|------|-------------|
| `id` | string | Video identifier (e.g., "tt1234567:1:1"). |
| `title` | string | Episode title. |
| `released` | string | ISO 8601 release date. |
| `thumbnail` | string | URL to episode thumbnail. |
| `season` | number | Season number. |
| `episode` | number | Episode number. |
| `overview` | string | Episode synopsis. |

---

## CastMember Object

Used in the `credits_cast` array for detailed cast information.

| Property | Type | Description |
|----------|------|-------------|
| `id` | number | TMDB person ID. |
| `name` | string | Person's name. |
| `character` | string | Character name in the content. |
| `profile_path` | string | TMDB image path (e.g., "/abc123.jpg"). |

---

## CrewMember Object

Used in the `credits_crew` array for detailed crew information.

| Property | Type | Description |
|----------|------|-------------|
| `id` | number | TMDB person ID. |
| `name` | string | Person's name. |
| `job` | string | Job title (e.g., "Director", "Executive Producer"). |
| `profile_path` | string | TMDB image path (e.g., "/abc123.jpg"). |

---

## Trailer Object

Used in the `trailers` array.

| Property | Type | Description |
|----------|------|-------------|
| `source` | string | YouTube video ID or URL. |

---

## behaviorHints Object

| Property | Type | Description |
|----------|------|-------------|
| `defaultVideoId` | string | Default video ID for immediate playback. |

---

## Example Meta Object (Movie)

```json
{
    "id": "tt1234567",
    "type": "movie",
    "name": "Example Movie",
    "poster": "https://example.com/poster.jpg",
    "background": "https://example.com/background.jpg",
    "logo": "https://example.com/logo.png",
    "description": "A brief description of the movie.",
    "releaseInfo": "2024",
    "genres": ["Action", "Drama"],
    "imdbRating": "8.5",
    "runtime": "120 min",
    "cast": ["Actor One", "Actor Two", "Actor Three"],
    "director": ["Director Name"],
    "credits_cast": [
        {
            "id": 12345,
            "name": "Actor One",
            "character": "Main Character",
            "profile_path": "/abc123.jpg"
        },
        {
            "id": 67890,
            "name": "Actor Two",
            "character": "Supporting Character",
            "profile_path": "/def456.jpg"
        }
    ],
    "credits_crew": [
        {
            "id": 11111,
            "name": "Director Name",
            "job": "Director",
            "profile_path": "/ghi789.jpg"
        },
        {
            "id": 22222,
            "name": "Producer Name",
            "job": "Executive Producer",
            "profile_path": "/jkl012.jpg"
        }
    ],
    "trailers": [
        { "source": "dQw4w9WgXcQ" }
    ]
}
```

---

## Example Meta Object (Series)

```json
{
    "id": "tt1234567",
    "type": "series",
    "name": "Example Series",
    "poster": "https://example.com/poster.jpg",
    "background": "https://example.com/background.jpg",
    "description": "A brief description of the series.",
    "releaseInfo": "2020-2024",
    "genres": ["Drama", "Thriller"],
    "imdbRating": "9.0",
    "cast": ["Lead Actor", "Supporting Actor"],
    "credits_cast": [
        {
            "id": 12345,
            "name": "Lead Actor",
            "character": "Protagonist",
            "profile_path": "/abc123.jpg"
        }
    ],
    "credits_crew": [
        {
            "id": 11111,
            "name": "Series Creator",
            "job": "Director",
            "profile_path": "/ghi789.jpg"
        }
    ],
    "trailers": [
        { "source": "trailer123" }
    ],
    "videos": [
        {
            "id": "tt1234567:1:1",
            "title": "Pilot",
            "season": 1,
            "episode": 1,
            "released": "2020-01-15T00:00:00.000Z",
            "overview": "The series begins..."
        },
        {
            "id": "tt1234567:1:2",
            "title": "Episode Two",
            "season": 1,
            "episode": 2,
            "released": "2020-01-22T00:00:00.000Z",
            "overview": "The story continues..."
        }
    ]
}
```

---

## Example Meta Response

```json
{
    "meta": {
        "id": "tt1234567",
        "type": "movie",
        "name": "Example Movie",
        "poster": "https://example.com/poster.jpg"
    }
}
```

---

*Document validated against codebase on 2026-02-02.*
