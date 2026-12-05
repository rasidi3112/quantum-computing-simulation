<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
    <img src="assets/logo.svg" alt="Mini Quantum Lab logo" width="150">
  </picture>
</p>

<h1 align="center">Mini Quantum Lab</h1>

<p align="center">
  <b>محاكي حوسبة كمية تفاعلي ومُختبَر للتعلّم</b><br>
  Python · NumPy · Streamlit · Plotly · 15 لغة للواجهة
</p>

<p align="center">
  <a href="https://quantum-computing-simulation.streamlit.app/"><img src="https://img.shields.io/badge/demo-streamlit.app-FF4B4B?logo=streamlit&logoColor=white" alt="Live demo"></a>
  <img src="https://img.shields.io/badge/python-3.11%2B-3776AB?logo=python&logoColor=white" alt="Python 3.11+">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-2ea44f" alt="License: MIT"></a>
</p>

<p align="center">
  <a href="README.md">English</a> ·
  <b>العربية</b> ·
  <a href="README_de.md">Deutsch</a> ·
  <a href="README_es.md">Español</a> ·
  <a href="README_fr.md">Français</a> ·
  <a href="README_hi.md">हिन्दी</a> ·
  <a href="README_id.md">Bahasa Indonesia</a> ·
  <a href="README_it.md">Italiano</a> ·
  <a href="README_ja.md">日本語</a> ·
  <a href="README_ko.md">한국어</a> ·
  <a href="README_ms.md">Bahasa Melayu</a> ·
  <a href="README_pl.md">Polski</a> ·
  <a href="README_pt.md">Português</a> ·
  <a href="README_ru.md">Русский</a> ·
  <a href="README_tr.md">Türkçe</a> ·
  <a href="README_vi.md">Tiếng Việt</a> ·
  <a href="README_zh.md">中文</a>
</p>

---

## نظرة عامة

‏Mini Quantum Lab تطبيق ويب تعليمي لاستكشاف أساسيات الحوسبة الكمية: بناء دوائر صغيرة بوابةً بوابة، ومراقبة متجه الحالة، ورؤية كل بت كمي على كرة بلوخ، وإجراء القياس، وإضافة الضوضاء، وتشغيل بعض البروتوكولات والخوارزميات المعروفة في الكتب الدراسية.

يحافظ الإصدار الحالي على مظهر المشروع الأصلي وطريقة العمل به، ويستبدل ما تحته: حزمة محاكاة مستقلة لها اختبارات وحدات، واصطلاح واحد موثَّق لترتيب البتات الكمية، وقياس متسق فيزيائيًا، وتمثيلات مرئية جديدة. التدقيق الذي دفع إلى هذه التغييرات موجود في [`docs/AUDIT.md`](docs/AUDIT.md).

> هذا المشروع مستوحى من الأسلوب البصري لأدوات مثل IBM Quantum Composer و Qiskit. وهو مشروع تعليمي مستقل **غير تابع لشركة IBM ولا معتمد منها** ولا من أي جهة أخرى في مجال الحوسبة الكمية. يحاكي بتات كمية مثالية وأخرى مع ضوضاء على حاسوب كلاسيكي، ولا يتصل بعتاد كمي.

## الميزات

