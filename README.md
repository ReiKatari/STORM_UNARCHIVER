<p align="center">
  <img src="logo.png" alt="STORM UNARCHIVER" width="128" height="128"/>
</p>

<h1 align="center">STORM UNARCHIVER</h1>

<p align="center">
  <img src="https://img.shields.io/badge/%D0%9F%D0%BB%D0%B0%D1%82%D1%84%D0%BE%D1%80%D0%BC%D0%B0-Windows_10_%2F_11_x64-3b82f6?style=for-the-badge" alt="Платформа Windows 10 / 11 x64"/>
  <img src="https://img.shields.io/badge/%D0%A1%D1%82%D0%B5%D0%BA-C%23_%2F_.NET_%2F_WinUI_3-8b5cf6?style=for-the-badge&logo=dotnet&logoColor=white" alt="Стек C# / .NET / WinUI 3"/>
  <img src="https://img.shields.io/badge/%D0%A4%D0%BE%D1%80%D0%BC%D0%B0%D1%82%D1%8B-100%2B_%D0%B0%D1%80%D1%85%D0%B8%D0%B2%D0%BE%D0%B2_%D0%B8_%D0%BE%D0%B1%D1%80%D0%B0%D0%B7%D0%BE%D0%B2-06b6d4?style=for-the-badge" alt="Форматы 100+ архивов и образов"/>
  <img src="https://img.shields.io/badge/%D0%94%D0%B2%D0%B8%D0%B6%D0%BA%D0%B8-7--Zip_%2B_SharpCompress-10b981?style=for-the-badge" alt="Движки 7-Zip + SharpCompress"/>
  <img src="https://img.shields.io/badge/%D0%9E%D1%84%D0%BE%D1%80%D0%BC%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5-8_%D1%82%D0%B5%D0%BC_STORM_%2B_Mica-a855f7?style=for-the-badge" alt="Оформление 8 тем STORM + Mica"/>
  <img src="https://img.shields.io/badge/%D0%A0%D0%B0%D0%B1%D0%BE%D1%82%D0%B0_%D0%B2_%D1%84%D0%BE%D0%BD%D0%B5-%D0%9C%D0%BE%D0%BD%D0%B8%D1%82%D0%BE%D1%80%D0%B8%D0%BD%D0%B3_%D0%B8_%D0%AD%D0%BA%D0%BE--%D1%80%D0%B5%D0%B6%D0%B8%D0%BC-f59e0b?style=for-the-badge" alt="Работа в фоне Мониторинг и Эко-режим"/>
</p>

## Описание

**STORM UNARCHIVER** - высокопроизводительный инструмент для автоматического фонового мониторинга каталогов и пакетной распаковки архивов в реальном времени под Windows. Приложение построено на базе C# (.NET 8.0) и Windows App SDK (WinUI 3) с использованием движков 7-Zip Standalone Core и SharpCompress, поддерживает более 100 форматов архивов и образов дисков (ZIP, RAR, 7Z, TAR, GZ, ISO, APK, CAB, BZ2, XZ, ZST, DMG, VHD, MSIX, CPIO, DEB, RPM, WIM и другие) и сочетает интеллектуальный подбор паролей по словарям, рекурсивную распаковку вложенных архивов, гибкую фильтрацию, работу в системном трее и энергоэффективный эко-режим со снижением нагрузки на CPU и диск.

## Происхождение и форки

Разработка экосистемы STORM SOFT на базе открытого движка архиватора **7-Zip** (Игорь Павлов) и библиотеки **SharpCompress** (Adam Hathcock), объединяющая их возможности в современном фоновом клиенте для Windows с автоматическим мониторингом каталогов и пакетной распаковкой.

## Описание технологического стека

- **Платформа и фреймворк**: C# (.NET 8.0), Windows App SDK (WinUI 3).
- **Графическая подсистема**: XAML, Mica Backdrop, аппаратно-ускоренные анимации.
- **Движки распаковки**: 7-Zip Standalone Core, SharpCompress.
- **Интеграция с системой**: фоновый системный трей (Message Window P/Invoke), Shell File Picker, FileSystemWatcher.
- **Сборка и автоматизация**: скрипты PowerShell (`.ps1`) и пакетные сценарии Windows (`.bat`).

