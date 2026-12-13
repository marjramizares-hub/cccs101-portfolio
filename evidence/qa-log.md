# QA Log: Juan Dela Cruz

## Test Matrix
Legend: PASS, FAIL (bug ID), or FIXED (bug ID, retested)

| Page | HTML valid | 1280 px | 768 px | 375 px | 320 px | Keyboard + skip link | Second browser:Brave |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| index.html | PASS | PASS | PASS | PASS | PASS | PASS | PASS |
| about.html | PASS | PASS | PASS | PASS | PASS | PASS | PASS |
| projects.html | PASS | PASS | PASS | PASS | PASS | PASS | PASS |
| domains.html | PASS | PASS | PASS | PASS | PASS | PASS | PASS |
| reflections.html | PASS | PASS | PASS | PASS | PASS | PASS | PASS |
| contact.html | FIXED (B01) | PASS | PASS | PASS | PASS | PASS | PASS |

CSS validator (style.css): PASS
Lighthouse Accessibility (live home page): 96

## Bug Log

| Bug ID | What Happened | Cause | Fix | Commit |
| :---: | :--- | :--- | :--- | :--- |
| B01 | There are stray end tags | Non-indention of some of the codes so | removed stray end tags | fix: let cards shrink so code blocks scroll inside them |

