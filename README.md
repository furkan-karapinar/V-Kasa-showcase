# V-Kasa

**Birkaç kişinin aynı anda sipariş paketlediği bir bölümde her ürünü barkodla doğrulatan ve aynı siparişin iki kişiye düşmesini önleyen program.**

![.NET](https://img.shields.io/badge/.NET_Framework_4.7.2-WinForms-512BD4?logo=dotnet&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![Test](https://img.shields.io/badge/otomatik_test-60%2B-2ea44f)

https://github.com/user-attachments/assets/11685015-ee03-40ea-93dc-ebd26d5fd9e0

Tanıtım filmi: 1 dk 24 sn, sesli · [filmi indir](assets/tanitim.mp4?raw=true) · [altyazı](assets/tanitim-altyazi.srt)

**Durum:** Firmanın paketleme bölümünde kullanıldı. Kaynak kodu kapalı, bu sayfa projeyi anlatıyor.

## Sorun

Paketleme bölümünde birkaç kişi aynı listeden çalışıyordu. Kimin hangi siparişi aldığı görünmüyordu. Firma ayrıca kimin kaç sipariş hazırladığını da görmek istiyordu.

## Çözüm

Boşta duran bir bilgisayara birkaç monitör bağlattım. Her ekran ayrı bir istasyon oldu ve her istasyonun kendi barkod okuyucusu var.

1. Çalışan kendi barkodunu okutup oturum açıyor.
2. Siparişi açtığında o satır diğer ekranlarda istasyonun rengine boyanıyor.
3. Aynı siparişi başka bir istasyon açmak isterse program uyarıyor ve siparişi kilitli tutuyor.
4. Ürünler tek tek okutuluyor. Yanlış üründe sesli ve renkli uyarı çıkıyor.
5. Bütün ürünler doğrulanmadan sipariş tamamlanmıyor.

## Firmaya ne kattı

- Aynı sipariş iki kişiye düşmüyor.
- Yanlış ya da eksik ürün paket kapanmadan fark ediliyor.
- Kimin kaç sipariş hazırladığı raporda görülüyor, Excel'e ve PDF'e aktarılabiliyor.
- Yeni bilgisayar almak yerine eldeki bir makine birkaç istasyona dönüştü.

## Nasıl çalışıyor

```mermaid
flowchart LR
    SS["Shopify Sistemi<br/>sipariş listesi"] --> API["Sipariş servisi<br/>.NET 8, yerel ağ"]
    API --> I1["İstasyon 1"]
    API --> I2["İstasyon 2"]
    API --> I3["Diğer istasyonlar"]
    O["Barkod okuyucular<br/>USB ve seri port"] --> I1 & I2 & I3
    I1 & I2 & I3 --> DB[("SQLite")]
```

Siparişler [Shopify Sistemi](https://github.com/furkan-karapinar/Shopify_System-showcase)'nden yerel ağ üzerinden geliyor.

## Öne çıkan teknik kararlar

- **Okutma sırasında ekran beklemiyor.** Kayıtlar sırası korunarak arka planda yazılıyor (`BackgroundDbWriter`).
- **Sipariş tek adımda bulunuyor.** Her okutmada listeyi baştan taramak yerine kargo koduna göre hazırlanmış bir dizin kullanılıyor (`OrderLookupIndex`).
- **Kestirme yol denetleniyor.** Barkod okutmadan art arda 10 elle onay verilirse uyarı ekranı açılıyor.
- **Okuyucu farkı sorun olmuyor.** Farklı okuyuculardan gelen barkodlar aynı biçime çevrildikten sonra karşılaştırılıyor.

Son maddenin kodu ve testleri [`ornek-kod/`](ornek-kod) klasöründe. Tek başına derleniyor.

## Teknolojiler

| Alan | Kullanılanlar |
|---|---|
| İstasyon programı | C#, .NET Framework 4.7.2, WinForms, DevExpress |
| Sipariş servisi | .NET 8 Minimal API, Windows Service |
| Veri | SQLite, CsvHelper |
| Donanım | USB (HID) ve seri port barkod okuyucular |
| Test | NUnit: 60'tan fazla test |

Yaklaşık 11.800 satır kod.

## Ekranlar

| | |
|---|---|
| ![Doğru ürün okutulunca çıkan yeşil Doğrulandı ekranı](assets/dogru-urun.png) Doğru ürün | ![Siparişte olmayan ürün okutulunca çıkan kırmızı Hatalı Barkod ekranı](assets/yanlis-urun.png) Yanlış ürün uyarısı |
| ![Başka istasyonda açık olan sipariş için İstasyon 1 tarafından işleniyor uyarısı](assets/istasyon-kilidi.png) Sipariş başka istasyonda açık | ![Çalışanların tamamladığı sipariş sayılarını gösteren rapor](assets/personel-raporu.png) Çalışan raporu |

Görsellerdeki ve filmdeki bütün sipariş, müşteri ve çalışan bilgileri kurgusal.

## Rolüm

Programı uzaktan çalışarak tek başıma geliştirdim: ihtiyacın çıkarılması, istasyon düzeni, okuyucu bağlantıları, geliştirme, kurulum ve destek.

Kod bir firmaya ait olduğu için açık değil. Teknik görüşmede programı ve kararlarımı ekran paylaşarak anlatabilirim.

[LinkedIn](https://linkedin.com/in/furkan-karapinar) · [furkankarapinar.2003@gmail.com](mailto:furkankarapinar.2003@gmail.com) · [Diğer projelerim](https://github.com/furkan-karapinar)

<details>
<summary>English summary</summary>

V-Kasa is a packing-verification program for a room where several people pack orders at the same time. One spare PC drives several monitors; each screen is a station with its own barcode reader. An order opened at one station is locked and coloured on the others, every item is scanned, and the order cannot be completed until all items are verified. Reports show how many orders each employee packed. C#, WinForms, SQLite and a .NET 8 order service. I was the sole developer. The source code is private.
</details>

<sub>Filmin seslendirmesi yapay sesle (XTTS-v2) üretildi. [Ses modelinin lisansı](https://huggingface.co/coqui/XTTS-v2/blob/main/LICENSE.txt)</sub>