| المجال | ما الذي يمكنك فعله |
|---|---|
| **المختبر** | من 1 إلى 6 بتات كمية؛ البوابات I و X و Y و Z و H و S و T على أي بت كمي؛ بوابة CNOT بين أي بتّين كميين؛ مخطط دائرة حي وجدول للحالة وسجل للبوابات |
| **تصوير الحالة** | توزيع الاحتمالات، والجزآن الحقيقي والتخيلي للسعات، وطور كل سعة، مع تسميات حالات الأساس |
| **كرة بلوخ** | كرة ثلاثية الأبعاد تفاعلية لكل بت كمي، تُرسم من *الحالة المختزلة* للبت الكمي، مع طول المتجه والنقاء للتمييز بين الحالات النقية والمختلطة |
| **القياس** | أخذ العينات بالطلقات (من 100 إلى 10 000 طلقة) مع بذرة، والقياس الإسقاطي لبت كمي واحد أو لجميع البتات مع انهيار الحالة |
| **التشابك** | مولّد لحالات بيل الأربع مع الإنتروبيا وعرض للانهيار؛ نقل آني كمي بثلاثة بتات كمية لأي حالة بت كمي واحد |
| **الضوضاء** | قنوات قلب البت وقلب الطور وإزالة الاستقطاب تُطبَّق بعد كل بوابة، وتُحاكى بدقة باستخدام مصفوفة الكثافة |
| **الخوارزميات** | بحث غروفر (من 2 إلى 5 بتات كمية) وخوارزمية دويتش–جوزا (من 1 إلى 4 بتات إدخال) مع الشرح والدوائر |
| **اللغات** | English, Indonesian, Spanish, Mandarin Chinese, Arabic, French, Japanese, Korean, German, Portuguese, Russian, Hindi, Turkish, Italian, Vietnamese |

## لقطات الشاشة

| المختبر: الدائرة والاحتمالات والسعات | كرات بلوخ (Q0 و Q1 متشابكان، Q2 نقي) |
|---|---|
| <img src="assets/screenshot_lab.png" alt="Lab" width="420"/> | <img src="assets/screenshot_bloch.png" alt="Bloch" width="420"/> |

| أخذ العينات بالطلقات والقياس الإسقاطي | النقل الآني الكمي |
|---|---|
| <img src="assets/screenshot_measurement.png" alt="Measurement" width="420"/> | <img src="assets/screenshot_teleportation.png" alt="Teleportation" width="420"/> |

| الضوضاء: حالة بيل المثالية مقابل منزوعة الاستقطاب | غروفر ودويتش–جوزا |
|---|---|
| <img src="assets/screenshot_noise.png" alt="Noise" width="420"/> | <img src="assets/screenshot_algorithms.png" alt="Algorithms" width="420"/> |

## التثبيت

يتطلب Python 3.11 أو أحدث (جرى الاختبار على 3.11 و 3.13).

```bash
git clone https://github.com/rasidi3112/quantum-computing-simulation.git
cd quantum-computing-simulation
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
streamlit run main.py
```

ثم افتح <http://localhost:8501>.

اعتماديات التشغيل هي `numpy` و `streamlit` و `plotly`. أما حزمة المحاكاة نفسها (`quantum_lab` دون `visualization`) فتحتاج إلى NumPy فقط.

## الاستخدام

1. اختر **عدد البتات الكمية** من الشريط الجانبي (تغييره يبدأ دائرة جديدة فارغة).
2. اختر بوابة وبتًّا كميًا مستهدفًا ثم اضغط **Apply Gate**؛ وعند وجود بتّين كميين أو أكثر اختر التحكم والهدف ثم اضغط **Apply CNOT**.
3. اقرأ النتيجة في علامات التبويب:
   - **Lab**: مخطط الدائرة والاحتمالات والسعات والأطوار وجدول الحالة؛
   - **Bloch Sphere**: كرة لكل بت كمي؛
   - **Measurement**: ‏*Run Measurement* يأخذ عينات دون المساس بالحالة؛ أما *Measure Qubit* و *Measure All Qubits* فيجعلانها تنهار؛
   - **Entanglement**, **Noise**, **Algorithms**: عروض مستقلة. الزر *Load into Lab* ينسخ دائرة بيل إلى المختبر.
4. ‏**Reset System** يعيد الحالة إلى |0…0⟩ ويعيد تشغيل مولّد الأعداد العشوائية من البذرة.

الرسوم تفاعلية (تمرير المؤشر، التكبير، التدوير). زر الكاميرا في شريط أدوات الرسم يحفظ صورة PNG؛ وأزرار *Save …* تنزّل ملف HTML تفاعليًا مستقلًا.

### دوائر نموذجية

