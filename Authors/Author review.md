---
tags: [author-review]
---
# Author review

Author notes whose **verified** box is still unchecked. Open one, check the person, photo, bio and current affiliation against their own page, then tick `verified` in its properties and it drops off this list.

```dataview
TABLE WITHOUT ID length(rows) AS "Still to verify"
FROM #author
WHERE !verified
GROUP BY true
```

```dataview
TABLE affiliation AS "Affiliation", affiliation-checked AS "Checked", wikidata AS "Wikidata"
FROM #author
WHERE !verified
SORT file.name ASC
```

## Verified

```dataview
LIST
FROM #author
WHERE verified
SORT file.name ASC
```

## Literature notes with author info to check

When you import a paper, Metalogue looks up its lead author in free scholarly databases and rates how sure it is. These notes still have the "I've checked the author information" box unticked. Low ratings first.

```dataview
TABLE author-confidence AS "Confidence", author AS "Authors"
FROM #literature-note
WHERE author-confidence AND !author-checked
SORT choice(author-confidence = "low", 0, choice(author-confidence = "medium", 1, 2)) ASC, file.name ASC
```
