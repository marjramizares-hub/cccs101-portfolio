# QA Log: Juan Dela Cruz

## Test Matrix
Legend: PASS, FAIL (bug ID), or FIXED (bug ID, retested)

| Page | HTML valid | 1280 px | 768 px | 375 px | 320 px | Keyboard + skip link | Second browser: Firefox |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| index.html | PASS | PASS | PASS | PASS | PASS | PASS | PASS |
| about.html | PASS | PASS | PASS | PASS | PASS | PASS | PASS |
| projects.html | PASS | PASS | PASS | FIXED (B01) | FIXED (B01) | PASS | PASS |
| domains.html | PASS | PASS | PASS | PASS | FIXED (B02) | PASS | PASS |
| reflections.html | PASS | PASS | PASS | PASS | PASS | PASS | PASS |
| contact.html | PASS | PASS | PASS | PASS | PASS | PASS | PASS |

CSS validator (style.css): PASS
Lighthouse Accessibility (live home page): 96

## Bug Log

| Bug ID | Page and Width | What Happened | Cause | Fix | Commit |
| :---: | :--- | :--- | :--- | :--- | :--- |
| B01 | projects.html, 375 px | Page scrolled sideways by 106 px | Card could not shrink below a long pre line | Added .card { min-width: 0; } | fix: let cards shrink so code blocks 
scroll inside them |
| B02 | domains.html, 320 px | Page scrolled sideways by 25 px | Table wider than the screen | Wrapped the table in a scrollable region | fix: wrap LLM table in a scrollable region |
