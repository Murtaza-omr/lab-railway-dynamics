# LAB 29 — مختبر هندسة السكك الحديدية وديناميكا القطارات | Railway Engineering & Train Dynamics Lab

**MURTAZA ENGINEERING & TECHNOLOGY LABS** · المطور مرتضى / Developer Mortada · Developer: MURTAZA

- المعاينة الحية | Live preview: https://murtaza-omr.github.io/lab-railway-dynamics/
- المستودع | Repository: https://github.com/Murtaza-omr/lab-railway-dynamics
- المنصة الموحدة | Unified platform: https://murtaza-omr.github.io/murtaza-engineering-labs/
- منصة المطور مرتضى | Mortada Platform: https://murtaza-omr.github.io/

## الوصف | Description

مختبر جامعي تفاعلي ثنائي اللغة (عربي RTL / إنجليزي LTR، `?lang=ar|en`) بحسابات حقيقية لحظية ولوحة تحكم بـ12 مؤشراً حياً وسجل أحداث، ومساعدة صابونة AI داخل الصفحة تجيب محلياً عن بياناتك الحية والأسئلة العامة عبر خدمة صابونة. كل نموذج مبسط موسوم صراحة وحدوده موثقة داخل الصفحة وفي `docs/REFERENCES.md` و`docs/MODEL_LIMITS.md` — العيّنة الاصطناعية موسومة. **تعليمي فقط: ليس تصميم إشارات أو سكة أو كبح معتمداً ولا شهادة سلامة، ولا بديلاً عن بيانات مركبة وسكة حقيقية ومعايير معتمدة.**

An interactive bilingual (Arabic RTL / English LTR, `?lang=ar|en`) university lab with real live calculations, a 12-indicator live dashboard with event log, and an in-page Sabouna AI assistant that answers locally from your live data and sends general questions to the Sabouna service. Every simplified model is explicitly labelled with documented limits in the page and in `docs/REFERENCES.md` and `docs/MODEL_LIMITS.md` — the synthetic sample is labelled. **Educational only: not signalling, track or certified braking design and not a safety certification, and no substitute for real vehicle/track data and approved standards.**

## الوحدات | Modules

1. **الجر ومقاومة ديفيس | Traction & Davis resistance** — R = A + B·V + C·V² (V بـ km/h، معاملاتك أنت)، مقاومة ميل m·g·i/1000، مقاومة منحنى تقريبية موسومة 600/R نيوتن لكل kN وزن، جهد جر مطلوب، حد التصاق μ·m_adh·g وهامش/استغلال، قدرة عجلة ودخل، تسارع = (أدنى المتاح وحد الالتصاق − المقاومة)/الكتلة. Davis resistance with user coefficients, gradient resistance, labelled 600/R curve approximation, required tractive effort, adhesion limit/margin/utilisation, wheel/input power, adhesion-limited acceleration.
2. **الكبح | Braking** — تباطؤ فعّال = كبح + g·i/1000 (النزول يقلّله؛ صفر/سالب = لا توقف، بلا مسافة وهمية)، مسافة رد فعل + كبح، زمن توقف، طاقة حركية ابتدائية MJ/kWh، التصاق مطلوب بفرض كل المحاور مكبوحة. Effective deceleration with gradient (zero/negative = honest no-stop), reaction + braking distance, stopping time, initial kinetic energy, required adhesion (all axles braked).
3. **المنحنى والكانت | Curve & cant** — h_eq ≈ قياس·v²/(g·R) تقريب موسوم بقياس السكة المدخل، نقص/فائض كانت، تسارع جانبي غير متوازن، أقصى سرعة وسرعة توازن. Labelled equilibrium-cant approximation using entered gauge, deficiency/excess, unbalanced lateral acceleration, max and equilibrium speeds.
4. **التقارب والسعة | Headway & capacity** — نموذج فصل مبسط موسوم على سكة مستوية: بلوك = v·t_r + v²/(2a) + طول + هامش؛ تقارب = بلوك/v + توقف محطة؛ سعة = 3600/تقارب. Labelled simplified separation model on level track: block = v·t_r + v²/(2a) + length + margin; headway = block/v + dwell; capacity = 3600/headway.
5. **طاقة الرحلة | Journey energy** — محاسبة ميزان واحد معلنة: W = شغل مقاومة + تغيّر وضع موقّع؛ جر = max(W,0)/كفاءة، مسترجع = كسر × max(−W,0) (الفائض فقط)، صافي ونوعي kWh/(t·km)، زر ملء المقاومة من القسم ١ (ديفيس+منحنى بلا ميل)، منحنى تراكم خطي موسوم. Single-balance accounting: W = resistance work + signed potential change; traction = max(W,0)/efficiency, regenerated = fraction × max(−W,0) (excess only), prefill from Section 1 (Davis+curve, excl. gradient), labelled linear cumulative curve.
6. **ملف سرعة CSV | Speed CSV** — time_s,speed_kmh بتحقق صارم (أعداد عشرية/علمية فقط، بلا اقتباس، زمن متزايد قطعاً، سرعة 0–400، 3–20000 صف، 5 MB لصقاً ورفعاً): مسافة شبه منحرف، مدة، متوسط/أقصى سرعة، أقصى تسارع/تباطؤ بفروق منتهية، توقفات بعتبة 0.5 km/h، سرعة نهائية، عيّنة اصطناعية موسومة ومسح. بيانات CSV الخام تبقى على جهازك. Strict validation; trapezoidal distance, finite-difference acceleration, 0.5 km/h stop threshold, labelled synthetic sample. Raw CSV stays on your device.

