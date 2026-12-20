# AD kullanıcılarını telefon/pager alanlarıyla dışa aktarma

Tüm AD kullanıcılarını ad, e-posta ve telefon alanlarıyla (pager dahil) CSV'ye aktarır. ActiveDirectory PowerShell modülü gerekir.

```powershell
Get-ADUser -Properties * -Filter * |
  Select-Object Name, EmailAddress, OfficePhone, HomePhone, MobilePhone, IPPhone, Pager |
  Export-Csv C:\users.csv -NoTypeInformation -Encoding UTF8
```

> Önceki gist kimliği (2026-12-20’de bu repoya taşındı): 16065957187cbf4599cd8eb04167e036