| الهدف | الخطوات | النتيجة المتوقعة |
|---|---|---|
| التراكب | 1 qubit: H → Q0 | P(0) = P(1) = 0.5; متجه بلوخ على +x |
| حالة بيل \|Φ+⟩ | 2 qubits: H → Q0, CNOT Q0 → Q1 | (\|00⟩ + \|11⟩)/√2; P(00) = P(11) = 0.5, P(01) = P(10) = 0; طول كلا متجهي بلوخ يساوي 0 |
| H·Z·H = X | 1 qubit: H, Z, H → Q0 | \|1⟩ |
| حالة GHZ | 3 qubits: H → Q0, CNOT Q0 → Q1, CNOT Q1 → Q2 | (\|000⟩ + \|111⟩)/√2 |
| الانهيار | حالة بيل ثم *Measure Qubit* على Q0 | \|00⟩ / \|11⟩; يصبح Q1 محدَّدًا |

```
q0: ──[H]──●──
           │
q1: ───────⊕──
```

### استخدام المحاكي من Python

```python
import numpy as np
from quantum_lab import Circuit, QuantumSimulator, gates

sim = QuantumSimulator(2)
sim.apply(gates.HADAMARD, [0])
sim.cnot(0, 1)
print(np.round(sim.state, 4))             # [0.7071 0 0 0.7071]
print(sim.sample_counts(1000, rng=42))    # [487 0 0 513] = counts of 00, 01, 10, 11
print(sim.measure_qubit(0, rng=7), sim.state)   # 0 [1 0 0 0]: collapsed to |00>

circuit = Circuit(2).gate("H", 0).cnot(0, 1).measure(0).measure(1)
print(circuit.draw())
print(circuit.run(rng=1).outcomes)        # {0: 0, 1: 0}; the two bits always agree
```

## الاصطلاحات الرياضية الكمية

**الحالة.** سجل من *n* بتًّا كميًا هو متجه مركّب من 2ⁿ سعة αᵢ يحقق Σ|αᵢ|² = 1، ويُهيَّأ على |0…0⟩.

**ترتيب البتات الكمية: big-endian في كل مكان.** البت الكمي 0 هو البت *الأقصى إلى اليسار* في تسمية الأساس والسلك *العلوي* في المخطط:

```
|q0 q1 … q(n-1)⟩      index = Σ_k q_k · 2^(n-1-k)      |ψ⟩ = |q0⟩ ⊗ |q1⟩ ⊗ … ⊗ |q(n-1)⟩
```

وعليه، مع بتّين كميين، تحوّل X على Q0 الحالة |00⟩ إلى |10⟩ (الفهرس 2). المصفوفة التي تؤثر في قائمة البتات `[a, b]` تعامل `a` على أنه البت الأعلى قيمة؛ وبالأخص `gates.CNOT` هي المصفوفة الخاصة بـ `[control, target]`. هذا هو اصطلاح الكتب الدراسية (Nielsen & Chuang). **أما Qiskit فيستخدم الترتيب المعاكس little-endian**؛ اعكس سلاسل البتات عند المقارنة.

**التطور.** يُفحص كل مؤثر للتأكد من أنه واحدي (U†U = I بتفاوت 10⁻¹⁰) قبل تطبيقه، ولا يُعاد تطبيع الحالة أبدًا أثناء التطور الواحدي. تؤكد الاختبارات أن المعيار يبقى ضمن 10⁻¹⁰ من 1 بعد 3000 بوابة.

**القياس (الأساس الحسابي):**

- *أخذ العينات بالطلقات* يسحب النتائج من P(i) = |αᵢ|². وهو ينمذج تحضير الحالة نفسها من جديد لكل طلقة؛ والحالة لا تتغير.
- *القياس الإسقاطي* للبت الكمي *k* يسحب m ∈ {0, 1} باحتمال P(m) = Σ_{i: bit k = m} |αᵢ|²، ثم يستبدل الحالة بـ P_m|ψ⟩ / √P(m). قياس جميع البتات يترك حالة أساس.
- *العشوائية.* البذرة الصحيحة تعطي نتائج قابلة للتكرار (`numpy.random.default_rng`). في التطبيق يستخدم أخذ العينات بالطلقات البذرة مباشرة (البذرة والحالة نفساهما ← المدرج التكراري نفسه)، أما القياسات الإسقاطية فتستهلك مولّدًا واحدًا يُعاد تشغيله عند إعادة الضبط وعند تغيير البذرة وعند تغيير حجم السجل.

