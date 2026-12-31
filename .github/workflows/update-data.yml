import html
import json
import os
import re
import time
import cloudscraper

BASE_URL = "https://hdplay4u.net"
MOVIES_DIR = "Movies"
SERIES_DIR = "Web Series"
MAX_PAGES = 250
DELAY_SEC = 0.5
MAX_RETRIES = 3

# Wrong category fix / force industry: tt_id -> "Bollywood" | "Hollywood" | "South"
INDUSTRY_OVERRIDES = {
    "tt47656914": "South",      # Killer
    "tt0241527": "Hollywood",   # Harry Potter 1
    "tt0295297": "Hollywood",   # Harry Potter 2
    "tt0304141": "Hollywood",   # Harry Potter 3
    "tt0330373": "Hollywood",   # Harry Potter 4
    "tt0373889": "Hollywood",   # Harry Potter 5
    "tt0417741": "Hollywood",   # Harry Potter 6
    "tt0926084": "Hollywood",   # Harry Potter 7 Part 1
    "tt1201607": "Hollywood",   # Harry Potter 7 Part 2
}

# Backup manual movies (jo site par na male to pan auto-update ma safe raheshe)
MANUAL_MOVIES = [
    {
        "id": "tt0241527",
        "title": "Harry Potter and the Sorcerer's Stone",
        "year": 2001,
        "type": "movie",
        "genres": ["Adventure", "Family", "Fantasy"],
        "languages": ["English", "Hindi"],
        "poster": "",
        "industry": "Hollywood",
    },
    {
        "id": "tt0295297",
        "title": "Harry Potter and the Chamber of Secrets",
        "year": 2002,
        "type": "movie",
        "genres": ["Adventure", "Family", "Fantasy"],
        "languages": ["English", "Hindi"],
        "poster": "",
        "industry": "Hollywood",
    },
    {
        "id": "tt0304141",
        "title": "Harry Potter and the Prisoner of Azkaban",
        "year": 2004,
        "type": "movie",
        "genres": ["Adventure", "Family", "Fantasy"],
        "languages": ["English", "Hindi"],
        "poster": "",
        "industry": "Hollywood",
    },
    {
        "id": "tt0330373",
        "title": "Harry Potter and the Goblet of Fire",
        "year": 2005,
        "type": "movie",
        "genres": ["Adventure", "Family", "Fantasy"],
        "languages": ["English", "Hindi"],
        "poster": "",
        "industry": "Hollywood",
    },
    {
        "id": "tt0373889",
        "title": "Harry Potter and the Order of the Phoenix",
        "year": 2007,
        "type": "movie",
        "genres": ["Adventure", "Family", "Fantasy"],
        "languages": ["English", "Hindi"],
        "poster": "",
        "industry": "Hollywood",
    },
    {
        "id": "tt0417741",
        "title": "Harry Potter and the Half-Blood Prince",
        "year": 2009,
        "type": "movie",
        "genres": ["Adventure", "Family", "Fantasy"],
        "languages": ["English", "Hindi"],
        "poster": "",
        "industry": "Hollywood",
    },
    {
        "id": "tt0926084",
        "title": "Harry Potter and the Deathly Hallows: Part 1",
        "year": 2010,
        "type": "movie",
        "genres": ["Adventure", "Family", "Fantasy"],
        "languages": ["English", "Hindi"],
        "poster": "",
        "industry": "Hollywood",
    },
    {
        "id": "tt1201607",
        "title": "Harry Potter and the Deathly Hallows: Part 2",
        "year": 2011,
        "type": "movie",
        "genres": ["Adventure", "Family", "Fantasy"],
        "languages": ["English", "Hindi"],
        "poster": "",
        "industry": "Hollywood",
    },
]

LANG_MAP = {
    "hi": "Hindi",
    "en": "English",
    "ta": "Tamil",
    "te": "Telugu",
    "ml": "Malayalam",
    "kn": "Kannada",
    "gu": "Gujarati",
    "pa": "Punjabi",
    "mr": "Marathi",
    "bn": "Bengali",
    "ko": "Korean",
    "ja": "Japanese",
    "zh": "Chinese",
    "es": "Spanish",
    "fr": "French",
    "de": "German",
    "bho": "Bhojpuri",
}

