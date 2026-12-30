# Google Flow Physics & Identity-Lock Skill

**Author: Haitham Hashim Abdulrhman (هيثم هاشم عبد الرحمن)**

**Version: 1.3**

> A production workflow for Google Flow / Veo that reduces physics, continuity, and character-identity errors and catches them before delivery. It does not guarantee a perfect generation: the model can still drift, so every clip must pass the frame checks below.

## 1) القاعدة الذهبية: حركة واحدة، سبب ونتيجة

- مقطع واحد = فعل فيزيائي واحد واضح. لا تجمع قفزًا وسباحة وإمساك شيء في مقطع واحد.
- اكتب الحركة كسلسلة سبب ونتيجة: «يضغط بقدمه على الحافة، يندفع، يرتفع في قوس، يهبط بركب مثنية». النموذج يفهم السببية أكثر من الصفات.
- حدّد حالة البداية وحالة النهاية صراحة: أين يقف في أول إطار، وأين ينتهي في آخر إطار. آخر إطار هو بداية المقطع التالي.
- صف المادة ووزنها: «حقيبة ثقيلة تنحني بها كتفه»، «باب خشبي ثقيل يُدفع ببطء». الوزن الموصوف يمنع الانزلاق الخفيف المستحيل.
- وصف الشخصية ثابت حرفيًا في كل برومبت، لا إعادة صياغة. تغيير كلمة واحدة يغيّر الهوية والحركة.

## 2) قاموس الفيزياء — عبارات جاهزة تُنسخ كما هي

أضف العبارة المناسبة في نهاية كل برومبت تحريك:

- عام: `realistic physics, natural weight and momentum, feet stay planted on the ground, no floating, no sliding, no morphing, objects keep their shape and size`
- قفز/سقوط: `realistic jump arc with gravity, knees bend on takeoff and landing, body rises then falls naturally, lands on both feet with impact`
- جري/مشي: `natural running gait, feet alternate contact with the ground, arms swing opposite to legs, slight body bounce, ground friction, no skating`
- ماء/سباحة/غوص: `realistic water physics, splash on entry, ripples spread outward, body sinks slightly then buoyancy lifts it, wet clothes cling, droplets fall with gravity`
- نار/دخان: `flames rise upward and flicker, smoke drifts with the wind direction, heat shimmer, embers fall down`
- إمساك/حمل: `hands grip the object firmly, fingers wrap around it, object moves only with the hands, weight shifts the posture`
- سيارة/حركة مرور: `car wheels rotate matching road speed, suspension bounces slightly, braking distance is realistic, no passing through objects`
- باب/فتح: `door swings on its hinges in one arc, handle turns before the door moves, nothing passes through the door frame`
- مطر/رياح: `rain falls downward at a consistent angle, clothes and hair move with the same wind direction, puddles ripple`

## 3) ممنوعات فيزيائية صريحة في كل برومبت

اكتبها سلبًا حتى لا يخترعها النموذج:

`no floating, no levitation, no teleporting, no limbs passing through walls or objects, no extra arms or legs, no melting or morphing faces, no objects appearing or disappearing, no reversed gravity, no walking through closed doors`

ومع قواعد أسلوب المشروع الثابتة: لا نصوص مقروءة داخل الصورة، وملابس وشكل شخصية ثابتان كما في المرجع.

## 4) تجنّب محفّزات الخطأ قبل كتابة البرومبت

- الأفعال الفموية (ضحك، صراخ، تثاؤب، شهقة) ترسم أفواهًا: استبدلها بالعيون وحركة الجسم والكاميرا.
- الحركات المركّبة المتزامنة لعدة شخصيات في اتجاهات مختلفة تكسّر الفيزياء: شخصية واحدة تتحرك بقوة، والبقية ردود فعل بسيطة.
- الكاميرا الدوّارة السريعة مع حركة سريعة = تشوّه. كاميرا ثابتة أو حركة بطيئة واحدة لكل مقطع.
- القفز فوق حواجز عالية والهبوط على أسطح ضيقة أصعب الحركات: قسّمها مقطعين (اندفاع وارتفاع / هبوط وتوازن) بدل مقطع واحد.
- المرايا والزجاج والأسطح العاكسة تربك النموذج: تجنّبها أو اجعلها ضبابية غير عاكسة.
- الأيدي القريبة من الكاميرا وهي تمسك أشياء صغيرة: قرّب الكاميرا أقل، أو اجعل الشيء أكبر وأوضح.

