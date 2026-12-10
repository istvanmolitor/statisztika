# 11. ⭐ Szórás és szórásnégyzet

## Hol tartunk

A [10. témában](10_varhato_ertek.md) megállapítottuk, hol van az eloszlás "súlypontja". Most azt mérjük meg, **mennyire szóródnak** az értékek e köré a pont köré. Ez a fogalom alapozza meg közvetlenül a [17. témát](17_csebisev_egyenlotlenseg.md) (Csebisev-egyenlőtlenség) és végig kulcsszerepet játszik a statisztikai részben (23. téma).

## Egyszerűen

Két eloszlásnak lehet ugyanaz a várható értéke, mégis teljesen másképp "viselkedhetnek": az egyik értékei szorosan a várható érték körül csoportosulnak, a másiké messze szóródnak. A szórás ezt a "mennyire messze szóródnak" tulajdonságot méri egyetlen számmal.

**Miért nem egyszerűen az eltérések átlagát nézzük?** Mert az eltérések ($\xi-M(\xi)$) néha pozitívak, néha negatívak, és ezek átlaga mindig **pontosan 0** lenne (hiszen $M(\xi-M(\xi))=M(\xi)-M(\xi)=0$) — ez semmilyen hasznos információt nem adna az ingadozás *mértékéről*. A megoldás: az eltérés **négyzetét** átlagoljuk (ez mindig pozitív, és a nagyobb eltéréseket jobban "bünteti"), ez a szórásnégyzet; ennek gyöke a szórás, ami már az eredeti mértékegységben értelmezhető ingadozás.

## Definíció

$$D^2(\xi)=M\big([\xi-M(\xi)]^2\big)\qquad D(\xi)=\sqrt{D^2(\xi)}$$

## ⭐ Számolási képlet (Steiner-azonosság)

A definíció szerinti képlet számoláshoz kényelmetlen (ki kell vonni a várható értéket minden értékből, négyzetre emelni, utána átlagolni). Van egy sokkal egyszerűbb, ekvivalens alak:
$$D^2(\xi)=M(\xi^2)-M^2(\xi)$$

**Miért igaz? (bizonyítás)** Legyen $m=M(\xi)$.
$$D^2(\xi)=M\big((\xi-m)^2\big)=M(\xi^2-2\xi m+m^2)$$
A várható érték linearitását (lásd [10. téma](10_varhato_ertek.md)) kihasználva, és felhasználva, hogy $m$ egy **konstans** (nem valószínűségi változó), tehát $M(2\xi m)=2m\,M(\xi)=2m\cdot m=2m^2$ és $M(m^2)=m^2$:
$$D^2(\xi)=M(\xi^2)-2m\cdot M(\xi)+m^2=M(\xi^2)-2m^2+m^2=M(\xi^2)-m^2 \qquad\blacksquare$$

Ez a gyakorlatban szinte mindig egyszerűbb út: elég $M(\xi^2)$-et és $M(\xi)$-et kiszámolni.

## Tulajdonságai

$$D(c)=0 \qquad D(c\xi)=|c|\,D(\xi) \qquad D^2(c\xi)=c^2D^2(\xi)$$
$$\text{ha }\xi,\eta\text{ függetlenek: } D^2(\xi+\eta)=D^2(\xi)+D^2(\eta)$$

## ⚠️ A legfontosabb figyelmeztetés

A **szórásokat nem adjuk össze**, csak a **szórásnégyzeteket** — és **csak akkor**, ha a változók **függetlenek**! Azaz $D(\xi+\eta)\ne D(\xi)+D(\eta)$ általában (még független esetben sem — csak a négyzetek adódnak össze). Ha az ingadozás mértékét (szórást) akarod, a négyzetek összegéből kell gyököt vonni: $D(\xi+\eta)=\sqrt{D^2(\xi)+D^2(\eta)}$ (független esetben).

## 📍 Kidolgozott példa — kockadobás szórása

$M(\xi)=3{,}5$ (lásd [10. téma](10_varhato_ertek.md)). Számoljuk ki $M(\xi^2)$-et:
$$M(\xi^2)=1^2\cdot\frac16+2^2\cdot\frac16+\dots+6^2\cdot\frac16=\frac{1+4+9+16+25+36}{6}=\frac{91}{6}\approx15{,}17$$
$$D^2(\xi)=M(\xi^2)-M^2(\xi)=15{,}17-3{,}5^2=15{,}17-12{,}25=2{,}92 \qquad D(\xi)\approx1{,}71$$

## 📍 Kidolgozott levezetés — céltábla szórása (ez pontosan a ZH egyik komplex kérdése!)

A [9. témában](09_valoszinusegek_suruseg_fuggvenybol.md) kapott $f(x)=\tfrac{2}{R^2}x$ sűrűségfüggvénnyel:
$$M(\xi^2)=\int_0^R x^2\cdot\frac{2}{R^2}x\,\mathrm dx=\frac{2}{R^2}\int_0^R x^3\,\mathrm dx=\frac{2}{R^2}\left[\frac{x^4}{4}\right]_0^R=\frac{2}{R^2}\cdot\frac{R^4}{4}=\frac{R^2}{2}$$

A [10. témából](10_varhato_ertek.md) $M(\xi)=\dfrac23R$, tehát $M^2(\xi)=\dfrac49R^2$. Steiner-azonossággal:
$$D^2(\xi)=M(\xi^2)-M^2(\xi)=\frac{R^2}{2}-\frac49R^2=\frac{9R^2-8R^2}{18}=\frac{R^2}{18}$$
$$D(\xi)=\sqrt{\frac{R^2}{18}}=\frac{R}{\sqrt{18}}=\frac{\sqrt2}{6}R\approx0{,}24R$$

**Tehát a találatok a középponttól átlagosan kb. $0{,}24R$-nyit ingadoznak.** *(Ez a levezetés szó szerint megegyezik a `ValszámZH.pdf` 2. komplex kérdésével — érdemes fejből, biztosan tudni.)*

## Ellenőrizd magad

1. Vezesd le a Steiner-azonosságot ($D^2(\xi)=M(\xi^2)-M^2(\xi)$) önállóan, a füzetedből eltakarva a fenti levezetést!
2. Miért nem adhatók össze a szórások, csak a szórásnégyzetek, és miért csak független változóknál?
3. Ha $D(\xi)=5$, mennyi $D(3\xi)$ és mennyi $D^2(3\xi)$?

---
**Előző téma:** [← 10. Várható érték](10_varhato_ertek.md) · **Következő téma:** [12. Binomiális eloszlás →](12_binomialis_eloszlas.md)
