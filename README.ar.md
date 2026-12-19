<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/brand/radpro-horizontal-dark.svg">
    <img src="assets/brand/radpro-horizontal-light.svg" width="340" height="87" alt="RADPRO">
  </picture>
</h1>

<p align="center" dir="rtl" lang="ar"><strong>العربية</strong> · <a href="./README.md" lang="en" dir="ltr">English</a></p>

<p align="center" dir="rtl" lang="ar"><strong>المصادقة عبر RADIUS والفوترة لمزوّدي الإنترنت الذين يستخدمون MikroTik</strong></p>

<p align="center" dir="rtl" lang="ar">
  <a href="#بدء-التثبيت"><strong>بدء التثبيت</strong></a> ·
  <a href="https://github.com/ansiabdo/radpro/releases">الإصدارات</a> ·
  <a href="https://hub.docker.com/r/ansiabdo/radpro" dir="ltr">Docker Hub</a> ·
  <a href="#الدعم-والروابط-الرسمية">الدعم</a>
</p>

<p align="center" dir="rtl" lang="ar">
  <a href="https://github.com/ansiabdo/radpro/releases/tag/v6.1.1"><strong dir="ltr">RADPRO v6.1.1</strong></a> ·
  <code dir="ltr">linux/amd64</code> <code dir="ltr">linux/arm64</code> ·
  <a href="https://github.com/ansiabdo/radpro/releases/download/v6.1.1/release-manifest.json">بيان الإصدار الموقّع</a>
</p>

<div dir="rtl" lang="ar">

أدِر مستخدمي PPPoE والهوتسبوت، والبطاقات مسبقة الدفع، والباقات، وحدود الاستخدام، والجلسات النشطة من لوحة ويب واحدة. يستخدم RADPRO خادم FreeRADIUS للمصادقة وتسجيل استخدام الشبكة، ويتيح إدارة كل شركة بصلاحيات مستقلة. ويدعم ربط أجهزة التوجيه عبر أنفاق SSTP وL2TP/IPsec.

## متطلبات النظام

| المكوّن | المتطلبات |
|---|---|
| مضيف Docker | نظام Ubuntu أو Debian بمعمارية AMD64 أو ARM64، مع Docker Engine وإضافة Compose بالإصدار الثاني أو أحدث (`docker compose`). يتحقق المثبّت من توفّرهما. |
| التثبيت المباشر | الأوامر أدناه مخصّصة لنظام Ubuntu Server 24.04 LTS بمعمارية AMD64، مع systemd وصلاحية `sudo`. |
| PostgreSQL | تتضمّن ملفات Compose المنشورة PostgreSQL **16.15**. يستخدم المثبّت المباشر على Ubuntu 24.04 الإصدار **16** من PostgreSQL. |
| مضيف VPN | يتطلب SSTP توفر `/dev/ppp` ودعم PPP في النواة وعمل nftables. ويتطلب L2TP/IPsec أيضاً دعم L2TP وIPsec في نواة المضيف. |

| الخدمة | المنافذ الواردة |
|---|---|
| الويب وواجهة API | منفذ TCP **8000** للوصول المباشر إلى Docker. يستخدم nginx في التثبيت المباشر منفذ TCP **80** افتراضياً. عند استخدام وكيل عكسي لـ HTTPS، اسمح بمنفذ TCP **443** على الوكيل. |
| RADIUS | منفذ UDP **1812** للمصادقة و**1813** للمحاسبة، من أجهزة MikroTik المصرّح لها. |
| SSTP | منفذ TCP **443** افتراضياً. اختر منفذاً متاحاً مثل **8443** إذا كان HTTPS يستخدم المنفذ 443 على العنوان نفسه. |
| L2TP/IPsec | منفذا UDP **500** و**4500** إلى نقطة اتصال IPsec. اسمح بحركة L2TP على منفذ UDP **1701** عبر IPsec. |

## بدء التثبيت