## Ключевые возможности

- **Автоматический мониторинг папок**: мгновенное обнаружение и фоновая декомпрессия новых архивов через FileSystemWatcher в неограниченном количестве пар каталогов.
- **Поддержка 100+ форматов**: распаковка ZIP, RAR, 7Z, TAR, GZ, ISO, APK, CAB, BZ2, XZ, ZST, DMG, VHD, MSIX, CPIO, DEB, RPM, WIM и других архивов и образов дисков.
- **Интеллектуальный словарь паролей**: автоматический перебор паролей по пользовательским словарям и текстовым базам данных при извлечении защищенных архивов.
- **Рекурсивная распаковка и фильтрация**: автоматическое извлечение вложенных архивов до заданной глубины вложенности с гибкой фильтрацией содержимого.
- **Эко-режим и регулировка нагрузки**: фоновый режим работы с пониженным приоритетом CPU и дисковой подсистемы.
- **8 стандартизированных тем оформления**: STORM DARK, STORM NIGHT, STORM DAY, STORM MIDNIGHT, STORM MATRIX, STORM CYBERPUNK, STORM FANTASY и STORM WARHAMMER 40K с эффектом Mica Backdrop.
- **Мультиязычный интерфейс**: полная локализация на 6 языков (Русский, English, Deutsch, Francais, 简体中文, 日本語) с переключением на лету.
- **Single Instance и системный трей**: контроль единственного экземпляра с активацией активного окна и фоновая работа через Message Window P/Invoke.

## Поддерживаемые платформы и форматы

- **Операционные системы**: Windows 10 и Windows 11 (архитектура x64).
- **Среда выполнения**: .NET 8.0 и Windows App SDK (WinUI 3).
- **Системная интеграция**: фоновая работа в системном трее Windows, Shell File Picker и отслеживание каталогов через FileSystemWatcher.

## Установка и запуск

- **Установщик Windows (рекомендуется)**: скачайте файл `Setup.exe` из раздела **Releases**, запустите мастер установки и следуйте инструкциям на экране.
- **Сборка из исходного кода**: клонируйте репозиторий и запустите скрипт `Build_Release.bat` или `Build_Release.ps1` для сборки релизного пакета.
- **Быстрый запуск проекта**: используйте `Start.bat` в корне репозитория или откройте исходники в папке `Sources` для запуска и отладки в среде .NET 8.0 / WinUI 3.
- **Начало работы**: после запуска добавьте пары отслеживаемых папок, при необходимости подключите словарь паролей и сверните приложение в системный трей.

## Благодарности

- **Движки и алгоритмы сжатия**: Игорь Павлов (7-Zip, формат 7z и алгоритмы LZMA/LZMA2), Yann Collet (высокоскоростные алгоритмы сжатия Zstandard и LZ4).
- **Библиотеки и форматы**: Adam Hathcock (библиотека SharpCompress для экосистемы .NET), Евгений Рошал и Alexander Roshal / RARLAB (формат сжатия RAR).
- **Платформа и интерфейс**: Microsoft (экосистема .NET, Windows App SDK и WinUI 3 с поддержкой Mica Backdrop).
- **Экосистема STORM SOFT**: стандартизированные темы оформления и интеграция с системным треем Windows.

## Локализация и описание на 16 языках

<details>
<summary><strong>Deutsch</strong></summary>

<div>

**Leistungsstarkes Windows-Werkzeug zur automatischen Echtzeit-Ordnerüberwachung und Stapel-Entpackung von über 100 Archivformaten.**

- **Automatische Ordnerüberwachung**: Sofortige Erkennung und Hintergrund-Entpackung neuer Archive in beliebig vielen Ordnerpaaren per FileSystemWatcher.
- **Über 100 Formate**: Entpackt ZIP, RAR, 7Z, TAR, GZ, ISO, APK, CAB, BZ2, XZ, ZST, DMG, VHD, MSIX, CPIO, DEB, RPM, WIM und viele mehr.
- **Intelligentes Passwort-Wörterbuch**: Automatische Passwortsuche anhand eigener Wörterbücher und Textdatenbanken.
- **Rekursives Entpacken & Eco-Modus**: Extrahiert verschachtelte Archive bis zur gewünschten Tiefe bei reduzierter CPU- und Datenträgerlast.
- **8 STORM-Themes & 6 Sprachen**: WinUI-3-Oberfläche mit Mica Backdrop, Live-Sprachwechsel, System-Tray und Single-Instance-Steuerung.

