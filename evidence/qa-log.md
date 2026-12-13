# QA Log: Juan Dela Cruz

## Test Matrix
Legend: PASS, FAIL (bug ID), or FIXED (bug ID, retested)

| Page | HTML valid | 1280 px | 768 px | 375 px | 320 px | Keyboard + skip link | Second browser:Brave |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| index.html | PASS | PASS | PASS | PASS | PASS | PASS | PASS |
| about.html | FIXED (B03) | PASS | PASS | PASS | PASS | PASS | PASS |
| projects.html | FIXED (B03) | PASS | PASS | PASS | PASS | PASS | PASS |
| domains.html | FIXED (B03)| PASS | PASS | PASS | PASS | PASS | PASS |
| reflections.html | PASS | PASS | PASS | PASS | PASS | PASS | PASS |
| contact.html | FIXED (B01)(B02) | PASS | PASS | PASS | FIXED (B02) | PASS | PASS |

CSS validator (style.css): PASS
Lighthouse Accessibility (live home page): 100

## Bug Log

| Bug ID | What Happened | Cause | Fix | Commit |
| :---: | :--- | :--- | :--- | :--- |
| B01 | There are stray end tags | Non-indention of some of the codes | removed stray end tags | fix: remove stray ends|
| B02 | A bullet points extend past the edge of the screen at 320px mobile view | No style is applied | a left padding was applied to the ul | fix: add padding for ul|
| B03 | Some images needed adjustments, and the Local Needs section lacked an offline alternative.| Image sizing needed correction, and SMS information was missing.| Adjusted selected images and added SMS as an alternative. | fix: add and correct website elements based on peer review |