**متجه بلوخ.** للبت الكمي *k* تعطي مصفوفة الكثافة المختزلة ρ_k = Tr_{others} |ψ⟩⟨ψ| المتجه r = (Tr ρ_kX, Tr ρ_kY, Tr ρ_kZ) حيث ρ_k = (I + r·σ)/2. يكون |r| = 1 للبت الكمي النقي، و |r| < 1 إذا كان متشابكًا مع بتات أخرى أو متأثرًا بالضوضاء، والنقاء هو Tr ρ_k² = (1 + |r|²)/2. السجل المتشابك ليس له متجه بلوخ واحد، لذلك لا يُرسم له متجه.

**الضوضاء.** بعد كل بوابة تؤثر القناة المختارة في كل بت كمي لمسته تلك البوابة (احتمال الخطأ *p* لكل تطبيق):

| القناة | التحويل |
|---|---|
| قلب البت | ρ → (1 − p)ρ + p XρX |
| قلب الطور | ρ → (1 − p)ρ + p ZρZ |
| إزالة الاستقطاب | ρ → (1 − p)ρ + (p/3)(XρX + YρY + ZρZ) |

بهذه الصياغة تضرب قناة إزالة الاستقطاب متجه بلوخ في 1 − 4p/3 (القيمة p = 3/4 تعطي الحالة المختلطة تمامًا). البتات الخاملة والقياسات خالية من الضوضاء. تُطوَّر مصفوفة الكثافة بدقة؛ والقياسات داخل دائرة فيها ضوضاء يُحسب متوسطها على نتائجها.

**الدقة (Fidelity).** ‏⟨ψ|ρ|ψ⟩ بالنسبة إلى مرجع نقي، ودقة أولمان (Tr √(√ρ σ √ρ))² في الحالة العامة.

## البوابات الكمية المدعومة

| البوابة | المصفوفة | التأثير |
|---|---|---|
| Identity (I) | [[1, 0], [0, 1]] | تترك البت الكمي دون تغيير |
| Pauli-X | [[0, 1], [1, 0]] | قلب البت \|0⟩ ↔ \|1⟩ |
| Pauli-Y | [[0, −i], [i, 0]] | Y\|0⟩ = i\|1⟩, Y\|1⟩ = −i\|0⟩ |
| Pauli-Z | [[1, 0], [0, −1]] | قلب الطور \|1⟩ → −\|1⟩ |
| Hadamard (H) | [[1, 1], [1, −1]]/√2 | \|0⟩ → \|+⟩, \|1⟩ → \|−⟩ |
| S | diag(1, i) | طور π/2 |
| T | diag(1, e^{iπ/4}) | طور π/4 |
| CNOT | \|0⟩⟨0\| ⊗ I + \|1⟩⟨1\| ⊗ X | تقلب الهدف إذا كان التحكم |1⟩ |

توفّر واجهة Python كذلك `rx` و `ry` و `rz` و `phase` ومؤثرات واحدية اختيارية على أي قائمة بتات كمية وبوابات بت كمي واحد متعددة التحكم؛ تستخدمها دائرتا النقل الآني وغروفر لكنها ليست في الشريط الجانبي بعد.

## الخوارزميات والبروتوكولات