Laden Sie `Setup.exe` aus den Releases herunter oder bauen Sie das Projekt mit `Build_Release.bat`, um die Hintergrundüberwachung zu starten.

</div>

</details>

<details>
<summary><strong>English</strong></summary>

<div>

**High-performance Windows tool for real-time folder monitoring and batch extraction of 100+ archive formats.**

- **Automatic Folder Monitoring**: Instant detection and background extraction of new archives across unlimited source-target folder pairs via FileSystemWatcher.
- **100+ Archive & Image Formats**: Supports ZIP, RAR, 7Z, TAR, GZ, ISO, APK, CAB, BZ2, XZ, ZST, DMG, VHD, MSIX, CPIO, DEB, RPM, WIM, and more.
- **Smart Password Dictionary**: Automatic password matching using custom wordlists and text databases for encrypted archives.
- **Recursive Unpacking & Eco Mode**: Extracts nested archives up to a configurable depth while throttling CPU and disk priority in the background.
- **8 STORM Themes & 6 Languages**: WinUI 3 UI with Mica Backdrop, on-the-fly language switching, system tray integration, and Single Instance Mode.

Download `Setup.exe` from Releases or build from source using `Build_Release.bat` to start automatic background archive extraction.

</div>

</details>

<details>
<summary><strong>Español</strong></summary>

<div>

**Herramienta de alto rendimiento para Windows que supervisa carpetas en tiempo real y descomprime más de 100 formatos en segundo plano.**

- **Monitoreo automático de carpetas**: Detección instantánea y descompresión en segundo plano de nuevos archivos en pares ilimitados de carpetas.
- **Soporte para más de 100 formatos**: Descomprime ZIP, RAR, 7Z, TAR, GZ, ISO, APK, CAB, BZ2, XZ, ZST, DMG, VHD, MSIX, CPIO, DEB, RPM, WIM y más.
- **Diccionario inteligente de contraseñas**: Búsqueda automática de contraseñas mediante listas personalizadas y bases de texto.
- **Descompresión recursiva y modo Eco**: Extrae archivos anidados hasta la profundidad configurada con menor prioridad de CPU y disco.
- **8 temas STORM y 6 idiomas**: Interfaz WinUI 3 con Mica Backdrop, cambio de idioma al vuelo, bandeja del sistema e instancia única.

Descarga `Setup.exe` desde Releases o compila desde el código fuente con `Build_Release.bat` para iniciar la extracción automática.

</div>

</details>

<details>
<summary><strong>Français</strong></summary>

<div>

**Outil Windows haute performance pour la surveillance en temps réel des dossiers et l'extraction par lots de plus de 100 formats d'archives.**

- **Surveillance automatique des dossiers**: Détection instantanée et extraction en arrière-plan des nouvelles archives sur un nombre illimité de paires de dossiers.
- **Plus de 100 formats pris en charge**: Prend en charge ZIP, RAR, 7Z, TAR, GZ, ISO, APK, CAB, BZ2, XZ, ZST, DMG, VHD, MSIX, CPIO, DEB, RPM, WIM et bien d'autres.
- **Dictionnaire intelligent de mots de passe**: Test automatique de mots de passe à partir de dictionnaires personnalisés et de bases texte.
- **Extraction récursive et mode Éco**: Décompression automatique des archives imbriquées jusqu'à la profondeur définie avec priorité CPU et disque réduite.
- **8 thèmes STORM et 6 langues**: Interface WinUI 3 avec Mica Backdrop, changement de langue à la volée, barre d'état système et instance unique.

Téléchargez `Setup.exe` depuis Releases ou compilez via `Build_Release.bat` pour activer la surveillance en arrière-plan.

</div>

</details>

<details>
<summary><strong>Italiano</strong></summary>

<div>

