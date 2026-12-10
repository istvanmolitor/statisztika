# 26. Konzisztens becslések

## Hol tartunk

A [25. témában](25_torzitatlan_becslesek.md) a torzítatlanságot (egy adott $n$-re vonatkozó tulajdonság) tárgyaltuk. Most a [24. téma](24_jo_becsles_kriteriumai.md) harmadik kritériumát dolgozzuk ki: mi történik a becsléssel, ha a mintát **egyre nagyobbra** növeljük? Ez a kapcsolat a Csebisev-egyenlőtlenséghez ([17. téma](17_csebisev_egyenlotlenseg.md)) és a nagy számok törvényéhez ([18. téma](18_nagy_szamok_torvenyei.md)) vezet vissza.

## Egyszerűen

Egy becslés konzisztens, ha egyre nagyobb mintával egyre biztosabban egyre közelebb kerülünk a valódi értékhez. Ez egy "legalább ne romoljon a helyzet, ha több adatunk van" típusú elvárás — és minden értelmes becslési eljárástól ezt is elvárjuk, nem csak a torzítatlanságot.

## Definíció

Az $\alpha_1,\alpha_2,\dots,\alpha_n,\dots$ becsléssorozat az $a$ paraméter **konzisztens** becslése, ha sztochasztikusan konvergál $a$-hoz, azaz bármely tetszőlegesen kicsi $\varepsilon>0$ számra
$$\lim_{n\to\infty}P(|\alpha_n-a|>\varepsilon)=0$$

## ⭐ Elégséges feltétel a konzisztenciára

> **Tétel.** Ha $\alpha_n$ torzítatlan becslése $a$-nak, és $\lim_{n\to\infty}D^2(\alpha_n)=0$, akkor $\alpha_n$ konzisztens.

**Bizonyítás.** Csebisev-egyenlőtlenséggel (ld. [17. téma](17_csebisev_egyenlotlenseg.md)), felhasználva, hogy $\alpha_n$ torzítatlan ($M(\alpha_n)=a$):
$$P(|\alpha_n-a|>\varepsilon)=P\big(|\alpha_n-M(\alpha_n)|>\varepsilon\big)\le\frac{D^2(\alpha_n)}{\varepsilon^2}\xrightarrow[n\to\infty]{}0\qquad\blacksquare$$

**Ez egy nagyon praktikus "recept":** ha egy becslésről már tudod, hogy torzítatlan, elég ellenőrizni, hogy a szórásnégyzete $0$-hoz tart-e $n\to\infty$ esetén — ez önmagában elegendő a konzisztenciához.

## Példák

- **A mintaközép** ($\bar\xi$) konzisztens: torzítatlan ($M(\bar\xi)=m$, ld. [22. téma](22_statisztikai_fuggveny_mintakozep.md)), és $D^2(\bar\xi)=\sigma^2/n\to0$.
- **A relatív gyakoriság** ($k/n$) konzisztens egy $A$ esemény $p$ valószínűségének becslésére: torzítatlan, és $D^2(k/n)=pq/n\to0$.

## Fontos tudnivaló — a feltétel csak elégséges, nem szükséges

A fenti tétel egy **elégséges** (de nem szükséges) feltétel: léteznek konzisztens becslések, amik **nem** torzítatlanok (pl. egy aszimptotikusan torzítatlan, de véges $n$-re torzított becslés is lehet konzisztens, ha a torzítás és a szórás együtt $0$-hoz tartanak). A gyakorlatban viszont a legtöbb "természetes" becslésnél (mintaközép, relatív gyakoriság, korrigált empirikus szórásnégyzet) ez az egyszerű "torzítatlan + szórás $\to0$" út a legkönnyebb módja a konzisztencia igazolásának.

## Gyakori hibák

- A konzisztencia **sztochasztikus konvergenciáról** szól (valószínűségi, nem pontonkénti vagy "biztos" konvergencia) — a definícióban szereplő $P(|\alpha_n-a|>\varepsilon)\to0$ azt jelenti, hogy a *nagy eltérés valószínűsége* tűnik el, nem azt, hogy $\alpha_n$ minden egyes kísérletben pontosan $a$-hoz tartana.
- Ne feledd a bizonyítás kulcslépését: a Csebisev-egyenlőtlenség **csak akkor** alkalmazható közvetlenül ebben a formában, ha $\alpha_n$ torzítatlan (hiszen $M(\alpha_n)=a$ kell ahhoz, hogy $|\alpha_n-a|=|\alpha_n-M(\alpha_n)|$ legyen).

## Ellenőrizd magad

1. Definiáld a konzisztens becslést!
2. Vezesd le a Csebisev-egyenlőtlenségből, miért konzisztens egy torzítatlan, $0$-hoz tartó szórásnégyzetű becslés!
3. Miért konzisztens a relatív gyakoriság ($k/n$) egy esemény valószínűségének becslésére?

---
**Előző téma:** [← 25. Torzítatlan becslések](25_torzitatlan_becslesek.md) · **Következő téma:** [27. Maximum likelihood módszer →](27_maximum_likelihood_modszer.md)
