# 24. ⭐ Becsléselmélet; a "jó" becslés kritériumai

## Hol tartunk

A [23. témában](23_empirikus_szorasnegyzet.md) láttuk, hogy ugyanarra a paraméterre **kétféle** becslés is adható ($S_n^2$ és $S_n^{*2}$), és ezek **nem egyformán jók**. Itt mondjuk ki általánosan, pontosan mit is jelent, hogy egy becslés "jó" — ez a mérce, amivel a [25–27. témákban](25_torzitatlan_becslesek.md) minden konkrét becslést minősíteni fogunk.

## Egyszerűen

Egy ismeretlen paramétert sokféleképpen "becsülhetünk" ugyanabból a mintából — pl. a várható értéket becsülhetnénk a mintaközéppel, de akár (kevésbé okosan) csak az első mintaelemmel, vagy a minta minimumával és maximumával is. Ahhoz, hogy eldöntsük, melyik a jó becslés, négy tulajdonságot vizsgálunk: hova "céloz" átlagosan a becslés, mennyire szóródik, mi történik, ha egyre nagyobb mintát veszünk, és mennyi hasznos információt használ ki a mintából.

## Alapprobléma

$\xi$ sűrűségfüggvénye $f(x;a)$, ahol $a$ ismeretlen paraméter. Az $n$ elemű mintából becsülni kell $a$-t: képezünk egy
$$\alpha_n=\alpha_n(\xi_1,\dots,\xi_n)$$
statisztikát, és ennek értékét tekintjük $a$ közelítő értékének.

**⚠️ A legfontosabb fogalmi tisztázás:** az $a$ paraméter **egy rögzített szám** (az ismeretlen valóság), a becslés ($\alpha_n$) viszont **valószínűségi változó**! Nem $a$ valódi értékét számoljuk ki, hanem egy véletlentől (a konkrét mintától) függő számot — ezért kell vizsgálni, mennyire "jellemzi jól" $\alpha_n$ az $a$-t.

## ⭐ A jó becsléssel szemben támasztott 4 követelmény (sorolja fel!)

> 1. **Torzítatlanság.** Először megköveteljük, hogy az $\alpha_n$ statisztikának a várható értéke megegyezzék a becsült paraméterrel, azaz $M(\alpha_n)=a$ legyen. Az ilyen becslést torzítatlan becslésnek nevezzük. *(Részletesen: [25. téma](25_torzitatlan_becslesek.md).)*
> 2. **Hatásosság (effektivitás).** Ugyanazt az elméleti paramétert a mintából általában többféle módon becsülhetjük. Két különböző becslés (statisztikai függvény) közül azt tekintjük hatásosabbnak (hatékonyabbnak), amelyiknek kisebb a szórása.
> 3. **Konzisztencia.** A jó becsléstől megköveteljük, hogy a minta elemszámának növelésével $\alpha_n$ sztochasztikusan konvergáljon az $a$ paraméterhez. Ezen azt értjük, hogy tetszőleges $\varepsilon>0$ megadása esetén
> $$\lim_{n\to\infty}P(|\alpha_n-a|>\varepsilon)=0$$
> legyen. *(Részletesen: [26. téma](26_konzisztens_becslesek.md).)*
> 4. **Elégségesség.** Végül arra törekszünk, hogy $\alpha_n$ statisztika a mintában rejlő minden információt magában foglaljon az $a$ paraméterre vonatkozólag. Az ilyen statisztikát elégséges statisztikának nevezzük.

**Szemléletes kép (céltábla-hasonlat):** gondolj a sok ismételt becslésre úgy, mint lövésekre egy céltáblán, ahol a tábla közepe a valódi $a$ érték.
- A **torzítatlanság** azt jelenti, hogy a lövések "súlypontja" pontosan a célponton van (nincs szisztematikus elcsúszás egyik irányba sem).
- A **hatásosság** azt jelenti, hogy a lövések szorosan együtt vannak (kis szórás) — nem szétszórva.

Lehet valaki torzítatlan, de pontatlan (a súlypont jó, de a lövések szétszórva), vagy torzított, de "szoros" (a lövések szorosan együtt vannak, de nem a célponton) — egyik sem ideális. A jó becslés mindkét tulajdonságot teljesíti: torzítatlan **és** kis szórású.

## Miért pont ez a négy kritérium?

- Torzítatlanság és hatásosság egy **adott** $n$ mellett (rögzített mintanagyság esetén) minősíti a becslést.
- Konzisztencia azt vizsgálja, mi történik, ha **egyre nagyobb** mintát vennénk — egy jó becslésnek "egyre jobbá" kell válnia.
- Elégségesség azt kérdezi, kihasználtuk-e **a teljes** mintában rejlő információt, vagy "pazaroltunk" (pl. ha csak a minta első elemét használnánk becslésként, az torzítatlan lehetne, de biztosan nem elégséges — hiszen a többi mintaelemet figyelmen kívül hagyja).

## Gyakori hibák

- A ZH mind a **4** kritériumot kéri felsorolni (nem elég csak torzítatlanságot és konzisztenciát mondani) — érdemes egy mnemotechnikai sorrendet rögzíteni: **T**orzítatlanság, **H**atásosság, **K**onzisztencia, **E**légségesség.
- Ne keverd össze a torzítatlanságot ("a becslés várható értéke $a$") a konzisztenciával ("nagy mintával *sztochasztikusan* közel kerül $a$-hoz") — ez a két, teljesen különböző típusú garancia gyakran összemosódik.

## Ellenőrizd magad

1. Sorold fel a "jó" becslés 4 kritériumát, és mindegyikhez mondj egy-egy mondatos magyarázatot!
2. Mi a különbség torzítatlanság és konzisztencia között?
3. Miért nem lenne jó becslés a várható értékre, ha csak a minta első elemét ($\xi_1$) használnánk?

---
**Előző téma:** [← 23. Empirikus szórásnégyzet](23_empirikus_szorasnegyzet.md) · **Következő téma:** [25. Torzítatlan becslések →](25_torzitatlan_becslesek.md)