**Strumento Windows ad alte prestazioni per il monitoraggio in tempo reale delle cartelle e l'estrazione batch di oltre 100 formati di archivio.**

- **Monitoraggio automatico delle cartelle**: Rilevamento immediato ed estrazione in background dei nuovi archivi su coppie illimitate di directory.
- **Oltre 100 formati supportati**: Supporta ZIP, RAR, 7Z, TAR, GZ, ISO, APK, CAB, BZ2, XZ, ZST, DMG, VHD, MSIX, CPIO, DEB, RPM, WIM e molti altri.
- **Dizionario intelligente delle password**: Ricerca automatica delle password tramite dizionari personalizzati e database testuali.
- **Estrazione ricorsiva e modalità Eco**: Decompressione automatica degli archivi annidati fino alla profondità scelta con priorità CPU e disco ridotta.
- **8 temi STORM e 6 lingue**: Interfaccia WinUI 3 con Mica Backdrop, cambio lingua al volo, tray di sistema e modalità istanza singola.

Scarica `Setup.exe` dalla sezione Releases oppure compila con `Build_Release.bat` per avviare il monitoraggio automatico.

</div>

</details>

<details>
<summary><strong>Português (Brasil)</strong></summary>

<div>

**Ferramenta Windows de alto desempenho para monitoramento de pastas em tempo real e extração em lote de mais de 100 formatos de arquivo.**

- **Monitoramento automático de pastas**: Detecção instantânea e extração em segundo plano de novos arquivos em pares ilimitados de diretórios.
- **Suporte a mais de 100 formatos**: Compatível com ZIP, RAR, 7Z, TAR, GZ, ISO, APK, CAB, BZ2, XZ, ZST, DMG, VHD, MSIX, CPIO, DEB, RPM, WIM e outros.
- **Dicionário inteligente de senhas**: Tentativa automática de senhas usando listas personalizadas e bancos de dados em texto.
- **Extração recursiva e modo Eco**: Descompacta arquivos aninhados até a profundidade configurada com menor prioridade de CPU e disco.
- **8 temas STORM e 6 idiomas**: Interface WinUI 3 com Mica Backdrop, troca de idioma instantânea, bandeja do sistema e instância única.

Baixe o instalador `Setup.exe` em Releases ou compile com `Build_Release.bat` para iniciar o monitoramento automático.

</div>

</details>

<details>
<summary><strong>Tiếng Việt</strong></summary>

<div>

**Công cụ Windows hiệu năng cao giúp giám sát thư mục theo thời gian thực và giải nén hàng loạt hơn 100 định dạng lưu trữ.**

- **Giám sát thư mục tự động**: Phát hiện tức thì và giải nén nền các tệp lưu trữ mới trên số lượng cặp thư mục không giới hạn.
- **Hỗ trợ hơn 100 định dạng**: Xử lý ZIP, RAR, 7Z, TAR, GZ, ISO, APK, CAB, BZ2, XZ, ZST, DMG, VHD, MSIX, CPIO, DEB, RPM, WIM và nhiều định dạng khác.
- **Từ điển mật khẩu thông minh**: Tự động dò mật khẩu theo danh sách từ điển tùy chỉnh và cơ sở dữ liệu văn bản.
- **Giải nén đệ quy và chế độ Eco**: Tự động giải nén các tệp lồng nhau theo độ sâu cấu hình với mức ưu tiên CPU và ổ đĩa thấp.
- **8 giao diện STORM và 6 ngôn ngữ**: Giao diện WinUI 3 với Mica Backdrop, đổi ngôn ngữ tức thì, khay hệ thống và Single Instance.

Tải trình cài đặt `Setup.exe` từ mục Releases hoặc build từ mã nguồn bằng `Build_Release.bat` để bắt đầu giám sát tự động.

</div>

</details>

<details>
<summary><strong>Беларуская</strong></summary>

<div>

**Высокапрадукцыйны інструмент для Windows для аўтаматычнага фонавага маніторынгу папак і распакоўкі 100+ фарматаў архіваў у рэальным часе.**

