# SQL Server lisans tipi ve sürüm sorgusu

SQL Server'ın lisans tipi, sürümü ve edition bilgisini döndürür.

```sql
SELECT SERVERPROPERTY('LicenseType') as Licensetype, SERVERPROPERTY('NumLicenses') as LicenseNumber, SERVERPROPERTY('productversion') as Productverion, SERVERPROPERTY ('productlevel')as ProductLevel, SERVERPROPERTY ('edition') as SQLEdition,@@VERSION as SQLversion
```

> Önceki gist kimliği (2026-12-20’de bu repoya taşındı): 7d5879192f597630739a2452607b9d8d
