# 9. Valószínűségek kiszámítása a sűrűségfüggvény segítségével

## Hol tartunk

A [8. témában](08_suruseg_fuggveny.md) megértettük, hogy $f$ önmagában nem valószínűség, csak a területe az. Most ezt alkalmazzuk: megadjuk, hogyan számolunk ki **bármilyen** valószínűséget $f$-ből integrálással. Ez az az eszköztár, amit a [10–11. témákban](10_varhato_ertek.md) (várható érték, szórás) közvetlenül újra fel fogunk használni.

## Kulcsképletek

$$P(\xi<a)=\int_{-\infty}^a f \qquad P(\xi>a)=\int_a^{+\infty} f \qquad P(a\le\xi<b)=\int_a^b f$$

Ez utóbbi a Newton–Leibniz-tétel alapján is adódik: $P(a\le\xi<b)=F(b)-F(a)=\int_a^b f$.

## ⭐ Fontos következmény: egyetlen pont valószínűsége mindig 0

Folytonos esetben $P(\xi=a)=0$ minden $a$-ra, mert $F$ folytonos (nincs ugrása). Ebből következik, hogy a határok zártsága/nyíltsága **mindegy**:
$$P(a<\xi<b)=P(a\le\xi<b)=P(a<\xi\le b)=P(a\le\xi\le b)$$

*(Ez éles ellentétben áll a diszkrét esettel — ott egy adott érték valószínűsége épp a kulcsmennyiség, lásd [7. téma](07_eloszlasfuggveny.md).)*

## 📍 Kidolgozott példa — céltábla, körgyűrűbe esés

Folytatva a [8. témában](08_suruseg_fuggveny.md) kapott $f(x)=\dfrac{2}{R^2}x$ ($0<x<R$) sűrűségfüggvényt: mennyi az esélye, hogy a találat az $r_1$ és $r_2$ sugarú ($0<r_1<r_2<R$), a céltáblával koncentrikus körök közötti **körgyűrűbe** esik?

$$P(r_1\le\xi\le r_2)=\int_{r_1}^{r_2}\frac{2}{R^2}x\,\mathrm dx=\frac{1}{R^2}\Big[x^2\Big]_{r_1}^{r_2}=\frac{r_2^2-r_1^2}{R^2}$$

**Ellenőrzés geometriai valószínűséggel:** a körgyűrű területe $r_2^2\pi-r_1^2\pi$, a teljes tábla területe $R^2\pi$, az arányuk pontosan $\dfrac{r_2^2-r_1^2}{R^2}$ — egyezik! Ez megerősíti, hogy a sűrűségfüggvényes és a geometriai valószínűséges számolás ugyanazt az eredményt kell, hogy adja (hiszen ugyanazt az eloszlást írják le két különböző úton).

## Lokális közelítés — mit "mond" valójában $f(x)$?

Kis $\Delta x>0$-ra:
$$P(x\le\xi<x+\Delta x)=\int_x^{x+\Delta x}f(t)\,\mathrm dt\approx f(x)\,\Delta x$$

Ez a közelítés az, ami megadja $f(x)$ gyakorlati jelentését: "egy $x$ körüli egységnyi szélességű sávba esés valószínűsége, osztva a sáv szélességével" — azaz valóban **sűrűség**.

## Gyakori hibák

- Ne feledd, hogy $P(\xi=a)=0$ folytonos esetben **nem azt jelenti, hogy $a$ lehetetlen érték** — csak azt, hogy egyetlen pontos értéknek nulla a valószínűsége egy kontinuum fölött (pont ugyanúgy, ahogy egy véletlen valós szám pontosan $\pi$ értékű is nulla eséllyel lesz).
- Integrálási határok elcserélése vagy a sűrűségfüggvény "darabolt" (szakaszonként definiált) jellegének figyelmen kívül hagyása — mindig nézd meg, hogy az integrálási tartomány mely részén mit ér $f$ (pl. a céltábla-példában $f=0$, ha $x\le0$ vagy $x\ge R$).

## Ellenőrizd magad

1. Miért nem mond ellent a $P(\xi=a)=0$ tény annak, hogy $\xi$ ténylegesen felvesz valamilyen konkrét értéket minden kísérletben?
2. A céltábla-példában számítsd ki $P(\xi\le R/2)$-t, és ellenőrizd geometriai valószínűséggel is!
3. Mit jelent, ha egy adott pontban $f(x)$ nagyobb, mint egy másik pontban — mire következtethetsz a találatok eloszlásáról?

---
**Előző téma:** [← 8. Sűrűségfüggvény](08_suruseg_fuggveny.md) · **Következő téma:** [10. Várható érték →](10_varhato_ertek.md)