- **Аўтаматычны маніторынг папак**: імгненнае выяўленне і фонавая распакоўка новых архіваў у неабмежаванай колькасці пар каталогаў.
- **Падтрымка 100+ фарматаў**: ZIP, RAR, 7Z, TAR, GZ, ISO, APK, CAB, BZ2, XZ, ZST, DMG, VHD, MSIX, CPIO, DEB, RPM, WIM і іншыя.
- **Інтэлектуальны слоўнік пароляў**: аўтаматычны падбор пароляў па карыстальніцкіх слоўніках і тэкставых базах дадзеных.
- **Рэкурсіўная распакоўка і эка-рэжым**: здабыванне ўкладзеных архіваў да зададзенай глыбіні і праца са зніжаным прыярытэтам CPU і дыска.
- **8 тэм STORM і 6 моў**: інтэрфейс WinUI 3 з Mica Backdrop, пераключэнне мовы на хаду, сістэмны трэй і Single Instance.

Спампуйце інсталятар `Setup.exe` з раздзела Releases або збярыце праект скрыптам `Build_Release.bat` і дадайце пары папак для маніторынгу.

</div>

</details>

<details>
<summary><strong>Русский</strong></summary>

<div>

**Высокопроизводительный инструмент для Windows для автоматического фонового мониторинга папок и пакетной распаковки более 100 форматов архивов.**

- **Автоматический мониторинг папок**: мгновенное обнаружение и фоновая распаковка новых архивов в неограниченном количестве пар каталогов.
- **Поддержка 100+ форматов**: ZIP, RAR, 7Z, TAR, GZ, ISO, APK, CAB, BZ2, XZ, ZST, DMG, VHD, MSIX, CPIO, DEB, RPM, WIM и другие.
- **Интеллектуальный словарь паролей**: автоматический перебор паролей по пользовательским словарям и текстовым базам.
- **Рекурсивная распаковка и эко-режим**: извлечение вложенных архивов до заданной глубины с пониженным приоритетом CPU и диска.
- **8 тем STORM и 6 языков**: интерфейс WinUI 3 с Mica Backdrop, смена языка на лету, системный трей и Single Instance.

Скачайте установщик `Setup.exe` из раздела Releases или соберите проект через `Build_Release.bat` для запуска фонового мониторинга.

</div>

</details>

<details>
<summary><strong>Українська</strong></summary>

<div>

**Високопродуктивний інструмент для Windows для автоматичного фонового моніторингу тек і пакетного розпакування понад 100 форматів архівів.**

- **Автоматичний моніторинг тек**: миттєве виявлення та фонове розпакування нових архівів у необмеженій кількості пар каталогів.
- **Підтримка 100+ форматів**: ZIP, RAR, 7Z, TAR, GZ, ISO, APK, CAB, BZ2, XZ, ZST, DMG, VHD, MSIX, CPIO, DEB, RPM, WIM та інші.
- **Інтелектуальний словник паролів**: автоматичний підбір паролів за користувацькими словниками та текстовими базами даних.
- **Рекурсивне розпакування та еко-режим**: видобування вкладених архівів до заданої глибини зі зниженим пріоритетом CPU і диска.
- **8 тем STORM і 6 мов**: інтерфейс WinUI 3 із Mica Backdrop, миттєве перемикання мови, системний трей і Single Instance.

Завантажте інсталятор `Setup.exe` із розділу Releases або зберіть проєкт через `Build_Release.bat` для запуску фонового моніторингу.

</div>

</details>

<details>
<summary><strong>اردو</strong></summary>

<div dir="rtl">

**ونڈوز کے لیے رئیل ٹائم فولڈر مانیٹرنگ اور 100 سے زائد آرکائیو فارمیٹس کی بیچ ان پیکنگ کا تیز رفتار ٹول۔**

