# 🛠️ Fullindir ToolBox Pro

![Version](https://img.shields.io/badge/S%C3%BCr%C3%BCm-v1.0.4.0%20Pro-0072C6?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Windows%207%20%2F%208%20%2F%2010%20%2F%2011-0078D6?style=for-the-badge&logo=windows)
![Framework](https://img.shields.io/badge/.NET%20Framework-4.8-512BD4?style=for-the-badge&logo=dotnet)
![Architecture](https://img.shields.io/badge/Yap%C4%B1-Tek%20Dosya%20(Portable)-10B981?style=for-the-badge)

**Fullindir ToolBox**, Windows işletim sistemlerinde katılımsız (silent) yazılımları ve taşınabilir (portable) araçları tek merkezden yönetmenizi, sistemdeki kurulu eski sürümleri otomatik tespit edip güncellemenizi ve tek tıkla arka planda toplu kurulum yapmanızı sağlayan modern, Türkçe ve tamamen taşınabilir bir kurulum platformudur.

---

## ✨ Öne Çıkan Özellikler

### 📦 1. Katılımsız Kurulumlar & 🚀 Diğer Programlar (Portable)
* **Katılımsızlar Sekmesi:** `.exe`, `.msi`, `.bat`, `.cmd`, `.ps1` kurulum paketlerinizi çoklu seçimle seçip arka planda sessizce (kullanıcı müdahalesi olmadan) kurar.
* **Diğer Programlar Sekmesi:** Kurulum gerektirmeyen taşınabilir araçlarınızı (*Rufus, CPU-Z, AnyDesk, CrystalDiskInfo vb.*) toplu seçim olmadan, satırdaki **▶ Çalıştır** veya **🛡️ Yönetici Olarak Çalıştır** butonlarıyla anında başlatır.

### 📁 2. Klasör Bazlı Otomatik Kategorilendirme & Açılır/Kapanır Gruplar
* `Software\Katılımsız` veya `Software\Diğer Programlar` içerisine açtığınız alt klasörler (*örn. `Ofis`, `Sistem`, `Araçlar`, `Medya`*) otomatik olarak kategori başlığı şeklinde algılanır.
* Kategori başlıklarına tıklayarak grupları açıp kapatabilir, tek tıkla **"Bu Kategoriyi Seç"** kutucuğunu kullanabilir veya **"Tümünü Aç / Kapat"** butonlarıyla listeyi kolayca yönetebilirsiniz.

### 🔍 3. Akıllı Sistem Taraması ve Sürüm Karşılaştırma
* Windows Kayıt Defteri'ni (32-Bit ve 64-Bit) anlık tarayarak sistemde hangi yazılımların kurulu olduğunu tespit eder.
* Elinizdeki paket sürümü ile sistemdeki kurulu sürümü karşılaştırır (`Güncelleme (v26.05 ➔ v26.06)`, `Güncel`, `Kurulu Değil`).
* **"Güncellenecekleri Seç"** butonuyla yalnızca eski kalmış programları tek tıkla seçip güncelleyebilirsiniz.

### 🖱️ 4. Sürükle-Bırak Sıralama & Kategori Taşıma
* Listedeki programları fareyle sürükleyip aynı kategori içinde yukarı/aşağı sıralayabilir veya doğrudan başka bir kategori başlığının üzerine bırakarak taşıyabilirsiniz.
* Yapılan tüm sıralamalar SQLite veritabanına kalıcı olarak kaydedilir.

### 💬 5. Program Notları (Baloncuk) ve 👁️ Gizle / Göster
* Sağ tık menüsünden herhangi bir programa özel bilgi/not (şifre, kurulum uyarısı vb.) ekleyebilirsiniz. Fareyle satırın üzerine geldiğinizde tam program adının altında şık bir konuşma baloncuğu olarak görüntülenir.
* Listede görmek istemediğiniz araçları diskten silmeden **"Programı Gizle"** ile gizleyebilirsiniz. Gizlenen öğeler kurulum ve toplu seçimlerde kesinlikle seçilmez; üstteki **"Gizliler"** butonundan istendiğinde tekrar görüntülenebilir.

### 🔄 6. Program İçinden Otomatik Güncelleme
* Açılışta GitHub Releases üzerinden yeni sürümü sessizce kontrol eder; güncelleme varsa üst kısımda bildirim gösterir.
* **Hakkında > Güncellemeleri Kontrol Et** menüsünden `Software` klasörünüz ve mevcut veritabanınız korunarak tek tıkla güncellenir.

### 🛑 7. Tam Kontrol & Profil Yönetimi
* **Kurulumu Durdur:** Devam eden toplu kurulumu alt süreçleriyle birlikte güvenli şekilde sonlandırır.
* **Profil Kaydet / Yükle:** Sık kurduğunuz temel yazılımları kaydedip format sonrası tek tıkla yeniden seçebilirsiniz.
* **Öncelik Sıralaması & Favoriler:** Öncelikli (ör. çalışma zamanı bileşenleri) yazılımları kurulum sırasının en başına alabilirsiniz.
* **Tek Dosya (Standalone):** Harici DLL gerektirmez; SQLite motoru dâhil tüm bileşenler tek `.exe` içine gömülüdür.

---

## 📂 Önerilen Klasör Yapısı

Programı çalıştırdığınız dizinde aşağıdaki klasör yapısı otomatik oluşturulur:

```text
FullindirToolBox.exe
└── Software\
    ├── Katılımsız\
    │   ├── Araçlar\
    │   │   └── 7zip.exe
    │   ├── Ofis\
    │   │   └── OfficeSetup.exe
    │   └── Chrome_Katilimsiz.exe
    └── Diğer Programlar\
        ├── Donanım\
        │   └── CPU-Z.exe
        └── Rufus.exe
```

---

## 📥 İndirme ve Kurulum

1. [Releases](https://github.com/fullindir-flood/fullindir-toolbox/releases/latest) sayfasından en güncel **`FullindirToolBox.zip`** (veya `.exe`) dosyasını indirin.
2. İstediğiniz bir klasöre veya USB belleğinize çıkarın.
3. Katılımsız kurulumların sorunsuz çalışabilmesi için programı **Yönetici Olarak** çalıştırın.
4. Kurmak istediğiniz programları `Software` altındaki ilgili klasörlere atın (veya doğrudan pencere üzerine sürükleyip bırakın).

---

## 💻 Sistem Gereksinimleri

* **İşletim Sistemi:** Windows 7 SP1 / 8 / 8.1 / 10 / 11 (32-Bit ve 64-Bit)
* **Gereksinim:** Microsoft .NET Framework 4.8 *(Windows 10 ve 11'de yerleşik olarak gelir)*

---

## 🌐 İletişim & Geliştirici

* **Web Sitesi:** [https://fullindir.biz](https://fullindir.biz)
* **E-Posta:** fullindir.biz@tutamail.com
* **Geliştirici:** By FLooD

---
Copyright © 2026 **Fullindir** — Tüm hakları saklıdır.
