# مخطّط RAID والتخزين | RAID & Storage Planner

**المبرمج مرتضى / Programmer Mortada**

## الوصف
أداة حقيقية لتخطيط مصفوفة تخزين NAS أو سيرفر قبل الشراء — من نوع حاسبات RAID المنتشرة في أمريكا وأوروبا والناذرة بالعربية. تدخل عدد الأقراص وحجمها ونوعها وسعرها والأقراص الاحتياطية، فتحسب فوراً: السعة القابلة للاستخدام، كفاءة التخزين، الأعطال المتزامنة المحتملة، زمن إعادة البناء، الكلفة لكل تيرابايت فعلي، احتمال عطل سنوي من AFR، احتمال مواجهة خطأ قراءة URE أثناء إعادة البناء، وكلفة الكهرباء السنوية. تقارن كل مستويات RAID 0/1/5/6/10/50/60 وRAIDZ1/2/3 على نفس الأقراص، مع خانات أقراص مرئية بأدوارها، ولوحة تحكم حية، ومساعد صابونة AI، وحفظ/تصدير للخطة. كل الحسابات في المتصفح؛ الحالات المستحيلة تظهر كتحذير صريح بدل أرقام وهمية.

## رابط المعاينة
https://murtaza-omr.github.io/raid-storage-planner/

## طريقة الاستخدام
1. اختر خطة جاهزة (NAS منزلي، أرشيف صور، مكتب SSD، سيرفر وسائط) أو عدّل الإعدادات بنفسك.
2. اختر مستوى RAID/ZFS وعدد الأقراص وحجم القرص ونوعه وسعره وعدد الاحتياطي الساخن.
3. راقب لوحة التحكم الحية: السعة الفعلية والكفاءة وتحمّل الأعطال والكلفة لكل TB وزمن إعادة البناء.
4. قارن كل المستويات في جدول المقارنة والرسم، واضغط أي صف لاعتماده.
5. راجع قسم المخاطر والطاقة، ثم احفظ خطتك أو صدّر تقرير JSON/CSV أو انسخ الملخص.
6. اسأل صابونة AI (الكرة الحمراء) عن خطتك — تجيب من أرقامك الحية.

## Description
A real planner for a NAS or server storage array before you buy — the kind of RAID calculator common in the US and Europe and rare in Arabic. Enter drive count, size, type, price and hot spares and it instantly computes usable capacity, storage efficiency, simultaneous failures survived, rebuild time, cost per usable TB, yearly failure probability from AFR, URE encounter probability during rebuild, and yearly electricity cost. It compares RAID 0/1/5/6/10/50/60 and RAIDZ1/2/3 on the same drives, with visual drive bays by role, a live dashboard, a Sabouna AI assistant, and plan save/export. All computation runs in the browser; impossible layouts show an explicit warning instead of fake numbers.

## Preview
https://murtaza-omr.github.io/raid-storage-planner/

## How to use
1. Pick a preset (home NAS, photo archive, office SSD, media server) or edit the settings yourself.
2. Choose the RAID/ZFS level, drive count, drive size/type/price and hot spares.
3. Watch the live dashboard: usable capacity, efficiency, fault tolerance, cost per TB and rebuild time.
4. Compare all levels in the table and chart; click any row to adopt it.
5. Review the risk & power panel, then save your plan or export a JSON/CSV report or copy the summary.
6. Ask Sabouna AI (the red ball) about your plan — it answers from your live numbers.

---
المبرمج مرتضى / Programmer Mortada
