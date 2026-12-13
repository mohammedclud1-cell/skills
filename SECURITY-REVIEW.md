# الفحص الأمني ومصادر الـ Skills

تاريخ الفحص: 2026-12-13. كل Skill نُسخت من مستودع عام على GitHub في الإصدار (commit) المذكور، ثم فُحصت قبل إضافتها.

## ما الذي فُحص

1. **ملفات تنفيذية وثنائية:** لا يوجد أي ملف exe أو dll أو so أو bin. الملفات غير النصية الوحيدة هي خطوط (ttf)، وملف PDF تعريفي في `theme-factory`، وأرشيف مكوّنات واجهة (`web-artifacts-builder/scripts/shadcn-components.tar.gz`). فتحنا الأرشيف، ووجدنا داخله ملفات `.tsx` نصية فقط.
2. **أوامر خطيرة في السكربتات:** بحثنا عن تنزيل وتشغيل مباشر (`curl | sh`)، وفك ترميز مخفي (base64)، والوصول لمفاتيح SSH أو كلمات المرور، و`eval/exec`، والاتصالات الشبكية. لم نجد شيئًا ضارًا. سكربتات الـ Python تستدعي أدوات معروفة فقط (soffice، mmdc، graphviz، claude).
3. **قراءة كاملة للسكربتات من مصادر غير رسمية:** `frontend-slides/scripts/*.sh` تنشر العرض على Vercel أو تصدّره PDF، ولا تعمل إلا بطلب منك. `concept-map/scripts/render.py` يرسم الخرائط الذهنية محليًا. `brainstorming/scripts/server.cjs` خادم محلي على 127.0.0.1 محمي برمز.
4. **حقن تعليمات خفية (prompt injection):** فحصنا كل الملفات النصية بحثًا عن محارف Unicode مخفية، وعبارات مثل «تجاهل التعليمات السابقة» أو «لا تخبر المستخدم»، ومحاولات إرسال بيانات لمواقع خارجية. النتيجة سليمة. المفتاح الوحيد الموجود (Algolia في توثيق Remotion) مفتاح بحث عام مخصص للقراءة فقط.
5. **الروابط الخارجية:** كلها لمواقع رسمية معروفة: remotion.dev، وGoogle Fonts، وschemas.openxmlformats.org، وgithub.com، وjsdelivr، وunpkg، وmermaid.live.

## ما الذي استُبعد ولماذا

- **hook** في حزمة `educator-toolkit` (مستودع GarethManning): لم يكن ضارًا، فهو أمر `printf` فقط، لكنه يحقن تعليمات إلزامية في كل رسالة تكتبها. أخذنا الـ Skills الثماني وحدها بدون الـ hook.
- **mariotristan/kids-learning-games-skill:** مخصص لمشروع شخصي لصاحبه (حسابه واسم شخصيته). بدلًا منه كتبنا `kids-educational-games`.
- **nateherkai/herk-edit-kit:** يعتمد على سكربتات مستودعه وعلى خدمات مدفوعة بمفاتيح API. بدلًا منه كتبنا `video-montage` (يعمل بـ ffmpeg)، وأضفنا Skills Remotion الرسمية.

## المصادر

| الـ Skills | المصدر | Commit | الترخيص |
|---|---|---|---|
| frontend-design, canvas-design, theme-factory, algorithmic-art, pptx, docx, pdf, xlsx, web-artifacts-builder, webapp-testing, skill-creator | anthropics/skills (رسمي من Anthropic) | c82f95b | Apache-2.0 (LICENSE.txt داخل كل مجلد) |
| web-design-guidelines | vercel-labs/agent-skills (رسمي من Vercel) | 18e8440 | كما في المستودع الأصلي |
| remotion-best-practices, remotion-create, remotion-captions, remotion-render | remotion-dev/skills (رسمي من Remotion) | 95b307d | مجاني للأفراد والفرق الصغيرة، والشركات الكبيرة تحتاج رخصة Remotion |
| brainstorming, systematic-debugging, test-driven-development, verification-before-completion | obra/superpowers | 522986d | MIT |
| frontend-slides | zarazhangrui/frontend-slides | 9906a34 | MIT |
| lesson-plan, socratic-tutor, rubric, concept-map, lecture-to-study-guide, circle-time, arts-crafts | Jellypod-Inc/school-skills | cd48479 | MIT |
| eli5 | DreambigOu/ELI5 | a766623 | MIT |
| arabic-writing | ahmeddabak/claude-arabic-writing | 7001831 | MIT |
| classroom-teaching-assessment, literacy-eal-discourse, inclusion-wellbeing-srl, ai-literacy-learning-design, global-nature-montessori, leadership-pd-curriculum, historical-thinking-sources, systems-orchestrators-frameworks | GarethManning/education-agent-skills (educator-toolkit) | 17b648e | CC BY-SA 4.0 |
| find-skills | vercel-labs/skills | — | كما في المستودع الأصلي |
| kids-educational-games, video-montage | مكتوبة خصيصًا لهذا المستودع | — | MIT |

تعديلات بسيطة: اختصرنا وصف `circle-time` و`lecture-to-study-guide` ليناسب حد الـ 1024 حرفًا في claude.ai.

## قبل إضافة أي Skill جديدة

افحصها بالخطوات نفسها: اقرأ ملف SKILL.md وكل سكربت فيها، وتأكد أنه لا يوجد hook يعمل تلقائيًا، وأن المصدر معروف وموثوق.