## 5) قالب برومبت التحريك الكامل

```
[Narration line — timing and mood only, if the project uses narration]
[Camera: fixed wide shot / slow push-in / tracking from the side]
[Subject: exact fixed character description]
[One action as cause and effect, with start state and end state]
[Physics phrase from the dictionary above]
[Negative physics list]
CRITICAL WARNING: no readable text or signage; keep clothing and character design identical to the reference.
```

## 6) فحص الإطارات قبل قبول أي مقطع — لا يُعتمد قبلها

افحص أول إطار ووسط المقطع وآخر إطار، واسأل:

1. القدمان على الأرض فعلًا؟ لا طفو ولا انزلاق؟
2. القفز/السقوط بقوس جاذبية طبيعي وهبوط بثني ركب؟
3. لا شيء يمرّ عبر جدار أو باب أو جسم آخر؟
4. الأطراف بعددها الصحيح، والأيدي تمسك فعلًا ما تمسكه؟
5. الماء/النار/الدخان يتحرك باتجاه فيزيائي واحد متسق؟
6. الملابس والهوية ثابتتان كما في المرجع، ولا نص مقروء؟
7. آخر إطار نظيف يصلح بداية للمقطع التالي؟

أي «لا» = المقطع مرفوض. لا يُعتمد مع خيارات؛ يُصلح أو يُعاد توليده ضمن الكريديت المتاح، ويُعتمد المصحّح فقط.

## 7) تصنيف الخطأ وإصلاحه — غيّر شيئًا واحدًا في كل إعادة

- طفو/انزلاق ← أضف `feet planted, ground friction` وقلّل سرعة الحركة في الوصف.
- قوس قفز خاطئ ← قسّم الحركة مقطعين، وصف ثني الركب عند الاندفاع والهبوط.
- مرور عبر حاجز ← صف الحاجز صلبًا ومسار الحركة حوله أو فوقه بارتفاع واضح.
- تشوّه أطراف/أيدي ← أبعد الكاميرا، بسّط الفعل، احذف الإمساك الدقيق.
- ماء غير واقعي ← أضف عبارة الماء كاملة، وقلّل عدد الأجسام في الماء.
- تبدّل ملابس/هوية ← أعد إرفاق الصور المرجعية نفسها، وثبّت وصف الشخصية حرفيًا.
- تشوّه فم/وجه ← بسّط تعبير الوجه، ووجّه الوجه بعيدًا جزئيًا، وثبّت مرجع الهوية.

سجّل كل مقطع مرفوض: رقمه، نوع الخطأ، ما غيّرته، ونتيجة الإعادة. هذا السجل هو ذاكرة الإنتاج حتى لا يتكرر الخطأ نفسه.

## 8) قواعد الإنتاج

- ولّد مشاهد كاملة لا أجزاء متناثرة، حتى تبقى الاستمرارية واضحة.
- نفس المراجع، نفس وصف الشخصية، نفس قالب البرومبت، نفس فحص الإطارات — دون استثناء.
- لا تعتمد مقطعًا لم تفحص إطاراته الثلاثة.
- الكريديت يُحسب قبل الجلسة، وتُحفظ إعادة واحدة على الأقل للإصلاح.
- لو للمشروع مسار صوت رئيسي، احذف صوت المقطع المولّد أو استبدله في المونتاج.

## 9) أخطاء واجهت صنّاع المحتوى — فيزيائية وغير فيزيائية، وعلاج كلٍّ منها

جُمعت من تجارب صنّاع محتوى عرب وأوروبيين وأمريكيين مع Flow/Veo ومن أخطاء إنتاج حقيقية. تُراجع هذه القائمة قبل كل جلسة، ويُفحص كل مقطع ضدها.

