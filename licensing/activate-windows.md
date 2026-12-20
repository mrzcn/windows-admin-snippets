# Windows / Windows Server'ı komut satırından etkinleştirme

Yönetici CMD'de ürün anahtarını yükleyip etkinleştirir. `<ÜRÜN-ANAHTARI>` yerine kendi lisans anahtarınızı yazın; KMS ortamında Microsoft'un yayımladığı genel KMS istemci anahtarları (GVLK) kullanılır.

```bat
slmgr.vbs /ipk <ÜRÜN-ANAHTARI>
slmgr.vbs /ato
slmgr.vbs /dlv
```

GVLK listesi: https://learn.microsoft.com/windows-server/get-started/kms-client-activation-keys

> Önceki gist kimliği (2026-12-20’de bu repoya taşındı): daf0feebb97818d1ff591413eacddff6
