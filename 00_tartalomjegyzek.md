# Valószínűségszámítás és Statisztika — tananyag a ZH-hoz

Ez a mappa a **27 hivatalos szóbeli tematika-pontot** (`forrás/Szóbeli vizsga tematika.md`) dolgozza fel, témakörönként **egy-egy külön fájlban**. Ugyanez a 27 pont adja a ZH elméleti kérdéseinek az alapját — a mintavizsga (`ValszámZH.pdf`) minden kérdése szó szerint megtalálható itt valahol.

**Miért van szétbontva?** Mert így egyenként, nyugodt tempóban át tudjuk venni, kibővíteni, és minden témát addig csiszolni, amíg tényleg világos nem lesz — nem kell egyetlen 600 soros dokumentumban keresgélni.

## Hogyan használd

Minden fájl ugyanazt a felépítést követi:
1. **Hol tartunk** — hogyan kapcsolódik ez a téma az előzőhöz/következőhöz (a "nagy kép").
2. **Egyszerűen** — köznyelvi magyarázat, analógia, mielőtt a képletek jönnének.
3. **Pontos definíció / tétel** — amit a ZH-n szó szerint el kell tudni mondani (⭐-gal jelölve, ha szerepelt is a mintavizsgán).
4. **Levezetés** — ahol a ZH levezetést/bizonyítást kérhet.
5. **Kidolgozott példa(ák)** — konkrét számokkal.
6. **Gyakori hibák** — amin a legtöbben elcsúsznak.
7. **Ellenőrizd magad** — pár kérdés, amit közösen tovább bővítünk.

Ha egy témát nem értesz elsőre, szólj — ott folytatjuk, ahol elakadtál, nem kell az egész fájlt újraolvasni.

## Tartalom

### A) Alapfogalmak: események és valószínűség
1. [Véletlen kísérlet, esemény, eseménytér, partíció](01_veletlen_kiserlet_esemenyter.md)
2. [Relatív gyakoriság, Kolmogorov-axiómák](02_relativ_gyakorisag_kolmogorov_axiomak.md) ⭐
3. [Valószínűségek közti összefüggések, klasszikus és geometriai valószínűség](03_valoszinusegek_osszefuggesei.md)
4. [Feltételes valószínűség, függetlenség](04_feltetes_valoszinuseg_fuggetlenseg.md)
5. [Teljes valószínűség tétele, Bayes-tétel](05_teljes_valoszinuseg_bayes_tetel.md) ⭐

### B) Valószínűségi változók és nevezetes eloszlások
6. [Valószínűségi változó és függetlenségük](06_valoszinusegi_valtozo.md) ⭐
7. [Eloszlásfüggvény és tulajdonságai](07_eloszlasfuggveny.md) ⭐
8. [Sűrűségfüggvény, tulajdonságai](08_suruseg_fuggveny.md)
9. [Valószínűségek kiszámítása a sűrűségfüggvényből](09_valoszinusegek_suruseg_fuggvenybol.md)
10. [Várható érték](10_varhato_ertek.md)
11. [Szórás és szórásnégyzet](11_szoras.md) ⭐
12. [Binomiális eloszlás](12_binomialis_eloszlas.md) ⭐
13. [Poisson-eloszlás](13_poisson_eloszlas.md) ⭐
14. [Egyenletes eloszlás](14_egyenletes_eloszlas.md)
15. [Normális eloszlás](15_normalis_eloszlas.md)
16. [Standard normális eloszlás, standardizálás](16_standard_normalis_eloszlas.md)
17. [Csebisev-egyenlőtlenség](17_csebisev_egyenlotlenseg.md) ⭐
18. [Nagy számok törvényei](18_nagy_szamok_torvenyei.md)
19. [Centrális határeloszlás-tétel](19_centralis_hataroszlas_tetel.md)

### C) Matematikai statisztika és becsléselmélet
20. [A statisztika fogalma, feladata, a becsléselmélet fogalma](20_statisztika_alapfeladata.md)
21. [Tapasztalati eloszlásfüggvény](21_tapasztalati_eloszlasfuggveny.md)
22. [Statisztikai függvény, mintaközép várható értéke és szórása](22_statisztikai_fuggveny_mintakozep.md)
23. [Empirikus és korrigált empirikus szórásnégyzet](23_empirikus_szorasnegyzet.md) ⭐
24. [A "jó" becslés kritériumai](24_jo_becsles_kriteriumai.md) ⭐
25. [Torzítatlan becslések](25_torzitatlan_becslesek.md)
26. [Konzisztens becslések](26_konzisztens_becslesek.md)
27. [Maximum likelihood módszer](27_maximum_likelihood_modszer.md)

## Honnan jön az anyag

- `forrás/probability_lecture_reference_style.pdf` — a teljes valószínűségszámítás-rész (1–16. témák), rengeteg konkrét kiszámolt példával (géptermék-selejt, buszmegálló, kockadobás, minőségellenőrzés stb.) — ezeket a példákat beépítettük a megfelelő fájlokba.
- `forrás/A normális eloszlás standardizálása.pdf` — a standardizálás (16. téma) és a statisztika rész (17–27. témák) forrása, szintén kidolgozott példákkal (henger hossza, selejtes termék stb.).
- `forrás/Adattudomány_valsz_stat_L_F_TTK_2627.pdf` — a hivatalos tantárgyi tematika; ebből látszik, hogy a félév később **konfidencia-intervallumot és hipotézisvizsgálatot** is tanít, de ezek **nem** szerepelnek sem a 27 pontos szóbeli tematikában, sem a mintavizsgán — ha ezekre is készülnünk kell, szólj, és hozzáadjuk külön témaként.
- `ValszámZH.pdf` — a 2024. májusi mintavizsga; minden kérdése be van azonosítva a megfelelő témánál ⭐-gal.
- `teszt_vizsga_1.md`, `vizsga_szamitasos_feladatok.md` — kiegészítő **számolós** gyakorlófeladatok (nem elmélet); ide csak hivatkozunk rájuk, ahol releváns.

## Következő lépés

Nézzük át együtt témánként — javasolom, hogy haladjunk sorban (1→27), és minden fájlnál mondd meg, ha valami nem világos vagy bővíteni/pontosítani kell.