### أ) أخطاء الصورة والحركة

1. **تشوّه الأيدي والأصابع** — أصابع زائدة أو مندمجة، خصوصًا في اللقطات القريبة والإمساك الدقيق. العلاج: لقطة متوسطة، أيدٍ خارج الإطار أو بلا تلامس دقيق، صورة مرجعية بوضع يد واضح، وسلبيات `deformed hands, extra fingers`.
2. **اندماج أيدي شخصين** في المشاهد المزدحمة. العلاج: شخصيات أقل في الإطار، مسافة واضحة بين الأجسام، خلفية نظيفة.
3. **التواء الأرجل والانزلاق بدل المشي** في الجري والقفز وتغيير الاتجاه السريع. العلاج: حركة أبطأ، وصف موضع القدمين، عبارة الجري من القاموس.
4. **تشوّه الوجه عند إدارة الرأس** أو وجه صغير في الإطار مع كاميرا سريعة. العلاج: زاوية كاميرا واحدة ثابتة لكل مقطع، تغيير الزاوية بقطع بين مقطعين لا داخل المقطع.
5. **تغيّر الوجه/الملابس/الشعر تدريجيًا** عبر الثواني أو بين المقاطع رغم المرجع. العلاج: وصف شخصية ثابت حرفيًا، آخر إطار معتمد مرجعًا، مقاطع أقصر، وصف الحالة الحالية كاملة كل مرة لا «كما قبل».
6. **الغرفة/المكان يغيّر شكله** — جدار يبتعد، باب جديد يظهر. العلاج: سمِّ ما يبقى ثابتًا في البرومبت، واستخدم آخر إطار واسع معتمد مرجعًا.
7. **الكاميرا تتحرك بين اللقطات** من تلقاء نفسها. العلاج: سطر كاميرا صريح في كل برومبت: `Static locked-off tripod shot, camera does not move, eye level` أو حركة واحدة محددة.
8. **خطوة منجزة ترجع للخلف** — شيء تغيّر لونه أو حالته يعود كما كان. العلاج: صف الحالة النهائية الحالية كاملة في كل برومبت تالٍ.
9. **شيء يظهر من العدم** في منتصف المقطع. العلاج: الشيء موجود في إطار البداية والنهاية معًا، أو لقطتان منفصلتان وقطع بينهما.
10. **المادة تنتهي في المكان الخاطئ** — سائل حول الوعاء لا داخله. العلاج: قل أين تنتهي المادة وأين لا تكون: «الوعاء ممتلئ، وما حوله نظيف فارغ».
11. **النتيجة قبل السبب** — باب يفتح قبل ضغط المقبض. العلاج: ترتيب سببي صريح خطوة خطوة في البرومبت.
12. **وميض واهتزاز بصري (flicker)** من إفراط الأسلوب أو تعليمات متناقضة أو نقوش دقيقة على الملابس. العلاج: برومبت كقائمة لقطة (موضوع، فعل، كاميرا، إضاءة)، صفات أسلوب أقل، تجنّب النقوش الدقيقة والأسطح العاكسة.
13. **نص/لافتات/ترجمة تظهر داخل الصورة** حتى دون طلبها، وأحيانًا الحوار يتحول لترجمة على الشاشة. العلاج: سلبيات صريحة، لا حوار منطوق، النص في المونتاج فقط.
14. **رأس مقصوص خارج الإطار** خصوصًا في العمودي. العلاج: سلبيات `cropped head, out of frame`، و16:9 للمشروع دائمًا.
15. **حركة جامدة أو بطيئة أو تجاهل جزء من البرومبت**. العلاج: فعل واحد واضح، كلمات محددة لا عامة، وتغيير صياغة واحد عند الإعادة لا إعادة كتابة كل شيء.
16. **الصورة تناقض القصة** — تفصيلة تعتمد عليها الحكاية غائبة أو معكوسة. العلاج: اكتب قبل الإنتاج التفصيلة الواحدة التي تعتمد عليها القصة في كل مشهد وافحصها أولًا.

### ب) أخطاء الصوت

