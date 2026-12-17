<!-- SPDX-License-Identifier: Apache-2.0 -->

# android_vendor_samsung_millet3g-common

<a id="english"></a>
## English

Generated common vendor partition tree for the `millet` device family on Evolution X.

[العربية](#arabic)

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](LICENSE)

## Overview

This repository is the shared vendor-side output location for the millet3g device family (`millet3g-common`) in the Evolution X build. Its files mirror the output of `device/samsung/millet3g-common/setup-makefiles.sh` (via `tools/extract-utils`). The committed state includes the generated makefiles plus the common proprietary blobs (audio, camera, radio/QMI, DSP, sensors), sourced from the upstream `S3NEO/android_vendor_samsung_millet-common` repository (`lineage-17.1` branch); the Samsung binaries remain governed by their own terms and are not covered by this repository's license.

Contents:

| File | Role |
| ---- | ---- |
| `BoardConfigVendor.mk` | Common vendor board configuration included by `BoardConfigCommon.mk`. |
| `millet3g-common-vendor.mk` | Common vendor product makefile inherited by the device trees. |
| `Android.mk` | Makefile entry guarded by `ifeq ($(TARGET_DEVICE),millet3g)`. |
| `Android.bp` | Empty Soong namespace declaration. |

## Status and verification scope

- Verified in this repository: generated makefiles present; `proprietary/` contains 136 blob files imported from upstream `lineage-17.1`.
- Not verified: on-device behavior of these blobs under Evolution X (Android 10); upstream pinned them for lineage-17.1. Re-extraction from SM-T331 stock firmware is still recommended to confirm hashes.

## Features

- Shared vendor tree populated at build time by the common extraction scripts.
- Keeps the manifest-defined `vendor/samsung/millet3g-common` path present for the build system.

## Architecture

```mermaid
flowchart LR
    SRC["stock ROM or device (adb)<br/>Samsung common blobs"] --> EX["common extract-files.sh /<br/>setup-makefiles.sh (this repository)"]
    EX --> OUT["vendor/samsung/millet3g-common/<br/>BoardConfigVendor.mk,<br/>millet3g-common-vendor.mk, blobs"]
```

## Devices

| Device (codename / model) | SoC | Architecture | DTS file (kernel repo) | defconfig (kernel repo) | UART / console | Storage | Build verified | Runtime verified | Hardware status |
| ------------------------- | --- | ------------ | ---------------------- | ----------------------- | -------------- | ------- | -------------- | ---------------- | --------------- |
| millet3g / SM-T331 (Tab 4 8.0 3G); millet family shared | Qualcomm MSM8226 (Snapdragon 400) | ARM | `arch/arm/boot/dts/msm8226/msm8226-sec-millet3geur-r02.dts` | `arch/arm/configs/evolution_millet3g_defconfig` | Not documented | eMMC | No | No | Not tested |

## Getting started

This tree is populated by the common device tree's scripts, not edited by hand:

```bash
# From device/samsung/millet3g inside the Evolution X tree (chains into common):
./extract-files.sh            # fills vendor/samsung/millet3g-common with blobs
./setup-makefiles.sh          # regenerates makefiles only
```

The scripts require `DEVICE_COMMON`, `DEVICE`, and `VENDOR` set by the calling device tree plus `tools/extract-utils/extract_utils.sh`; running them outside a synced tree exits with an error.

## Repository layout

```
android_vendor_samsung_millet3g-common/
├── Android.bp               # generated Soong namespace (empty)
├── Android.mk               # generated makefile guarded by TARGET_DEVICE
├── BoardConfigVendor.mk     # generated vendor board config (header only)
├── millet3g-common-vendor.mk  # generated vendor product makefile (header only)
├── LICENSE                  # Apache-2.0 license text
└── scripts/                 # check-docs.sh tooling
```

## Customizing

Do not hand-edit generated files; changes belong in `device/samsung/millet3g-common` (common blob list `common-proprietary-files.txt`) so they survive regeneration.

## Known limitations

- The committed tree contains no binaries; a build requires running the extraction scripts against a stock ROM or device.
- Blob entries may pin specific Samsung firmware versions (see comments in `common-proprietary-files.txt` in the common device tree).

