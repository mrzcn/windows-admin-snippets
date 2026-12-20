# Takılı kalan (Stopping) servisi yeniden başlatmadan durdurma

1. Servisin adını bulun (Hizmetler → servis → "Hizmet adı").
2. Servisin PID'sini öğrenin.
3. Süreci zorla sonlandırın. Aynı süreci paylaşan başka servisler varsa (ör. `svchost`) onlar da durur; dikkat edin.

```bat
sc queryex <hizmet-adı>
taskkill /F /PID <PID>
```

> Önceki gist kimliği (2026-12-20’de bu repoya taşındı): 6d4723fbd48c2f52d5bc045ba7fb84f9 (kendi cümlelerimle yeniden yazıldı)
