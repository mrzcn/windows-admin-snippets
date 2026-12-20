# Yazdırma kuyruğunu temizleme

Takılan yazdırma işlerini temizler (yönetici CMD).

```bat
net stop spooler
del %systemroot%\System32\spool\printers\* /Q /F /S
net start spooler
```

> Önceki gist kimliği (2026-12-20’de bu repoya taşındı): 68f7119c817eb2d03c9dbd9bd602a7fb
