# تصحيح البابل شيت بالموبايل

**[جرّبه من المتصفح: moustafamzaalouk.github.io/bubble-sheet-mobile](https://moustafamzaalouk.github.io/bubble-sheet-mobile/)**

نسخة تجريبية للمدرسين. اطبع نموذج الـ٢٠ سؤال من الصفحة، صوّر ورقة واحدة بكل علامات الأركان، راجع كل الإجابات، واحفظ الدرجة CSV. القراءة بتحصل داخل المتصفح، بدون تسجيل وبدون رفع الصورة. جرّب بورق من غير أسماء طلاب، وما تعتمدش على نتيجة من غير مراجعة.

![الصفحة الرئيسية للتطبيق](docs/screenshots/home.png)

## إيه اللي بيعمله

- **نموذج جاهز للطباعة:** ورقة A4 فيها ٢٠ سؤال، كل سؤال أربع دوائر (A–D)، وأربع علامات أركان سوداء. الـPDF متولّد داخل الصفحة، مفيش ملف خارجي.
- **قراءة على الجهاز:** تختار صورة أو تفتح الكاميرا، والصورة بتتحلل في المتصفح. مفيش سيرفر ولا رفع ولا تخزين.
- **تصحيح الميل:** بيلاقي علامات الأركان الأربعة، بيعدّل المنظور، وبيقارن منطقة التظليل بالورق حواليها — مش مجرد عتبة سطوع ثابتة.
- **مراجعة إجبارية:** كل سؤال بيتعرض بحالته (اتقرت / أكثر من علامة / مش واضح تظليل)، والأسئلة المشكوك فيها بتتعلّم بالبرتقالي ولازم تختار لها إجابة. الدرجة مش بتظهر غير بعد ما تأكدت إنك راجعت.
- **مفتاح إجابة وCSV:** تكتب مفتاح الإجابة (٢٠ حرف من A لـ D)، والتطبيق يحسب الدرجة، وتنزّل النتيجة CSV.

![الورقة بعد التصحيح: أخضر للإجابة المقترحة، وبرتقالي للأسئلة اللي محتاجة مراجعة](docs/screenshots/detection.png)

![جدول المراجعة: حالة كل سؤال وتعديل الإجابة](docs/screenshots/review.png)

## How it works

GitHub Pages serves a standalone HTML app with the A4 template, sample photo, app code and the MIT-licensed js-aruco2 detector embedded. The app detects four registration markers, corrects the perspective, compares the mark area to surrounding paper, allows corrections to all 20 questions, and shows a score only after manual review. No backend, analytics, storage, or accounts. To run locally, open `index.html` through a local static web server.

Detection is a contrast comparison, not a trained model: for each bubble the app compares the ink inside the circle against the local paper around it, then flags anything that is ambiguous, doubled, or erased. That is why review is mandatory rather than optional.

## Trial checks

| Camera-style synthetic images of this template | Sheets |
| --- | ---: |
| All 20 answers read correctly, no individual review flags | 9 |
| Read with at least one answer flagged for review | 29 |
| Refused the image and asked for a retake | 8 |
| Any mismatched unflagged answer | 0 |

The 38 accepted images had 600 unflagged and 160 flagged answers in total. The artificial set included perspective, a cropped marker, shadow, crease and curl, motion blur, compression, low resolution, a desktop background, marks drawn outside circles, different ink strengths, erasures and double marks. Marked blanks are also flagged because a blank can be a weak mark. Very blurred, very small or cropped images can be rejected. Curl can trigger widespread flags; flatten the sheet before shooting. Four real camera image files from the MIT-licensed [OMRChecker sample repository](https://github.com/Udayraj123/OMRChecker/) used other layouts and were correctly rejected as unsupported. They were not republished. These are test cases, not a real-world accuracy estimate or a field trial. One template only.

A live-classroom trial on anonymous sheets is still needed. Keep the manual review step in use even if a sheet has no flags.

## الحدود المعروفة

- نموذج واحد بس، ٢٠ سؤال و٤ اختيارات. مفيش دعم لنماذج تانية أو أرقام جلوس أو باركود.
- ورقة واحدة في المرة، وصورة واحدة لكل ورقة.
- لازم علامات الأركان الأربعة تكون كاملة وواضحة في الصورة.
- الصور الضبابية جدًا أو الصغيرة أو المقطوعة بتترفض وبتطلب إعادة تصوير.
- مفيش تجربة ميدانية على ورق طلاب حقيقي لحد الآن؛ الأرقام فوق من صور اختبار اصطناعية بنفس النموذج.
- مفيش حفظ للنتائج على السيرفر: كل حاجة بتخلص مع الصفحة، والـCSV هو نسختك الوحيدة.

## التشغيل محليًا

```bash
python3 -m http.server 8000
# افتح http://localhost:8000
```

الملف الوحيد المطلوب هو `index.html`. الكاميرا في المتصفح محتاجة HTTPS أو localhost.

## الترخيص

كود التطبيق والنموذج: MIT — راجع [LICENSE](LICENSE).

كاشف علامات الأركان [js-aruco2](https://github.com/doubletranslate/js-aruco2) مضمّن داخل الصفحة ومرخّص MIT، وحقوقه محفوظة لأصحابه.
