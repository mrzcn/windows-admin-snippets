# SMBv1'i kapatma

SMBv1 eski ve güvensizdir (WannaCry/NotPetya bu protokolü kullandı). Önce kullanan istemci var mı denetleyin, sonra kapatın.

**1. Denetim (Windows 10 / Server 2016+):**

```powershell
Set-SmbServerConfiguration -AuditSmb1Access $true
# Olay Görüntüleyicisi: Applications and Services Logs\Microsoft\Windows\SMBServer\Audit
```

**2. Kapatma (Windows 8.1 / Server 2012 R2 ve sonrası):**

```powershell
Disable-WindowsOptionalFeature -Online -FeatureName SMB1Protocol
# Server: Remove-WindowsFeature FS-SMB1
```

**3. Eski sürümler veya kayıt defteri ile (sunucu + istemci):**

```powershell
Set-itemproperty -path "HKLM:\System\CurrentControlSet\Services\LanmanServer\Parameters" SMB1 -Type Dword -Value 0 -Force
Set-itemProperty -path "HKLM:\SYSTEM\CurrentControlSet\Services\LanmanServer\Parameters" SMB2 -Type Dword -Value 1 -Force
Set-itemProperty -path "HKLM:\SYSTEM\CurrentControlSet\services\lanmanworkstation" -name "DependOnService" -value "Bowser", "MRxSmb20", "NSI" -type MultiString
Set-itemProperty -path "HKLM:\SYSTEM\CurrentControlSet\services\mrxsmb10" -name "Start" -type Dword -Value 4 -Force
Set-itemProperty -path "HKLM:\SYSTEM\CurrentControlSet\services\mrxsmb20" -name "Start" -type Dword -Value 2 -Force
```

**4. Grup İlkesi ile toplu kapatma:** Group Policy Preferences → Windows Settings → Registry altında yukarıdaki üç değeri bir GPO'ya ekleyin:

- `HKLM\SYSTEM\CurrentControlSet\Services\LanmanServer\Parameters` → `SMB1` = `0` (REG_DWORD)
- `HKLM\SYSTEM\CurrentControlSet\Services\mrxsmb10` → `Start` = `4` (REG_DWORD)
- `HKLM\SYSTEM\CurrentControlSet\Services\LanmanWorkstation` → `DependOnService` = `Bowser`, `MRxSmb20`, `NSI` (REG_MULTI_SZ)

GPO'yu önce küçük bir test OU'sunda uygulayın; eski yazıcı/NAS cihazları SMBv1 gerektirebilir. İstemciler yeniden başlatıldığında etkin olur.

Ayrıntı: https://learn.microsoft.com/windows-server/storage/file-server/troubleshoot/detect-enable-and-disable-smbv1-v2-v3

> Önceki gist kimliği (2026-12-20’de bu repoya taşındı): deb9ce899d6a559c94de98be771c530c (Grup İlkesi bölümü kendi cümlelerimle özetlendi)
