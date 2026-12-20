# Programı yönetici yetkisiyle çalıştırma kısayolu

Bir kısayolun hedefine yazıldığında programı yönetici hesabıyla açar. `/savecred` parolayı Windows Kimlik Bilgileri'ne kaydeder; ortak kullanılan makinelerde önerilmez.

```bat
runas /user:<BILGISAYAR>\Administrator /savecred "C:\Program Files\Uygulama\uygulama.exe"
```

> Önceki gist kimliği (2026-12-20’de bu repoya taşındı): f12b2d01e6475921fc4fc431af26cc1a
