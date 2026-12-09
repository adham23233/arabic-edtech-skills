# مستودع المهارات التربوية العربية للوكلاء الذكيين (Arabic EdTech Skills)

[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-skills.sh-0D7377?style=for-the-badge)](https://skills.sh/)
[![License: MIT](https://img.shields.io/badge/License-MIT-1B365D?style=for-the-badge)](LICENSE)
[![Language: Arabic](https://img.shields.io/badge/Language-العربية%20%7C%20AR-B45309?style=for-the-badge)](#المهارات-المتوفرة)

مستودع مفتوح المصدر يضم حزمة **مهارات تربوية وتقنية متخصصة باللغة العربية** لوكلاء الذكاء الاصطناعي (مثل **Antigravity** و**Claude Code** و**Cursor**)، متوافقة تمامًا مع منظومة [vercel-labs/skills](https://github.com/vercel-labs/skills) وقابلة للتثبيت المباشر عبر `npx skills add`.

> **English Summary:** An open-source collection of Arabic Educational Technology (EdTech) Agent Skills covering Instructional Design (ADDIE/UDL), E-Assessment & Rubrics, Peer-Reviewed Educational Research (APA 7th / JARS / PRISMA 2020), and E-Learning Course Quality Assurance (Quality Matters & WCAG 2.1 AA).

---

## المهارات المتوفرة

| المهارة (`Skill`) | المسار | التخصص والوظيفة |
| :--- | :--- | :--- |
| **`arabic-instructional-design`** | `skills/arabic-instructional-design/SKILL.md` | تصميم الوحدات والمقررات الإلكترونية وفق نموذج **ADDIE** وتصنيف **بلوم المعدّل** ومبادئ **UDL** و**ماير للوسائط المتعددة**. |
| **`arabic-e-assessment`** | `skills/arabic-e-assessment/SKILL.md` | بناء جداول المواصفات، وبنوك الأسئلة متعددة المستويات مع التغذية الراجعة التفسيرية، وسلالم التقدير (**Rubrics**). |
| **`arabic-edtech-research`** | `skills/arabic-edtech-research/SKILL.md` | إعداد وتحكيم الأبحاث التربوية المحكّمة وفق معايير **Q1/Q2** (**IMRAD**، **APA 7th**، **JARS**، **PRISMA 2020**) وبوابة منع الهلوسة المرجعية. |
| **`arabic-course-qa-review`** | `skills/arabic-course-qa-review/SKILL.md` | مراجعة وتدقيق جودة المقررات الإلكترونية العربية وفق معايير **Quality Matters (QM)** وإمكانية الوصول **WCAG 2.1 AA** ودعم **RTL**. |

---

## التثبيت السريع عبر `Skills CLI`

### تثبيت جميع المهارات دفعة واحدة (عالميًا):
```bash
npx skills add adham23233/arabic-edtech-skills -g -y
```

### تثبيت مهارة واحدة محددة:
```bash
# مهارة التصميم التعليمي
npx skills add adham23233/arabic-edtech-skills@arabic-instructional-design -g -y

# مهارة التقويم الإلكتروني وسلالم التقدير
npx skills add adham23233/arabic-edtech-skills@arabic-e-assessment -g -y

# مهارة البحث التربوي المحكّم
npx skills add adham23233/arabic-edtech-skills@arabic-edtech-research -g -y

# مهارة مراجعة جودة المقررات الإلكترونية
npx skills add adham23233/arabic-edtech-skills@arabic-course-qa-review -g -y
```

*(على نظام Windows PowerShell عند حظر السكربتات، استخدم `npx.cmd` بدلًا من `npx`).*

---

## هيكل المستودع

```text
arabic-edtech-skills/
├── README.md
├── LICENSE
├── .gitignore
└── skills/
    ├── arabic-instructional-design/
    │   └── SKILL.md
    ├── arabic-e-assessment/
    │   └── SKILL.md
    ├── arabic-edtech-research/
    │   └── SKILL.md
    └── arabic-course-qa-review/
        └── SKILL.md
```

---

## المساهمة في تطوير المستودع (Contributing)

نرحّب بمساهمات الباحثين والمتخصصين في تكنولوجيا التعليم والمناهج وطرق التدريس لإضافة مهارات عربية جديدة أو تحسين المهارات الحالية:
1. انسخ المستودع (`Fork`) وأنشئ فرعًا جديدًا (`git checkout -b feat/new-skill`).
2. أنشئ مجلدًا جديدًا داخل `skills/<skill-name>/` وأضف ملف `SKILL.md` متضمنًا بيانات `YAML Frontmatter` (`name` و`description`) وقائمة تحقق جودة إلزامية.
3. افتح طلب دمج (`Pull Request`) مع مثال تطبيقي يوضح أثر المهارة.

---

## الرخصة (License)

هذا المشروع مفتوح المصدر ومرخّص بموجب رخصة **MIT** — انظر ملف [LICENSE](LICENSE) للتفاصيل.