- **حالات بيل.** بوابات X تختار الإدخال، ثم H و CNOT.
- **النقل الآني.** يحمل Q0 الحالة cos(θ/2)|0⟩ + e^{iφ}sin(θ/2)|1⟩، ويتشارك Q1 و Q2 زوج بيل. تطبّق أليس CNOT و H وتقيس Q0 و Q1؛ ويطبّق بوب X إذا كان m₁ = 1 و Z إذا كان m₀ = 1. الدقة المعروضة تُحسب من الحالة المحاكاة وتساوي 1 في الفروع الأربعة كلها.
- **Grover.** الأوراكل = X على البتات الصفرية للعنصر المعلَّم، ثم Z متعددة التحكم، ثم X مرة أخرى؛ الانتشار = Hⁿ Xⁿ (MCZ) Xⁿ Hⁿ. احتمال النجاح المحاكى يطابق sin²((2k+1)θ) حيث sin θ = 1/√N.
- **Deutsch–Jozsa.** يُبنى الأوراكل U_f|x⟩|y⟩ = |x⟩|y ⊕ f(x)⟩ من جدول الحقيقة للدالة f. يوفّر التطبيق دوال ثابتة وزوجيات بتات مختارة ودوال متوازنة عشوائية.

## البنية

```
quantum-computing-simulation/
├── main.py                  Streamlit interface (widgets, session state, layout)
├── translations.py          original 54 keys × 15 languages + lookup helpers
├── translations_extra.py    80 additional keys × 15 languages
├── quantum_lab/             simulation core, no Streamlit imports
│   ├── gates.py             gate matrices, unitarity check, dense reference expansions
│   ├── simulator.py         QuantumSimulator (state vector)
│   ├── measurement.py       probabilities, shot sampling, projective collapse
│   ├── states.py            reduced density matrices, Bloch vectors, entropy
│   ├── circuit.py           Circuit / Operation, execution, text diagram
│   ├── density.py           DensityMatrix (mixed states)
│   ├── noise.py             Kraus channels, noisy circuit simulation
│   ├── protocols.py         Bell, GHZ, teleportation
│   ├── algorithms.py        Grover, Deutsch–Jozsa
│   └── visualization.py     Plotly figures
├── tests/                   pytest suite (500 tests)
├── benchmarks/bench_gates.py
├── docs/AUDIT.md            audit of the original version
├── assets/                  screenshots
├── requirements.txt         runtime dependencies
└── requirements-dev.txt     + pytest, ruff
```

تتجه الاعتماديات في اتجاه واحد: `main.py` ← `quantum_lab` و `translations`؛ وداخل الحزمة `visualization` هي الوحدة الوحيدة التي تستورد Plotly ولا تستورد أي وحدة Streamlit، فيمكن استخدام النواة واختبارها بمفردها.

## الاختبارات

```bash
pip install -r requirements-dev.txt
pytest
pytest --ignore=tests/test_app.py
ruff check .
python benchmarks/bench_gates.py
```

يستغرق `pytest` نحو دقيقة ونصف (أغلبها اختبارات الواجهة دون متصفح)؛ ومع `--ignore=tests/test_app.py` تُختبر النواة وحدها في ثوانٍ.

| الملف | ما يغطيه |
|---|---|
| `test_gates.py` | كون كل بوابة واحدية، المتطابقات الجبرية، نشر كرونكر، مصفوفات CNOT |
| `test_simulator.py` | التطبيع، سلوك باولي وهادامارد، H مرتين، جداول الحقيقة لـ CNOT، حالات بيل و GHZ، المقارنة مع المصفوفات الكثيفة، المدخلات غير الصالحة |
| `test_measurement.py` | قاعدة بورن، التوزيعات الهامشية، أخذ العينات ببذرة، الإحصاء، الانهيار وإعادة التطبيع |
| `test_states.py` | الأثر الجزئي، متجهات بلوخ، النقاء، إنتروبيا التشابك |
| `test_circuit.py` | بناء الدوائر وتنفيذها، البوابات المشروطة، تخطيط المخطط |
| `test_noise.py` | القنوات تحفظ الأثر، النتائج التحليلية، الجمع الشامل على مسارات الخطأ |
| `test_protocols.py` | حالات بيل الأربع، النقل الآني في الفروع الأربعة |
| `test_algorithms.py` | غروفر مقابل الصيغة المغلقة، دويتش–جوزا لكل دالة متوازنة على مدخلين وثلاثة مداخل |
| `test_visualization.py` | الأشكال تحتوي البيانات الصحيحة |
| `test_translations.py` | 15 لغة، مفاتيح وعناصر نائبة متطابقة، وجود كل مفتاح تستخدمه الواجهة |
| `test_app.py` | تطبيق Streamlit من البداية إلى النهاية (دون متصفح) بكل اللغات |