- **خودکار فولڈر مانیٹرنگ**: لامحدود فولڈر جوڑوں میں نئے آرکائیوز کی فوری شناخت اور بیک گراؤنڈ میں ان پیکنگ۔
- **100 سے زائد فارمیٹس کی سپورٹ**: ZIP، RAR، 7Z، TAR، GZ، ISO، APK، CAB، BZ2، XZ، ZST، DMG، VHD، MSIX اور WIM سمیت متعدد فارمیٹس۔
- **سمارٹ پاس ورڈ لغت**: کسٹم ورڈ لسٹس اور ٹیکسٹ ڈیٹا بیس کے ذریعے پاس ورڈ محفوظ آرکائیوز کا خودکار ان لاک۔
- **ریکرسیو ان پیکنگ اور ایکو موڈ**: مقررہ گہرائی تک اندرونی آرکائیوز نکالنے اور کم CPU و ڈسک ترجیح کے ساتھ کام کرنے کی سہولت۔
- **8 STORM تھیمز اور 6 زبانیں**: Mica Backdrop کے ساتھ WinUI 3 انٹرفیس، فوری زبان تبدیلی، سسٹم ٹرے اور سنگل انسٹینس موڈ۔

Releases سے `Setup.exe` انسٹالر ڈاؤن لوڈ کریں یا `Build_Release.bat` کے ذریعے بلڈ کر کے خودکار مانیٹرنگ شروع کریں۔

</div>

</details>

<details>
<summary><strong>العربية</strong></summary>

<div dir="rtl">

**أداة عالية الأداء لنظام Windows لمراقبة المجلدات تلقائيا وفك ضغط أكثر من 100 صيغة أرشيف في الوقت الفعلي.**

- **مراقبة تلقائية للمجلدات**: اكتشاف فوري وفك ضغط في الخلفية للأرشيفات الجديدة عبر عدد غير محدود من أزواج المجلدات.
- **دعم أكثر من 100 صيغة**: فك ضغط ZIP وRAR و7Z وTAR وGZ وISO وAPK وCAB وBZ2 وXZ وZST وDMG وVHD وMSIX وWIM وغيرها.
- **قاموس كلمات مرور ذكي**: تجربة تلقائية لكلمات المرور من قواميس المستخدم وقواعد البيانات النصية للأرشيفات المحمية.
- **فك ضغط متداخل ووضع اقتصادي**: استخراج متكرر للأرشيفات المتداخلة بعمق محدد مع أولوية منخفضة للمعالج والقرص.
- **واجهة WinUI 3 و8 سمات STORM**: تأثير Mica Backdrop وتبديل فوري بين 6 لغات وعمل مستمر في علبة النظام.

قم بتنزيل ملف التثبيت `Setup.exe` من قسم Releases أو ابن المشروع عبر `Build_Release.bat` لبدء المراقبة التلقائية للمجلدات.

</div>

</details>

<details>
<summary><strong>हिन्दी</strong></summary>

<div>

**Windows के लिए रियल-टाइम फ़ोल्डर मॉनिटरिंग और 100+ आर्काइव फ़ॉर्मेट की बैच अनपैकिंग का उच्च-प्रदर्शन टूल।**

- **स्वचालित फ़ोल्डर मॉनिटरिंग**: असीमित फ़ोल्डर जोड़ों में नए आर्काइव की तुरंत पहचान और बैकग्राउंड एक्सट्रैक्शन।
- **100+ फ़ॉर्मेट सपोर्ट**: ZIP, RAR, 7Z, TAR, GZ, ISO, APK, CAB, BZ2, XZ, ZST, DMG, VHD, MSIX, WIM आदि का सपोर्ट।
- **स्मार्ट पासवर्ड डिक्शनरी**: कस्टम शब्दकोश और टेक्स्ट डेटाबेस से पासवर्ड-सुरक्षित आर्काइव का स्वचालित अनलॉक।
- **रिकर्सिव अनपैकिंग और इको-मोड**: तय गहराई तक नेस्टेड आर्काइव निकालना और कम CPU व डिस्क प्राथमिकता के साथ संचालन।
- **8 STORM थीम और 6 भाषाएँ**: Mica Backdrop के साथ WinUI 3 इंटरफ़ेस, तुरंत भाषा बदलाव, सिस्टम ट्रे और सिंगल इंस्टेंस मोड।

Releases से `Setup.exe` इंस्टॉलर डाउनलोड करें या `Build_Release.bat` से बिल्ड करके बैकग्राउंड मॉनिटरिंग शुरू करें।

</div>

</details>

<details>
<summary><strong>বাংলা</strong></summary>

<div>

**উইন্ডোজের জন্য রিয়েল-টাইমে ফোল্ডার মনিটরিং এবং ১০০+ আর্কাইভ ফরম্যাট ব্যাচ এক্সট্র্যাকশনের উচ্চ-গতির টুল।**