## طريقة الاستخدام | How to use

1. افتح المعاينة وابدأ بلوحة التحكم: 12 مؤشراً حياً. Open the preview and start at the dashboard: 12 live indicators.
2. غيّر أي مدخل فتتحدث النتائج والرسوم والتحذيرات فوراً. Change any input; results, plots and warnings update instantly.
3. جرّب رفع الميل أو خفض μ لرؤية تجاوز حد الالتصاق، وميل نزول حاد في الكبح لرؤية تحذير «لا يتوقف»، ورفع سرعة المنحنى لتجاوز حد نقص الكانت. Try raising the gradient or lowering μ to exceed the adhesion limit, a steep downhill in braking for the honest no-stop warning, and raising curve speed past the deficiency limit.
4. في CSV الصق عمودي `time_s,speed_kmh` ثم اضغط «حلّل ملف السرعة»، أو ارفع ملفاً فيُحلَّل تلقائياً (حد 5 MB)، أو جرّب العيّنة الاصطناعية الموسومة. Paste `time_s,speed_kmh` then press Analyse, upload a file for automatic analysis (5 MB limit), or try the labelled synthetic sample.
5. صدّر CSV/JSON (منظّف من حقن الصيغ، بعلم `valid` موثق)، واسأل صابونة AI من الزر الأحمر. Export CSV/JSON (formula-injection sanitised, documented `valid` flag), and ask Sabouna AI from the red button.
6. بدّل اللغة عربي/English أو استخدم `?lang=en`. Switch Arabic/English or use `?lang=en`.

## حدود المدخلات | Input caps (summary)

- جر: كتلة [1,10⁸] kg، كتلة لاصقة [0,10⁸] و≤ الكلية، A ±10⁷ N، B ±10⁵ N/(km/h)، C ±10⁴ N/(km/h)²، سرعة [0,500] km/h، ميل ±200 ‰، نصف قطر 0/فارغ (مستقيم) أو [10,10⁶] m، μ [0,1]، كفاءة [0.01,1]، جهد متاح [0,10⁵] kN. Traction: mass [1,1e8] kg, adhesive [0,1e8] and ≤ total, A ±1e7 N, B ±1e5, C ±1e4, speed [0,500] km/h, gradient ±200 ‰, radius 0/empty (straight) or [10,1e6] m, μ [0,1], efficiency [0.01,1], available TE [0,1e5] kN.
- كبح: سرعة [0,500] km/h، تباطؤ [0.01,5] m/s²، رد فعل [0,60] s، ميل ±200 ‰، كتلة [1,10⁸] kg. Braking: speed [0,500], deceleration [0.01,5], reaction [0,60] s, gradient ±200 ‰, mass [1,1e8] kg.
- منحنى: R [10,10⁶] m، سرعة [0,500] km/h، قياس [500,3000] mm، كانت وحد نقص [0,500] mm. Curve: R [10,1e6] m, speed [0,500] km/h, gauge [500,3000] mm, cant/limit [0,500] mm.
- تقارب: سرعة [0.1,500] km/h، تباطؤ [0.01,5]، رد فعل [0,60] s، طول/هامش [0,5000] m، توقف [0,3600] s. Headway: speed [0.1,500], deceleration [0.01,5], reaction [0,60] s, length/margin [0,5000] m, dwell [0,3600] s.
- طاقة: كتلة [1,10⁸] kg، مسافة [0.001,10⁶] km، Δh ±10⁵ m، مقاومة [0,10⁸] N، كفاءة [0.01,1]، استرجاع [0,1]. Energy: mass [1,1e8] kg, distance [0.001,1e6] km, Δh ±1e5 m, resistance [0,1e8] N, efficiency [0.01,1], recovery [0,1].
- CSV: زمن [0,10⁷] s متزايد قطعاً، سرعة [0,400] km/h، 3–20000 صف، ≤5 MB. CSV: time [0,1e7] s strictly increasing, speed [0,400] km/h, 3–20000 rows, ≤5 MB.

## تعريف `valid` | Export `valid` definition

`valid=true` فقط عندما تكون كل المدخلات الأساسية في الأقسام 1–5 صالحة، وبيانات CSV إن حُلّلت صالحة (رفض CSV يجعلها false). العيّنة الاصطناعية والنماذج المبسطة الموسومة تُعلَّم منفصلاً (`syntheticSample`, `labelledSimplifiedModels`) ولا تبطل وحدها. تحذيرات فيزيائية (تجاوز التصاق، لا توقف، تجاوز نقص كانت) تُعرض في الصفحة ولا تُخفي النتائج الصالحة حسابياً.

`valid=true` only when all core inputs in sections 1–5 are valid, and analysed CSV data (if any) is valid (a rejected CSV makes it false). The synthetic sample and labelled simplified models are flagged separately (`syntheticSample`, `labelledSimplifiedModels`) and do not by themselves invalidate. Physical warnings (adhesion exceeded, no-stop, deficiency over limit) are shown in-page and do not hide mathematically valid results.

## الاعتماد والتواصل | Credit & contact

المطور مرتضى / Developer Mortada · Developer: MURTAZA · MURTAZA ENGINEERING & TECHNOLOGY LABS

- Instagram: [@hd34](https://instagram.com/hd34)
- Phone: [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

## الترخيص | License

MIT — see `LICENSE`. المراجع وحدود النموذج | References & model limits: `docs/REFERENCES.md`, `docs/MODEL_LIMITS.md`.
