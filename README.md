<!-- logo -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="about/logo-dark.svg">
    <img src="about/logo.svg" height="84" alt="Arabic CIS Controls">
  </picture>
</p>
<!-- /logo -->

# ضوابط CIS بالعربية

<div dir="rtl">

شرح بالعربية لضابطين من ضوابط مركز أمن الإنترنت (CIS) ولمجموعات التطبيق الثلاث، ومعه مسرد من 45 مصطلحا، لمن يطبق الضوابط في مؤسسة تعمل بالعربية.

وليس في المستودع ترجمة للضوابط كلها، فالترجمة الرسمية هي [ورقة عمل ضوابط CIS بالعربية](https://www.cisecurity.org/insights/white-papers/cis-controls-v8-1-2-worksheet-arabic) التي ينشرها المركز، وقد أعدها علي العنزي بدعم منه.

## ما في المستودع

| الملف | ما فيه |
|---|---|
| [الضابط الأول](control-01.md) | جرد أصول المؤسسة: لماذا هو الأول، وخطواته، وما تقيسه |
| [الضابط الثالث](control-03.md) | حماية البيانات: الجرد والتصنيف والحماية، وما تفعله إذا تسربت |
| [مجموعات التطبيق](docs/implementation-groups.md) | الفرق بين IG1 وIG2 وIG3، وكيف تختار وتنتقل |
| [المسرد](glossary.md) | 45 مصطلحا بالعربية والإنجليزية ومعانيها |

ابدأ بمجموعات التطبيق لتعرف ما يطلب منك، ثم بالضابط الأول لأن ما بعده يعتمد عليه.

## الضوابط الثمانية عشر

| الرقم | الضابط | اسمه الرسمي |
|---|---|---|
| 1 | جرد أصول المؤسسة ومراقبتها | Inventory and Control of Enterprise Assets |
| 2 | جرد الأصول البرمجية ومراقبتها | Inventory and Control of Software Assets |
| 3 | حماية البيانات | Data Protection |
| 4 | التهيئة الآمنة للأصول والبرمجيات | Secure Configuration of Enterprise Assets and Software |
| 5 | إدارة الحسابات | Account Management |
| 6 | إدارة التحكم في الوصول | Access Control Management |
| 7 | الإدارة المستمرة للثغرات | Continuous Vulnerability Management |
| 8 | إدارة سجلات التدقيق | Audit Log Management |
| 9 | حماية البريد الإلكتروني ومتصفح الويب | Email and Web Browser Protections |
| 10 | الحماية من البرمجيات الخبيثة | Malware Defenses |
| 11 | استعادة البيانات | Data Recovery |
| 12 | إدارة البنية التحتية للشبكة | Network Infrastructure Management |
| 13 | مراقبة الشبكة والدفاع عنها | Network Monitoring and Defense |
| 14 | التوعية الأمنية والتدريب على المهارات | Security Awareness and Skills Training |
| 15 | إدارة مقدمي الخدمات | Service Provider Management |
| 16 | أمن برمجيات التطبيقات | Application Software Security |
| 17 | إدارة الاستجابة للحوادث | Incident Response Management |
| 18 | اختبار الاختراق | Penetration Testing |

المجموعة الأولى 56 إجراء في 15 ضابطا، والثانية 130 إجراء في الضوابط كلها، والثالثة الإجراءات كلها وعددها 153.

## للعمل على الضوابط

| الأداة | ما تفعله |
|---|---|
| [CIS Controls Education Tool](https://siteq8.github.io/cis-edu-tool/) | الإجراءات كلها بالعربية والإنجليزية، وثلاثة أسئلة تعرف منها مجموعتك |
| [CIS Controls Platform](https://siteq8.github.io/cis-controls-platform/) | أدوات مجانية ونصائح لتطبيق كل ضابط |
| [CIS Kuwait Assessment](https://siteq8.github.io/CIS-Kuwait-Assessment/) | تقييم من 72 سؤالا للجهات الحكومية في الكويت |
| [CIS Controls Roadmap Tool](https://siteq8.github.io/cis-controls-tool/) | خطة لتطبيق الضوابط على مراحل، ولكل مرحلة تاريخ |

وللمؤلف [ورقة](https://www.researchgate.net/publication/384449388) عن تطبيق ضوابط CIS في الجهات الحكومية الكويتية.

## الأطر الوطنية

المقابلة بين ضوابط CIS والأطر الوطنية في مشروعين آخرين للمؤلف، هما [Kuwait-NBCC](https://github.com/SiteQ8/Kuwait-NBCC) للضوابط الوطنية الأساسية في الكويت و[NCA ECC Crosswalk](https://github.com/SiteQ8/NCA-ECC-Crosswalk) للضوابط الأساسية للأمن السيبراني في السعودية.

## المساهمة

أكثر ما ينفع هنا تصحيح كلمة في المسرد، أو التنبيه إلى خطوة في الشرح لم تنجح عندك، فافتح بلاغا في صفحة Issues واذكر فيه الموضع والسبب.

</div>

## In English

Arabic explanations of two of the CIS Controls v8.1 and of the implementation groups, with a glossary of 45 terms in Arabic and English. The full official translation is the [Arabic worksheet](https://www.cisecurity.org/insights/white-papers/cis-controls-v8-1-2-worksheet-arabic) that CIS publishes, made by Ali AlEnezi with its support. All 153 safeguards are listed in both languages in the [CIS Controls Education Tool](https://siteq8.github.io/cis-edu-tool/).

<!-- about -->
## The author and the book

<a href="https://cyberingulf.3li.info/"><img src="about/books-en.webp" width="360" align="right" alt="The two books standing side by side, the English textbook in front and the Arabic reference behind it"></a>

Arabic CIS Controls is by [Ali AlEnezi](https://3li.info), a senior security architect in Kuwait who leads security architecture at one of the largest financial institutions in the country and chairs cybersecurity risk committees in the financial sector in Kuwait and the Arabian Gulf.

Its information is used to update his textbook, [Cybersecurity in the Gulf](https://cyberingulf.3li.info/). When a better Arabic word turns up for a term, it is changed here and in the Arabic reference together, so that readers meet the same word in both. It adds:

- The steps of a device inventory, from the first scan to the regular review (chapter 5, Principles of Security Engineering and Risk)
- The steps of protecting data, and what an organization does when it leaks (chapter 10, Data Protection and Privacy Engineering)
- The Arabic for the terms of the controls, for teams that write in both languages (chapter 21, People, Culture and Workforce)

<br clear="both">

<div dir="rtl">

## عن الأداة والكتاب

<a href="https://gulfcyber.3li.info/"><img src="about/books-ar.webp" width="360" align="left" alt="الكتابان واقفان جنبا إلى جنب، المرجع العربي في الأمام والكتاب الإنجليزي خلفه"></a>

شرح بالعربية لضابطين من ضوابط CIS ولمجموعات التطبيق الثلاث، مع مسرد من 45 مصطلحا، لمن يطبق الضوابط في مؤسسة تعمل بالعربية.

الأداة من إعداد [علي العنزي](https://3li.info)، وهو مهندس وقيادي في أمن المعلومات يقود هندسة الأمن في إحدى كبرى المؤسسات المالية في الكويت، ويرأس لجانا لمخاطر الأمن السيبراني في القطاع المالي في الكويت والخليج العربي.

تستخدم معلومات الأداة في تحديث كتابه [«المرجع الخليجي الشامل في الأمن السيبراني»](https://gulfcyber.3li.info/).

حين يظهر لمصطلح مقابل عربي أصح يعدل المسرد والكتاب معا، فيقرأ القارئ الكلمة نفسها في الموضعين.

- المقابل العربي لمصطلحات الضوابط بكلمات يفهمها القارئ من أول مرة (الفصل 1، مدخل إلى أمن المعلومات)
- خطوات جرد الأجهزة، من الفحص الأول إلى المراجعة الدورية (الفصل 3، إدارة المخاطر)
- خطوات حماية البيانات، وما تفعله المؤسسة إذا تسربت (الفصل 11، أمن البيانات والخصوصية)

<br clear="both">

</div>
<!-- /about -->

## License

The text is under the [MIT License](LICENSE). The CIS Controls belong to the Center for Internet Security. This project is independent and is not affiliated with CIS or endorsed by it.
