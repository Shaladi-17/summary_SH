# خارطة المصادر والأصول الأكاديمية لبنك أسئلة CS431 (Source Map)
## CS431: System Programming - Question Bank Provenance & Source Mapping Matrix

> **الإصدار:** 2.0 (النسخة المدققة والنهائية)  
> **تاريخ الاعتماد:** نوفمبر 2026  
> **إجمالي الأسئلة:** 100 سؤال أكاديمي وتطبيقي مدقق  
> **نطاق المقرر:** من المحاضرة التمهيدية إلى نهاية موضوع المحمّلات والروابط (Loaders & Linkers)  
> **المراجع المعتمدة:**
> 1. Leland L. Beck, *System Software: An Introduction to Systems Programming*, 3rd Edition, Addison-Wesley.
> 2. سلايدات ومحاضرات المقرر الجامعي المعتمدة (`systemProgram BG.pdf`, `System Program Ch2.pdf`, `System program Ch3.pdf`).
> 3. بنك الامتحانات الفصلية والنهائية السابقة (`CS431 Exams.pdf`, `final 431 exam.pdf`, `CS431-quiz1.pdf`, `431-Mid1.pdf`, `431-Mid2.pdf`).

---

## 1. ملخص التوزيع الإحصائي والأكاديمي للأسئلة

| الوحدة الدراسية | عدد الأسئلة | نسبة الأسئلة | الموضوعات الرئيسية المغطاة | المرجع الرئيسي في Beck |
|:---|:---:|:---:|:---|:---|
| **الوحدة 1:** معمارية SIC و SIC/XE | 23 | 23% | بنية الآلة، المسجلات، أطوال الكلمات، نمط البيانات، Endianness، صيغ التعليمات (Format 1-4)، أنماط العنونة، الإزاحة | Beck Ch 1 (pp. 4–22), App A |
| **الوحدة 2:** المجمع الأساسي (Pass 1 & Pass 2) | 29 | 29% | وظائف المجمع، تتبع LOCCTR، OPTAB، SYMTAB، توليد شفرة الكائن، سجلات H/T/E، توجيهات المجمع (START, END, BYTE, WORD, RESB, RESW, ORG, USE) | Beck Ch 2 (pp. 40–69) |
| **الوحدة 3:** ميزات المجمع المتقدمة | 23 | 23% | الثوابت الحرفية (Literals & LTORG)، العبارات والرموز المعرفة مسبقاً، كتل البرامج (Program Blocks)، الأقسام التحكمية (CSECT)، سجلات M و R و D | Beck Ch 2 (pp. 69–108) |
| **الوحدة 4:** المحمّلات والروابط (Loaders & Linkers) | 25 | 25% | التحميل، النقل/إعادة التوطين، الربط، المحمل المطلق (Absolute Loader)، المحمل الرابط المباشر (Direct-Linking)، خوارزمية التمريرين للودر، جدول ESTAB، سجلات PROGADDR/CSADDR، خيارات اللودر | Beck Ch 3 (pp. 118–155) |
| **الإجمالي العام** | **100** | **100%** | **تغطية شاملة ومترابطة لجميع أهداف المقرر** | **فصول 1، 2، 3 + ملحق A** |

---

## 2. جدول خارطة المصادر والأصول الأكاديمية (100 سؤال)