GENRE_MAP = {
    "action-adventure": "Action & Adventure",
    "sci-fi-fantasy": "Sci-Fi & Fantasy",
    "war-politics": "War & Politics",
    "science-fiction": "Science Fiction",
}

CARD_RE = re.compile(
    r'<article\b[^>]*class=["\'][^"\']*\bposter-card\b[^"\']*["\'][^>]*>.*?</article>',
    re.S | re.I,
)
HREF_RE = re.compile(
    r'href=["\'](?:https?://[^/"\']+)?/(watch|movie|series)/(tt\d+)',
    re.I,
)
TITLE_RE = re.compile(r'data-title="([^"]*)"', re.I)
YEAR_RE = re.compile(r'data-year="([^"]*)"', re.I)
GENRES_RE = re.compile(r'data-genres="([^"]*)"', re.I)
LANGS_RE = re.compile(r'data-langs="([^"]*)"', re.I)
IMG_RE = re.compile(r'<img[^>]+src="([^"]+)"', re.I)


def parse_genres(raw: str) -> list[str]:
    out = []
    for g in raw.split(","):
        g = g.strip().lower()
        if not g:
            continue
        out.append(GENRE_MAP.get(g, g.replace("-", " ").title()))
    return out


def parse_langs(raw: str) -> list[str]:
    out = []
    for code in raw.split(","):
        code = code.strip().lower()
        if not code:
            continue
        out.append(LANG_MAP.get(code, code.upper()))
    return out


def get_with_retry(scraper, url: str):
    for attempt in range(1, MAX_RETRIES + 1):
        try:
            res = scraper.get(url, timeout=25)
            if res.status_code == 200:
                return res
            print(f"  HTTP {res.status_code} (attempt {attempt}/{MAX_RETRIES})")
            if res.status_code in (403, 429, 500, 502, 503, 504):
                time.sleep(attempt * 2)
                continue
            return res
        except Exception as e:
            print(f"  Request error (attempt {attempt}/{MAX_RETRIES}): {e}")
            time.sleep(attempt * 2)
    return None


def fetch_section(scraper, query: str) -> list[dict]:
    items = {}
    for page in range(1, MAX_PAGES + 1):
        url = f"{BASE_URL}/?{query}&page={page}"
        print(f"Fetching: {url}")
        res = get_with_retry(scraper, url)
        if not res or res.status_code != 200:
            print(f"  Failed on page {page}, stopping section.")
            break

        cards = CARD_RE.findall(res.text)
        if not cards:
            break

        added = 0
        for card in cards:
            hm = HREF_RE.search(card)
            if not hm:
                continue
            kind_raw, tt_id = hm.group(1).lower(), hm.group(2).lower()
            if tt_id in items:
                continue

            tm = TITLE_RE.search(card)
            ym = YEAR_RE.search(card)
            gm = GENRES_RE.search(card)
            lm = LANGS_RE.search(card)
            im = IMG_RE.search(card)

            title = html.unescape(tm.group(1)).strip() if tm else tt_id
            year_str = ym.group(1).strip() if ym else ""
            year = int(year_str) if year_str.isdigit() else None

            items[tt_id] = {
                "id": tt_id,
                "title": title,
                "year": year,
                "type": "movie" if kind_raw in ("watch", "movie") else "series",
                "genres": parse_genres(gm.group(1)) if gm else [],
                "languages": parse_langs(lm.group(1)) if lm else [],
                "poster": im.group(1).strip() if im else "",
            }
            added += 1

        if added == 0:
            break
        time.sleep(DELAY_SEC)

    return list(items.values())


def save_json(folder: str, filename: str, data: list[dict], allow_empty: bool = False) -> None:
    if not data and not allow_empty:
        print(f"Skipped {folder}/{filename}: 0 items fetched (keeping existing file safe).")
        return
    os.makedirs(folder, exist_ok=True)
    path = os.path.join(folder, filename)
    with open(path, "w", encoding="utf-8") as f:
        json.dump(data, f, indent=2, ensure_ascii=False)
    print(f"Saved {path}: {len(data)} items")