تستخدم المقارنات العددية تفاوتات (10⁻¹² للسعات، ونطاقات 5σ لإحصاءات العينات) بدل المساواة التامة للأعداد العشرية.

التوليفات المتحقَّق منها: Python 3.11 + NumPy 1.26.4 / Streamlit 1.50.0 / Plotly 5.24.0; Python 3.13 + NumPy 2.5.4 / Streamlit 1.67.0 / Plotly 7.1.0.

## الأداء والحدود

| الكمية | متجه الحالة | مصفوفة الكثافة |
|---|---|---|
| الذاكرة | 16 · 2ⁿ bytes | 16 · 4ⁿ bytes |
| بوابة واحدة على k بتًّا كميًا | O(2ⁿ · 2ᵏ) | O(4ⁿ · 2ᵏ) |
| الحد الأقصى في الشيفرة | `MAX_QUBITS = 20` (16 MiB) | `MAX_DENSITY_QUBITS = 10` (16 MiB) |
| الحد في الواجهة | 6 qubits | 6 qubits |

كان الإصدار الأصلي يبني مصفوفة كثيفة 2ⁿ × 2ⁿ لكل بوابة؛ أما الإصدار الحالي فيختزل البوابة مع ممتد الحالة مباشرة. القياس بواسطة `benchmarks/bench_gates.py` (بوابة هادامارد واحدة، أفضل نتيجة من عدة تشغيلات، جهاز واحد؛ تُعدّ الأرقام استرشادية):

| Qubits | مصفوفة كثيفة | الاختزال | النسبة |
|---|---|---|---|
| 3 | 35 µs | 40 µs | 0.9× |
| 6 | 100 µs | 43 µs | 2× |
| 8 | 553 µs | 44 µs | 13× |
| 10 | 7.6 ms | 49 µs | 155× |
| 12 | 184 ms | 57 µs | ≈ 3200× |

عند الحد القديم وهو ثلاثة بتات كمية لا يوجد تسريع (التحقق من المدخلات يكلّف بضعة ميكروثوانٍ)؛ الفائدة أن السجلات الأكبر صارت عملية. تبقى كلفة المحاكاة تتضاعف مع كل بت كمي. هذه أداة تعليمية لسجلات صغيرة وليست محاكيًا للأغراض العامة.

## القيود المعروفة

- تتيح الواجهة من 1 إلى 6 بتات كمية؛ والبوابات في الشريط الجانبي هي I و X و Y و Z و H و S و T و CNOT. بوابات الدوران موجودة في واجهة Python فقط.
- القياس في الأساس الحسابي (Z) فقط.
- الضوضاء هي ضوضاء باولي على بت كمي واحد بعد البوابات. لا يوجد تخميد سعة ولا خطأ قراءة ولا ضوضاء أثناء الخمول ولا ضوضاء مترابطة.
- يبحث غروفر عن عنصر معلَّم واحد؛ ويُطبَّق أوراكل دويتش–جوزا كصندوق واحدي واحد بدل تفكيكه إلى بوابات أولية.
- الدائرة تقبل الإضافة فقط (لا تراجع ولا تحرير ولا سحب وإفلات).
- مخطط الدائرة نص ثابت العرض؛ والدوائر الطويلة جدًا تُمرَّر أفقيًا.
- العربية مترجمة لكن تخطيط الصفحة لا يُعكس من اليمين إلى اليسار.
- السلاسل الثمانون الأحدث في الواجهة تُرجمت دون مراجعة من ناطقين أصليين؛ التصويبات مرحَّب بها.
- لا يوجد اتصال بعتاد كمي حقيقي ولا بخدمات سحابية.

## تغييرات عن الإصدار الأصلي قد تؤثر فيك