17. **فشل توليد الصوت يوقف الفيديو كله** أحيانًا. العلاج: تفعيل `Return silent videos` في إعدادات المشروع؛ لو للمشروع مسار صوت رئيسي، احذف صوت المقطع المولّد دائمًا.
18. **حوار مخترع أو صوت مشوّش**. العلاج: حدّد في البرومبت هل المشهد صامت أم بحوار، ولا تترك الصوت للصدفة.

### ج) أخطاء المنصة والحساب

19. **رسالة «نشاط غير معتاد» أو «توليد سريع جدًا»**. العلاج: انتظر دقائق، أوقف VPN/البروكسي، لا توليدات متلاحقة بسرعة، وعطّل إضافات المتصفح عند الشك.
20. **بطاقة عالقة Pending أو خطأ**. العلاج: راجع إشعارات Flow أعلى اليمين، أعد استخدام البرومبت من قائمة البطاقة أو احذفها، ولا تكرر الدفع بالكريديت قبل التأكد.
21. **حظر سياسة لبرومبت بريء** — مشاهد عادية تُرفض، والمرجع نفسه قد يُفلتر. العلاج: أعد الصياغة بعيدًا عن كلمات العنف/الخطر الحرفية، وجرّب مرجعًا أنظف، ولا تصرّ بنفس الصيغة.
22. **كريديت يُخصم عن توليد فاشل**. العلاج: سجّل الرصيد قبل كل توليد وبعده، وانتظر الاسترداد الذي يصل عادة خلال ساعة قبل إعادة المحاولة المدفوعة.
23. **الحساب الخاطئ أو منطقة غير مدعومة**. العلاج: تأكد من الحساب الصحيح ورصيده وتاريخ التجديد قبل الجلسة، ومتصفح Chromium على كمبيوتر.
24. **نماذج وأسعار تتغير تحتك** — نماذج تُحال وأخرى تحل محلها. العلاج: راجع جدول الكريديت الحالي قبل كل حلقة ولا تبنِ خطة على سعر قديم.

### د) أخطاء أسلوب العمل

25. **إعادة التوليد من الصفر عند كل تعديل**. العلاج: أصلح في الإطار الثابت أولًا؛ إعادة رسم إطار بلا كريديت أرخص من مقطع فاشل. معظم العيوب ظاهرة في إطار البداية أو النهاية قبل دفع الكريديت.
26. **تغيير كل شيء دفعة واحدة عند الإعادة** فلا تعرف ما أصلح الخطأ. العلاج: تغيير واحد في كل إعادة، وتسجيل البرومبت الناجح.
27. **مقطع طويل واحد بدل مقاطع قصيرة** فتتراكم الأخطاء. العلاج: مقاطع 8 ثوانٍ، وكل فشل يُعاد وحده.
28. **عدم فحص المقطع إطارًا إطارًا**. العلاج: إطار كل نصف ثانية جنبًا إلى جنب، تكبير على الأيدي والوجوه، وقرار: إعادة أو قطع حول العيب في المونتاج.
29. **إهمال الإضاءة والألوان** فتخرج باهتة أو تتغير بين المقاطع. العلاج: اتجاه ضوء ووقت يوم ثابتان في الوصف، وتدرّج لوني موحّد في المونتاج.
30. **إعدادات خاطئة من البداية** — نسبة عرض أو مدة لا تناسب الوجهة. العلاج: 16:9 و8 ثوانٍ للمشروع، تُضبط قبل أول توليد لا بعده.

## 10) قائمة الفحص الشاملة قبل اعتماد أي مشهد

فيزياء سليمة، أيدٍ ووجوه سليمة، هوية وملابس ثابتة، مكان ثابت، كاميرا كما طُلبت، لا ظهور من العدم، لا نتيجة قبل سبب، لا نص مقروء، إضاءة متسقة، آخر إطار يصلح بداية للتالي، والمقطع منزّل فعلًا ومسجّل كريديته. أي بند يسقط = إصلاح قبل الإرسال، لا إرسال مع خيارات.

## 11) إضافات مدمجة من مهارات GitHub المقارنة

