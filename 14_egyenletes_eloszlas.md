# 14. Egyenletes eloszlás

## Hol tartunk

A [12–13. témák](12_binomialis_eloszlas.md) után ez egy rövidebb, egyszerűbb téma: az "egyenletesség" fogalmát formalizáljuk, amit valójában már a [3. témában](03_valoszinusegek_osszefuggesei.md) (geometriai valószínűség) és a [9. témában](09_valoszinusegek_suruseg_fuggvenybol.md) (céltábla-példa) is implicit módon használtunk.

## Egyszerűen

Az "egyenletes eloszlás" azt jelenti: minden lehetséges érték (vagy minden egyenlő hosszúságú részintervallum) **egyformán valószínű** — nincs egyik felé sem "húzás". Ez a legegyszerűbb, "semmi extra információ nincs" eloszlás.

## Diszkrét egyenletes eloszlás

$\xi$ $n$ paraméterű ($n\ge1$, egész) diszkrét egyenletes eloszlású, ha lehetséges értékei $x_1,\dots,x_n$ valós számok, és
$$P(\xi=x_i)=\frac1n\qquad(i=1,\dots,n)$$

A várható érték ekkor egyszerűen a lehetséges értékek **számtani közepe**:
$$M(\xi)=\sum_{i=1}^n x_i\cdot\frac1n=\frac1n\sum_{i=1}^n x_i$$

*(Pl. a szabályos kockadobás — ld. [10–11. téma](10_varhato_ertek.md) — éppen egy $n=6$ paraméterű diszkrét egyenletes eloszlás: minden érték $1/6$ valószínűségű.)*

## Folytonos egyenletes eloszlás

$\xi$ **egyenletes eloszlású** az $(a,b)$ intervallumon, ha a sűrűségfüggvénye
$$f(x)=\begin{cases}\dfrac{1}{b-a},& a<x<b\\0,&\text{egyébként}\end{cases}$$

*(Ellenőrzés: $\int_a^b \frac{1}{b-a}\,\mathrm dx=1$ — a téglalap területe épp 1, hiszen alapja $(b-a)$, magassága $\frac{1}{b-a}$.)*

Az eloszlásfüggvény ebből integrálással:
$$F(x)=\begin{cases}0,&x\le a\\ \dfrac{x-a}{b-a},&a<x<b\\1,&x\ge b\end{cases}$$

## Kulcsképletek

$$M(\xi)=\frac{a+b}{2}\qquad D^2(\xi)=\frac{(b-a)^2}{12}\qquad D(\xi)=\frac{\sqrt3}{6}(b-a)$$

**A várható érték levezetése triviálisan adódik szimmetriából:** mivel $f$ konstans az $(a,b)$ intervallumon, a sűrűségfüggvény grafikonja egy téglalap — a súlypontja (= várható érték) pontosan a téglalap közepén, $\dfrac{a+b}2$-nél van. (Ez egyben a **medián** is, hiszen szimmetrikus eloszlásról van szó.)

**A szórásnégyzet levezetése** a Steiner-azonossággal ekvivalens, de közvetlenül is számolható:
$$D^2(\xi)=\int_a^b\left(x-\frac{a+b}2\right)^2\frac{1}{b-a}\,\mathrm dx=\frac{(b-a)^2}{12}$$

## Kidolgozott példa

A [3. témában](03_valoszinusegek_osszefuggesei.md) tárgyalt buszmegálló-példa: a várakozási idő egyenletes eloszlású a $(0,10)$ intervallumon (percben). Ekkor
$$M(\xi)=\frac{0+10}{2}=5\text{ perc},\qquad D(\xi)=\frac{\sqrt3}{6}\cdot10\approx2{,}89\text{ perc}$$

Tehát átlagosan 5 percet várunk, és ez az érték tipikusan kb. $\pm2{,}89$ percet ingadozik.

## Gyakori hibák

- Ne keverd össze a diszkrét és folytonos egyenletes eloszlás képleteit — a diszkrétnél véges sok, konkrét érték van ($P(\xi=x_i)=1/n$), a folytonosnál egy teljes intervallum ($f(x)=1/(b-a)$).
- A szórásnégyzet képletében a **12**-es osztó könnyen elfelejtődik (sokan csak a $(b-a)^2$-et írják) — érdemes memorizálni, mert gyors "sanity check"-ként is jó: minél hosszabb az intervallum, annál nagyobb a szórás, ez stimmel a képlettel.

## Ellenőrizd magad

1. Miért pont az intervallum felezőpontja a várható érték egyenletes eloszlásnál?
2. Számítsd ki $D^2(\xi)$-et egy $(0,1)$-en egyenletes eloszlású változóra!
3. Mi a kapcsolat a diszkrét egyenletes eloszlás és a klasszikus valószínűség ([3. téma](03_valoszinusegek_osszefuggesei.md)) között?

---
**Előző téma:** [← 13. Poisson-eloszlás](13_poisson_eloszlas.md) · **Következő téma:** [15. Normális eloszlás →](15_normalis_eloszlas.md)
