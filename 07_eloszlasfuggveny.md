# 7. ⭐ Eloszlásfüggvény és tulajdonságai

## Hol tartunk

A [6. témában](06_valoszinusegi_valtozo.md) bevezettük a valószínűségi változót. Most megadjuk azt az **egységes eszközt**, amivel *bármilyen* valószínűségi változó (diszkrét vagy folytonos) viselkedését le tudjuk írni — ez az eloszlásfüggvény. Minden, ami ezután jön (sűrűségfüggvény, várható érték, nevezetes eloszlások), ebből indul ki.

## Egyszerűen

Az eloszlásfüggvény egyetlen kérdésre válaszol minden $x$ valós számra: **"mekkora a valószínűsége, hogy a változó $x$-nél kisebb értéket vesz fel?"** Ha ezt minden $x$-re tudod, akkor tulajdonképp mindent tudsz a változó eloszlásáról — bármilyen intervallumba esés valószínűségét ki tudod belőle számolni.

## Definíció

A $\xi$ valószínűségi változó **eloszlásfüggvénye** minden valós $x$-hez hozzárendeli annak valószínűségét, hogy $\xi$ $x$-nél **kisebb** értéket vesz fel:
$$F(x)=P(\xi<x),\qquad\forall x\in\mathbb R$$

## ⭐ Az eloszlásfüggvény 4 tulajdonsága (sorolja fel!)

> 1. **Értékkészlete** $[0,1]$: $0\le F(x)\le 1$ minden $x$-re (hiszen $F(x)$ maga egy valószínűség).
> 2. **Monoton nem csökkenő:** ha $a<b$, akkor $F(a)\le F(b)$.
> 3. **Balról folytonos** minden pontban: $\lim_{x\to a-0}F(x)=F(a)$. Ahol $\xi$ pozitív valószínűséggel vesz fel egy $a$ értéket, ott $F$-nek **ugrása** van, pontosan akkora, mint $P(\xi=a)$.
> 4. **Határértékei:** $\lim_{x\to-\infty}F(x)=0$ és $\lim_{x\to+\infty}F(x)=1$.

**Miért igaz a 2. (monotonitás)?** $\{\xi<b\}=\{\xi<a\}+\{a\le\xi<b\}$ két kizáró esemény összege ($a<b$ esetén), így az additivitás miatt $F(b)=F(a)+P(a\le\xi<b)\ge F(a)$, hiszen egy valószínűség sosem negatív.

## Valószínűségek kiszámítása $F$-ből (kulcsképletek)

$$P(\xi<a)=F(a) \qquad P(\xi\ge a)=1-F(a) \qquad P(a\le\xi<b)=F(b)-F(a)$$

## 📍 Kidolgozott példa — diszkrét eloszlásfüggvény

Négy egymás után vizsgált készülék közül mindegyik egymástól függetlenül $0{,}8$ valószínűséggel felel meg a minőségi követelménynek. Legyen $\xi$ a megvizsgált (de nem feltétlenül megfelelő) készülékek száma, amíg... — itt egy egyszerűbb, gyakran előkerülő eset: legyen $\xi$ a 4 készülék közül a megfelelők száma. A lehetséges értékek $0,1,2,3,4$, és (a függetlenséget kihasználva):
$$p_0=P(\xi=0)=0{,}2^4=0{,}0016,\quad p_1=0{,}8\cdot0{,}2^3\cdot\binom41=0{,}0256$$
$$p_2=\binom42\cdot0{,}8^2\cdot0{,}2^2=0{,}1536,\quad p_3=\binom43\cdot0{,}8^3\cdot0{,}2=0{,}4096,\quad p_4=0{,}8^4=0{,}4096$$

*(Ez valójában egy $B(4;\ 0{,}8)$ binomiális eloszlás — bővebben lásd [12. téma](12_binomialis_eloszlas.md).)*

Az eloszlásfüggvény ebből **lépcsősfüggvényként** épül fel: minden lehetséges érték alatt $F$ az addigi valószínűségek összege, és minden $x_i$ helyen pontosan $p_i$-vel "ugrik":
$$F(x)=\sum_{x_i<x}p_i$$

Azaz: $F(x)=0$, ha $x\le0$; $F(x)=0{,}0016$, ha $0<x\le1$; $F(x)=0{,}0272$, ha $1<x\le2$; és így tovább, míg $F(x)=1$, ha $x>4$. A lépcsők magassága éppen az adott érték valószínűsége — ez illusztrálja a **3. tulajdonságot**: diszkrét változónál az eloszlásfüggvény szakaszonként állandó, és minden lehetséges értéknél ugrik.

## 📍 Kidolgozott példa — folytonos eloszlásfüggvény (céltábla)

A [3. témában](03_valoszinusegek_osszefuggesei.md) bevezetett céltábla-példában ($R$ sugarú tábla, $\xi$ = a találat távolsága a középponttól, geometriai valószínűség):
$$F(x)=P(\xi<x)=\begin{cases}0,&x\le0\\ \dfrac{x^2}{R^2},&0<x\le R\\ 1,&x>R\end{cases}$$

Itt $F$ **folytonos** függvény (nincs ugrása sehol) — ez jellemző a folytonos valószínűségi változókra, és ez vezet át minket a [8. témára](08_suruseg_fuggveny.md) (sűrűségfüggvény), ahol ugyanezt a példát folytatjuk.

## Gyakori hibák

- $F(x)=P(\xi<x)$ **szigorú** egyenlőtlenséggel van definiálva! Ezért $P(\xi\ge a)=1-F(a)$ (nem $1-F(a^-)$), és $P(\xi=a)=F(a^+)-F(a)$ — folytonos eloszlásnál ez mindig 0, diszkrétnél az adott pont ugrásmérete.
- Ne feledd: $F$ minden valós $x$-re definiált, nemcsak a lehetséges értékekre — a lehetséges értékek közötti (vagy azokon kívüli) $x$-ekre is meg kell tudni mondani $F(x)$-et.

## Ellenőrizd magad

1. Miért balról folytonos az eloszlásfüggvény, és mi történik, ha $\xi$ pozitív valószínűséggel vesz fel egy adott $a$ értéket?
2. A fenti készülék-példában mennyi $P(\xi>2)$?
3. Rajzold fel (vázlatosan) a céltábla-példa $F(x)$ függvényének alakját!

---
**Előző téma:** [← 6. Valószínűségi változó](06_valoszinusegi_valtozo.md) · **Következő téma:** [8. Sűrűségfüggvény →](08_suruseg_fuggveny.md)
