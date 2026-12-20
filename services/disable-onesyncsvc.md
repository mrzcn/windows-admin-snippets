# Windows Server 2016'da OneSyncSvc servisini kapatma

OneSyncSvc ve kullanıcıya özel kopyası (`OneSyncSvc_<rastgele>`) için `Start` değerini `4` (Devre dışı) yapın. Sondaki ek her makinede farklıdır.

```text
HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\OneSyncSvc
HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\OneSyncSvc_<ek>   (ör. OneSyncSvc_2e345)
  Start = 4
```

PowerShell ile:

```powershell
Get-ChildItem HKLM:\SYSTEM\CurrentControlSet\Services | Where-Object PSChildName -like 'OneSyncSvc*' |
  ForEach-Object { Set-ItemProperty $_.PSPath -Name Start -Value 4 }
```

> Önceki gist kimliği (2026-12-20’de bu repoya taşındı): 1e46dd964749d396156fc40607c918f4
