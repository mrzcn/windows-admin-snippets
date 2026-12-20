# IIS sitesine HTTPS binding ekleme (appcmd)

Aynı IP ve sertifikayı kullanan her site için `C:\Windows\System32\Inetsrv\` klasöründe çalıştırın.

```bat
cd C:\Windows\System32\Inetsrv
appcmd set site /site.name:"<IIS-Site-Adı>" /+bindings.[protocol='https',bindingInformation='*:443:<host-adı>']
```

> Önceki gist kimliği (2026-12-20’de bu repoya taşındı): c25d17130953e430971a623cc849376d