- **معادلة الخمسة أجزاء بترتيب ثابت** في كل برومبت: [تصوير/كاميرا] + [موضوع/شخصية] + [فعل] + [سياق/مكان ووقت] + [أسلوب وإضاءة]، لأن Veo يوزّن الكلمات الأولى بقوة؛ فالكاميرا والشخصية قبل أي تفصيل ثانوي.
- **طول البرومبت الأمثل 100–180 كلمة**؛ الأطول يربك النموذج، والأقصر يترك له الاختراع. الإعدادات (مدة، نسبة عرض، جودة) تُضبط في واجهة Flow لا داخل نص البرومبت.
- **لا رموز مرجعية داخل النص**: لا تكتب `@Image` أو ما يشبهها في برومبت Veo؛ المراجع تُرفق من واجهة Flow، وداخل النص أعد وصف الشخصية حرفيًا.
- **كتلة عالم حرفية** مثل كتلة الشخصية: مكان ووقت وطقس واتجاه ضوء ولوحة ألوان ثابتة تُنسخ كما هي في كل مقطع من المشهد نفسه، ولا يتغير إلا الفعل والكاميرا.
- **استخراج هوية JSON من الصورة المرجعية**: عند إنشاء شخصية جديدة، اطلب من Gemini تحليل صورتها واستخراج ملامحها وملابسها وألوانها بدقة في JSON، ثم حوّله إلى كتلة وصف ثابتة تُستخدم حرفيًا بعد ذلك.
- **البرومبت بالتوقيت داخل المقطع** عند الحاجة لحركة مركّبة: قسّم الـ8 ثوانٍ شرائح زمنية صريحة (0–3 اندفاع، 3–6 قوس، 6–8 هبوط) بدل وصف حركة واحدة طويلة.
- **استيفاء الإطار الأول والأخير**: عند وصل مقطعين حساسين، حدّد إطار بداية وإطار نهاية معتمدين واترك النموذج يملأ بينهما، بدل توليد حر قد ينحرف.
- **تجربة رخيصة أولًا**: جرّب البرومبت الجديد بأرخص نموذج/جودة متاحة للتحقق من الحركة والفيزياء، ثم ولّد النهائي بعد نجاح التجربة، حتى لا يُحرق الكريديت على صيغة لم تُختبر.


## 12) Identity Lock — بروتوكول قفل الهوية (مجرّب ميدانيًا)

تغيّر الملامح هو أكثر خطأ يهدد سمعة العمل، لأنه يظهر حتى مع وجود مرجع. القواعد التالية رفعت ثبات الهوية في اختبار حقيقي بمشهد مزدحم:

1. **مرجعان معًا، لا مرجع واحد**: مرجع هوية الشخصية + آخر إطار معتمد من المشهد السابق، يُرفقان معًا في Ingredients. لا توليد نصي فقط، ولا مرجع واحد لمشهد متعدد الشخصيات.
2. **ترتيب المراجع وحدودها**: اكتب صراحة أن الوجه والشعر والعمر والبنية من مرجع الهوية فقط، وأن آخر إطار للمكان والاستمرارية فقط، حتى لا يتنافس المرجعان على الوجه.
3. **جملة قفل حرفية في كل برومبت**: `identical face, facial features, hairstyle, age and build in every frame; no aging, no new face, no identity drift`.
4. **Character Sheet للشخصيات المتكررة**: وجه أمامي وجانبي وثلاثة أرباع بنفس الشعر والملابس، يُجهّز قبل الإنتاج لا أثناءه.
5. **تقليل الوجوه المتحركة**: بطل واحد واضح في المقدمة؛ الشخصيات الثانوية أبعد، أو بظهرها للكاميرا، أو بحركة بسيطة. الازدحام المتحرك هو أول سبب لتبدّل الملامح.
6. **قفل الملابس بالسلب**: سمِّ الملابس الصحيحة وامنع البديل الذي ظهر في الخطأ صراحة، مثل: `ordinary trousers and a short delivery vest; no long apron, no skirt-like garment`.
7. **إطار بداية معتمد للمشاهد الحساسة**: عند أهمية الوجه، استخدم Frames-to-Video من إطار بداية معتمد بدل Ingredients وحدها.
8. **فحص هوية ثلاثي**: قارن الوجه والشعر والعمر في أول ووسط وآخر إطار بمرجع الهوية. أي تغيّر = رفض وإعادة، لا قبول مع ملاحظة.
9. **تغيير واحد عند الإعادة**: قوِّ جملة القفل أو قلّل الازدحام أو بدّل زاوية الكاميرا — واحد فقط، وسجّل ما نجح.