def main() -> None:
    scraper = cloudscraper.create_scraper(
        browser={"browser": "chrome", "platform": "windows", "mobile": False}
    )

    series_industry = {}
    series_fallback = {}

    sources = [
        ("Bollywood", "industry=bollywood", "bollywood.json"),
        ("Hollywood", "industry=hollywood", "hollywood.json"),
        ("South", "tag=south", "south.json"),
    ]

    movies_by_industry = {ind: {} for ind, _, _ in sources}
    movies_by_industry["Other"] = {}
    fetched_counts = {ind: 0 for ind, _, _ in sources}
    assigned_movie_ids = set()

    # 1. Fetch main industry sections
    for industry, query, _ in sources:
        fetched = fetch_section(scraper, query)
        for item in fetched:
            tt_id = item["id"].lower()
            target_industry = INDUSTRY_OVERRIDES.get(tt_id, industry)
            if item["type"] == "movie":
                fetched_counts[industry] += 1
                entry = dict(item)
                entry["industry"] = target_industry
                if target_industry in movies_by_industry:
                    movies_by_industry[target_industry][tt_id] = entry
                    assigned_movie_ids.add(tt_id)
            else:
                series_industry.setdefault(tt_id, target_industry)
                if tt_id not in series_fallback:
                    entry = dict(item)
                    entry["industry"] = target_industry
                    series_fallback[tt_id] = entry

    # 2. Fetch ALL movies (type=movie) so untagged/other movies are never missed
    all_movies = fetch_section(scraper, "type=movie")
    for item in all_movies:
        if item["type"] != "movie":
            continue
        tt_id = item["id"].lower()
        if tt_id in assigned_movie_ids:
            continue
        target_industry = INDUSTRY_OVERRIDES.get(tt_id, "Other")
        entry = dict(item)
        entry["industry"] = target_industry
        movies_by_industry[target_industry][tt_id] = entry
        assigned_movie_ids.add(tt_id)

    # 3. Merge manual movies only if not already fetched live
    for manual in MANUAL_MOVIES:
        tt_id = manual["id"].lower()
        if tt_id in assigned_movie_ids:
            continue
        target_industry = INDUSTRY_OVERRIDES.get(tt_id, manual.get("industry", "Hollywood"))
        entry = dict(manual)
        entry["id"] = tt_id
        entry["industry"] = target_industry
        movies_by_industry[target_industry][tt_id] = entry
        assigned_movie_ids.add(tt_id)

    # 4. Save Bollywood, Hollywood, South
    for industry, _, out_file in sources:
        if fetched_counts[industry] == 0:
            print(f"Skipped {MOVIES_DIR}/{out_file}: 0 live movies fetched.")
            continue
        save_json(MOVIES_DIR, out_file, list(movies_by_industry[industry].values()))

    # 5. Save remaining movies into Movies/other.json
    if all_movies:
        save_json(MOVIES_DIR, "other.json", list(movies_by_industry["Other"].values()), allow_empty=True)
    else:
        print("Skipped Movies/other.json: type=movie returned 0 items.")

    # 6. Fetch all web series into "Web Series/series.json"
    all_series = fetch_section(scraper, "type=series")
    series_map = {}
    for item in all_series:
        if item["type"] != "series":
            continue
        tt_id = item["id"].lower()
        entry = dict(item)
        if tt_id in series_industry:
            entry["industry"] = series_industry[tt_id]
        series_map[tt_id] = entry

    for tt_id, entry in series_fallback.items():
        if tt_id not in series_map:
            series_map[tt_id] = entry

    save_json(SERIES_DIR, "series.json", list(series_map.values()))

    print(
        f"Summary -> Bollywood: {len(movies_by_industry['Bollywood'])}, "
        f"Hollywood: {len(movies_by_industry['Hollywood'])}, "
        f"South: {len(movies_by_industry['South'])}, "
        f"Other: {len(movies_by_industry['Other'])}, "
        f"Series: {len(series_map)}"
    )


if __name__ == "__main__":
    main()
