# Mobile bubble-sheet grader

**[Open the app: moustafamzaalouk.github.io/bubble-sheet-mobile](https://moustafamzaalouk.github.io/bubble-sheet-mobile/)**

A trial tool for teachers who grade on paper. Print the 20-question answer sheet, photograph one sheet with all four corner markers visible, review every answer, and export the score as CSV. The image is read inside the browser: no account, no upload, no server. Use sheets without student names, and never rely on a score you have not reviewed.

![The app landing page](docs/screenshots/home.png)

## What it does

- **Printable sheet:** an A4 page with 20 questions, four bubbles each (A-D) and four black corner markers. The PDF is generated in the page itself; there is no external file.
- **On-device reading:** pick a photo or open the camera, and the image is analysed in the browser. Nothing is uploaded or stored.
- **Perspective correction:** it finds the four corner markers, corrects the perspective, and compares each mark against the paper around it rather than against a fixed brightness threshold.
- **Mandatory review:** every question shows its status (read, more than one mark, unclear shading). Anything doubtful is highlighted and must be answered by hand. The score is withheld until the review is confirmed.
- **Answer key and CSV:** type a 20-letter key (A-D), the app scores the sheet, and you download the result as CSV.

![A sheet after reading: green is the suggested answer, orange needs review](docs/screenshots/detection.png)

![The review table: status per question and a correction dropdown](docs/screenshots/review.png)

The screenshots show the app in Arabic, which is the language of the teachers it is built for. The interface is Arabic by design; this README is in English.

## How it works

GitHub Pages serves a standalone HTML app with the A4 template, a sample photo, the app code and the MIT-licensed js-aruco2 marker detector embedded. The app detects the four registration markers, corrects the perspective, compares the ink inside each bubble with the local paper around it, allows corrections to all 20 questions, and shows a score only after manual review. No backend, analytics, storage or accounts.

Detection is a contrast comparison, not a trained model. Anything ambiguous, doubled or erased is flagged rather than guessed, which is why the review step is required rather than optional.

## Trial checks

| Camera-style synthetic images of this template | Sheets |
| --- | ---: |
| All 20 answers read correctly, no individual review flags | 9 |
| Read with at least one answer flagged for review | 29 |
| Refused the image and asked for a retake | 8 |
| Any mismatched unflagged answer | 0 |

The 38 accepted images had 600 unflagged and 160 flagged answers in total. The artificial set included perspective, a cropped marker, shadow, crease and curl, motion blur, compression, low resolution, a desktop background, marks drawn outside circles, different ink strengths, erasures and double marks. Marked blanks are also flagged, because a blank can be a weak mark. Very blurred, very small or cropped images can be rejected. Curl can trigger widespread flags; flatten the sheet before shooting.

Four real camera images from the MIT-licensed [OMRChecker sample repository](https://github.com/Udayraj123/OMRChecker/) used other layouts and were correctly rejected as unsupported. They are not republished here.

These are synthetic test cases of one template, not a real-world accuracy estimate and not a field trial. A live-classroom trial on anonymous sheets is still needed, and the manual review step should stay in use even when a sheet raises no flags.

## Known limits

- One template only: 20 questions, four options. No other layouts, no student numbers, no barcodes.
- One sheet at a time, one photo per sheet.
- All four corner markers must be complete and visible in the photo.
- Very blurred, very small or cropped photos are refused with a retake request.
- No classroom trial on real student sheets yet; the numbers above come from synthetic images of this template.
- Nothing is saved on a server. Everything ends with the page, so the CSV is your only copy.

## Run it locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

`index.html` is the only file the app needs. The browser camera requires HTTPS or localhost.

## Licence

Application code and template: MIT, see [LICENSE](LICENSE).

The [js-aruco2](https://github.com/doubletranslate/js-aruco2) marker detector is embedded in the page and is MIT-licensed; its copyright stays with its authors.
