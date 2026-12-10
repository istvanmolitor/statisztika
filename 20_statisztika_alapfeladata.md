# 20. A statisztika fogalma, feladata; a becsléselmélet fogalma

## Hol tartunk

Itt kezdődik a C) fejezet, a **matematikai statisztika**. Az A) és B) fejezetben (1–19. téma) mindig **ismertnek** tételeztük fel az eloszlást és paramétereit, és ebből számoltunk ki valószínűségeket. Most megfordítjuk az irányt: a mérési adatokból próbálunk következtetni az ismeretlen eloszlásra/paraméterekre. Ez az irányváltás az, ami miatt a statisztika "máshogy gondolkodik", mint a valószínűségszámítás — érdemes ezt a különbséget jól rögzíteni, mielőtt a technikai részletekbe (21–27. témák) belemennénk.

## Egyszerűen

A valószínűségszámításban úgy indulunk, hogy "tudjuk, a kocka szabályos ($p=1/6$ minden oldalra), mi az esélye, hogy X-et dobunk". A statisztikában fordítva: "nem tudjuk, szabályos-e a kocka — de van 1000 dobásunk eredménye, ebből mit mondhatunk a valódi $p$-kről?" A statisztika **adatokból indul ki**, és ezekből von le (bizonytalansággal terhelt) következtetéseket az ismeretlen valóságról.

## A két irány

- **Valószínűségszámítás:** ismerjük az eloszlást és paramétereit $\Rightarrow$ kiszámítjuk egy esemény valószínűségét.
- **Statisztika:** a paraméterek (sőt néha az eloszlás típusa is) ismeretlenek $\Rightarrow$ a mérési adatokból (mintából) következtetünk rájuk.

**A matematikai statisztika alapfeladata:** tapasztalati (megfigyelési, mérési) adatokból következtetni az események ismeretlen valószínűségeire, a valószínűségi változók ismeretlen eloszlásfüggvényeire vagy azok paramétereire.

**Miért nem tudjuk "egyszerűen kiszámolni" a paramétert?** A gyakorlatban a vizsgált jelenséget leíró paraméterek (pl. a selejtarány, egy alkatrész várható élettartama) jelentését ismerjük, de a *valódi értéküket* csak a mérési adatokból tudjuk megközelíteni. Ha újabb mintát vennénk, általában más számértéket kapnánk — ezért a paraméter **pontos** meghatározása helyett annak **becslésével** kell megelégednünk.

## Pontbecslés vs. intervallumbecslés

- **Pontbecslés:** az ismeretlen paraméterhez **egyetlen számot** rendelünk (pl. a mintaközepet, $\bar x$-et, a várható érték $m$ becsléseként).
- **Intervallumbecslés:** alsó és felső határt adunk, amely nagy biztonsággal (nagy valószínűséggel) tartalmazza az ismeretlen paramétert.

*(A 27 pontos tematika és a mintavizsga kizárólag pontbecslésekkel foglalkozik — az intervallumbecslés/konfidencia-intervallum a hivatalos tantárgyi tematika [`Adattudomány_valsz_stat_L_F_TTK_2627.pdf`] szerint a félév **későbbi** anyaga, de egyelőre nem szerepel sem a 27 pontos szóbeli tematikában, sem a mintavizsgán — ha ez is kell a ZH-ra, szólj, és ezt a részt is kidolgozzuk.)*

## A becsléselmélet

**A becsléselmélet** a becslések módszereivel, tulajdonságaival, megbízhatóságával foglalkozik. A kérdés, amit megválaszol: *adott egy ismeretlen $a$ paraméter, és egy $\alpha_n=\alpha_n(\xi_1,\dots,\xi_n)$ statisztika (a mintából számolt mennyiség) — mennyire "jó becslője" ez $a$-nak?* Ezt a kérdést a [22–27. témák](22_statisztikai_fuggveny_mintakozep.md) dolgozzák ki részletesen: mi a mintaközép, mi az empirikus szórásnégyzet, milyen kritériumoknak kell megfelelnie egy "jó" becslésnek, és hogyan lehet konkrétan becslést konstruálni (maximum likelihood módszer).

## A matematikai statisztika másik nagy területe (kitekintés)

A becsléselmélet mellett a statisztika másik klasszikus fejezete a **hipotézisvizsgálat**: egy valószínűségi változó eloszlására vagy tulajdonságára vonatkozó feltevést (statisztikai hipotézist) fogalmazunk meg, majd mérési adatok alapján eldöntjük, elfogadjuk-e vagy elvetjük. *(Ez — a hivatalos tantárgyi tematika szerint — szintén a félév része, de a 27 pontos szóbeli tematikában és a mintavizsgán nem szerepel; ha kell, külön témaként pótoljuk.)*

## Gyakori hibák

- Ne keverd össze: a paraméter (pl. $m$, a valódi várható érték) **egy rögzített, ismeretlen szám** — a belőle készített becslés (pl. $\bar x$) viszont **a mintától függő, véletlen** mennyiség. Ez a különbségtétel válik élesen fontossá a [24. témánál](24_jo_becsles_kriteriumai.md) (a "jó" becslés kritériumai).
- A statisztika **nem** ad 100%-os bizonyosságot — mindig csak véges mintából dolgozik, ezért minden következtetéshez hozzátartozik valamilyen bizonytalanság (ezt méri pl. a becslés szórása, vagy egy intervallumbecslés megbízhatósági szintje).

## Ellenőrizd magad

1. Fogalmazd meg saját szavaiddal, mi a különbség a valószínűségszámítás és a statisztika "gondolkodásmódja" között!
2. Mi a különbség pontbecslés és intervallumbecslés között?
3. Miért nem lehet egy paramétert "pontosan kiszámolni" egy véges mintából?

---
**Előző téma:** [← 19. Centrális határeloszlás-tétel](19_centralis_hataroszlas_tetel.md) · **Következő téma:** [21. Tapasztalati eloszlásfüggvény →](21_tapasztalati_eloszlasfuggveny.md)
