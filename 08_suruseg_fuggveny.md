# 8. Sűrűségfüggvény, tulajdonságai, kapcsolata az eloszlásfüggvénnyel

## Hol tartunk

A [7. témában](07_eloszlasfuggveny.md) láttuk, hogy folytonos valószínűségi változóknál $F$ nem lépcsős, hanem "sima" (folytonos) függvény. Most megadjuk azt az eszközt, amivel folytonos változóknál a legtöbb számolás ténylegesen történik: a sűrűségfüggvényt. Ez közvetlenül előkészíti a [9. témát](09_valoszinusegek_suruseg_fuggvenybol.md) (valószínűségek kiszámítása belőle) és a [10–11. témákat](10_varhato_ertek.md) (várható érték, szórás).

## Egyszerűen

Gondolj az eloszlásfüggvényre úgy, mint egy "görbe alatti területre": a sűrűségfüggvény az a görbe, aminek a területe (integrálja) adja $F$-et. Önmagában a sűrűségfüggvény **egy pontban felvett értéke nem valószínűség** — csak akkor nyer "valószínűség" jelentést, ha egy intervallum fölötti **területét** (integrálját) nézzük. Ez az a pont, amin a legtöbben elcsúsznak — érdemes jól rögzíteni.

## Definíció

$\xi$ (és eloszlása) **folytonos**, ha van olyan $f\ge0$ függvény (**sűrűségfüggvény**), hogy
$$F(x)=\int_{-\infty}^x f(t)\,\mathrm dt\qquad\forall x\in\mathbb R$$

**Kulcskapcsolat** (ahol $F$ deriválható):
$$F(x)=\int_{-\infty}^x f \quad\Longleftrightarrow\quad f=F'$$

## A sűrűségfüggvény 2 tulajdonsága

> 1. $f(x)\ge0$ minden $x$-re *(mert $F$ monoton nő, és $f$ a deriváltja ott, ahol $F$ deriválható)*.
> 2. $\displaystyle\int_{-\infty}^{+\infty}f(x)\,\mathrm dx=1$ — a görbe alatti **teljes terület 1** *(mert $F(+\infty)=1$)*.

## ⚠️ A legfontosabb figyelmeztetés

Az $F(x)$ **érték** mindig valószínűség (0 és 1 közötti szám). Az $f(x)$ sűrűségfüggvény-**érték** viszont **nem az**! Ezért simán lehet $f(x)>1$ is — ha a változó egy nagyon szűk intervallumban koncentrálódik, a sűrűség ott magas lehet, hiszen csak a *terület* kötött 1-re, nem az egyes pontbeli magasság. Valószínűséget kizárólag az $f$ görbe alatti **területe** (integrálja) ad, sosem egy önmagában vett $f(x)$-érték.

**Szemléletesen:** kis $\Delta x$-re
$$P(x\le\xi<x+\Delta x)\approx f(x)\,\Delta x$$
tehát $f(x)$ az "egységnyi hosszra jutó valószínűség" egy adott pont környékén — innen a "sűrűség" elnevezés (hasonlóan, mint a fizikai sűrűség "egységnyi térfogatra jutó tömeg").

## 📍 Kidolgozott példa — céltábla (folytatás a 7. témából)

A [7. témában](07_eloszlasfuggveny.md) kapott eloszlásfüggvény ($0<x\le R$ tartományon $F(x)=x^2/R^2$). Ott, ahol $F$ deriválható ($0<x<R$), a sűrűségfüggvény $f=F'$:
$$f(x)=\frac{2}{R^2}x\quad(0<x<R),\qquad f(x)=0\text{ egyébként.}$$

Fontos megjegyzés: az $x=0$ és $x=R$ pontokban $F$-nek **töréspontja** (nem differenciálható pontja) van, ott $f$ nincs értelmezve (de ez egyetlen pont, ami az integrálra nézve nem számít). Ellenőrizzük a 2. tulajdonságot:
$$\int_0^R \frac{2}{R^2}x\,\mathrm dx=\frac{2}{R^2}\left[\frac{x^2}{2}\right]_0^R=\frac{2}{R^2}\cdot\frac{R^2}{2}=1\ \checkmark$$

*(Ezt a sűrűségfüggvényt fogjuk használni a [9–11. témákban](09_valoszinusegek_suruseg_fuggvenybol.md) valószínűségek, várható érték és szórás kiszámítására — érdemes megjegyezni, mert többször visszatér.)*

## Gyakori hibák

- "$f(2)=1{,}5$, ez lehetetlen, hiszen a valószínűség max. 1" — **ez téves érvelés**, $f(x)$ nem valószínűség, nincs felülről korlátozva.
- $F$ és $f$ szerepének felcserélése: $F$-et helyettesítünk be egy képletbe, ahol $f$ kellene (vagy fordítva) — mindig nézd meg, integrálnod vagy deriválnod kell-e az adott lépésben.

## Ellenőrizd magad

1. Miért nem lehet $f(x)$ egy valószínűség, miközben $F(x)$ igen?
2. Ha egy $f$ sűrűségfüggvény egy nagyon keskeny $[0;0{,}01]$ intervallumon kívül mindenhol 0, hozzávetőleg mekkora lehet $f$ maximuma ezen az intervallumon (a 2. tulajdonság alapján)?
3. A céltábla-példában mekkora $f(R/2)$, és mit jelent ez a szám (mihez képest "sűrűség")?

---
**Előző téma:** [← 7. Eloszlásfüggvény](07_eloszlasfuggveny.md) · **Következő téma:** [9. Valószínűségek kiszámítása a sűrűségfüggvényből →](09_valoszinusegek_suruseg_fuggvenybol.md)