## Safety and disclaimer

Extracting blobs from a real device uses `adb pull` and does not modify the device, but flashing the resulting images does. Follow the warnings in the device tree documentation.

## Documentation index

| Document | Description |
| -------- | ----------- |
| [README.md](README.md) | This file |
| [CONTRIBUTING.md](CONTRIBUTING.md) | How to contribute changes and submit patches |
| [SECURITY.md](SECURITY.md) | How to report security issues |
| [NOTICE](NOTICE) | Copyright and attribution notices |

## Contributing and security reporting

Contributions are submitted as pull requests to the GitHub repository (`github.com/mohammed-abdelghani/android_vendor_samsung_millet3g-common`). See [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md).

## License

Generated files carry Apache-2.0 headers; the license text is in [LICENSE](LICENSE). The proprietary blobs this tree receives are Samsung binaries governed by their own terms and are not covered by this license.

## Credits

Evolution X extract-utils for the generation flow; Samsung for the proprietary binaries.

---

<a id="arabic"></a>

<div dir="rtl" lang="ar">

## العربية

شجرة partition المورد المشتركة المولّدة لعائلة أجهزة `millet` على Evolution X.

[English](#english)

## نظرة عامة

هذا المستودع هو موقع مخرجات جانب المورد المشترك لأجهزة millet3g (`millet3g-common`) في بناء Evolution X. تُطابِق ملفاته مخرجات `device/samsung/millet3g-common/setup-makefiles.sh` (‏عبر `tools/extract-utils`). وتحتوي الحالة المودَعة على ملفات makefiles المولّدة بالإضافة إلى الـ blobs المملوكة المشتركة (‏الصوت، الكاميرا، الراديو/QMI، الـ DSP، الحساسات)، المستوردة من مستودع `S3NEO/android_vendor_samsung_millet-common` ‏(فرع `lineage-17.1`)؛ وتظل ثنائيات Samsung خاضعة لشروطها الخاصة وغير مشمولة بترخيص هذا المستودع.

المحتويات:

| الملف | الدور |
| ----- | ----- |
| `BoardConfigVendor.mk` | تهيئة بورد المورد المشتركة التي يتضمّنها `BoardConfigCommon.mk`. |
| `millet3g-common-vendor.mk` | ملف makefiles منتج المورد المشترك الذي ترثه أشجار الأجهزة. |
| `Android.mk` | مدخل makefile محروس بـ `ifeq ($(TARGET_DEVICE),millet3g)`. |
| `Android.bp` | تصريح نطاق Soong فارغ. |

## حالة المشروع ونطاق التحقق

- تم التحقق في هذا المستودع: وجود ملفات makefiles المولّدة؛ ويحتوي `proprietary/` على 136 ملف blob مستوردة من upstream `lineage-17.1`.
- لم يتم التحقق من: سلوك هذه الـ blobs على الجهاز تحت Evolution X (‏أندرويد 10)؛ فقد ثبّتها upstream لـ lineage-17.1. يُنصح بإعادة الاستخراج من firmware ستوك لـ SM-T331 لتأكيد البصمات. لم يُوصَل عتاد.

## المزايا

- شجرة مورد مشتركة يملؤها سكربتا الاستخراج وقت البناء.
- تُبقي مسار `vendor/samsung/millet3g-common` المعرف في الـ manifest موجودًا لنظام البناء.

## المعمارية

```
+---------------------------+     common extract-files/  +------------------------------+
| stock ROM or device (adb) | --> setup-makefiles.sh --> | vendor/samsung/              |
| (Samsung common blobs)    |     (this repository)      | millet3g-common/           |
+---------------------------+                           | BoardConfigVendor.mk,        |
                                                        | millet3g-common-vendor.mk, |
                                                        | blobs                        |
                                                        +------------------------------+
```

## الأجهزة

| الجهاز (الاسم الرمزي / الطراز) | المعالج | المعمارية | ملف DTS (مستودع النواة) | defconfig (مستودع النواة) | UART / وحدة التحكم | التخزين | التحقق من البناء | التحقق من التشغيل | حالة العتاد الفعلي |
| ----------------------------- | ------ | --------- | ---------------------- | ------------------------ | ------------------ | ------- | ---------------- | ----------------- | ----------------- |
| millet3g / SM-T331 (‏Tab 4 8.0 3G)؛ ‏مشترك لعائلة millet | Qualcomm MSM8226 (Snapdragon 400) | ARM | `arch/arm/boot/dts/msm8226/msm8226-sec-millet3geur-r02.dts` | `arch/arm/configs/evolution_millet3g_defconfig` | غير موثّق | eMMC | لا | لا | لم يُختبر |

## البدء السريع

تُملأ هذه الشجرة عبر سكربتات شجرة الجهاز المشتركة وليس بالتحرير اليدوي:

```bash
# من داخل device/samsung/millet3g في شجرة Evolution X (يتصل بالمشترك):
./extract-files.sh            # يملأ vendor/samsung/millet3g-common بـ blobs
./setup-makefiles.sh          # يعيد توليد ملفات makefiles فقط
```

تتطلب السكربتات المتغيرات `DEVICE_COMMON` و`DEVICE` و`VENDOR` التي يضبطها شجرة الجهاز المستدعية بالإضافة إلى `tools/extract-utils/extract_utils.sh`؛ وتخرج بخطأ خارج شجرة متزامَنة.

## هيكل المستودع

```
android_vendor_samsung_millet3g-common/
├── Android.bp               # نطاق Soong مولّد (فارغ)
├── Android.mk               # makefile مولّد محروس بـ TARGET_DEVICE
├── BoardConfigVendor.mk     # تهيئة بورد مورد مولّدة (ترويسة فقط)
├── millet3g-common-vendor.mk  # ملف makefiles منتج مورد مولّد (ترويسة فقط)
├── LICENSE                  # نص رخصة Apache-2.0
└── scripts/                 # أدوات check-docs.sh
```

## التخصيص

لا تحرّر الملفات المولّدة يدويًا؛ فالتغييرات تنتمي إلى `device/samsung/millet3g-common` (‏قائمة blobs المشتركة `common-proprietary-files.txt`) لتنجو من إعادة التوليد.

## القيود المعروفة

- لا تحتوي الشجرة المودَعة أي ثنائيات؛ فالبناء يتطلب تشغيل سكربتات الاستخراج على ROM مصنع أو جهاز.
- قد تثبّت مدخلات blobs إصدارات firmware محددة من Samsung (راجع التعليقات في `common-proprietary-files.txt` في شجرة الجهاز المشتركة).

## السلامة وإخلاء المسؤولية

استخراج blobs من جهاز فعلي يستخدم `adb pull` ولا يعدّل الجهاز، لكن فلاش الصور الناتجة يعدّل. اتبع تحذيرات وثائق شجرة الجهاز.

## فهرس الوثائق

| الوثيقة | الوصف |
| ------- | ----- |
| [README.md](README.md) | هذا الملف |
| [CONTRIBUTING.md](CONTRIBUTING.md) | كيفية المساهمة وإرسال التصحيحات |
| [SECURITY.md](SECURITY.md) | كيفية الإبلاغ عن الثغرات الأمنية |
| [NOTICE](NOTICE) | إشعارات حقوق النشر والإسناد |

## المساهمة والإبلاغ الأمني

تُقدَّم المساهمات كطلبات سحب إلى مستودع GitHub (`github.com/mohammed-abdelghani/android_vendor_samsung_millet3g-common`). راجع [CONTRIBUTING.md](CONTRIBUTING.md) و[SECURITY.md](SECURITY.md).

## الترخيص

تحمل الملفات المولّدة ترويسات Apache-2.0؛ ونص الترخيص في [LICENSE](LICENSE). الملفات الثنائية المملوكة التي تستقبلها هذه الشجرة ثنائيات Samsung تخضع لشروطها الخاصة ولا يشملها هذا الترخيص.

## الاعتمادات

extract-utils الخاص بـ Evolution X لتدفق التوليد؛ وSamsung للثنائيات المملوكة.

</div>
