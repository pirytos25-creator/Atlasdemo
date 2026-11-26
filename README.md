# Atlasdemo: Atlas układów ciała (wersja demonstracyjna)

Demo atlasu z projektu BIOGENESIS HIIT. Pokazuje 12 układów ciała w stanach **spoczynek** i **sprint HIIT**: na planszach 2D i w widoku 3D z obrotem w poziomie i ujęciami kluczowymi.

- **Atlas:** https://pirytos25-creator.github.io/Atlasdemo/
- **Prototyp serca (test techniczny animacji 3D):** https://pirytos25-creator.github.io/Atlasdemo/serce/?m1=1
  To prototyp, a nie gotowa gablota. Ruch, tempo i wielkość krwinek są poglądowe, co strona sama zaznacza. Poziom „wysoki” jest przeznaczony dla mocnych kart graficznych.

Uwagi:
- Działa na komputerze. Na wąskim ekranie (telefon) przycisk „Obróć w 3D” jest celowo ukryty.
- To gotowa, zbudowana strona, bez kodu źródłowego projektu.
- Wersja robocza: treści są nadal sprawdzane i rozwijane.

## Źródła modeli i licencje

- **Z-Anatomy** (Gauthier Kervyn, Marcin Zieliński; na bazie BodyParts3D, DBCLS): licencja **CC BY-SA 4.0**.
  Pliki `atlas3d/**/za_*.glb` i plansze 2D w `atlas/` są pochodnymi tych modeli (uproszczenie siatek, scalenie, rendery) i są udostępniane na tej samej licencji CC BY-SA 4.0.
  https://github.com/Z-Anatomy/Models-of-human-anatomy
- **HuBMAP Human Reference Atlas / NIH Visible Human**: licencja **CC BY 4.0**.
  Pliki `atlas3d/**/hra_*.glb` oraz model serca w `serce/_assets/` są pochodnymi tych modeli (uproszczenie, scalenie, przekrój).
  https://github.com/hubmapconsortium/ccf-3d-reference-object-library
- Nie użyto modeli z licencją „NC” (nerka i ucho wewnętrzne Z-Anatomy).
- Biblioteki: three.js, React (licencje MIT).