- **نتائج CNOT تختلف لأن القديمة كانت خاطئة.** كان الإصدار الأصلي يخلط بين ترتيبين للبتات الكمية، فكانت الدوائر التي تجمع بوابات البت الواحد مع CNOT تعطي حالات غير صحيحة (انظر `docs/AUDIT.md`، الملاحظة Q1).
- انتقل `QuantumSimulator` من `main.py` إلى `quantum_lab`. دوالّه الأصلية (`apply_gate` و `get_probabilities` و `get_amplitudes` و `measure` و `reset` و `_expand_gate` و `_create_cnot_matrix`) باقية. المدخلات غير الصالحة تُطلق الآن `ValueError` أو `TypeError` بدل قبولها بصمت، و `state` للقراءة فقط، والمصفوفات غير الواحدية تُرفض.
- يظهر المدرج التكراري للقياس بعد الضغط على *Run Measurement* بدل إعادة توليده عند كل تفاعل.
- الرسوم تعتمد Plotly بدل Matplotlib. أزرار *Save …* تنزّل الآن HTML تفاعليًا؛ وتصدير PNG موجود في شريط أدوات كل رسم.
- أُزيلت `matplotlib` و `qiskit` غير المستخدمة من `requirements.txt`، وأُضيفت `plotly`.

## النشر على Streamlit Community Cloud

1. ادفع المستودع (أو نسختك المتفرعة) إلى GitHub.
2. سجّل الدخول إلى <https://share.streamlit.io> بحساب GitHub وأنشئ تطبيقًا جديدًا.
3. اختر المستودع والفرع، واضبط main file path على `main.py`.
4. في advanced settings اختر Python 3.11 أو أحدث ثم انشر.

تُثبَّت الاعتماديات من `requirements.txt`؛ ولا حاجة إلى أسرار أو متغيرات بيئة. كُتبت هذه الخطوات اعتمادًا على الخبرة بالمنصة ولم يتسنَّ التحقق منها مقابل توثيقها الحالي أثناء إعداد هذا الإصدار. إذا اختلفت الشاشات فاتبع <https://docs.streamlit.io/deploy/streamlit-community-cloud>.

إعداد `.devcontainer` يشغّل Streamlit مع تعطيل حماية CORS و XSRF، وهو ما يتطلبه توجيه المنافذ في GitHub Codespaces. لا تستخدم هذه الخيارات في نشر عام.

## خارطة الطريق

- بوابات الدوران (Rx و Ry و Rz) وبوابات إضافية على بتّين كميين (CZ و SWAP) في الشريط الجانبي
- التراجع وتحرير الدائرة؛ حفظ الدوائر وتحميلها
- القياس في أسس أخرى؛ القيم المتوقعة لمرصودات باولي
- قنوات تخميد السعة وخطأ القراءة
- تصدير الدوائر إلى OpenQASM
- مراجعة الترجمات من ناطقين أصليين؛ تخطيط من اليمين إلى اليسار

## المساهمون

<table>
  <tr>
    <td align="center" width="200">
      <a href="https://github.com/rasidi3112"><img src="https://github.com/rasidi3112.png" width="80" alt="Rasidi"><br><b>Rasidi</b></a><br>
      <sub>المنشئ والمشرف على المشروع</sub>
    </td>
    <td align="center" width="200">
      <a href="https://github.com/claude"><img src="https://github.com/claude.png" width="80" alt="Claude"><br><b>Claude</b></a><br>
      <sub>مساعد ذكاء اصطناعي</sub>
    </td>
  </tr>
</table>

## الترخيص والنسبة

منشور بموجب [ترخيص MIT](LICENSE)، Copyright (c) 2025 rasidi3112. ملف الترخيص لم يتغير.

أنشأ Mini Quantum Lab [Rasidi](https://github.com/rasidi3112)، وهو من كتب التطبيق الأصلي والواجهة والترجمات. الإصدار الحالي (نواة المحاكاة والاختبارات والتمثيلات المرئية والميزات المضافة) مبني على ذلك العمل.
