# تصحيح البابل شيت بالموبايل

نسخة تجريبية للمدرسين. اطبع نموذج الـ٢٠ سؤال من الصفحة، صوّر ورقة واحدة بكل علامات الأركان، راجع كل الإجابات، واحفظ الدرجة CSV. القراءة بتحصل داخل المتصفح، بدون تسجيل وبدون رفع الصورة. جرّب بورق من غير أسماء طلاب، وما تعتمدش على نتيجة من غير مراجعة.

## How it works

GitHub Pages serves a standalone HTML app with the A4 template, sample photo, app code and the MIT-licensed js-aruco2 detector embedded. The app detects four registration markers, corrects the perspective, compares the mark area to surrounding paper, allows corrections to all 20 questions, and shows a score only after manual review. No backend, analytics, storage, or accounts. To run locally, open `index.html` through a local static web server.

## Trial checks

| Camera-style synthetic images of this template | Sheets |
| --- | ---: |
| All 20 answers read correctly, no individual review flags | 9 |
| Read with at least one answer flagged for review | 29 |
| Refused the image and asked for a retake | 8 |
| Any mismatched unflagged answer | 0 |

The 38 accepted images had 600 unflagged and 160 flagged answers in total. The artificial set included perspective, a cropped marker, shadow, crease and curl, motion blur, compression, low resolution, a desktop background, marks drawn outside circles, different ink strengths, erasures and double marks. Marked blanks are also flagged because a blank can be a weak mark. Very blurred, very small or cropped images can be rejected. Curl can trigger widespread flags; flatten the sheet before shooting. Four real camera image files from the MIT-licensed [OMRChecker sample repository](https://github.com/Udayraj123/OMRChecker/) used other layouts and were correctly rejected as unsupported. They were not republished. These are test cases, not a real-world accuracy estimate or a field trial. One template only.

A live-classroom trial on anonymous sheets is still needed. Keep the manual review step in use even if a sheet has no flags.
