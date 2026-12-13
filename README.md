# Skills المعلّم

مجموعة Skills لـ Claude مخصصة للمعلم: التصميم، والبرمجة، وتحضير الدروس، والسلايدات، والشروح، والمواقع، والألعاب التعليمية للأطفال، والمونتاج.

- `.claude/skills/`: الـ Skills نفسها (41 skill)، وتعمل تلقائيًا في Claude Code.
- `CLAUDE.md`: تعريف «أنا معلم» وطريقة العمل المفضلة، ويُقرأ تلقائيًا في Claude Code.
- `claude-ai-uploads/`: نسخة مضغوطة (zip) من كل skill لرفعها في claude.ai أو تطبيق Claude.
- `SECURITY-REVIEW.md`: مصادر كل skill ونتيجة الفحص الأمني.

## كيف تكون متاحة في كل محادثة

**1) Claude Code (هذا المستودع):** أي جلسة تفتحها على هذا المستودع تحمّل الـ Skills و`CLAUDE.md` تلقائيًا، ولا تحتاج أي خطوة إضافية.

**2) claude.ai وتطبيق Claude (الجوال والكمبيوتر):** تحتاج الرفع مرة واحدة فقط:
1. نزّل ملفات `.zip` التي تحتاجها من مجلد `claude-ai-uploads/`.
2. افتح **Settings ← Capabilities** وتأكد أن **Code execution** و **Skills** مفعّلة.
3. في قسم Skills اضغط **Upload skill** وارفع كل ملف zip.
4. لتعريف «أنا معلم» في كل محادثة: افتح **Settings ← Profile** وانسخ محتوى `CLAUDE.md` إلى خانة التفضيلات الشخصية (personal preferences).

ملاحظة: Skills ‏`docx` و`pdf` و`pptx` و`xlsx` موجودة أصلًا في claude.ai من Anthropic، فلا تحتاج رفعها هناك.

**3) Claude Code على جهازك الشخصي (لكل المشاريع):** انسخ محتويات `.claude/skills/` إلى `~/.claude/skills/` وانسخ `CLAUDE.md` إلى `~/.claude/CLAUDE.md`.

## الـ Skills حسب المجال

| المجال | الـ Skills |
|---|---|
| تحضير الدروس والتقييم | lesson-plan، rubric، concept-map، lecture-to-study-guide، classroom-teaching-assessment، literacy-eal-discourse، inclusion-wellbeing-srl، ai-literacy-learning-design، global-nature-montessori، leadership-pd-curriculum، historical-thinking-sources، systems-orchestrators-frameworks |
| الشرح والتدريس | eli5، socratic-tutor، circle-time، arts-crafts، arabic-writing |
| السلايدات والملفات | pptx، frontend-slides، docx، pdf، xlsx، theme-factory |
| التصميم | canvas-design، frontend-design، algorithmic-art، web-design-guidelines |
| المواقع والألعاب | web-artifacts-builder، webapp-testing، kids-educational-games |
| المونتاج والفيديو | video-montage، remotion-best-practices، remotion-create، remotion-captions، remotion-render |
| البرمجة | brainstorming، systematic-debugging، test-driven-development، verification-before-completion، skill-creator |
| البحث عن Skills | find-skills |