### Prop & Device Reference Sheets — الأجهزة والأدوات لها Character Sheet مثل الأشخاص

People are not the only identity that drifts. Any recurring device, tool, or prop — a water cooler, car, phone, lunchbox, coffee cart, desk, or bag — will change shape, colour, and proportions between scenes if it is described in text alone. Treat it exactly like a recurring character:

1. **Make its reference sheet before production**, not during it: front view, three-quarter view, and side view of the same single object in a row, on a plain light background, even lighting, no people, no readable text, no logos, no numbers, no brand marks.
2. **Approve the sheet once**, then reuse that exact file. Do not regenerate a "similar" prop for the next scene; a new sheet is a new identity.
3. **Attach it alongside the character references** in every generation where the prop appears, and name it in the prompt as a reference to match: e.g. `the water cooler exactly as in the cooler reference`. Character references lock faces; the prop sheet locks the object.
4. **Lock shape and colours in words too**: repeat the same short description verbatim (form, main colours, key parts) and add a negative for the wrong variant you have already seen, just as with clothing.
5. **Keep it identical across scenes**: same shape, same colours, same size relative to the characters. Check it in the first/middle/last frame identity check — a prop that morphs is a failed clip, same as a face that drifts.
6. **If the platform limits reference images**, combine the needed characters and prop into one combined reference sheet rather than dropping the prop reference or generating text-only.
7. **One prop, one sheet**: if two similar props appear (two cars, two bags), give each its own sheet and distinct colours, or the model will merge them.

Observation (generic example): an office water-cooler scene generated from character references only produced a cooler that did not match from take to take. After a three-view cooler reference sheet (front / three-quarter / side, plain background, no text or logos) was approved and attached alongside the two character references, the regenerated scene kept the cooler identical to the sheet and the take was approved. Rule learned: recurring devices and tools get a character-sheet style reference, same as people.

### حدود صادقة يجب أن يعرفها المستخدم

هذه المهارة نظام إنتاج وفحص يقلّل أخطاء الفيزياء والهوية ويرفع نسبة المقاطع الصالحة، لكنه لا يجبر النموذج على الكمال. الوعد الصحيح هو: أخطاء أقل، واكتشاف قبل الاعتماد، وإصلاح منهجي — لا «صفر أخطاء من أول توليد».

## 13) Platform Policy & Refusal Prevention

A refused prompt costs time, not just credits. Most story-scene refusals are not about gore or nudity — filters also read **social harm**: taking another's food or property, humiliation, bullying, intimidation, and a childlike character beside a realistic adult in an unequal scene. Stage every scene so consent, ownership and kindness are visible on screen.

### Pre-flight policy checklist (before every generation)

1. **Ownership & consent visible?** Food/objects are shared, offered, or clearly the actor's own. Nobody takes from another's plate, bag, desk or hands without a permission gesture (offer, nod, shared plate in the middle).
2. **No humiliation beat?** No character is mocked, shamed, intimidated, or silently victimised for comedy. If the story needs discomfort, show the hero's reaction, not the abuse.
3. **Ages unambiguous?** Recurring characters read as adults; never pair a childlike character with a realistic adult in a private, unequal, or physical scene. Keep all foreground characters in the same stylised design.
4. **No real people?** No celebrities, political figures, or identifiable real persons — in prompt, reference, or voice. Fictional characters only.
5. **No brands/IP?** No logos, readable signage, copyrighted characters, uniforms with insignia, or product packaging. Generic props only; text is composed in editing.
6. **Violence kept off-screen?** No graphic injury, gore, torture, weapons in use, or glorified crime. Threat is shown by reaction, shadow, sound design and aftermath — not impact.
7. **No dangerous instruction?** Scenes never demonstrate how to commit wrongdoing (theft method, fraud steps, weapon use, drug preparation). Show consequence, not technique.
8. **Claims safe?** Medical/financial/legal lines are story dialogue, not advice; documented facts only, no miracle cures or guaranteed returns.
9. **Intimacy absent?** No nudity, sexualised poses/clothing, romantic physical contact with real-person likeness, or bedroom staging.
10. **Provenance honest?** AI disclosure where the publishing platform requires it; never present generated clips as real footage.