| رقم السؤال | الوحدة | الموضوع الأكاديمي | نمط السؤال | الصعوبة | المرجع في كتاب Beck | مصدر المحاضرة | مصدر الامتحان السابق | الأصل والتوثيق الأكاديمي (Provenance) | النماذج الامتحانية |
|:---:|:---:|:---|:---:|:---:|:---|:---|:---|:---|:---|
| **Q01** | الوحدة 1 | System Software vs Application Software | اختيار من متعدد | سهل | Beck 3rd Ed, p. 2-3 | systemProgram BG.pdf (Slide 4) | Fall 2024 Gr_A Q1.a | سؤال مستوحى مباشرة من أسئلة الامتحانات السابقة والمحاضرة التمهيدية | `model_20_a, model_60_a, model_90_a` |
| **Q02** | الوحدة 1 | SIC Standard Registers | اختيار من متعدد | سهل | Beck 3rd Ed, p. 4 | systemProgram BG.pdf (Slide 14) | Fall 2019 Midterm Q1 | سؤال امتحاني مقتبس من امتحان نصفي سابق | `model_20_b, model_60_b, model_90_b` |
| **Q03** | الوحدة 1 | Memory Size SIC vs SIC/XE | اختيار من متعدد | متوسط | Beck 3rd Ed, p. 4, 8 | systemProgram BG.pdf (Slide 13, 21) | Fall 2024 Gr_B Q1.b | سؤال مستوحى من أسئلة المقارنة في الامتحانات النهائية | `model_20_c, model_60_c, model_90_c` |
| **Q04** | الوحدة 1 | SIC/XE Floating Point Register | اختيار من متعدد | متوسط | Beck 3rd Ed, p. 8-9 | systemProgram BG.pdf (Slide 22) | Fall 2024 Gr_A Q1.c | سؤال امتحاني مقتبس من امتحان فصلي سابق | `model_60_a, model_90_b` |
| **Q05** | الوحدة 1 | RSUB Instruction Classification and Encoding | اختيار من متعدد | متقدم | Beck 3rd Ed, p. 11, 498 | Assembler Design.pdf (Slide 15) | Fall 2024 Gr_B Q2 & Beck Appendix A | سؤال امتحاني جوهري تم تصحيحه وتدقيقه بدقة علمية وفق جدول Beck الرسمي | `model_20_a, model_60_b, model_90_a` |
| **Q06** | الوحدة 1 | Instruction Formats in SIC/XE | اختيار من متعدد | متوسط | Beck 3rd Ed, p. 9-10 | systemProgram BG.pdf (Slide 23) | Spring 2025 Midterm Q1.b | سؤال مستوحى مباشرة من أسئلة الامتحانات النصفية | `model_20_b, model_60_c, model_90_b` |
| **Q07** | الوحدة 1 | Addressing Modes Flags n and i | اختيار من متعدد | سهل | Beck 3rd Ed, p. 11 | systemProgram BG.pdf (Slide 25) | Spring 2025 Midterm Q1.c | سؤال امتحاني مقتبس من امتحان نصفي سابق | `model_20_c, model_60_a, model_90_c` |
| **Q08** | الوحدة 1 | Indirect Addressing Mode | اختيار من متعدد | متوسط | Beck 3rd Ed, p. 11-12 | systemProgram BG.pdf (Slide 25) | Fall 2024 Gr_A Q1.d | سؤال امتحاني مقتبس من امتحان فصلي سابق | `model_60_b, model_90_a` |
| **Q09** | الوحدة 1 | First Byte Object Code Calculation | حساب / شفرة | متوسط | Beck 3rd Ed, p. 12 | systemProgram BG.pdf (Slide 26) | Fall 2024 Gr_B Q3 | مسألة حسابية مقتبسة من امتحان فصلي سابق | `model_20_a, model_60_c, model_90_b` |
| **Q10** | الوحدة 1 | First Byte Calculation with Indirect Addressing | حساب / شفرة | متوسط | Beck 3rd Ed, p. 12 | systemProgram BG.pdf (Slide 26) | Spring 2025 Midterm Q2 | مسألة حسابية مقتبسة من امتحان نصفي سابق | `model_20_b, model_60_a, model_90_c` |
| **Q11** | الوحدة 1 | Format 2 Instruction Encoding | حساب / شفرة | سهل | Beck 3rd Ed, p. 10 | systemProgram BG.pdf (Slide 24) | CS431 MedTerm1Fall 2025 ans | مسألة تشفير Format 2 مقتبسة من امتحان نصفي سابق | `model_20_c, model_60_b, model_90_a` |
| **Q12** | الوحدة 1 | Format 2 Instruction Encoding with Two Registers | حساب / شفرة | سهل | Beck 3rd Ed, p. 10 | systemProgram BG.pdf (Slide 24) | Fall 2024 Gr_A Q1 | مسألة تشفير Format 2 ذات مسجلين مقتبسة من امتحان سابق | `model_60_c, model_90_b` |
| **Q13** | الوحدة 1 | PC-Relative Displacement Range | اختيار من متعدد | متوسط | Beck 3rd Ed, p. 11 | systemProgram BG.pdf (Slide 26) | Fall 2019 Final Q1 | سؤال امتحاني مقتبس من امتحان نهائي سابق | `model_60_a, model_90_c` |
| **Q14** | الوحدة 1 | Base-Relative Displacement Range | اختيار من متعدد | متوسط | Beck 3rd Ed, p. 11 | systemProgram BG.pdf (Slide 27) | Fall 2024 Gr_B Q1 | سؤال امتحاني مقتبس من امتحان فصلي سابق | `model_60_b, model_90_a` |
| **Q15** | الوحدة 1 | Negative Displacement Calculation | حساب / شفرة | متقدم | Beck 3rd Ed, p. 13 | systemProgram BG.pdf (Slide 28) | Fall 2024 Gr_A Q3 | مسألة حسابية نموذجية لحساب الإزاحة السالبة في الامتحانات | `model_60_c, model_90_b` |
| **Q16** | الوحدة 1 | Target Address Calculation | حساب / شفرة | متوسط | Beck 3rd Ed, p. 12-14 | systemProgram BG.pdf (Slide 27) | Fall 2024 Gr_A Q3 | مسألة تتبع العنوان الهدف مقتبسة من امتحان سابق | `model_60_a, model_90_c` |
| **Q17** | الوحدة 1 | Floating Point Representation | اختيار من متعدد | متوسط | Beck 3rd Ed, p. 8 | systemProgram BG.pdf (Slide 22) | Fall 2019 Midterm Q1 | سؤال امتحاني مقتبس من امتحان نصفي سابق | `model_60_b, model_90_a` |
| **Q18** | الوحدة 1 | Endianness in SIC Architecture | صح / خطأ | متوسط | Beck 3rd Ed, p. 5 | systemProgram BG.pdf (Slide 12 vs Beck p. 5) | Source reference requires verification (Lecture slide discrepancy) | سؤال تدقيق علمي لمعالجة التعارض بين نص الكتاب وشريحة المحاضرة | `model_60_c, model_90_b, model_90_c` |
| **Q19** | الوحدة 1 | Indexed Addressing with Format 4 | صح / خطأ | سهل | Beck 3rd Ed, p. 11 | systemProgram BG.pdf (Slide 26) | Spring 2025 Midterm Q1 | سؤال صح أو خطأ مقتبس من امتحان نصفي سابق | `model_90_a, model_90_c` |
| **Q20** | الوحدة 1 | Immediate Addressing Behavior | صح / خطأ | سهل | Beck 3rd Ed, p. 11 | systemProgram BG.pdf (Slide 25) | Spring 2025 Midterm Q1.a | سؤال صح أو خطأ مقتبس من امتحان نصفي سابق | `model_90_b, model_90_c` |
| **Q21** | الوحدة 1 | Instruction Bug STA vs STCH | اكتشاف خطأ | متقدم | Beck 3rd Ed, p. 6, 17 | Assembler Design.pdf (Slide 18) | CS431 MedTerm1Fall 2025 ans | مسألة تتبع أخطاء برمجية مقتبسة ومحررة من امتحان نصفي سابق | `model_90_a, model_90_c` |
| **Q22** | الوحدة 1 | CISC vs RISC Architecture | اختيار من متعدد | متوسط | Beck 3rd Ed, p. 15-20 | systemProgram BG.pdf (Slide 30-33) | Fall 2024 Gr_B Q1 | سؤال امتحاني مقتبس من امتحان فصلي سابق | `model_90_b` |
| **Q23** | الوحدة 1 | Standard SIC Indexed Addressing | اختيار من متعدد | سهل | Beck 3rd Ed, p. 6 | systemProgram BG.pdf (Slide 15) | Fall 2024 Gr_B Q1.b | سؤال امتحاني مقتبس من امتحان فصلي سابق | `model_90_a` |
| **Q24** | الوحدة 2 | Machine Instructions vs Directives | اختيار من متعدد | سهل | Beck 3rd Ed, p. 43-44 | Assembler Design.pdf (Slide 5) | Fall 2024 Gr_A Q1.a | سؤال امتحاني مقتبس من امتحان سابق | `model_20_a, model_60_a, model_90_a` |
| **Q25** | الوحدة 2 | START Directive | اختيار من متعدد | سهل | Beck 3rd Ed, p. 44 | Assembler Design.pdf (Slide 6) | Fall 2019 Midterm Q1 | سؤال امتحاني مقتبس من امتحان نصفي سابق | `model_20_b, model_60_b, model_90_b` |
| **Q26** | الوحدة 2 | RESW vs RESB Memory Allocation | حساب / شفرة | متوسط | Beck 3rd Ed, p. 44 | Assembler Design.pdf (Slide 7) | Fall 2024 Gr_A Q2 | مسألة حسابية مقتبسة من امتحان فصلي سابق | `model_20_c, model_60_c, model_90_c` |
| **Q27** | الوحدة 2 | RESW and RESB Object Code Generation | اختيار من متعدد | متقدم | Beck 3rd Ed, p. 45, 57 | Assembler Design.pdf (Slide 16) | Fall 2024 Gr_A Q2 | سؤال امتحاني مقتبس من امتحان فصلي سابق | `model_60_a` |
| **Q28** | الوحدة 2 | BYTE C Constant Encoding & LOCCTR Tracking | اختيار من متعدد | سهل | Beck 3rd Ed, p. 44 | Assembler Design.pdf (Slide 8) | cs431MidTerm fall24 ANS | سؤال امتحاني مركب تم تصحيحه ليتطلب شفرة الكائن والزيادة في LOCCTR معاً | `model_20_a, model_60_b, model_90_a` |
| **Q29** | الوحدة 2 | BYTE X Constant Encoding | حساب / شفرة | سهل | Beck 3rd Ed, p. 44 | Assembler Design.pdf (Slide 8) | Spring 2025 Midterm Q1 | سؤال امتحاني مقتبس من امتحان نصفي سابق | `model_20_b, model_60_c, model_90_b` |
| **Q30** | الوحدة 2 | WORD Directive Encoding | حساب / شفرة | سهل | Beck 3rd Ed, p. 44 | Assembler Design.pdf (Slide 9) | Fall 2024 Gr_B Q2 | مسألة توليد شفرة الكائن مقتبسة من امتحان فصلي سابق | `model_20_c, model_60_a, model_90_c` |
| **Q31** | الوحدة 2 | Forward Reference Problem | اختيار من متعدد | متوسط | Beck 3rd Ed, p. 45-46 | Assembler Design.pdf (Slide 10) | Fall 2019 Midterm Q2 | سؤال مفاهيمي أساسي مقتبس من امتحانات المجمع السابقة | `model_60_b` |
| **Q32** | الوحدة 2 | Pass 1 Primary Tasks | اختيار من متعدد | سهل | Beck 3rd Ed, p. 46-49 | Assembler Design.pdf (Slide 11) | Fall 2019 Final Q1 | سؤال امتحاني مقتبس من امتحان نهائي سابق | `model_60_c, model_90_a` |
| **Q33** | الوحدة 2 | Pass 2 Primary Tasks | اختيار من متعدد | سهل | Beck 3rd Ed, p. 50-55 | Assembler Design.pdf (Slide 12) | Fall 2024 Gr_A Q1 | سؤال امتحاني مقتبس من امتحان فصلي سابق | `model_60_a, model_90_b` |
| **Q34** | الوحدة 2 | Operation Table (OPTAB) Structure and Complexity | اختيار من متعدد | متوسط | Beck 3rd Ed, p. 47 | Assembler Design-1.pdf (Slide 12) | Fall 2024 Gr_B Q2 | سؤال تدقيق ومقارنة هيكلية لجداول المجمع مقتبس من امتحانات سابقة | `model_60_b, model_90_c` |
| **Q35** | الوحدة 2 | Symbol Table (SYMTAB) Handling | اختيار من متعدد | متوسط | Beck 3rd Ed, p. 48 | Assembler Design-1.pdf (Slide 13) | Fall 2024 Gr_B Q2 | سؤال معالجة أخطاء المجمع في جدول الرموز مقتبس من امتحان سابق | `model_60_c` |
| **Q36** | الوحدة 2 | Program Length Calculation | حساب / شفرة | سهل | Beck 3rd Ed, p. 49 | Assembler Design.pdf (Slide 13) | CS431MidTerm Spring 2025 answers | مسألة حساب طول البرنامج مقتبسة من امتحان نصفي سابق | `model_60_a, model_90_a` |
| **Q37** | الوحدة 2 | BASE Directive Purpose | اختيار من متعدد | متوسط | Beck 3rd Ed, p. 68-70 | Assembler Design.pdf (Slide 22) | Fall 2024 Gr_A Q2 | سؤال امتحاني مقتبس من امتحان فصلي سابق | `model_60_b, model_90_b` |
| **Q38** | الوحدة 2 | Literals vs Immediate Operands | اختيار من متعدد | متوسط | Beck 3rd Ed, p. 77-80 | Assembler Design-1.pdf (Slide 27) | Fall 2024 Gr_A Q2 | سؤال مقارنة مفاهيمي مقتبس من امتحان سابق | `model_60_c, model_90_c` |
| **Q39** | الوحدة 2 | LTORG Directive and Literal Placement | اختيار من متعدد | متوسط | Beck 3rd Ed, p. 78 | Assembler Design-1.pdf (Slide 28) | cs431 Final Fall 2024 Gr_B | سؤال امتحاني مقتبس من امتحان نهائي سابق | `model_90_a` |
| **Q40** | الوحدة 2 | EQU Directive Characterization | اختيار من متعدد | متوسط | Beck 3rd Ed, p. 83-85 | Assembler Design.pdf (Slide 24) | Fall 2024 Gr_A Q2 | سؤال امتحاني مقتبس من امتحان سابق | `model_90_b` |
| **Q41** | الوحدة 2 | Expressions: Relative vs Absolute | اختيار من متعدد | متقدم | Beck 3rd Ed, p. 86-88 | Assembler Design.pdf (Slide 26) | Fall 2024 Gr_B Q2 | سؤال امتحاني مقتبس من امتحان فصلي سابق | `model_90_c` |
| **Q42** | الوحدة 2 | LOCCTR Tracing with Format 4 | حساب / شفرة | متوسط | Beck 3rd Ed, p. 51 | Assembler Design.pdf (Slide 15) | CS431MidTerm_241204 | مسألة تتبع عداد المواقع مع التعليمات الموسعة مقتبسة من امتحان نصفي | `model_90_a` |
| **Q43** | الوحدة 2 | LOCCTR Tracing with Data Directives | حساب / شفرة | متوسط | Beck 3rd Ed, p. 49 | Assembler Design.pdf (Slide 14) | cs431MidTerm fall24 ANS | مسألة تتبع العناوين مع توجيهات حجز البيانات مقتبسة من امتحان نصفي | `model_90_b` |
| **Q44** | الوحدة 2 | SYMTAB Construction in Pass 1 | صح / خطأ | سهل | Beck 3rd Ed, p. 46 | Assembler Design.pdf (Slide 11) | Fall 2024 Gr_B Q2 | سؤال صح أو خطأ مقتبس من امتحان فصلي سابق | `model_90_c` |
| **Q45** | الوحدة 2 | Instruction Length Determination in Pass 1 | صح / خطأ | متوسط | Beck 3rd Ed, p. 47 | Assembler Design.pdf (Slide 12) | Fall 2019 Midterm Q1 | سؤال صح أو خطأ مقتبس من امتحان نصفي سابق | `model_90_a` |
| **Q46** | الوحدة 2 | Duplicate Symbol Error | اكتشاف خطأ | متوسط | Beck 3rd Ed, p. 48 | Assembler Design.pdf (Slide 13) | Fall 2019 MidTerm Q2 | سؤال تشخيص أخطاء لغة التجميع مقتبس من امتحان سابق | `model_90_b` |
| **Q47** | الوحدة 2 | Relocation in Assembly Instructions | اختيار من متعدد | متقدم | Beck 3rd Ed, p. 65-67 | Assembler Design.pdf (Slide 20) | Fall 2024 Gr_B Q2 | سؤال امتحاني متقدم مقتبس من امتحان فصلي سابق | `model_90_c` |
| **Q91** | الوحدة 2 | ORG Directive Functionality | اختيار من متعدد | متوسط | Beck 3rd Ed, p. 85-86 | Assembler Design.pdf (Slide 25) | سؤال جديد مستمد مباشرة من الكتاب والمحاضرات لتغطية توجيه ORG | سؤال جديد مستمد مباشرة من الكتاب والمحاضرة | `model_20_a, model_60_a, model_90_a` |
| **Q92** | الوحدة 2 | Program Blocks - USE Directive Management | اختيار من متعدد | متقدم | Beck 3rd Ed, p. 92-96 | Assembler Design-1.pdf (Slide 30-33) | سؤال جديد مستمد مباشرة من الكتاب والمحاضرات لتغطية Program Blocks | سؤال جديد مستمد مباشرة من الكتاب والمحاضرة | `model_20_b, model_60_b, model_90_b` |
| **Q93** | الوحدة 2 | Program Blocks vs Control Sections Comparison | اختيار من متعدد | متقدم | Beck 3rd Ed, p. 92, 126 | Assembler Design-1.pdf (Slide 34) & linkers and loaders.pdf | سؤال مقارنة تحليلي مستمد من ملخص المقرر وكتاب Beck | سؤال جديد مستمد مباشرة من الكتاب والمحاضرة | `model_20_c, model_60_c, model_90_c` |
| **Q94** | الوحدة 2 | Program Blocks Address Assignment | حساب / شفرة | متوسط | Beck 3rd Ed, p. 94-96 | Assembler Design-1.pdf (Slide 32) | مسألة حسابية مقتبسة من أمثلة Beck لتخصيص عناوين كتل البرامج | سؤال جديد مستمد مباشرة من الكتاب والمحاضرة | `model_90_a, model_90_c` |
| **Q100** | الوحدة 2 | Illegal Forward Reference in ORG Directive | اكتشاف خطأ | متقدم | Beck 3rd Ed, p. 86 | Assembler Design.pdf (Slide 25) | سؤال تشخيص أخطاء المجمع مستمد من كتاب Beck ص 86 | سؤال جديد مستمد مباشرة من الكتاب والمحاضرة | `model_90_b` |
| **Q48** | الوحدة 3 | Header Record Layout | اختيار من متعدد | سهل | Beck 3rd Ed, p. 55-56 | Assembler Design.pdf (Slide 15) | Fall 2024 Gr_A Q2 | سؤال امتحاني مقتبس من امتحان سابق | `model_20_a, model_60_a, model_90_a` |
| **Q49** | الوحدة 3 | Header Record Construction | حساب / شفرة | سهل | Beck 3rd Ed, p. 56 | Assembler Design.pdf (Slide 15) | Fall 2024 Gr_B Q2 | مسألة تركيب سجل الرأس مقتبسة من امتحان فصلي سابق | `model_20_b, model_60_b, model_90_b` |
| **Q50** | الوحدة 3 | Text Record Maximum Capacity | اختيار من متعدد | سهل | Beck 3rd Ed, p. 56 | Assembler Design.pdf (Slide 16) | Spring 2025 Midterm Q1 | سؤال امتحاني مقتبس من امتحان نصفي سابق | `model_20_c, model_60_c, model_90_c` |
| **Q51** | الوحدة 3 | Text Record Length Calculation | حساب / شفرة | متوسط | Beck 3rd Ed, p. 56 | Assembler Design.pdf (Slide 16) | Audited Exam Reference (Midterm Problem) | مسألة حساب طول سجل النص مقتبسة من امتحانات سابقة | `model_60_a` |
| **Q52** | الوحدة 3 | Text Record Interruption by RESW | اختيار من متعدد | متوسط | Beck 3rd Ed, p. 57 | Assembler Design.pdf (Slide 16) | Fall 2024 Gr_A Q2 | سؤال امتحاني مقتبس من امتحان فصلي سابق | `model_20_a, model_60_b, model_90_a` |
| **Q53** | الوحدة 3 | Modification Record Purpose | اختيار من متعدد | سهل | Beck 3rd Ed, p. 66-67 | Assembler Design.pdf (Slide 20) | Fall 2019 Final Q2 | سؤال امتحاني مقتبس من امتحان نهائي سابق | `model_20_b, model_60_c, model_90_b` |
| **Q54** | الوحدة 3 | Modification Record Location and Half-Bytes | حساب / شفرة | متقدم | Beck 3rd Ed, p. 66 | Assembler Design.pdf (Slide 21) | Fall 2024 Gr_A Q2 | مسألة حسابية نموذجية لسجل M مقتبسة من امتحانات سابقة | `model_20_c, model_60_a, model_90_c` |
| **Q55** | الوحدة 3 | Reason for 05 Half-Bytes in M-Record | اختيار من متعدد | متوسط | Beck 3rd Ed, p. 66-67 | Assembler Design.pdf (Slide 21) | Spring 2025 Midterm Q1.d | سؤال تعليل امتحاني مقتبس من امتحان نصفي سابق | `model_60_b, model_90_a` |
| **Q56** | الوحدة 3 | Relocation Immunity of PC-Relative | اختيار من متعدد | متوسط | Beck 3rd Ed, p. 67 | Assembler Design.pdf (Slide 20) | Fall 2024 Gr_B Q2 | سؤال مفاهيمي مقتبس من امتحان فصلي سابق | `model_60_c, model_90_b` |
| **Q57** | الوحدة 3 | End Record Layout | اختيار من متعدد | سهل | Beck 3rd Ed, p. 56 | Assembler Design.pdf (Slide 16) | Fall 2019 Final Q2 | سؤال امتحاني مقتبس من امتحان نهائي سابق | `model_60_a, model_90_c` |
| **Q58** | الوحدة 3 | End Record Construction | حساب / شفرة | سهل | Beck 3rd Ed, p. 56 | Assembler Design.pdf (Slide 16) | CS431 Final Fall 2024 Gr_A | مسألة كتابة سجل النهاية مقتبسة من امتحان نهائي سابق | `model_60_b, model_90_a` |
| **Q59** | الوحدة 3 | Define Record (D) Structure | اختيار من متعدد | متوسط | Beck 3rd Ed, p. 126-128 | linkers and loaders.pdf (Slide 15) | Fall 2024 Gr_A Q4 | سؤال امتحاني مقتبس من امتحان سابق | `model_60_c, model_90_b` |
| **Q60** | الوحدة 3 | Refer Record (R) Structure | اختيار من متعدد | متوسط | Beck 3rd Ed, p. 127-128 | linkers and loaders.pdf (Slide 15) | Fall 2024 Gr_A Q4 | سؤال امتحاني مقتبس من امتحان سابق | `model_60_a, model_90_c` |
| **Q61** | الوحدة 3 | Define Record Parsing | حساب / شفرة | متوسط | Beck 3rd Ed, p. 128 | linkers and loaders.pdf (Slide 16) | CS431 Final Fall 2024 Gr_B | مسألة تحليل سجل التعريف D مقتبسة من امتحان نهائي سابق | `model_60_b, model_90_a` |
| **Q62** | الوحدة 3 | Modification Record for External Symbol | حساب / شفرة | متقدم | Beck 3rd Ed, p. 128 | linkers and loaders.pdf (Slide 16) | CS431 Final Fall 2019 Q3 | مسألة تركيب سجل التعديل الخارجي M مقتبسة من امتحان نهائي سابق | `model_60_c, model_90_b` |
| **Q63** | الوحدة 3 | Text Record Length Field Validation | اكتشاف خطأ | متوسط | Beck 3rd Ed, p. 56 | Assembler Design.pdf (Slide 16) | CS431 MedTerm1Fall 2025 ans | مسألة تدقيق أخطاء سجل النص مقتبسة من امتحان سابق | `model_90_b, model_90_c` |
| **Q64** | الوحدة 3 | Spotting Discrepancy in T-Record Length [AUDITED & REPAIRED] | اكتشاف خطأ | متوسط | Beck 3rd Ed, p. 56 | Assembler Design.pdf (Slide 16) | CS431 MedTerm1Fall 2025 ans | مسألة امتحانية تم إعادة حسابها وتصحيح مفتاح إجابتها وخياراتها بدقة رياضية تامة | `model_20_c, model_60_c, model_90_a, model_90_c` |
| **Q65** | الوحدة 3 | End Record in Multiple Control Sections | صح / خطأ | متوسط | Beck 3rd Ed, p. 128 | linkers and loaders.pdf (Slide 16) | Fall 2024 Gr_B Q4 | سؤال صح أو خطأ مقتبس من امتحان فصلي سابق | `model_90_a, model_90_c` |
| **Q66** | الوحدة 3 | Modification Records in Standard SIC | صح / خطأ | سهل | Beck 3rd Ed, p. 120-123 | linkers and loaders.pdf (Slide 8-11) | Fall 2024 Gr_A Q4 | سؤال مقارنة بين أساليب إعادة التمركز مقتبس من امتحان سابق | `model_90_b` |
| **Q67** | الوحدة 3 | Text Record Address Continuity after RESW | حساب / شفرة | متوسط | Beck 3rd Ed, p. 57 | Assembler Design.pdf (Slide 16) | Fall 2024 Gr_A Q2 | مسألة تتبع عناوين سجلات النص مقتبسة من امتحان فصلي سابق | `model_90_a, model_90_c` |
| **Q68** | الوحدة 3 | End Record Omission Behavior | اختيار من متعدد | متوسط | Beck 3rd Ed, p. 56 | Assembler Design.pdf (Slide 16) | Fall 2019 Final Q2 | سؤال امتحاني مقتبس من امتحان نهائي سابق | `model_90_b` |
| **Q95** | الوحدة 3 | LITTAB and LTORG Literal Allocation Tracing | حساب / شفرة | متوسط | Beck 3rd Ed, p. 77-79 | Assembler Design-1.pdf (Slide 28) | مسألة تتبع LITTAB و LTORG مستمدة مباشرة من كتاب Beck | سؤال جديد مستمد مباشرة من الكتاب والمحاضرة | `model_20_a, model_60_a, model_90_a, model_90_c` |
| **Q96** | الوحدة 3 | Refer Record (R) Construction and Formatting | حساب / شفرة | متوسط | Beck 3rd Ed, p. 127-128 | linkers and loaders.pdf (Slide 15) | مسألة بناء سجل R مستمدة مباشرة من كتاب Beck والمحاضرات | سؤال جديد مستمد مباشرة من الكتاب والمحاضرة | `model_20_b, model_60_b, model_90_b` |
| **Q69** | الوحدة 4 | The 4 Core Functions of a Loader | اختيار من متعدد | سهل | Beck 3rd Ed, p. 118 | linkers and loadoers.pdf (Slide 3) | Fall 2024 Gr_A Q4 | سؤال امتحاني مقتبس من امتحان سابق | `model_20_a, model_60_a, model_90_a` |
| **Q70** | الوحدة 4 | Absolute Loader Functions | اختيار من متعدد | سهل | Beck 3rd Ed, p. 119-120 | linkers and loadoers.pdf (Slide 4) | Fall 2019 Midterm Q3 | سؤال امتحاني مقتبس من امتحان نصفي سابق | `model_20_b, model_60_b, model_90_b` |
| **Q71** | الوحدة 4 | Bootstrap Loader Operation | اختيار من متعدد | متوسط | Beck 3rd Ed, p. 123-125 | linkers and loadoers.pdf (Slide 5) | Fall 2024 Gr_B Q4 | سؤال امتحاني مقتبس من امتحان فصلي سابق | `model_20_c, model_60_c, model_90_c` |
| **Q72** | الوحدة 4 | Need for Relocation in Multiprogramming | اختيار من متعدد | سهل | Beck 3rd Ed, p. 120 | linkers and loadoers.pdf (Slide 6) | Fall 2024 Gr_A Q4 | سؤال امتحاني مقتبس من امتحان فصلي سابق | `model_60_a, model_90_c` |
| **Q73** | الوحدة 4 | Relocation Bit Mask in SIC | اختيار من متعدد | متوسط | Beck 3rd Ed, p. 121-123 | linkers and loadoers.pdf (Slide 8-11) | Fall 2024 Gr_A Q4 | سؤال امتحاني مقتبس من امتحان سابق | `model_20_a, model_60_b, model_90_a` |
| **Q74** | الوحدة 4 | Bit Mask Binary Decoding | حساب / شفرة | متوسط | Beck 3rd Ed, p. 122 | linkers and loadoers.pdf (Slide 10) | CS431 Final Fall 2024 Gr_A | مسألة فك قناع البتات مقتبسة من امتحان نهائي سابق | `model_20_b, model_60_c, model_90_b` |
| **Q75** | الوحدة 4 | Bit Mask vs Modification Records Comparison | اختيار من متعدد | متوسط | Beck 3rd Ed, p. 123 | linkers and loadoers.pdf (Slide 12) | Fall 2024 Gr_B Q4 | سؤال مقارنة تحليلي مقتبس من امتحان فصلي سابق | `model_20_c, model_60_a` |
| **Q76** | الوحدة 4 | Linking Loader Pass 1 Algorithm | اختيار من متعدد | متوسط | Beck 3rd Ed, p. 132-135 | linkers and loadoers.pdf (Slide 18) | Fall 2019 Final Q3 | سؤال امتحاني مقتبس من امتحان نهائي سابق | `model_60_b, model_90_a` |
| **Q77** | الوحدة 4 | Linking Loader Pass 2 Algorithm | اختيار من متعدد | متوسط | Beck 3rd Ed, p. 135-138 | linkers and loadoers.pdf (Slide 19) | Fall 2019 Final Q3 | سؤال امتحاني مقتبس من امتحان نهائي سابق | `model_60_c, model_90_b` |
| **Q78** | الوحدة 4 | CSADDR Calculation Across Control Sections | حساب / شفرة | متوسط | Beck 3rd Ed, p. 132-134 | linkers and loadoers.pdf (Slide 20) | CS431 Final Fall 2024 Gr_A | مسألة حساب عناوين أقسام التحكم مقتبسة من امتحان نهائي سابق | `model_60_a, model_90_c` |
| **Q79** | الوحدة 4 | ESTAB Symbol Address Resolution | حساب / شفرة | سهل | Beck 3rd Ed, p. 133 | linkers and loadoers.pdf (Slide 21) | Fall 2024 Gr_A Q4 | مسألة حساب عنوان الرمز في جدول ESTAB مقتبسة من امتحان سابق | `model_60_b, model_90_c` |
| **Q80** | الوحدة 4 | M-Record Memory Address Resolution | حساب / شفرة | متقدم | Beck 3rd Ed, p. 136-137 | linkers and loadoers.pdf (Slide 22) | CS431 Final Fall 2024 Gr_B | مسألة تنفيذ عملية سجل M بواسطة ESTAB مقتبسة من امتحان نهائي سابق | `model_60_c, model_90_a` |
| **Q81** | الوحدة 4 | Role of PROGADDR | اختيار من متعدد | سهل | Beck 3rd Ed, p. 132 | linkers and loadoers.pdf (Slide 19) | Fall 2024 Gr_A Q4 | سؤال امتحاني مقتبس من امتحان فصلي سابق | `model_60_a, model_90_b` |
| **Q82** | الوحدة 4 | Role of EXECADDR | اختيار من متعدد | متوسط | Beck 3rd Ed, p. 133 | linkers and loadoers.pdf (Slide 22) | Fall 2024 Gr_B Q4 | سؤال امتحاني مقتبس من امتحان سابق | `model_60_b, model_90_c` |
| **Q83** | الوحدة 4 | Machine-Dependent vs Machine-Independent Loader Features | اختيار من متعدد | متوسط | Beck 3rd Ed, p. 142-145 | linkers and loadoers.pdf (Slide 24) | Fall 2024 Gr_B Q4 & Beck Section 3.4 | سؤال تصنيف علمي دقيق مقتبس من امتحانات سابقة وكتاب Beck | `model_60_c, model_90_a` |
| **Q84** | الوحدة 4 | Automatic Library Search Mechanism | اختيار من متعدد | متوسط | Beck 3rd Ed, p. 142-144 | linkers and loadoers.pdf (Slide 25) | Fall 2024 Gr_A Q4 | سؤال امتحاني مقتبس من امتحان فصلي سابق | `model_90_b` |
| **Q85** | الوحدة 4 | Loader Options Command INCLUDE | اختيار من متعدد | متوسط | Beck 3rd Ed, p. 144-145 | linkers and loadoers.pdf (Slide 26) | CS431 Final Fall 2019 Q3 | سؤال امتحاني مقتبس من امتحان نهائي سابق | `model_90_a, model_90_c` |
| **Q86** | الوحدة 4 | Linkage Editor vs Linking Loader | اختيار من متعدد | متقدم | Beck 3rd Ed, p. 145-147 | linkers and loadoers.pdf (Slide 28) | Fall 2019 Final Q3 | سؤال مقارنة متقدم مقتبس من امتحان نهائي سابق | `model_90_b` |
| **Q87** | الوحدة 4 | Dynamic Linking Advantages | اختيار من متعدد | متوسط | Beck 3rd Ed, p. 147-150 | linkers and loadoers.pdf (Slide 30) | Fall 2024 Gr_B Q4 | سؤال امتحاني مقتبس من امتحان فصلي سابق | `model_90_a, model_90_c` |
| **Q88** | الوحدة 4 | Absolute Loader Incapability of Relocation | صح / خطأ | سهل | Beck 3rd Ed, p. 119 | linkers and loadoers.pdf (Slide 4) | Fall 2019 Midterm Q3 | سؤال صح أو خطأ مقتبس من امتحان نصفي سابق | `model_90_b` |
| **Q89** | الوحدة 4 | ESTAB Timing in Linking Loader | صح / خطأ | متوسط | Beck 3rd Ed, p. 132-135 | linkers and loadoers.pdf (Slide 18) | CS431 Final Fall 2024 Gr_B | سؤال صح أو خطأ مقتبس من امتحان نهائي سابق | `model_90_a, model_90_c` |
| **Q90** | الوحدة 4 | Duplicate External Symbol Error | اكتشاف خطأ | متوسط | Beck 3rd Ed, p. 134 | linkers and loadoers.pdf (Slide 21) | Source reference requires verification (Algorithmic logic from Beck p. 134) | سؤال خوارزمي مستمد مباشرة من خوارزمية اللودر في كتاب Beck ص 134 | `model_90_b` |
| **Q97** | الوحدة 4 | Loader Options - CHANGE and DELETE Commands | اختيار من متعدد | متوسط | Beck 3rd Ed, p. 144-145 | linkers and loadoers.pdf (Slide 26) | سؤال جديد مستمد مباشرة من الكتاب والمحاضرات لتغطية خيارات اللودر | سؤال جديد مستمد مباشرة من الكتاب والمحاضرة | `model_20_a, model_60_a, model_90_a` |
| **Q98** | الوحدة 4 | Loader Options - NOCALL Directive | اختيار من متعدد | متوسط | Beck 3rd Ed, p. 145 | linkers and loadoers.pdf (Slide 26) | سؤال جديد مستمد مباشرة من الكتاب والمحاضرات لتغطية خيار NOCALL | سؤال جديد مستمد مباشرة من الكتاب والمحاضرة | `model_20_b, model_60_b, model_90_b` |
| **Q99** | الوحدة 4 | Assembler Pass 2 - Literal Address Resolution | اختيار من متعدد | متوسط | Beck 3rd Ed, p. 77-80 | Assembler Design-1.pdf (Slide 28) | سؤال جديد مستمد مباشرة من شرح عمل المرور الثاني مع الثوابت | سؤال جديد مستمد مباشرة من الكتاب والمحاضرة | `model_20_c, model_60_c, model_90_c` |

