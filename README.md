# Atlasdemo: Atlas układów ciała (wersja demonstracyjna)

Demo atlasu z projektu BIOGENESIS HIIT. Pokazuje 12 układów ciała w stanach **spoczynek** i **sprint HIIT**: na planszach 2D i w widoku 3D z obrotem w poziomie i ujęciami kluczowymi.

**Strona:** https://pirytos25-creator.github.io/Atlasdemo/

- Działa na komputerze. Na wąskim ekranie (telefon) przycisk „Obróć w 3D” jest celowo ukryty.
- To gotowa, zbudowana strona, bez kodu źródłowego projektu.
- Wersja robocza: treści są nadal sprawdzane i rozwijane.

## Źródła modeli i licencje

- **Z-Anatomy** (Gauthier Kervyn, Marcin Zieliński; na bazie BodyParts3D, DBCLS): licencja **CC BY-SA 4.0**.
  Pliki `atlas3d/**/za_*.glb` i plansze 2D w `atlas/` są pochodnymi tych modeli (uproszczenie siatek, scalenie, rendery) i udostępniane są na tej samej licencji CC BY-SA 4.0.
  https://github.com/Z-Anatomy/Models-of-human-anatomy
- **HuBMAP Human Reference Atlas / NIH Visible Human**: licencja **CC BY 4.0**.
  Pliki `atlas3d/**/hra_*.glb` są pochodnymi tych modeli (uproszczenie, scalenie).
  https://github.com/hubmapconsortium/ccf-3d-reference-object-library
- Nie użyto modeli z licencją „NC” (nerka i ucho wewnętrzne Z-Anatomy).
- Biblioteki: three.js, React (licencje MIT).
