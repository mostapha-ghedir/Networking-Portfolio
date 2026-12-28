# شرح المشروع: الأوامر والهجمات والحماية

## 1. المفاهيم الأساسية

| التقنية | ماذا تفعل | لماذا استعملناها |
|---|---|---|
| VLAN | تقسم السويتش إلى شبكات منطقية منفصلة | عزل الأقسام وتقليل البث |
| Trunk (802.1Q) | ينقل عدة VLANs على رابط واحد | ربط السويتشات |
| SVI | واجهة Layer 3 لكل VLAN | التوجيه بين الأقسام |
| EtherChannel (LACP) | يجمع كابلين في رابط واحد | احتياط وسرعة أكبر |
| Rapid PVST+ | يمنع حلقات Layer 2 | منع انهيار الشبكة |
| DHCP | يوزع العناوين تلقائياً | إدارة أسهل |
| DNS | يحول الأسماء إلى عناوين | الوصول بالاسم |
| OSPF | بروتوكول توجيه ديناميكي | تبادل المسارات بين Core و Edge |
| NAT/PAT | يحول العناوين الخاصة إلى عامة | خروج الأقسام إلى الإنترنت |
| NTP / Syslog | توحيد الوقت وتجميع السجلات | تحليل الحوادث |

## 2. أوامر Cisco

### الأساسيات

| الأمر | وظيفته |
|---|---|
| `enable` | الدخول لوضع الصلاحيات |
| `configure terminal` | الدخول لوضع الإعدادات |
| `hostname SW-HR` | تسمية الجهاز |
| `no ip domain-lookup` | يمنع محاولة ترجمة الأوامر الخاطئة كأسماء |
| `write memory` | حفظ الإعدادات حتى لا تضيع عند الإطفاء |

### VLAN و Trunk و EtherChannel

| الأمر | وظيفته |
|---|---|
| `vlan 20` ثم `name HR` | إنشاء VLAN وتسميته |
| `switchport mode access` | منفذ لجهاز نهائي |
| `switchport access vlan 20` | وضع المنفذ في VLAN |
| `switchport mode trunk` | منفذ ينقل عدة VLANs |
| `switchport trunk allowed vlan 20,99,998` | السماح بهذه الـ VLANs فقط |
| `switchport trunk native vlan 998` | تغيير VLAN غير الموسوم |
| `channel-group 2 mode active` | ضم المنفذ إلى EtherChannel بـ LACP |
| `spanning-tree portfast` | تشغيل منفذ الجهاز فوراً |

### التوجيه والخدمات

| الأمر | وظيفته |
|---|---|
| `ip routing` | تفعيل التوجيه في سويتش Layer 3 |
| `no switchport` | تحويل المنفذ إلى منفذ Routed |
| `ip dhcp excluded-address` | حجز عناوين لا توزع |
| `ip dhcp pool` / `network` / `default-router` / `dns-server` | تعريف ما يوزعه DHCP |
| `router ospf 1` / `network ... area 0` | تفعيل OSPF على الشبكات |
| `passive-interface default` | عدم إرسال OSPF إلا حيث نسمح |
| `ip route 0.0.0.0 0.0.0.0 ...` | المسار الافتراضي للإنترنت |
| `ip nat inside source list 1 interface g0/1 overload` | PAT: عنوان عام واحد للجميع |
| `ip nat inside source static tcp ...` | نشر خادم الويب للخارج |

### التحقق (مهم جداً في المقابلات)

| الأمر | يعرض |
|---|---|
| `show vlan brief` | الـ VLANs ومنافذها |
| `show interfaces trunk` | روابط الـ Trunk |
| `show etherchannel summary` | حالة التجميع، والمطلوب `SU` و `P` |
| `show ip interface brief` | العناوين وحالة الواجهات |
| `show ip route` | جدول التوجيه |
| `show ip ospf neighbor` | جيران OSPF |
| `show ip dhcp binding` | العناوين الموزعة |
| `show access-lists` | قواعد ACL وعدد المطابقات |
| `show ip nat translations` | ترجمات NAT |
| `show port-security` | حالة حماية المنافذ |

## 3. حماية الأجهزة وكلمات المرور