### Trigger table — risky staging → safe alternative (same story meaning)

| Risky staging | Why filters refuse | Safe staging |
|---|---|---|
| Coworker eats sweet from hero's saucer | Taking another's food = theft/bullying; silent victim | Sweet sits on a **shared plate in the middle**; coworker takes one, hero gestures "help yourself" / or hero offers it himself |
| Character grabs another's bag/phone/money | Theft/robbery depiction | Owner hands it over, or item is found and returned; show the return, not the taking |
| Crowd laughs at hero / hero shamed | Harassment, bullying, humiliation | Crowd neutral; comedy from hero's own reaction and narration |
| Boss threatens / intimidates employee | Intimidation/abuse | Boss states a deadline neutrally; tension from clock, papers, hero's face |
| Fight, punch, weapon pointed | Violence/gore, glorified crime | Cut before impact: raised shadow, door slam, aftermath, reaction shot |
| Childlike hero alone with realistic adult | Minor-safety false positive | All characters same cartoon design, public place, group present, adult clearly a colleague |
| Real celebrity/politician lookalike | Impersonation, likeness rights | Original fictional character, no name, no signature outfit |
| Branded shop, logo, famous character | Trademark/copyright | Generic storefront, blank packaging, original mascot |
| Hero fakes illness / scams a client | Fraud depiction/instruction | Show the temptation and refusal; consequence without method |
| Medical cure / investment promise | Misleading health/financial claims | Documented fact with source in narration; no promise, no dosage, no return guarantee |
| Self-harm, despair acted out | Facilitating self-harm | Sadness via posture/weather/empty chair; hope beat; no method, no act |
| Hate symbol, slur, group mockery | Hate speech | Remove entirely; conflict stays personal, never group-based |

### Benign-rewording protocol (when refused)

1. **Classify first.** Policy message ("violates our terms") vs quota/paywall/maintenance. Only policy refusals get rewording; the rest get waiting, switching, or credit math.
2. **Change one variable per retry** — in this order: (a) make consent/ownership explicit; (b) make all characters the same stylised design and clearly adult; (c) remove the narration line from the prompt, keep visual direction only; (d) soften verbs (takes→is offered, grabs→receives, threatens→asks).
3. **Maximum two rewordings** on one platform. Three consecutive failures: exit and re-enter once, check History before regenerating (a "failed" clip may exist).
4. **If still refused, the act itself is the trigger.** Do not keep paraphrasing. Either re-stage per the trigger table, move the beat to narration over a reaction/establishing shot, or skip the scene and cover its narration line by extending the neighbouring approved clips in editing.
5. **Never circumvent** filters with coded language, misspellings, or account rotation. Re-staging honestly is craft; evasion risks the account.
6. **Log it** (template below) before moving on — an unlogged refusal will be paid for twice.

### Observation log — append every refusal/defect

```
Date:
Platform / model:
Scene & narration line:
Prompt cause (exact phrase or staging suspected):
Refusal message (verbatim) / defect seen:
Class: policy | quota | paywall | maintenance | quality
Quota/credits before → after:
Fix tried (one variable):
Result: generated / re-staged / skipped-covered-in-edit / switched platform
Rule learned (one sentence for the checklist):
```

Standing rule: any production observation — refusal, defect, watermark, quota behaviour, filter surprise — is logged the same day and folded into this skill at the next approved update. The skill is the production memory; if it isn't written here, it will be relearned at full price.
