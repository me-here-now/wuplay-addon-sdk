# WuPlay - Addon SDK Reference

This documentation describes the subset of the [Stremio Addon SDK](https://github.com/Stremio/stremio-addon-sdk/tree/master/docs/api) supported by this Android TV client.

## Important Note

**This documentation only lists properties that WuPlay supports.** If a property is not listed, assume it is not supported. Support for additional properties may be added based on user feedback.

---

## Why a Subset?

This is a focused subset of the Stremio Addon SDK, prioritizing commonly-used features while keeping implementations lightweight and robust.

This spec supports only **direct HTTP(S) streaming** and does not include some of the grey-area protocols found in the full Stremio Addon SDK (P2P, torrents, usenet).

This documentation serves as a reference for addon developers building compatible addons.

---

## Supported Resources

| Resource | Description |
|----------|-------------|
| Manifest | Addon description and capabilities |
| Catalog | Content collections for Board, Discover, Search |
| Meta | Full item details |
| Stream | Direct HTTP(S) URLs only |
| Subtitles | External subtitle tracks |

---

## Supported Media Types

| Type | Description |
|------|-------------|
| `movie` | Feature films |
| `series` | TV series with episodes |

---

## Documentation

### Requests
- [Catalog Request](requests/defineCatalogHandler.md) - How the client requests catalogs
- [Meta Request](requests/defineMetaHandler.md) - How the client requests metadata
- [Stream Request](requests/defineStreamHandler.md) - How the client requests streams
- [Subtitles Request](requests/defineSubtitlesHandler.md) - How the client requests subtitles

### Responses
- [Manifest](responses/manifest.md) - Addon manifest specification
- [Meta Response](responses/meta.md) - Full metadata specification
- [Stream Response](responses/stream.md) - Stream object specification
- [Subtitles Response](responses/subtitles.md) - Subtitle object specification

---

## SDK Flow

```
1. Client fetches /manifest.json
2. User browses catalogs -> Client fetches /catalog/{type}/{id}.json
3. User selects item -> Client fetches /meta/{type}/{id}.json
4. User plays -> Client fetches /stream/{type}/{id}.json
5. Playback starts -> Client fetches /subtitles/{type}/{id}.json
```

---

## Building Compatible Addons

To build an addon compatible with this client:

1. **Return direct HTTP(S) URLs** in stream responses (no torrent hashes)
2. **Use standard media types** (`movie`, `series`)
3. **Include `bingeGroup`** in behavior hints for series (enables auto-play next episode)
4. **Serve valid JSON** with proper `Content-Type: application/json` headers
5. **Support CORS** if addon is hosted on a different domain

---

## References

- [Official Stremio Addon SDK](https://github.com/Stremio/stremio-addon-sdk) (the client implements a subset)
