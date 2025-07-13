## 1. Endpoints

### 1.1. Get a paginated list of schools

```
GET /api/schools
```

**Query parameters** (all optional):

| Name                        | Type    | Description                                            |
| --------------------------- | ------- | ------------------------------------------------------ |
| `voivodeship_ids`           | string  | comma‑separated list of voivodeship IDs (e.g. `1,5,8`) |
| `county_ids`                | string  | comma‑separated list of county IDs                     |
| `borough_ids`               | string  | comma‑separated list of borough IDs                    |
| `locality_ids`              | string  | comma‑separated list of locality IDs                   |
| `typ_id`                    | integer | filter by school type ID                               |
| `status_publicznoprawny_id` | integer | filter by public/legal status ID                       |
| `kategoria_uczniow_id`      | integer | filter by student category ID                          |
| `etap_ids`                  | string  | comma‑separated list of education‑stage IDs            |
| `ksztalcenie_ids`           | string  | comma‑separated list of vocational‑training‑IDs        |
| `score_min`, `score_max`    | number  | score range filters (e.g. `score_min=50&score_max=80`) |
| `page`                      | integer | page number (default: `1`)                             |
| `size`                      | integer | items per page (default: `50`, max: `500`)             |

> **Why query parameters?**
>
> - **Discoverability**: clients see at a glance what they can filter on.
> - **Caching & bookmarking**: filter URLs are unique and cacheable.
> - **Incremental enhancement**: you can add new filters (e.g. by director name, number of students) simply by introducing new params, without changing your paths or HTTP verbs.

#### Example request

```http
GET /api/schools?
    voivodeship_ids=2,5
    &score_min=60
```

#### Example JSON response (only necessary information about school displayed as a point on the map)

```json
{
	"data": [
		{
			"id": 156,
			"nazwa": "Zespół Szkół nr 3",
			"geolokalizacja_latitude": 52.2297,
			"geolokalizacja_longitude": 21.0122,
			"score": 78.4,
			"typ": "Technikum",
			"status_publicznoprawny": "Publiczna"
		}
		/* …more schools… */
	]
}
```

---

### 1.2. Get details for a single school

```
GET /api/schools/{id}
```

- **Path parameter**:

    - `id` (integer) — the primary key of the school.

#### Example

```http
GET /api/schools/156
```

```json
{
	"id": 156,
	"numer_rspo": 102345,
	"nazwa": "Zespół Szkół nr 3"
	/* …all detailed information about school… */
}
```

---

## 2. Hierarchy endpoints

To dynamically populate filter dropdowns (e.g. “list all counties in voivodeship 2”):

```http
GET /api/voivodeships
GET /api/voivodeships/{voivodeship_id}/counties
GET /api/counties/{county_id}/boroughs
GET /api/boroughs/{borough_id}/localities
```

Each returns an array of `{ id, name }`.

---