> [!IMPORTANT]
> الإصدار RADPRO v6.1.1 مخصّص للتثبيت الجديد. إذا كنت تستخدم RADPRO بالفعل، راجع [إرشادات الترقية الموقّعة](#الترقية-والاستعادة) قبل اختيار طريقة التثبيت.

### الخيار الأول — Docker Compose (موصى به)

للتثبيت الأساسي على مضيف جديد، يتحقّق المثبّت من بيانات الإصدار وملف Compose، ثم ينشئ كلمة مرور لقاعدة البيانات ويسحب الصور ويشغّل RADPRO.

<div dir="ltr" align="left">

```bash
curl -fsSL https://github.com/ansiabdo/radpro/releases/download/v6.1.1/radpro-install.sh | sudo bash
```

</div>

للنشر مباشرةً من ملفات الإصدار، استخدم `managed-compose.yml` للتشغيل القياسي أو `sstp-compose.yml` للتشغيل مع SSTP. شغّل إعداداً واحداً لكل مضيف. تقرأ الملفات المنشورة بيانات الاتصال بقاعدة البيانات مباشرةً من ملف YAML، لذا تضبط الأوامر أدناه كلمة المرور نفسها لكل خدمة تحتاج إليها. لاختيار SSTP، غيّر قيمة `compose` إلى `sstp-compose.yml` قبل تشغيل الأوامر.

<div dir="ltr" align="left">

```bash
(
  set -euo pipefail
  umask 077
  mkdir "$HOME/radpro-6.1.1"
  cd "$HOME/radpro-6.1.1"

  release=https://github.com/ansiabdo/radpro/releases/download/v6.1.1
  compose=managed-compose.yml
  # To deploy with SSTP, change the line above to: compose=sstp-compose.yml

  curl -fsSLO "$release/$compose"
  curl -fsSLO "$release/SHA256SUMS"
  grep -F "  $compose" SHA256SUMS | sha256sum -c -

  password=$(openssl rand -hex 32)
  sed -i "s/change-me-strong-random-string/$password/g" "$compose"
  sudo docker compose -f "$compose" pull
  sudo docker compose -f "$compose" up -d
)
```

</div>

لإعداد SSTP، افتح **System → VPN → SSTP → Server** في RADPRO بصلاحيات المشرف العام. اختر **Install SSTP runtime** إذا ظهر الخيار، واضبط نقطة الاتصال وشهادة TLS، ثم اختر **Enable SSTP**. على كل جهاز MikroTik، أضف جهة إصدار الشهادة إلى الجهات الموثوقة وفعّل التحقق من شهادة الخادم وعنوانه.

### الخيار الثاني — التثبيت المباشر على Linux

على مضيف AMD64 جديد، نزّل الأرشيف الخاص بالإصدار وملف التحقق منه من GitHub Releases. نفّذ الأوامر في مجلد عمل جديد.

<div dir="ltr" align="left">

```bash
release=https://github.com/ansiabdo/radpro/releases/download/v6.1.1
curl -fsSLO "$release/radpro-6.1.1.tar.gz" &&
curl -fsSLO "$release/radpro-6.1.1.tar.gz.sha256" &&
sha256sum -c radpro-6.1.1.tar.gz.sha256 &&
tar -xzf radpro-6.1.1.tar.gz &&
sudo bash radpro-6.1.1/install.sh
```

</div>

### التحقق من التثبيت

بعد بدء الخدمات، نفّذ الفحصين التاليين على مضيف RADPRO. ينبغي أن يعرض `/health` الإصدار `6.1.1` والحالة `ok`، وأن يُرجع `/health/radius` القيمة `ok`.

<div dir="ltr" align="left">

```bash
curl -fsS http://127.0.0.1:8000/health
curl -fsS http://127.0.0.1:8000/health/radius
```

</div>

تحقّق من تسجيل دخول تجريبي ووصول تحديث للمحاسبة من أحد أجهزة MikroTik. إذا فعّلت SSTP، تحقّق أيضاً من أن الجهاز يعيد الاتصال مع تفعيل التحقق من الشهادة.

## الميزات والخدمات

- **المصادقة والمحاسبة عبر RADIUS.** صادِق على مستخدمي PPPoE والهوتسبوت على MikroTik، وطبّق حدود الباقات، وتابع الجلسات النشطة والاستخدام.
- **بطاقات الهوتسبوت.** أدِر مجموعات البطاقات، وصدّرها بصيغة CSV أو TXT، وافصل جلسة محدّدة. فعّل حماية عناوين MAC لكل جهاز توجيه. يمكنك البدء بوضع **Log Only** لمراجعة محاولات تسجيل الدخول المشبوهة قبل تفعيل سياسة الحماية.
- **إدارة أجهزة التوجيه.** راجع استيراد البيانات من Router User Manager قبل تطبيقه. استخدم SSTP لربط أجهزة RouterOS 6 و7 التي تشترك في عنوان IP عام واحد، أو استخدم L2TP/IPsec إذا كان أنسب لشبكتك.
- **الإدارة والمراسلة.** أدِر الشركات وصلاحيات المشغّلين. تتوفر خدمات اختيارية للإشعارات وTelegram وربط WhatsApp عبر رمز QR.
- **خدمات الحاويات.** يتضمّن التشغيل الأساسي واجهة الويب وواجهة API، ومعالج المهام في الخلفية، وخدمة RADIUS الخاصة بـ RADPRO، وFreeRADIUS، وPostgreSQL. يضيف ملف Compose المنفصل الخاص بـ SSTP خدمة إدارة الأنفاق، وتتوفر خدمات إضافية ضمن ملفات الإصدار المنشورة. [ملفات الإصدار v6.1.1](https://github.com/ansiabdo/radpro/releases/expanded_assets/v6.1.1)

## الترقية والاستعادة

1. **خذ نسخة احتياطية أولاً.** تحقّق من إمكانية استعادة نسخة قاعدة البيانات. احتفظ بإصدار RADPRO المطابق وإعداداته وبيانات الاعتماد ووحدات التخزين الدائمة وحالة VPN.
2. **راجع مسار الترقية الموقّع.** الإصدار v6.1.1 مخصّص للتثبيت الجديد. أبقِ الإصدار الحالي قيد التشغيل حتى يتوفر مسار موقّع لإصدارك وطريقة نشره. نفّذ الترقية خلال فترة صيانة، ثم تحقّق من واجهة API ومصادقة RADIUS والمحاسبة وأنفاق SSTP المستخدمة. [مسار الترقية الموقّع](https://github.com/ansiabdo/radpro/releases/download/v6.1.1/upgrade-path.json)
3. **استعد النسخة السابقة عند الحاجة.** أوقف حركة الشبكة الواردة والخدمات التي تكتب إلى قاعدة البيانات مؤقتاً. احتفظ بالتغييرات التي حدثت بعد الانتقال أو سوِّها قبل الاستعادة. استعد قاعدة البيانات السابقة وإصدار RADPRO السابق والإعدادات ووحدات التخزين المطابقة معاً. أعد فحص الخدمات قبل السماح بمرور الحركة.

## التحقق من الإصدار والأمان

تستخدم إصدارات RADPRO الرسمية بيانات إصدار موقّعة رقمياً. يسجّل البيان الموقّع بصمات ملفات الإصدار وصور الحاويات. قارن بصمات الملفات التي نزّلتها بقيم SHA-256 المنشورة كما في أوامر التثبيت أعلاه. [بصمات SHA-256](https://github.com/ansiabdo/radpro/releases/download/v6.1.1/SHA256SUMS) · [بيان الإصدار الموقّع](https://github.com/ansiabdo/radpro/releases/download/v6.1.1/release-manifest.json)

## الدعم والروابط الرسمية

- [موقع RADPRO](https://radpro.io)
- [الإصدارات على GitHub](https://github.com/ansiabdo/radpro/releases)
- [صور الحاويات على Docker Hub](https://hub.docker.com/r/ansiabdo/radpro)
- **الدعم** — <a href="mailto:ansi@radpro.io" dir="ltr">ansi@radpro.io</a>

</div>