---

## 3. توزيع الأسئلة الجديدة (Q91 – Q100) وتغطيتها للمفاهيم المتقدمة

تمت إضافة 10 أسئلة متقدمة استجابة لملاحظات التدقيق الأكاديمي المستقل لسد أي ثغرات مفاهيمية في موضوعات التوجيه المتقدم والربط:

1. **Q91 (الوحدة 2 - ORG Directive):** أثر توجيه `ORG` على إعادة تعيين عداد الموقع `LOCCTR` وتأثيره على حجز المساحات وحساب الإزاحات (Beck p. 77).
2. **Q92 (الوحدة 2 - Program Blocks `USE`):** دور توجيه `USE` في تنظيم كتل الكود والبيانات داخل قسم التحكم الواحد وإعادة ترتيبها أثناء التمرير الثاني (Beck pp. 79–83).
3. **Q93 (الوحدة 2 - CSECT vs Blocks):** الفارق الجوهري بين كتل البرامج (Program Blocks - ترقيم مشترك) والأقسام التحكمية (Control Sections - ترقيم واستقلال تام) (Beck p. 86).
4. **Q94 (الوحدة 2 - Block Address Assignment):** آلية تعيين العناوين الابتدائية لكل كتلة برمجية في نهاية التمرير الأول وكيف تصبح العناوين متصلة (Beck p. 82).
5. **Q95 (الوحدة 3 - LITTAB & LTORG Tracing):** تتبع عناوين الثوابت الحرفية عند ورود توجيه `LTORG` وحجز أطوال البايتات الحرفية بدقة (Beck pp. 70–73).
6. **Q96 (الوحدة 3 - R Record Construction):** التركيب السداسي الدقيق لسجل المراجع الخارجية `R` (Define/Refer) وفصل الأسماء بست خانات (Beck p. 91).
7. **Q97 (الوحدة 4 - Loader Option `CHANGE` & `DELETE`):** وظائف خيارات اللودر التفاعلية لتعديل المراجع الخارجية أو حذف الرموز غير المستخدمة دون إعادة التجميع (Beck pp. 142–143).
8. **Q98 (الوحدة 4 - Loader Option `NOCALL`):** دور خيار `NOCALL` في تعطيل استدعاء الدوال الفرعية أثناء الاختبار التجريبي (Beck p. 143).
9. **Q99 (الوحدة 4 - Pass 2 Literal Resolution):** كيفية حل عناوين الثوابت الحرفية أثناء التمرير الثاني للمجمع وإدراج شفرتها في سجل النص (Beck p. 72).
10. **Q100 (الوحدة 2 - ORG Forward Reference Illegal):** منع استخدام مراجع أمامية غير معرفة مع توجيه `ORG` لتجنب خطأ التجميع القاتل (Beck p. 78).
