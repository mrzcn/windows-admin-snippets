# Taskkill kullanım örnekleri

Süreçleri ada, PID'ye veya filtreye göre sonlandırma örnekleri.

```bat
TASKKILL /IM notepad.exe
TASKKILL /PID 1230 /PID 1241 /PID 1253 /T
TASKKILL /F /IM cmd.exe /T
TASKKILL /F /FI "PID ge 1000" /FI "WINDOWTITLE ne adsız*"
TASKKILL /F /FI "USERNAME eq NT AUTHORITY\SYSTEM" /IM notepad.exe
TASKKILL /S <sistem> /U <etki-alanı>\<kullanıcı> /FI "USERNAME ne NT*" /IM *
TASKKILL /S <sistem> /U <kullanıcı> /P <parola> /FI "IMAGENAME eq not*"

wmic process where "name='cmd.exe'" delete
```

> Önceki gist kimliği (2026-12-20’de bu repoya taşındı): 92b92502f29dfdf1d00f94b8bab3a6a5
