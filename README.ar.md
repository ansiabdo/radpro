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
  <a href="https://github.com/ansiabdo/radpro/releases/tag/v6.3.0"><strong dir="ltr">RADPRO v6.3.0</strong></a> ·
  <code dir="ltr">linux/amd64</code> <code dir="ltr">linux/arm64</code> ·
  <a href="https://dl.yemed.net/releases/download/v6.3.0/release-manifest.json">بيان الإصدار الموقّع</a>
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
> اختر طريقة واحدة فقط للتثبيت الجديد. إذا كنت تستخدم RADPRO بالفعل، راجع [إرشادات الترقية الموقّعة](#الترقية-والاستعادة) قبل اختيار طريقة التثبيت.

استخدم نسخة موثوقة من هذا الدليل. يتحقق كل مثال من بصمة SHA-256 لقائمة البصمات الخاصة بالإصدار، ثم من بصمة ملف التثبيت. يكشف هذا الفحص تغيّر الملفات المنزّلة، لكنه لا يضمن سلامة الدليل نفسه إذا استُبدل. أبقِ التحقق من توقيع الإصدار مفعّلًا. إذا فشل الفحص، فتوقّف وراجع الإصدار والمصدر.

### الخيار الأول — Docker Compose (موصى به)

للتثبيت الأساسي على مضيف جديد، يتحقّق المثبّت من بيانات الإصدار وملف Compose، ثم ينشئ كلمة مرور لقاعدة البيانات ويسحب الصور ويشغّل RADPRO.

استخدم Ubuntu أو Debian على معمارية AMD64 أو ARM64 مع Bash وcurl وsudo وsha256sum. نفّذ الأوامر بحساب يملك صلاحية sudo. يستطيع المثبّت تثبيت Docker Engine وCompose، ويولّد بيانات الدخول ويحفظ الإعدادات في المسار `/opt/samm-docker`. احمِ هذا المجلد ونسخه الاحتياطية.

<div dir="ltr" align="left">

```bash
(
  set -eu
  work=$(mktemp -d)
  cd "$work"
  curl -fsSL 'https://dl.yemed.net/releases/download/v6.3.0/SHA256SUMS' -o SHA256SUMS
  printf '%s  SHA256SUMS\n' 'ed087876adb1101134c580ecff88ef6cb18547d1ea5608c915553cb5740402a1' | sha256sum -c -
  curl -fsSL 'https://github.com/ansiabdo/radpro/releases/download/v6.3.0/radpro-install.sh' -o radpro-install.sh
  grep -E '^[0-9a-f]{64}  radpro-install\.sh$' SHA256SUMS | sha256sum -c -
  sudo bash ./radpro-install.sh
)
```

</div>

للنشر مباشرةً من ملفات الإصدار، استخدم `managed-compose.yml` للتشغيل القياسي أو `sstp-compose.yml` للتشغيل مع SSTP. شغّل إعداداً واحداً لكل مضيف. تقرأ الملفات المنشورة بيانات الاتصال بقاعدة البيانات مباشرةً من ملف YAML، لذا تضبط الأوامر أدناه كلمة المرور نفسها لكل خدمة تحتاج إليها. لاختيار SSTP، غيّر قيمة `compose` إلى `sstp-compose.yml` قبل تشغيل الأوامر. ثبّت OpenSSL أولًا. يولّد المثال رمزًا سريًا مستقلًا للجسر. احتفظ بنسخة احتياطية آمنة من الملف الناتج.

<div dir="ltr" align="left">

```bash
(
  set -euo pipefail
  umask 077
  mkdir "$HOME/radpro-6.3.0"
  cd "$HOME/radpro-6.3.0"

  release=https://dl.yemed.net/releases/download/v6.3.0
  compose=managed-compose.yml
  # To deploy with SSTP, change the line above to: compose=sstp-compose.yml

  curl -fsSL "$release/$compose" -o "$compose"
  curl -fsSL 'https://dl.yemed.net/releases/download/v6.3.0/SHA256SUMS' -o SHA256SUMS
  printf '%s  SHA256SUMS\n' 'ed087876adb1101134c580ecff88ef6cb18547d1ea5608c915553cb5740402a1' | sha256sum -c -
  awk -v name="$compose" '$2 == name' SHA256SUMS | sha256sum -c -

  password=$(openssl rand -hex 32)
  token=$(openssl rand -hex 32)
  sed -i -e "s/change-me-strong-random-string/$password/g" \
         -e "s/change-me-random-token/$token/g" "$compose"
  sudo docker compose -f "$compose" config --quiet
  sudo docker compose -f "$compose" pull
  sudo docker compose -f "$compose" up -d
)
```

</div>

لإعداد SSTP، افتح **System → VPN → SSTP → Server** في RADPRO بصلاحيات المشرف العام. اختر **Install SSTP runtime** إذا ظهر الخيار، واضبط نقطة الاتصال وشهادة TLS، ثم اختر **Enable SSTP**. على كل جهاز MikroTik، أضف جهة إصدار الشهادة إلى الجهات الموثوقة وفعّل التحقق من شهادة الخادم وعنوانه.

### الخيار الثاني — التثبيت المباشر على Linux

على خادم AMD64 جديد، نزّل الأرشيف من GitHub وملفات التحقق من Yemed. تنشئ الأوامر مجلد عمل خاصًا وتتحقق من الملفات قبل فك الضغط.

<div dir="ltr" align="left">

```bash
(
  set -euo pipefail
  umask 077
  work=$(mktemp -d)
  cd "$work"
  curl -fsSL 'https://dl.yemed.net/releases/download/v6.3.0/SHA256SUMS' -o SHA256SUMS
  printf '%s  SHA256SUMS\n' 'ed087876adb1101134c580ecff88ef6cb18547d1ea5608c915553cb5740402a1' | sha256sum -c -
  curl -fsSL 'https://dl.yemed.net/releases/download/v6.3.0/radpro-6.3.0.tar.gz.sha256' -o radpro-6.3.0.tar.gz.sha256
  grep -F '  radpro-6.3.0.tar.gz.sha256' SHA256SUMS | sha256sum -c -
  curl -fsSL 'https://github.com/ansiabdo/radpro/releases/download/v6.3.0/radpro-6.3.0.tar.gz' -o radpro-6.3.0.tar.gz
  sha256sum -c radpro-6.3.0.tar.gz.sha256
  tar -xzf radpro-6.3.0.tar.gz
  sudo bash radpro-6.3.0/install.sh
)
```

</div>

### الخيار الثالث — Windows

استخدم Windows 10 أو 11 بإصدار Pro أو Enterprise أو Education مع دعم المحاكاة الافتراضية وHyper-V. افتح PowerShell بصلاحيات المسؤول. ينشئ Multipass جهازًا افتراضيًا بنظام Ubuntu متصلًا بالشبكة المحلية عبر جسر. اختر له عنوانًا غير مستخدم واحجزه. إذا منع Windows تشغيل الملف، فاتبع إجراءات اعتماد البرامج النصية في مؤسستك.

<div dir="ltr" align="left">

```powershell
& {
    $ErrorActionPreference = 'Stop'
    $dir = New-Item -ItemType Directory -Path (Join-Path $env:TEMP ([guid]::NewGuid().ToString()))
    $list = Join-Path $dir.FullName 'SHA256SUMS'
    $file = Join-Path $dir.FullName 'radpro-install-windows.ps1'
    Invoke-WebRequest -UseBasicParsing -Uri 'https://dl.yemed.net/releases/download/v6.3.0/SHA256SUMS' -OutFile $list
    if ((Get-FileHash $list -Algorithm SHA256).Hash -ne 'ed087876adb1101134c580ecff88ef6cb18547d1ea5608c915553cb5740402a1') { throw 'Unexpected SHA256SUMS' }
    $line = @(Get-Content $list | Where-Object { $_ -cmatch '^[0-9a-f]{64}  radpro-install-windows\.ps1$' })
    if ($line.Count -ne 1) { throw 'Missing or duplicate installer hash' }
    Invoke-WebRequest -UseBasicParsing -Uri 'https://github.com/ansiabdo/radpro/releases/download/v6.3.0/radpro-install-windows.ps1' -OutFile $file
    if ((Get-FileHash $file -Algorithm SHA256).Hash -ne $line[0].Substring(0,64)) { throw 'Installer hash mismatch' }
    & $file
}
```

</div>

### التحقق من التثبيت

1. انتظر اكتمال التشغيل وافتح عنوان الإدارة الذي يعرضه المثبّت من شبكة موثوقة. غيّر كلمة المرور الأولية فورًا واضبط HTTPS قبل السماح بالوصول عن بُعد.
2. أضف جهاز MikroTik إلى RADPRO واضبط سرّ RADIUS نفسه على الطرفين. استخدم عنوان خادم لينكس أو الجهاز الافتراضي على Windows. اسمح للموجّهات المصرّح لها فقط بالوصول إلى منفذ UDP 1812 للمصادقة ومنفذ UDP 1813 للمحاسبة.
3. أنشئ باقة ومستخدمًا للاختبار. تأكّد من نجاح المصادقة وظهور الجلسة وتحديث الاستهلاك قبل نقل العملاء. إذا لم تظهر بيانات المحاسبة، فراجع عنوان مصدر الموجّه والجدار الناري والسرّ المشترك.

بعد بدء الخدمات، نفّذ الفحصين التاليين على مضيف RADPRO. ينبغي أن يعرض `/health` الإصدار `6.3.0` والحالة `ok`، وأن يُرجع `/health/radius` القيمة `ok`. على Windows، نفّذ الفحصين داخل جهاز Ubuntu الافتراضي. عدّل المنفذ إذا غيّرته.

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
- **خدمات الحاويات.** يتضمّن التشغيل الأساسي واجهة الويب وواجهة API، ومعالج المهام في الخلفية، وخدمة RADIUS الخاصة بـ RADPRO، وFreeRADIUS، وPostgreSQL. يضيف ملف Compose المنفصل الخاص بـ SSTP خدمة إدارة الأنفاق، وتتوفر خدمات إضافية ضمن ملفات الإصدار المنشورة. [ملفات الإصدار v6.3.0](https://github.com/ansiabdo/radpro/releases/expanded_assets/v6.3.0)

## الترقية والاستعادة

1. **خذ نسخة احتياطية أولاً.** تحقّق من إمكانية استعادة نسخة قاعدة البيانات. احتفظ بإصدار RADPRO المطابق وإعداداته وبيانات الاعتماد ووحدات التخزين الدائمة وحالة VPN.
2. **راجع مسار الترقية الموقّع.** استخدم أداة التحديث المدمجة. يمكنك الترقية من v6.2.5 أو v6.2.6 إلى v6.3.0 عندما تعرض الأداة المسار الموقّع المناسب لطريقة النشر. تُطبّق الترقية ترحيلات قاعدة البيانات 0329–0332. يحدّد كل مسار إصدار البداية للرجوع إليه عند الفشل. احتفظ محلياً بملف تثبيت ذلك الإصدار أو بصور حاوياته قبل الترقية. الرجوع إلى إصدار التطبيق السابق لا يلغي ترحيلات قاعدة البيانات. اتبع الخطوات المتاحة بالترتيب للإصدارات الأقدم. أبقِ الإصدار الحالي قيد التشغيل حتى يتوفر مسار موقّع لإصدارك وطريقة نشره. نفّذ الترقية خلال فترة صيانة، ثم تحقّق من واجهة API ومصادقة RADIUS والمحاسبة وأنفاق SSTP المستخدمة. [مسار الترقية الموقّع](https://dl.yemed.net/releases/download/v6.3.0/upgrade-path.json)
3. **استعد النسخة السابقة عند الحاجة.** أوقف حركة الشبكة الواردة والخدمات التي تكتب إلى قاعدة البيانات مؤقتاً. احتفظ بالتغييرات التي حدثت بعد الانتقال أو سوِّها قبل الاستعادة. استعد قاعدة البيانات السابقة وإصدار RADPRO السابق والإعدادات ووحدات التخزين المطابقة معاً. أعد فحص الخدمات قبل السماح بمرور الحركة.

## التحقق من الإصدار والأمان

تستخدم إصدارات RADPRO الرسمية بيانات إصدار موقّعة رقمياً. يسجّل البيان الموقّع بصمات ملفات الإصدار وصور الحاويات. قارن بصمات الملفات التي نزّلتها بقيم SHA-256 المنشورة كما في أوامر التثبيت أعلاه. [بصمات SHA-256](https://dl.yemed.net/releases/download/v6.3.0/SHA256SUMS) · [بيان الإصدار الموقّع](https://dl.yemed.net/releases/download/v6.3.0/release-manifest.json)

بدءاً من v6.2.6، إذا تعذّر التنزيل من GitHub، يمكن لأدوات التحديث المتوافقة جلب ملفات الإصدار نفسه من موقع تنزيلات RADPRO والتحقق منها باستخدام بيانات الإصدار الموقّعة.

## تنزيلات v6.3.0

[ملاحظات الإصدار](https://dl.yemed.net/releases/download/v6.3.0/6.3.0.md) · [وسوم الصور](https://hub.docker.com/r/ansiabdo/radpro/tags)

ينطبق اختيار الإصدار على التثبيت الأول فقط. راجع إعدادات التحديث التلقائي بعد التثبيت. إذا لم يظهر مسار متاح، فتواصل مع Yemed.

استخدم ملفات الإصدار نفسه في جميع الخطوات. عند التثبيت اليدوي، احتفظ بكل ملف Compose مع أداة التحديث المقابلة له، واستبدل القيم المؤقتة للأسرار قبل تشغيل الخدمات.

| الغرض | الملفات |
|---|---|
| ملفات التثبيت | [radpro-install.sh](https://github.com/ansiabdo/radpro/releases/download/v6.3.0/radpro-install.sh) · [radpro-install-windows.ps1](https://github.com/ansiabdo/radpro/releases/download/v6.3.0/radpro-install-windows.ps1) |
| حزمة التثبيت المباشر | [radpro-6.3.0.tar.gz](https://github.com/ansiabdo/radpro/releases/download/v6.3.0/radpro-6.3.0.tar.gz) · [radpro-6.3.0.tar.gz.sha256](https://dl.yemed.net/releases/download/v6.3.0/radpro-6.3.0.tar.gz.sha256) |
| Docker | [docker-compose.yml](https://github.com/ansiabdo/radpro/releases/download/v6.3.0/docker-compose.yml) · [host-updater.sh](https://github.com/ansiabdo/radpro/releases/download/v6.3.0/host-updater.sh) |
| أسماء الملفات البديلة | [radpro-docker-compose.yml](https://github.com/ansiabdo/radpro/releases/download/v6.3.0/radpro-docker-compose.yml) · [radpro-host-updater.sh](https://github.com/ansiabdo/radpro/releases/download/v6.3.0/radpro-host-updater.sh) |
| التحقق | [SHA256SUMS](https://dl.yemed.net/releases/download/v6.3.0/SHA256SUMS) · [release-manifest.json](https://dl.yemed.net/releases/download/v6.3.0/release-manifest.json) · [upgrade-path.json](https://dl.yemed.net/releases/download/v6.3.0/upgrade-path.json) |
| إعدادات إضافية | [managed-compose.yml](https://dl.yemed.net/releases/download/v6.3.0/managed-compose.yml) · [full-compose.yml](https://dl.yemed.net/releases/download/v6.3.0/full-compose.yml) · [sstp-compose.yml](https://dl.yemed.net/releases/download/v6.3.0/sstp-compose.yml) · [radpro-docker-compose.mikrotik.yml](https://dl.yemed.net/releases/download/v6.3.0/radpro-docker-compose.mikrotik.yml) |

## الدعم والروابط الرسمية

- [موقع RADPRO](https://radpro.io)
- [الإصدارات على GitHub](https://github.com/ansiabdo/radpro/releases)
- [صور الحاويات على Docker Hub](https://hub.docker.com/r/ansiabdo/radpro)
- **الدعم** — <a href="mailto:ansi@radpro.io" dir="ltr">ansi@radpro.io</a>

</div>
