---
name: lostark-openapi
description: Use when building or debugging Lost Ark OpenAPI integrations — character lookup, armory, market search, auction queries, game calendar, or news endpoints. Use when hitting rate limits, auth errors, or mapping API responses to app models.
---

# Lost Ark OpenAPI Skill

## Source of Truth

- **Base URL:** `https://developer-lostark.game.onstove.com`
- **Auth:** `Authorization: bearer {YOUR_API_KEY}` (note: lowercase `bearer`, space required)
- **Rate limit:** 100 req/min per client — HTTP 429 on exceed, auto-reset every 60s
- **Content-Type:** `application/json`

## Endpoints Quick Reference

### Characters
| Method | Path | Description |
|--------|------|-------------|
| GET | `/characters/{characterName}/siblings` | All characters on the same account |

### Armories
| Method | Path | Description |
|--------|------|-------------|
| GET | `/armories/characters/{characterName}` | Full profile summary (all data) |
| GET | `/armories/characters/{characterName}/profiles` | Basic profile info |
| GET | `/armories/characters/{characterName}/equipment` | Equipped gear |
| GET | `/armories/characters/{characterName}/avatars` | Avatars |
| GET | `/armories/characters/{characterName}/combat-skills` | Combat skills |
| GET | `/armories/characters/{characterName}/engravings` | Engravings |
| GET | `/armories/characters/{characterName}/cards` | Cards |
| GET | `/armories/characters/{characterName}/gems` | Gems |
| GET | `/armories/characters/{characterName}/colosseums` | Colosseum info |
| GET | `/armories/characters/{characterName}/collectibles` | Collections |
| GET | `/armories/characters/{characterName}/arkpassive` | Ark Passive |
| GET | `/armories/characters/{characterName}/arkgrid` | Ark Grid |

### Markets
| Method | Path | Description |
|--------|------|-------------|
| GET | `/markets/options` | Available filter options (categories, grades, tiers, classes) |
| GET | `/markets/items/{itemId}` | Pricing history for a specific item by ID |
| POST | `/markets/items` | Search active market listings |
| POST | `/markets/trades` | Recently traded items |

**POST `/markets/items` body:**
```json
{
  "Sort": "GRADE | YDAY_AVG_PRICE | RECENT_PRICE | CURRENT_MIN_PRICE",
  "CategoryCode": 0,
  "ItemTier": 0,
  "ItemGrade": "",
  "ItemName": "",
  "CharacterClass": "",
  "PageNo": 1,
  "SortCondition": "ASC | DESC"
}
```

### Auctions
| Method | Path | Description |
|--------|------|-------------|
| GET | `/auctions/options` | Filter metadata (item levels, grades, skill options, etc.) |
| POST | `/auctions/items` | Search active auction listings |

**POST `/auctions/items` body:**
```json
{
  "ItemLevelMin": 0,
  "ItemLevelMax": 0,
  "ItemGradeQuality": 0,
  "SkillOptions": [{ "FirstOption": 0, "SecondOption": 0, "MinValue": 0, "MaxValue": 0 }],
  "EtcOptions": [{ "FirstOption": 0, "SecondOption": 0, "MinValue": 0, "MaxValue": 0 }],
  "Sort": "BIDSTART_PRICE | BUY_PRICE | EXPIREDATE | ITEM_GRADE | ITEM_LEVEL | ITEM_QUALITY",
  "CategoryCode": 0,
  "CharacterClass": "",
  "ItemTier": 0,
  "ItemGrade": "",
  "ItemName": "",
  "PageNo": 1,
  "SortCondition": "ASC | DESC"
}
```

### Game Contents
| Method | Path | Description |
|--------|------|-------------|
| GET | `/gamecontents/calendar` | Weekly event calendar with rewards |

**Calendar response fields:** `CategoryName`, `ContentsName`, `ContentsIcon`, `MinItemLevel`, `StartTimes[]`, `Location`, `RewardItems[]`

### News
| Method | Path | Description |
|--------|------|-------------|
| GET | `/news/notices` | Notices (query: `searchText`, `type`: 공지/점검/상점/이벤트) |
| GET | `/news/events` | Events with thumbnail, dates, rewards |
| GET | `/news/alarms` | Push alarms with polling flag |

## Authentication Setup

```swift
// Swift example
var request = URLRequest(url: url)
request.setValue("bearer \(apiKey)", forHTTPHeaderField: "Authorization")
request.setValue("application/json", forHTTPHeaderField: "Content-Type")
```

```kotlin
// Kotlin/Retrofit example
@Headers("Content-Type: application/json")
// Pass via interceptor: "Authorization: bearer $apiKey"
```

## Rate Limit Handling

Check response headers:
- `X-RateLimit-Limit` — max requests/min
- `X-RateLimit-Remaining` — remaining quota
- `X-RateLimit-Reset` — epoch timestamp of reset

On HTTP 429: back off until `X-RateLimit-Reset` epoch.

## Error Codes

| Code | Meaning |
|------|---------|
| 400 | Bad request / invalid params |
| 401 | Missing or invalid auth token |
| 403 | Forbidden |
| 404 | Character/item not found |
| 415 | Unsupported media type |
| 429 | Rate limit exceeded |
| 500/502/503/504 | Server error — retry with backoff |

## Common Mistakes

- **Auth rejected:** `bearer` must be lowercase, single space before token
- **Character not found (404):** Character name is case-sensitive and URL-encoded (use `encodeURIComponent` / `URLEncoder`)
- **Market POST returns empty:** Fetch `/markets/options` first to get valid `CategoryCode` values
- **Auction options mismatch:** `SkillOptions`/`EtcOptions` IDs must come from `/auctions/options` — do not hardcode

## Output Contract

When using this skill, always output:
1. Selected endpoint and reason
2. Required headers (redact API key)
3. Full request params/body
4. Response field mapping to app model
5. Error handling plan (404, 429, 5xx)
