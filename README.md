# Windows Admin Snippets

Windows, Active Directory, Exchange ve IIS yönetimi için kısa komut notları. Önceden ayrı gist'ler olarak duruyordu; tek yerde ve konu klasörlerinde toplandı.

*Short command notes for Windows, Active Directory, Exchange and IIS administration (Turkish).*

## Active Directory

- [AD kullanıcılarını telefon/pager alanlarıyla dışa aktarma](active-directory/export-users-with-phone-fields.md)

## Exchange / Outlook

- [Outlook 2016: Exchange ActiveSync (EAS) hesabı eklerken "Sunucu bulunamadı"](exchange-outlook/outlook-eas-server-not-found.md)

## IIS

- [IIS sitesine HTTPS binding ekleme (appcmd)](iis/add-https-binding.md)

## Kurulum

- [.NET Framework 3.5'i çevrimdışı kurma](install/dotnet35-offline.md)
- ["Windows bu diske yüklenemiyor. Seçilen disk GPT bölüm stilinde" hatası](install/windows-gpt-install-error.md)

## Lisanslama

- [Windows / Windows Server'ı komut satırından etkinleştirme](licensing/activate-windows.md)
- [Windows ürün anahtarını kaldırma](licensing/remove-product-key.md)
- [SQL Server lisans tipi ve sürüm sorgusu](licensing/sql-server-license-type.md)

## Bakım

- [KAYNAK: Bu script başka bir yazara aittir (Fransızca yorumlu; orijinal yazar ve lisansı bilinmiyor).](maintenance/disk-cleanup-cleanmgr.ps1)

## Yazdırma

- [Yazdırma kuyruğunu temizleme](printing/clear-print-spooler.md)

## Uzak yönetim

- [Uzaktaki bilgisayarı yeniden başlatma](remote/remote-restart.md)
- [Programı yönetici yetkisiyle çalıştırma kısayolu](remote/runas-admin-shortcut.md)

## Güvenlik

- [SMBv1'i kapatma](security/disable-smbv1.md)

## Servisler ve süreçler

- [Windows Server 2016'da OneSyncSvc servisini kapatma](services/disable-onesyncsvc.md)
- [Takılı kalan (Stopping) servisi yeniden başlatmadan durdurma](services/kill-stuck-service.md)
- [Taskkill kullanım örnekleri](services/taskkill-examples.md)

## Uyarı

Komutları önce test ortamında deneyin; çoğu yönetici yetkisi ister ve sistem ayarlarını değiştirir. `<...>` ile gösterilen yerleri kendi değerlerinizle değiştirin.

## Lisans

Bu depodaki notlar [CC0 1.0](LICENSE) ile kamu malına bırakılmıştır. İstisna: dosyanın başında **KAYNAK** notu bulunan içerikler (ör. `maintenance/disk-cleanup-cleanmgr.ps1`) orijinal yazarlarına aittir ve CC0 kapsamında değildir. Hak sahibiyseniz bir issue açın, içerik kaldırılır.
