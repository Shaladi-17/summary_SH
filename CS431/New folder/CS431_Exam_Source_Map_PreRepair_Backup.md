# مصفوفة المرجعية الأكاديمية والامتحانية لبنك أسئلة مقرر CS431
## CS431 - System Programming: Question Bank & Source Mapping Matrix

> **تاريخ الإعداد والتدقيق:** نوفمبر 2026  
> **المرجع المعتمد:** كتاب *System Software* (Leland L. Beck, 3rd Edition)، محاضرات المقرر المعتمدة، وتحليل الامتحانات الجامعية السابقة (2019-2025).  
> **نطاق بنك الأسئلة:** من المحاضرة الأولى حتى نهاية موضوع برامج التحميل والربط (Loaders & Linkers) حصراً.

---

### 1. إحصائيات بنك الأسئلة وتوزيعها

| الوحدة التعليمية | النطاق الموضوعي | عدد الأسئلة | النسبة المئوية |
| :--- | :--- | :---: | :---: |
| **الوحدة 1** | معمارية الآلة (SIC & SIC/XE Machine Architecture) | 23 | 25.6% |
| **الوحدة 2** | لغة التجميع وتصميم المجمع (Assembly & Assembler Design) | 24 | 26.7% |
| **الوحدة 3** | بنية وسجلات برنامج الكائن (Object Program Records: H, T, M, D, R, E) | 21 | 23.3% |
| **الوحدة 4** | برامج التحميل والربط (Loaders and Linkers) | 22 | 24.4% |
| **المجموع الكلي** | **تغطية شاملة لكل مفردات المقرر حتى نهاية Loaders & Linkers** | **90** | **100%** |

#### توزيع أنماط الأسئلة:
- **اختيار من متعدد (Multiple Choice):** 52 أسئلة (57.8%)
- **مسائل حسابية وتشفير (Object Code & Math):** 24 أسئلة (26.7%)
- **صح أو خطأ مع التعليل (True / False):** 9 أسئلة (10.0%)
- **تحليل كود واكتشاف أخطاء (Error Spotting):** 5 أسئلة (5.6%)

#### توزيع مستويات الصعوبة:
- **مستوى سهل:** 30 أسئلة (33.3%)
- **مستوى متوسط:** 50 أسئلة (55.6%)
- **مستوى متقدم:** 10 أسئلة (11.1%)

---

### 2. مصفوفة النماذج الامتحانية التسعة (Exam Models Matrix)

| الفئة والمدة | اسم النموذج | عدد الأسئلة | توزيع الوحدات (و1 / و2 / و3 / و4) | الغرض التربوي |
| :--- | :--- | :---: | :---: | :--- |
| **20 دقيقة** | `model_20_a` - الاختبار القصير السريع (النموذج أ) | 12 سؤالاً | 3 / 3 / 3 / 3 | 20 دقيقة - 12 سؤالاً مركّزاً لتثبيت المفاهيم والمراجعة السريعة |
| **20 دقيقة** | `model_20_b` - الاختبار القصير السريع (النموذج ب) | 12 سؤالاً | 3 / 3 / 3 / 3 | 20 دقيقة - 12 سؤالاً تطبيقياً وحسابات سريعة |
| **20 دقيقة** | `model_20_c` - الاختبار القصير السريع (النموذج ج) | 12 سؤالاً | 3 / 3 / 3 / 3 | 20 دقيقة - 12 سؤالاً دقيقاً في التوجيهات والسجلات وإعادة التمركز |
| **60 دقيقة** | `model_60_a` - محاكاة الامتحان النصفي (النموذج أ) | 24 سؤالاً | 6 / 6 / 6 / 6 | 60 دقيقة - 24 سؤالاً شاملاً لقياس عمق الفهم النظري والتطبيقي |
| **60 دقيقة** | `model_60_b` - محاكاة الامتحان النصفي (النموذج ب) | 24 سؤالاً | 6 / 6 / 6 / 6 | 60 دقيقة - 24 سؤالاً متقدماً مع التركيز على تتبع الأخطاء وشفرات الكائن |
| **60 دقيقة** | `model_60_c` - محاكاة الامتحان النصفي (النموذج ج) | 24 سؤالاً | 6 / 6 / 6 / 6 | 60 دقيقة - 24 سؤالاً في حسابات الإزاحات والسجلات وخوارزميات المجمع واللودر |
| **90 دقيقة** | `model_90_a` - الامتحان الجامعي الشامل (النموذج الذهبي أ) | 36 سؤالاً | 9 / 9 / 9 / 9 | 90 دقيقة - 36 سؤالاً تحاكي الامتحانات النهائية وتغطي كل جزئية ومسألة |
| **90 دقيقة** | `model_90_b` - الامتحان الجامعي الشامل (النموذج الذهبي ب) | 36 سؤالاً | 9 / 9 / 9 / 9 | 90 دقيقة - 36 سؤالاً لقياس أعلى مستويات التفكير والتحليل وحل المسائل البرمجية |
| **90 دقيقة** | `model_90_c` - الامتحان الجامعي الشامل (النموذج الذهبي ج) | 36 سؤالاً | 9 / 9 / 9 / 9 | 90 دقيقة - 36 سؤالاً مكثفاً مع التركيز على حالات الحافة والتفسيرات الدقيقة |

---

### 3. جدول تفاصيل الأسئلة والمرجعيات (The Comprehensive Question Map)

