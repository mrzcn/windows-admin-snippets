# "Windows bu diske yüklenemiyor. Seçilen disk GPT bölüm stilinde" hatası

Kurulum medyası UEFI yerine eski BIOS (Legacy) modunda açıldığında GPT diske kurulum reddedilir. İki çözüm var:

1. **Önerilen:** Kurulum USB'sini UEFI modunda başlatın (önyükleme menüsünde `UEFI:` ile başlayan girişi seçin). Disk GPT olarak kalır.
2. Eski BIOS modu şartsa diski MBR'ye çevirin. **Diskteki tüm veri silinir.** Kurulum ekranında Shift+F10 ile komut satırını açın:

```bat
diskpart
list disk
select disk <numara>
clean
convert mbr
exit
```

Ayrıntı: https://learn.microsoft.com/windows-hardware/manufacture/desktop/windows-setup-installing-using-the-mbr-or-gpt-partition-style

> Önceki gist kimliği (2026-12-20’de bu repoya taşındı): 4e38e7236f5f050e7403f59168ed9671 (kendi cümlelerimle yeniden yazıldı)
