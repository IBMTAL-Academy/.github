<div align="center">
  <img src="https://raw.githubusercontent.com/IBMTAL-Academy/.github/main/assets/banner.svg" alt="İBMTAL Academy — Bilişim Teknolojileri Ders ve Proje Merkezi" width="100%" />
</div>

<br/>

**İBMTAL Academy**, İrfan Bileydi Mesleki ve Teknik Anadolu Lisesi (**Bilişim Teknolojileri** & **Siber Güvenlik**) öğrencilerinin ders materyallerini, uygulama kodlarını ve dönem projelerini tek çatı altında düzenli olarak takip etmesi için oluşturulmuş GitHub organizasyonudur.

---

## Depo Dizini

### Proje Takibi
| Depo | Tür | Açıklama |
| :--- | :---: | :--- |
| [**`proje-takip-merkezi`**](https://github.com/IBMTAL-Academy/proje-takip-merkezi) | Takip | Tüm öğrenci projelerinin, haftalık görevlerin ve değerlendirme aşamalarının merkezi Issue takip alanı |
| [**`proje-robotik-minisumo`**](https://github.com/IBMTAL-Academy/proje-robotik-minisumo) | Proje | Arduino Nano tabanlı Mini-Sumo robot kodları, QTR sensör kütüphanesi ve bağlantı şeması |

### Ders Materyalleri
| Depo | Tür | Açıklama |
| :--- | :---: | :--- |
| [**`ders-nesne-tabanli-programlama`**](https://github.com/IBMTAL-Academy/ders-nesne-tabanli-programlama) | Ders | Nesne Tabanlı Programlama (C#) çalışma soruları, proje rehberleri ve sınav hazırlık notları |
| [**`ders-bilisim-temelleri`**](https://github.com/IBMTAL-Academy/ders-bilisim-temelleri) | Ders | Bilişim Teknolojileri dersi haftalık işlenen içerikler ve uygulama arşivi |
| [**`ders-robotik-kodlama`**](https://github.com/IBMTAL-Academy/ders-robotik-kodlama) | Ders | Robotik ve Kodlama dersi sensör rehberleri, örnek devreler ve proje dizini |

> **Not:** Özel (`private`) depolar yalnızca organizasyona ekli öğrenci ve öğretmenler tarafından görüntülenebilir.

---

## Repo İsimlendirme Standardı

Organizasyona yeni bir depo açarken aşağıdaki `kebab-case` (küçük harf, Türkçe karaktersiz, tireli) kuralı uygulanır:

| Ön Ek | Amaç | Örnek |
| :--- | :--- | :--- |
| `ders-` | Ders notları, slaytlar, çalışma kağıtları | `ders-web-tasarim`, `ders-siber-guvenlik` |
| `proje-` | Öğrenci veya takım projeleri | `proje-web-kutuphane`, `proje-robotik-cizgi-izleyen` |
| `odev-` | Dönemlik sınıf ödev ve uygulama havuzları | `odev-10a-csharp-temelleri` |
| `sablon-` | Başlangıç (starter) proje şablonları | `sablon-csharp-console`, `sablon-web-vite` |

---

## Ders & Proje Takip Akışı

1. **Planla:** [`proje-takip-merkezi`](https://github.com/IBMTAL-Academy/proje-takip-merkezi/issues/new/choose) üzerinden **Proje Takip Kartı** şablonuyla Issue aç (`durum: planlanıyor`).
2. **Geliştir:** İlgili proje reposunda kendi branch'ini aç (örn. `feat/sensor-kalibrasyonu`) ve durumu `durum: geliştiriliyor` yap.
3. **Teslim Et / İnceleme:** Değişikliklerini Pull Request ile gönder, PR açıklamasına ilgili Issue numarasını (`Closes #12`) ekle ve `durum: incelemede` etiketine geçir.
4. **Tamamla:** Öğretmen veya takım lideri onayından sonra branch merge edilir ve kart `durum: tamamlandı` olarak kapatılır.

---

## Okul Bilgisi

- **Okul:** İrfan Bileydi Mesleki ve Teknik Anadolu Lisesi (Alanya / Antalya)
- **Alanlar:** Bilişim Teknolojileri · Siber Güvenlik
- **Resmî Web Sitesi:** [irfanbileydimtal.meb.k12.tr](https://irfanbileydimtal.meb.k12.tr/)