| المعرف | الوحدة | الموضوع | النمط | الصعوبة | نص السؤال المختصر | مرجع الكتاب (Beck) | مرجع المحاضرة | مرجع الامتحان السابق | المهارة المستهدفة |
| :---: | :---: | :--- | :---: | :---: | :--- | :--- | :--- | :--- | :--- |
| `Q01` | الوحدة 1 | System Software vs Application Software | اختيار | سهل | ما هي السمة الجوهرية التي تُميز برمجيات النظم (System Sof... | Beck 3rd Ed, p. 2-3 | systemProgram BG.pdf (Slide 4) | Fall 2024 Gr_A Q1.a | فهم الفروق الأساسية بين برامج النظم والتطبيقات |
| `Q02` | الوحدة 1 | SIC Standard Registers | اختيار | سهل | في حاسوب SIC القياسي، ما هو المسجل المخصص لحفظ عنوان التع... | Beck 3rd Ed, p. 4 | systemProgram BG.pdf (Slide 14) | Fall 2019 Midterm Q1 | معرفة مسجلات SIC القياسية ووظائفها وأرقامها |
| `Q03` | الوحدة 1 | Memory Size SIC vs SIC/XE | اختيار | متوسط | ما هو الحجم الأقصى للذاكرة التي يمكن عنونتها في معمارية S... | Beck 3rd Ed, p. 4, 8 | systemProgram BG.pdf (Slide 13, 21) | Fall 2024 Gr_B Q1.b | المقارنة بين سعة الذاكرة في SIC و SIC/XE |
| `Q04` | الوحدة 1 | SIC/XE Floating Point Register | اختيار | متوسط | ما هو المسجل المضاف في معمارية SIC/XE المخصص للعمليات الح... | Beck 3rd Ed, p. 8-9 | systemProgram BG.pdf (Slide 22) | Fall 2024 Gr_A Q1.c | تحديد مسجل الفاصلة العائمة وحجمه في SIC/XE |
| `Q05` | الوحدة 1 | RSUB Instruction Format Classification | اختيار | متقدم | وفق المرجع الأكاديمي المعتمد (Leland Beck)، ما هو التصنيف... | Beck 3rd Ed, p. 11, 498 | Assembler Design.pdf (Slide 15) | Fall 2024 Gr_B Q2 & Audit Sec 2.1 | التمييز الدقيق لصيغ تعليمات SIC وعدم الخلط بين RSUB و Format 1 |
| `Q06` | الوحدة 1 | Instruction Formats in SIC/XE | اختيار | متوسط | كم يبلغ طول التعليمات في الصيغ الأربع (Format 1, 2, 3, 4)... | Beck 3rd Ed, p. 9-10 | systemProgram BG.pdf (Slide 23) | Spring 2025 Midterm Q1.b | معرفة أطوال صيغ التعليمات في SIC/XE |
| `Q07` | الوحدة 1 | Addressing Modes Flags n and i | اختيار | سهل | في تعليمة من الصيغة الثالثة أو الرابعة، إذا كانت قيمة الب... | Beck 3rd Ed, p. 11 | systemProgram BG.pdf (Slide 25) | Spring 2025 Midterm Q1.c | تحديد نمط العنونة الفورية من بتات n و i |
| `Q08` | الوحدة 1 | Indirect Addressing Mode | اختيار | متوسط | في العنونة غير المباشرة (Indirect Addressing) حيث n = 1 و... | Beck 3rd Ed, p. 11-12 | systemProgram BG.pdf (Slide 25) | Fall 2024 Gr_A Q1.d | فهم آلية عمل العنونة غير المباشرة |
| `Q09` | الوحدة 1 | First Byte Object Code Calculation | مسائل | متوسط | إذا علمت أن رمز العملية للتعليمة LDA هو 00 (بالسداسي عشر)... | Beck 3rd Ed, p. 12 | systemProgram BG.pdf (Slide 26) | Fall 2024 Gr_B Q3 | حساب البايت الأول لشفرة الكائن بدمج رمز العملية مع بتي n و i |
| `Q10` | الوحدة 1 | First Byte Calculation with Indirect Addressing | مسائل | متوسط | إذا كان رمز العملية لتعليمة القفز إلى برنامج فرعي JSUB هو... | Beck 3rd Ed, p. 12 | systemProgram BG.pdf (Slide 26) | Spring 2025 Midterm Q2 | حساب البايت الأول في شفرة الكائن للتعليمة غير المباشرة |
| `Q11` | الوحدة 1 | Format 2 Instruction Encoding | مسائل | سهل | تعليمة الصيغة الثانية CLEAR X تقوم بتصفير المسجل X. إذا ع... | Beck 3rd Ed, p. 10 | systemProgram BG.pdf (Slide 24) | CS431 MedTerm1Fall 2025 ans | تشفير تعليمات الصيغة الثانية Format 2 |
| `Q12` | الوحدة 1 | Format 2 Instruction Encoding with Two Registers | مسائل | سهل | تعليمة المقارنة بين المسجلات COMPR A, S من الصيغة الثانية... | Beck 3rd Ed, p. 10 | systemProgram BG.pdf (Slide 24) | Fall 2024 Gr_A | تشفير تعليمات Format 2 ذات المسجلين |
| `Q13` | الوحدة 1 | PC-Relative Displacement Range | اختيار | متوسط | في العنونة النسبية لعداد البرنامج (PC-Relative Addressing... | Beck 3rd Ed, p. 11 | systemProgram BG.pdf (Slide 26) | Fall 2019 Final Q1 | معرفة مدى الإزاحة في العنونة النسبية لعداد البرنامج |
| `Q14` | الوحدة 1 | Base-Relative Displacement Range | اختيار | متوسط | في العنونة النسبية لمسجل الأساس (Base-Relative Addressing... | Beck 3rd Ed, p. 11 | systemProgram BG.pdf (Slide 27) | Fall 2024 Gr_B | معرفة مدى الإزاحة في العنونة النسبية لمسجل الأساس |
| `Q15` | الوحدة 1 | Negative Displacement Calculation | مسائل | متقدم | أثناء تجميع تعليمة قفز نسبي لعداد البرنامج، كان عنوان الت... | Beck 3rd Ed, p. 13 | systemProgram BG.pdf (Slide 28) | Fall 2024 Gr_A & Audited Sec 2.1 | حساب الإزاحة السالبة بمكمل الاثنين في العنونة النسبية لعداد البرنامج |
| `Q16` | الوحدة 1 | Target Address Calculation | مسائل | متوسط | تعليمة Format 3 شفرتها 032014h، وبتات التحكم بها هي: p=1,... | Beck 3rd Ed, p. 12-14 | systemProgram BG.pdf (Slide 27) | Fall 2024 Gr_A Q3 | حساب العنوان الهدف انطلاقاً من شفرة الكائن وقيمة عداد البرنامج |
| `Q17` | الوحدة 1 | Floating Point Representation | اختيار | متوسط | في معمارية SIC/XE، يتم تمثيل أرقام الفاصلة العائمة في 48 ... | Beck 3rd Ed, p. 8 | systemProgram BG.pdf (Slide 22) | Fall 2019 Midterm Q1 | معرفة بنية الفاصلة العائمة في SIC/XE |
| `Q18` | الوحدة 1 | Endianness in SIC | صح | متوسط | حاسوب SIC القياسي يخزن الكلمة المكونة من 24 بت بحيث يُحفظ... | Beck 3rd Ed, p. 5 | systemProgram BG.pdf (Slide 12 vs Beck p. 5) | Audited Report Sec 2.1 | التحقق من ترتيب البايتات (Endianness) وفق المرجع الأكاديمي |
| `Q19` | الوحدة 1 | Indexed Addressing with Format 4 | صح | سهل | في معمارية SIC/XE، يمكن دمج العنونة المفهرسة (Indexed Add... | Beck 3rd Ed, p. 11 | systemProgram BG.pdf (Slide 26) | Spring 2025 Midterm | فهم توافق العنونة المفهرسة مع الصيغة الرابعة |
| `Q20` | الوحدة 1 | Immediate Addressing Behavior | صح | سهل | في العنونة الفورية (Immediate Addressing حيث n=0 و i=1)، ... | Beck 3rd Ed, p. 11 | systemProgram BG.pdf (Slide 25) | Spring 2025 Q1.a | فهم السلوك التنفيذي للعنونة الفورية وتفادي الوصول غير الضروري للذاكرة |
| `Q21` | الوحدة 1 | Instruction Bug STA vs STCH | تحليل | متقدم | قام مبرمج بكتابة حلقة تكرارية لنسخ مصفوفة محارف طولها 100... | Beck 3rd Ed, p. 6, 17 | Assembler Design.pdf (Slide 18) | MedTerm1Fall 2025 ans & Audit Sec 3.1 | اكتشاف الأخطاء البرمجية الناتجة عن الخلط بين تعليمات الكلمة (STA) والمحرف (STCH) |
| `Q22` | الوحدة 1 | CISC vs RISC Architecture | اختيار | متوسط | أي من الخصائص التالية تُمثل سمة أساسية من سمات معمارية ال... | Beck 3rd Ed, p. 15-20 | systemProgram BG.pdf (Slide 30-33) | Fall 2024 Gr_B | التمييز بين معماريات RISC و CISC |
| `Q23` | الوحدة 1 | Standard SIC Indexed Addressing | اختيار | سهل | في حاسوب SIC القياسي، كيف يتم حساب العنوان المستهدف (Targ... | Beck 3rd Ed, p. 6 | systemProgram BG.pdf (Slide 15) | Fall 2024 Gr_B Q1.b | فهم العنونة المفهرسة في SIC القياسي |
| `Q24` | الوحدة 2 | Machine Instructions vs Directives | اختيار | سهل | ما هو الفارق الجوهري بين تعليمة الآلة (Machine Instructio... | Beck 3rd Ed, p. 43-44 | Assembler Design.pdf (Slide 5) | Fall 2024 Gr_A Q1.a | التمييز بين تعليمات الآلة وتوجيهات المجمع |
| `Q25` | الوحدة 2 | START Directive | اختيار | سهل | في بداية برنامج التجميع، ماذا يُحقق التوجيه: COPY START 2... | Beck 3rd Ed, p. 44 | Assembler Design.pdf (Slide 6) | Fall 2019 Midterm | فهم توجيه START وتهيئة LOCCTR |
| `Q26` | الوحدة 2 | RESW vs RESB Memory Allocation | مسائل | متوسط | إذا ورد في برنامج تجميع التوجيهان التاليان: BUFFER RESB 1... | Beck 3rd Ed, p. 44 | Assembler Design.pdf (Slide 7) | Fall 2024 Gr_A Q2 | حساب المساحة المحجوزة بالبايت والسداسي عشر لتوجيهي RESB و RESW |
| `Q27` | الوحدة 2 | RESW and RESB Object Code Generation | اختيار | متقدم | ما هو التأثير الفعلي لتوجيهات حجز الذاكرة غير المهيأة (مث... | Beck 3rd Ed, p. 45, 57 | Assembler Design.pdf (Slide 16) | Audited Report Sec 2.2 | فهم سلوك المجمع وسجلات النص عند مواجهة RESW و RESB |
| `Q28` | الوحدة 2 | BYTE C Constant Encoding | مسائل | سهل | إذا كان لدينا التوجيه: EOFBYTE BYTE C'EOF' ، فما هي شفرة ... | Beck 3rd Ed, p. 44 | Assembler Design.pdf (Slide 8) | cs431MidTerm fall24 ANS | حساب شفرة الكائن والزيادة في LOCCTR للثوابت المحرفية |
| `Q29` | الوحدة 2 | BYTE X Constant Encoding | مسائل | سهل | في التوجيه: TEST BYTE X'F1E2' ، كم بايت سيتم حجزها في الذ... | Beck 3rd Ed, p. 44 | Assembler Design.pdf (Slide 8) | Spring 2025 Midterm | حساب حجم وشفرة الثوابت السداسية عشر X |
| `Q30` | الوحدة 2 | WORD Directive Encoding | مسائل | سهل | ما هي شفرة الكائن الناتجة عن التوجيه: THREE WORD 3 المكون... | Beck 3rd Ed, p. 44 | Assembler Design.pdf (Slide 9) | Fall 2024 Gr_B | توليد شفرة الكائن لتوجيه WORD |
| `Q31` | الوحدة 2 | Forward Reference Problem | اختيار | متوسط | ما هي معضلة 'المرجع الأمامي' (Forward Reference Problem) ... | Beck 3rd Ed, p. 45-46 | Assembler Design.pdf (Slide 10) | Fall 2019 Midterm | فهم معضلة المرجع الأمامي وحتمية تصميم المجمع بمرورين |
| `Q32` | الوحدة 2 | Pass 1 Primary Tasks | اختيار | سهل | أي من المهام التالية تُعد الوظيفة الأساسية للمرور الأول (... | Beck 3rd Ed, p. 46-49 | Assembler Design.pdf (Slide 11) | Fall 2019 Final Q1 | تحديد وظائف المرور الأول Pass 1 بدقة |
| `Q33` | الوحدة 2 | Pass 2 Primary Tasks | اختيار | سهل | أي من العمليات التالية تقع حصراً ضمن مسؤوليات المرور الثا... | Beck 3rd Ed, p. 50-55 | Assembler Design.pdf (Slide 12) | Fall 2024 Gr_A Q1 | تحديد وظائف المرور الثاني Pass 2 بدقة |
| `Q34` | الوحدة 2 | Operation Table (OPTAB) Structure | اختيار | متوسط | لماذا يتم تنظيم جدول رموز العمليات (OPTAB) في المجمع بوصف... | Beck 3rd Ed, p. 47 | Assembler Design-1.pdf (Slide 12) | Fall 2024 Gr_B | فهم البنية الهيكلية لجدول العمليات OPTAB |
| `Q35` | الوحدة 2 | Symbol Table (SYMTAB) Handling | اختيار | متوسط | ماذا يحدث أثناء المرور الأول (Pass 1) إذا حاول المجمع إدخ... | Beck 3rd Ed, p. 48 | Assembler Design-1.pdf (Slide 13) | Fall 2024 Gr_B Q2 | فهم آلية عمل جدول الرموز واكتشاف الرموز المكررة |
| `Q36` | الوحدة 2 | Program Length Calculation | مسائل | سهل | بدأ برنامج تجميع بتوجيه: PROG START 1000، وانتهى بتوجيه: ... | Beck 3rd Ed, p. 49 | Assembler Design.pdf (Slide 13) | CS431MidTerm Spring 2025 answers | حساب طول البرنامج بطرح العنوان الابتدائي من القيمة النهائية لـ LOCCTR |
| `Q37` | الوحدة 2 | BASE Directive Purpose | اختيار | متوسط | لماذا يلتزم المبرمج بكتابة التوجيه BASE LENGTH إلى جانب ت... | Beck 3rd Ed, p. 68-70 | Assembler Design.pdf (Slide 22) | Fall 2024 Gr_A Q2 | فهم وظيفة التوجيه BASE وعلاقته بالعنونة النسبية لمسجل الأساس |
| `Q38` | الوحدة 2 | Literals vs Immediate Operands | اختيار | متوسط | ما هو الفارق بين المعامل الفوري المسبوق بـ '#' (مثل #3) و... | Beck 3rd Ed, p. 77-80 | Assembler Design-1.pdf (Slide 27) | Fall 2024 Gr_A | المقارنة بين المعاملات الفورية والثوابت الصريحة (Literals) |
| `Q39` | الوحدة 2 | LTORG Directive and Literal Placement | اختيار | متوسط | إذا لم يكتب المبرمج التوجيه LTORG في أي موضع داخل كود الت... | Beck 3rd Ed, p. 78 | Assembler Design-1.pdf (Slide 28) | cs431 Final Fall 2024 Gr_B | فهم آلية توجيه LTORG وتخصيص مواقع الثوابت الصريحة |
| `Q40` | الوحدة 2 | EQU Directive Characterization | اختيار | متوسط | ما هو نوع الرمز وقيمته الناتجة عن التوجيه: MAXLEN EQU 409... | Beck 3rd Ed, p. 83-85 | Assembler Design.pdf (Slide 24) | Fall 2024 Gr_A | فهم توجيه EQU والرموز المطلقة |
| `Q41` | الوحدة 2 | Expressions: Relative vs Absolute | اختيار | متقدم | إذا كان BUFFER و BUFEND ملصقين رمزيين يمثلان عناوين ذاكرة... | Beck 3rd Ed, p. 86-88 | Assembler Design.pdf (Slide 26) | Fall 2024 Gr_B Q2 | تطبيق قواعد التعبيرات الحسابية المطلقة والنسبية |
| `Q42` | الوحدة 2 | LOCCTR Tracing with Format 4 | مسائل | متوسط | تتبع قيمة عداد المواقع (LOCCTR) بالسداسي عشر للتعليمات ال... | Beck 3rd Ed, p. 51 | Assembler Design.pdf (Slide 15) | CS431MidTerm_241204 | تتبع عداد المواقع مع التعليمات الموسعة Format 4 |
| `Q43` | الوحدة 2 | LOCCTR Tracing with Data Directives | مسائل | متوسط | إذا كان لدينا المقطع التالي في برنامج التجميع: 2000  ALPH... | Beck 3rd Ed, p. 49 | Assembler Design.pdf (Slide 14) | cs431MidTerm fall24 ANS | حساب العناوين وتتبع LOCCTR مع توجيهات حجز البيانات |
| `Q44` | الوحدة 2 | SYMTAB Construction in Pass 1 | صح | سهل | في المجمع القياسي ثنائي المرور (Two-Pass Assembler)، يكتم... | Beck 3rd Ed, p. 46 | Assembler Design.pdf (Slide 11) | Fall 2024 Gr_B | فهم دور Pass 1 في حل المراجع الأمامية |
| `Q45` | الوحدة 2 | Instruction Length Determination in Pass 1 | صح | متوسط | خلال المرور الأول (Pass 1)، يحتاج المجمع إلى توليد شفرة ا... | Beck 3rd Ed, p. 47 | Assembler Design.pdf (Slide 12) | Fall 2019 Midterm | فهم كيفية تحديد طول التعليمات في Pass 1 دون توليد شفرة |
| `Q46` | الوحدة 2 | Duplicate Symbol Error | تحليل | متوسط | فحص مجمع برنامج تجميع يحتوي على السطور التالية: ....  CLO... | Beck 3rd Ed, p. 48 | Assembler Design.pdf (Slide 13) | Fall 2019 MidTerm | تشخيص خطأ تكرار تعريف الرموز في لغة التجميع |
| `Q47` | الوحدة 2 | Relocation in Assembly Instructions | اختيار | متقدم | لماذا تتطلب تعليمة مثل: +JSUB RDREC (صيغة Format 4 ذات عن... | Beck 3rd Ed, p. 65-67 | Assembler Design.pdf (Slide 20) | Fall 2024 Gr_B | الربط بين طبيعة المعاملات والحاجة إلى إعادة التمركز |
| `Q48` | الوحدة 3 | Header Record Layout | اختيار | سهل | في سجل الرأس (Header Record - H) لبرنامج الكائن، ماذا تمث... | Beck 3rd Ed, p. 55-56 | Assembler Design.pdf (Slide 15) | Fall 2024 Gr_A Q2 | معرفة حقول وتنسيق سجل الرأس Header Record |
| `Q49` | الوحدة 3 | Header Record Construction | مسائل | سهل | برنامج تجميع باسم COPY يبدأ عند العنوان 001000h وطوله الإ... | Beck 3rd Ed, p. 56 | Assembler Design.pdf (Slide 15) | Fall 2024 Gr_B Q2 | بناء سجل الرأس بطريقة صحيحة ودقيقة |
| `Q50` | الوحدة 3 | Text Record Maximum Capacity | اختيار | سهل | ما هو الحد الأقصى المسموح به لعدد بايتات شفرة الكائن التي... | Beck 3rd Ed, p. 56 | Assembler Design.pdf (Slide 16) | Spring 2025 Midterm | معرفة السعة القصوى لسجل النص Text Record |
| `Q51` | الوحدة 3 | Text Record Length Calculation | مسائل | متوسط | يحتوي سجل نص على 4 تعليمات من الصيغة الثالثة (Format 3، ط... | Beck 3rd Ed, p. 56 | Assembler Design.pdf (Slide 16) | Audited Report Sec 2.3 | حساب حقل طول سجل النص بالسداسي عشر بدقة |
| `Q52` | الوحدة 3 | Text Record Interruption by RESW | اختيار | متوسط | ما هو الإجراء الذي يقوم به المجمع بالنسبة لسجلات النص عند... | Beck 3rd Ed, p. 57 | Assembler Design.pdf (Slide 16) | Fall 2024 Gr_A Q2 | فهم قاعدة فصل سجلات النص عند الفجوات المحجوزة |
| `Q53` | الوحدة 3 | Modification Record Purpose | اختيار | سهل | ما هي الوظيفة الجوهرية لسجل التعديل (Modification Record ... | Beck 3rd Ed, p. 66-67 | Assembler Design.pdf (Slide 20) | Fall 2019 Final Q2 | فهم وظيفة سجل التعديل M في إعادة التمركز |
| `Q54` | الوحدة 3 | Modification Record Location and Half-Bytes | مسائل | متقدم | تعليمة Format 4 موسعة: +JSUB RDREC تبدأ عند العنوان النسب... | Beck 3rd Ed, p. 66 | Assembler Design.pdf (Slide 21) | Fall 2024 Gr_A Q2 & Audit Sec 2.1 | حساب بداية وطول حقل العنوان في سجل التعديل M بالسداسي عشر |
| `Q55` | الوحدة 3 | Reason for 05 Half-Bytes in M-Record | اختيار | متوسط | لماذا يتم تحديد طول الحقل المراد تعديله في سجل M الخاص بت... | Beck 3rd Ed, p. 66-67 | Assembler Design.pdf (Slide 21) | Spring 2025 Midterm Q1.d | تعليل سبب استخدام 05 نصف بايت في سجل M لتعليمات Format 4 |
| `Q56` | الوحدة 3 | Relocation Immunity of PC-Relative | اختيار | متوسط | لماذا لا تحتاج تعليمات العنونة النسبية لعداد البرنامج (PC... | Beck 3rd Ed, p. 67 | Assembler Design.pdf (Slide 20) | Fall 2024 Gr_B Q2 | فهم مناعة العنونة النسبية ضد تأثيرات إعادة التمركز |
| `Q57` | الوحدة 3 | End Record Layout | اختيار | سهل | في سجل النهاية (End Record - E) لبرنامج الكائن، ماذا يمثل... | Beck 3rd Ed, p. 56 | Assembler Design.pdf (Slide 16) | Fall 2019 Final | معرفة وظيفة ومحتوى حقل العنوان في سجل النهاية |
| `Q58` | الوحدة 3 | End Record Construction | مسائل | سهل | برنامج تجميع حُددت فيه نقطة انطلاق التنفيذ عند العنوان 00... | Beck 3rd Ed, p. 56 | Assembler Design.pdf (Slide 16) | CS431 Final Fall 2024 Gr_A | كتابة سجل النهاية بصيغة صحيحة |
| `Q59` | الوحدة 3 | Define Record (D) Structure | اختيار | متوسط | في البرامج متعددة أقسام التحكم (Control Sections)، ما هو ... | Beck 3rd Ed, p. 126-128 | linkers and loaders.pdf (Slide 15) | Fall 2024 Gr_A Q4 | فهم بنية ودور سجل التعريف D في البرامج متعددة الأقسام |
| `Q60` | الوحدة 3 | Refer Record (R) Structure | اختيار | متوسط | ماذا يسجل المجمع في سجل الرجوع الخارجي (Refer Record - R)... | Beck 3rd Ed, p. 127-128 | linkers and loaders.pdf (Slide 15) | Fall 2024 Gr_A Q4 | فهم بنية ودور سجل الرجوع الخارجي R |
| `Q61` | الوحدة 3 | Define Record Parsing | مسائل | متوسط | إذا ورد سجل التعريف التالي في ملف الكائن: DLISTA 000040EN... | Beck 3rd Ed, p. 128 | linkers and loaders.pdf (Slide 16) | CS431 Final Fall 2024 Gr_B | تحليل واستخراج الرموز والعناوين من سجل التعريف D |
| `Q62` | الوحدة 3 | Modification Record for External Symbol | مسائل | متقدم | في قسم تحكم يستخدم مرجعاً خارجياً، ظهر تعبير يحتاج إلى إض... | Beck 3rd Ed, p. 128 | linkers and loaders.pdf (Slide 16) | CS431 Final Fall 2019 | صياغة سجل التعديل الموسع للمراجع الرمزية الخارجية |
| `Q63` | الوحدة 3 | Text Record Length Field Validation | تحليل | متوسط | فحص مدقق سجل النص التالي في ملف الكائن: T0010000814103348... | Beck 3rd Ed, p. 56 | Assembler Design.pdf (Slide 16) | Audited Report Sec 2.3 | التحقق من تطابق حقل الطول مع محتوى شفرة الكائن في سجل النص |
| `Q64` | الوحدة 3 | Spotting Discrepancy in T-Record Length | تحليل | متوسط | إذا كان سجل النص مكتوباً بالصورة: T0020000B0010004C000000... | Beck 3rd Ed, p. 56 | Assembler Design.pdf (Slide 16) | CS431 MedTerm1Fall 2025 ans | اكتشاف التناقض بين طول السجل المعلن وشفرة الكائن الفعلية |
| `Q65` | الوحدة 3 | End Record in Multiple Control Sections | صح | متوسط | في برنامج كائن يحتوي على عدة أقسام تحكم (Control Sections... | Beck 3rd Ed, p. 128 | linkers and loaders.pdf (Slide 16) | Fall 2024 Gr_B | معرفة قواعد كتابة سجل النهاية في البرامج متعددة الأقسام |
| `Q66` | الوحدة 3 | Modification Records in Standard SIC | صح | سهل | تعتمد برامج الكائن في حاسوب SIC القياسي على سجلات التعديل... | Beck 3rd Ed, p. 120-123 | linkers and loaders.pdf (Slide 8-11) | Fall 2024 Gr_A Q4 | التمييز بين أساليب إعادة التمركز في SIC القياسي و SIC/XE |
| `Q67` | الوحدة 3 | Text Record Address Continuity after RESW | مسائل | متوسط | انتهى سجل النص الأول عند العنوان 00101Eh (بحيث كان آخر با... | Beck 3rd Ed, p. 57 | Assembler Design.pdf (Slide 16) | Fall 2024 Gr_A Q2 | حساب عنوان بداية سجل النص التالي بعد تخطي مساحة محجوزة بـ RESW |
| `Q68` | الوحدة 3 | End Record Omission Behavior | اختيار | متوسط | إذا كُتب سجل النهاية بالشكل البسيط: E (أي دون تحديد أي عن... | Beck 3rd Ed, p. 56 | Assembler Design.pdf (Slide 16) | Fall 2019 Final | معرفة السلوك الافتراضي عند إغفال عنوان التنفيذ في سجل النهاية |
| `Q69` | الوحدة 4 | The 4 Core Functions of a Loader | اختيار | سهل | يتولى اللودر أربع وظائف جوهرية هي: حجز الذاكرة (Allocatio... | Beck 3rd Ed, p. 118 | linkers and loadoers.pdf (Slide 3) | Fall 2024 Gr_A Q4 | التمييز الدقيق بين وظائف اللودر الأربع |
| `Q70` | الوحدة 4 | Absolute Loader Functions | اختيار | سهل | أي من الوظائف الأساسية الأربع يقوم بها المحمل المطلق (Abs... | Beck 3rd Ed, p. 119-120 | linkers and loadoers.pdf (Slide 4) | Fall 2019 Midterm | فهم طبيعة وحدود المحمل المطلق Absolute Loader |
| `Q71` | الوحدة 4 | Bootstrap Loader Operation | اختيار | متوسط | كيف يبدأ محمل الإقلاع الذاتي (Bootstrap Loader) عمله عند ... | Beck 3rd Ed, p. 123-125 | linkers and loadoers.pdf (Slide 5) | Fall 2024 Gr_B Q4 | فهم آلية عمل محمل الإقلاع الذاتي Bootstrap Loader |
| `Q72` | الوحدة 4 | Need for Relocation in Multiprogramming | اختيار | سهل | لماذا تُعد خاصية إعادة التمركز (Relocation) مطلباً حتمياً... | Beck 3rd Ed, p. 120 | linkers and loadoers.pdf (Slide 6) | Fall 2024 Gr_A Q4 | إدراك ضرورة إعادة التمركز في أنظمة التشغيل الحديثة |
| `Q73` | الوحدة 4 | Relocation Bit Mask in SIC | اختيار | متوسط | في المحمل النسبي لحاسوب SIC القياسي، كيف يُستخدم قناع بتا... | Beck 3rd Ed, p. 121-123 | linkers and loadoers.pdf (Slide 8-11) | Fall 2024 Gr_A Q4 | فهم هيكل وآلية عمل قناع بتات إعادة التمركز Bit Mask |
| `Q74` | الوحدة 4 | Bit Mask Binary Decoding | مسائل | متوسط | ورد في سجل نص لحاسوب SIC القياسي قناع البتات التالي: FEC ... | Beck 3rd Ed, p. 122 | linkers and loadoers.pdf (Slide 10) | CS431 Final Fall 2024 Gr_A | فك شفرة قناع البتات وعد الكلمات المطلوب إعادة تمركزها |
| `Q75` | الوحدة 4 | Bit Mask vs Modification Records Comparison | اختيار | متوسط | متى يكون استخدام سجلات التعديل (Modification Records) أكث... | Beck 3rd Ed, p. 123 | linkers and loadoers.pdf (Slide 12) | Fall 2024 Gr_B Q4 | المقارنة التحليلية بين سجلات M وقناع البتات |
| `Q76` | الوحدة 4 | Linking Loader Pass 1 Algorithm | اختيار | متوسط | ما هي المسؤولية الحصرية للمرور الأول (Pass 1) في خوارزمية... | Beck 3rd Ed, p. 132-135 | linkers and loadoers.pdf (Slide 18) | Fall 2019 Final Q3 | فهم خوارزمية المرور الأول لمحمل الربط وبناء ESTAB |
| `Q77` | الوحدة 4 | Linking Loader Pass 2 Algorithm | اختيار | متوسط | ما هي العمليات التي ينفذها المرور الثاني (Pass 2) في محمل... | Beck 3rd Ed, p. 135-138 | linkers and loadoers.pdf (Slide 19) | Fall 2019 Final | فهم خوارزمية المرور الثاني لمحمل الربط وتنفيذ التعديل والتحميل |
| `Q78` | الوحدة 4 | CSADDR Calculation Across Control Sections | مسائل | متوسط | برنامج يتكون من 3 أقسام تحكم، وقام نظام التشغيل بتحديد عن... | Beck 3rd Ed, p. 132-134 | linkers and loadoers.pdf (Slide 20) | CS431 Final Fall 2024 Gr_A | حساب عناوين تحميل أقسام التحكم المتعاقبة CSADDR |
| `Q79` | الوحدة 4 | ESTAB Symbol Address Resolution | مسائل | سهل | حُمّل قسم التحكم MAIN عند العنوان المطلق 4000h في الذاكرة... | Beck 3rd Ed, p. 133 | linkers and loadoers.pdf (Slide 21) | Fall 2024 Gr_A Q4 | حساب العنوان المطلق للرموز في جدول ESTAB |
| `Q80` | الوحدة 4 | M-Record Memory Address Resolution | مسائل | متقدم | أثناء تنفيذ المرور الثاني للودر، كان الموقع في الذاكرة يح... | Beck 3rd Ed, p. 136-137 | linkers and loadoers.pdf (Slide 22) | CS431 Final Fall 2024 Gr_B | تطبيق عملية التعديل والربط في الذاكرة بواسطة سجل M وجدول ESTAB |
| `Q81` | الوحدة 4 | Role of PROGADDR | اختيار | سهل | في محمل الربط المباشر، ما هو المتغير PROGADDR ومن أين يست... | Beck 3rd Ed, p. 132 | linkers and loadoers.pdf (Slide 19) | Fall 2024 Gr_A | فهم دور ومصدر المتغير PROGADDR |
| `Q82` | الوحدة 4 | Role of EXECADDR | اختيار | متوسط | كيف يتم تحديد قيمة متغير عنوان التنفيذ (EXECADDR) أثناء ع... | Beck 3rd Ed, p. 133 | linkers and loadoers.pdf (Slide 22) | linkers and loadoers slide 22 | تحديد مصدر واستخدام عنوان التنفيذ EXECADDR |
| `Q83` | الوحدة 4 | Machine-Dependent vs Machine-Independent Loader Features | اختيار | متوسط | وفق التصنيف العلمي المعتمد لبرامج التحميل والربط، أي من ا... | Beck 3rd Ed, p. 142-145 | linkers and loadoers.pdf (Slide 24) | Audited Report Sec 2.5 & Fall 2024 Gr_B | تصنيف خواص اللودر إلى معتمدة ومستقلة عن الآلة بدقة علمية |
| `Q84` | الوحدة 4 | Automatic Library Search Mechanism | اختيار | متوسط | كيف يتعامل محمل الربط مع الرموز الخارجية غير المحلولة عبر... | Beck 3rd Ed, p. 142-144 | linkers and loadoers.pdf (Slide 25) | Fall 2024 Gr_A | فهم آلية البحث التلقائي في المكتبات |
| `Q85` | الوحدة 4 | Loader Options Command INCLUDE | اختيار | متوسط | أي من أوامر خيارات المحمل (Loader Options) يُستخدم لتوجيه... | Beck 3rd Ed, p. 144-145 | linkers and loadoers.pdf (Slide 26) | CS431 Final Fall 2019 | معرفة وظائف أوامر خيارات المحمل Loader Options |
| `Q86` | الوحدة 4 | Linkage Editor vs Linking Loader | اختيار | متقدم | ما هو الفارق الجوهري في آلية العمل والناتج بين محرر الربط... | Beck 3rd Ed, p. 145-147 | linkers and loadoers.pdf (Slide 28) | Fall 2019 Final Q3 | المقارنة التحليلية العميقة بين Linkage Editor و Linking Loader |
| `Q87` | الوحدة 4 | Dynamic Linking Advantages | اختيار | متوسط | ما هي الميزة التشغيلية الأهم للربط الديناميكي (Dynamic Li... | Beck 3rd Ed, p. 147-150 | linkers and loadoers.pdf (Slide 30) | Fall 2024 Gr_B Q4 | فهم مزايا وتطبيقات الربط الديناميكي Dynamic Linking |
| `Q88` | الوحدة 4 | Absolute Loader Incapability of Relocation | صح | سهل | يستطيع المحمل المطلق (Absolute Loader) تعديل عناوين المعا... | Beck 3rd Ed, p. 119 | linkers and loadoers.pdf (Slide 4) | Fall 2019 Midterm | إدراك عجز المحمل المطلق عن إجراء أي إعادة تمركز |
| `Q89` | الوحدة 4 | ESTAB Timing in Linking Loader | صح | متوسط | في محمل الربط المباشر ثنائي المرور، يتم بناء جدول الرموز ... | Beck 3rd Ed, p. 132-135 | linkers and loadoers.pdf (Slide 18) | CS431 Final Fall 2024 Gr_B | فهم التوقيت الدقيق لبناء واستخدام جدول ESTAB عبر المرورين |
| `Q90` | الوحدة 4 | Duplicate External Symbol Error | تحليل | متوسط | إذا واجه محمل الربط أثناء تنفيذ المرور الأول رمقاً معرّفا... | Beck 3rd Ed, p. 134 | linkers and loadoers.pdf (Slide 21) | linkers and loadoers slide 21 | معرفة معالجة الأخطاء والتضارب في جدول ESTAB |

---

### 4. الالتزام الصارم بحدود المنهج (Scope Compliance Audit)

> [!IMPORTANT]
> تم تدقيق كامل بنك الأسئلة وفق الشروط الأكاديمية الصارمة للمقرر:
> 1. **انعدام موضوعات ما بعد اللودر:** لا يحتوي بنك الأسئلة على أي سؤال متعلق بمعالجات الماكرو (Macro Processors) أو المترجمات (Compilers) أو التحليل المعجمي (Lexical Analysis) أو قواعد النحو النحوية (Grammars & Parsers).
> 2. **التصحيح العلمي للرموز:** تم الالتزام بتصنيف `RSUB` كصيغة Format 3 (وليس Format 1)، وتصنيف `M00000705` لتعليمات Format 4 بـ 5 أنصاف بايت، وتصنيف ترتيب البايتات في SIC كـ Big-Endian، وتصنيف وظائف اللودر بدقة (الربط وإعادة التمركز معتمدان على الآلة، بينما البحث التلقائي مستقل).
> 3. **توازن الصعوبة والأنماط:** يغطي البنك 90 سؤالاً تتدرج من التثبيت المفهومي وحتى حل المسائل المعقدة وتتبع الأخطاء البرمجية.