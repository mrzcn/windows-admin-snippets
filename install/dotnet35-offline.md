# .NET Framework 3.5'i çevrimdışı kurma

Windows kurulum medyası (`D:`) takılıyken, internet olmadan .NET 3.5'i kurar.

```bat
DISM /Online /Enable-Feature /FeatureName:NetFx3 /All /LimitAccess /Source:D:\sources\sxs
```

> Önceki gist kimliği (2026-12-20’de bu repoya taşındı): fb2d8e4e95595c5957fc381d8d32919f