- **স্বয়ংক্রিয় ফোল্ডার মনিটরিং**: সীমাহীন ফোল্ডার জোড়ায় নতুন আর্কাইভ তাৎক্ষণিক শনাক্তকরণ এবং ব্যাকগ্রাউন্ডে আনপ্যাক করা।
- **১০০+ ফরম্যাট সমর্থন**: ZIP, RAR, 7Z, TAR, GZ, ISO, APK, CAB, BZ2, XZ, ZST, DMG, VHD, MSIX, WIM ও আরও অনেক ফরম্যাট।
- **স্মার্ট পাসওয়ার্ড অভিধান**: কাস্টম অভিধান ও টেক্সট ডাটাবেস ব্যবহার করে পাসওয়ার্ড-সুরক্ষিত আর্কাইভ স্বয়ংক্রিয়ভাবে খোলা।
- **রিকার্সিভ আনপ্যাক ও ইকো-মোড**: নির্দিষ্ট গভীরতা পর্যন্ত নেস্টেড আর্কাইভ এক্সট্র্যাকশন এবং কম CPU ও ডিস্ক অগ্রাধিকার।
- **WinUI 3 ও ৮টি STORM থিম**: Mica Backdrop, তাৎক্ষণিক ৬-ভাষা পরিবর্তন, সিস্টেম ট্রে এবং Single Instance সমর্থন।

Releases থেকে `Setup.exe` ইনস্টলার ডাউনলোড করুন অথবা `Build_Release.bat` দিয়ে বিল্ড করে স্বয়ংক্রিয় আর্কাইভ মনিটরিং শুরু করুন।

</div>

</details>

<details>
<summary><strong>日本語</strong></summary>

<div>

**100種類以上のアーカイブ形式をリアルタイム監視・一括展開する高性能Windows向けバックグラウンド解凍ツールです。**

- **自動フォルダ監視**: FileSystemWatcherにより無制限のフォルダペアで新規アーカイブを即座に検出し、バックグラウンドで展開します。
- **100種類以上の形式に対応**: ZIP、RAR、7Z、TAR、GZ、ISO、APK、CAB、BZ2、XZ、ZST、DMG、VHD、MSIX、CPIO、DEB、RPM、WIMなどをサポートします。
- **スマートパスワード辞書**: カスタム辞書やテキストデータベースを用いたパスワード保護アーカイブの自動解除に対応します。
- **再帰展開とエコモード**: 指定した階層までネストされたアーカイブを自動展開し、CPUとディスクの優先度を下げて省電力で動作します。
- **8種類のSTORMテーマと6言語**: Mica Backdrop採用のWinUI 3 UI、リアルタイム言語切替、システムトレイ常駐、シングルインスタンス制御を備えています。

Releasesから`Setup.exe`インストーラーをダウンロードするか、`Build_Release.bat`でビルドして自動監視を開始してください。

</div>

</details>

<details>
<summary><strong>简体中文</strong></summary>

<div>

**适用于 Windows 的高性能实时文件夹监控与批量解压工具，支持 100 多种压缩包与镜像格式。**

- **自动文件夹监控**: 通过 FileSystemWatcher 在不限数量的文件夹配对中实时检测并后台解压新压缩包。
- **支持 100+ 种格式**: 支持 ZIP、RAR、7Z、TAR、GZ、ISO、APK、CAB、BZ2、XZ、ZST、DMG、VHD、MSIX、CPIO、DEB、RPM、WIM 等常见压缩包与镜像。
- **智能密码字典**: 支持使用自定义词典和文本密码库自动匹配并解压加密压缩包。
- **递归解压与节能模式**: 支持按设定深度自动解压嵌套压缩包，并以低 CPU 和磁盘优先级在后台运行。
- **8 套 STORM 主题与 6 种语言**: 基于 WinUI 3 与 Mica Backdrop 打造，支持即时切换语言、系统托盘驻留与单实例控制。

从 Releases 下载 `Setup.exe` 安装程序，或使用 `Build_Release.bat` 从源码构建并开启自动文件夹监控。

</div>

</details>