| الأمر | الفائدة | حدوده |
|---|---|---|
| `enable secret` | يخزن كلمة السر كـ Hash | قوة الـ Hash تعتمد على نسخة IOS |
| `service password-encryption` | يخفي كلمات السر في الإعدادات (Type 7) | **ليس تشفيراً آمناً**، يمكن عكسه بسهولة |
| `username ... secret` | مستخدم خاص بدل كلمة مشتركة | الأفضل حساب لكل شخص |
| `transport input ssh` | يمنع Telnet الذي يرسل كل شيء كنص واضح | |
| `access-class 10 in` | يسمح بـ SSH من قسم IT فقط | |
| `banner motd` | تحذير قانوني | لا يمنع الدخول |

**Hashing والتشفير:** الـ Hash اتجاه واحد ويستعمل لحفظ كلمات السر. التشفير يمكن فكه بالمفتاح ويستعمل لحماية البيانات أثناء النقل، كما في SSH و HTTPS و WPA.

## 4. الهجمات وطرق الحماية

"مطبق" تعني أنه موجود في إعدادات هذا المشروع.

### هجمات داخلية (Layer 2)

| الهجوم | الفكرة | الحماية | في المشروع |
|---|---|---|---|
| ARP Spoofing | جهاز يدعي أنه الـ Gateway فتمر البيانات عبره | Dynamic ARP Inspection | مطبق |
| MITM | المهاجم بين طرفين يقرأ أو يغير | DAI و DHCP Snooping وبروتوكولات مشفرة | جزئي |
| Rogue DHCP | خادم مزيف يوزع Gateway أو DNS خبيثاً | DHCP Snooping | مطبق |
| DHCP Starvation | استنزاف كل العناوين | Port Security و rate limit | مطبق |
| MAC Flooding | إغراق جدول العناوين فيصبح السويتش يبث للجميع | Port Security | مطبق |
| VLAN Hopping | الوصول إلى VLAN آخر عبر Trunk أو Double Tagging | Access صريح و Native VLAN غير مستعمل | مطبق |
| هجوم STP | جهاز يدعي أنه Root Bridge | BPDU Guard و Root Guard | BPDU Guard فقط |
| وصل جهاز غريب | استعمال منفذ فارغ | إغلاق المنافذ و 802.1X | إغلاق المنافذ |

### هجمات على الخدمات والأشخاص

| الهجوم | الفكرة | الحماية |
|---|---|---|
| Sniffing | التقاط البيانات غير المشفرة | SSH و HTTPS و SMTPS |
| Brute Force | تجربة كلمات سر كثيرة | كلمات طويلة، `login block-for`، MFA |
| DNS Spoofing | توجيه الاسم إلى عنوان خاطئ | خوادم DNS موثوقة و DNSSEC |
| Phishing | خداع الموظف ليعطي بياناته | تدريب و MFA مقاومة للتصيد |
| Ransomware وانتشاره | تشفير الملفات والانتقال بين الأجهزة | عزل VLANs و ACL ونسخ احتياطي معزول وتحديثات |

### هجمات خارجية

| الهجوم | الفكرة | الحماية |
|---|---|---|
| Port Scanning | البحث عن خدمات مفتوحة | Firewall ونشر الضروري فقط |
| DoS / DDoS | إغراق الخدمة | حماية من مزود الإنترنت أو CDN |
| IP Spoofing | تزوير عنوان المصدر | ACL على المدخل و uRPF |
| استغلال الثغرات | مهاجمة خادم غير محدث | تحديثات و DMZ و IPS |

### هجمات WiFi

| الهجوم | الحماية |
|---|---|
| Evil Twin (نقطة وصول مزيفة) | 802.1X مع التحقق من شهادة الخادم |
| تخمين كلمة WPA2-PSK | كلمة طويلة أو WPA3 |
| Deauthentication | Protected Management Frames (إلزامي في WPA3) |

## 5. ما ينقص هذا المشروع

ذكر هذه النقاط يدل على فهم، فهي تفيدك في المقابلة:

- خادم الويب المنشور في نفس شبكة السيرفرات الداخلية، والأفضل وضعه في **DMZ**.
- جهاز Core واحد وراوتر واحد، أي نقاط فشل منفردة.
- ACL ليست Firewall يتتبع حالة الاتصال.
- OSPF بدون authentication.
- HTTP و POP3 و SMTP و Syslog بدون تشفير.
- WiFi بكلمة سر مشتركة، وكلمات المرور في المستودع للمختبر فقط.
