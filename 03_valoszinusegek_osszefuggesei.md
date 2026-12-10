# 3. Valószínűségek közti összefüggések, klasszikus és geometriai valószínűség

## Hol tartunk

A [2. témában](02_relativ_gyakorisag_kolmogorov_axiomak.md) lefektettük az axiómákat. Most ezekből **levezetünk** néhány nagyon gyakran használt tételt, majd megnézzük a valószínűség két legkonkrétabb kiszámítási módját: amikor véges sok egyformán valószínű eset van (klasszikus), illetve amikor egy geometriai tartományon egyenletesen "landolunk" (geometriai).

## Egyszerűen

Ha tudod két esemény külön-külön esélyét, hogyan számolod ki "vagy az egyik, vagy a másik" esélyét? Ha nem fednék át egymást, egyszerűen összeadnád. De ha átfednek (van közös rész), az átfedést egyszer *túl sokszor* számolnád be, ha csak összeadnál — ezért azt egyszer vissza kell vonni. Ez a logika minden ide tartozó tételben visszaköszön.

## ⭐ Alaptételek (mind az axiómákból következnek)

- **Komplementer valószínűsége:** $P(\bar A)=1-P(A)$
  *(Mert $A+\bar A=\Omega$ és $A\bar A=\emptyset$, így a 3. axióma szerint $P(A)+P(\bar A)=P(\Omega)=1$.)*
- **Lehetetlen esemény:** $P(\emptyset)=0$ *(mert $\emptyset=\bar\Omega$)*.
- **Teljes eseményrendszerre:** $P(A_1)+P(A_2)+\dots=1$ *(hiszen összegük $\Omega$, és páronként kizáróak)*.
- **Monotonitás:** ha $A\subseteq B$, akkor $P(A)\le P(B)$.
- **Két esemény különbsége:** $P(B-A)=P(B)-P(AB)$, és ha $A\subseteq B$: $P(B-A)=P(B)-P(A)$.
- **⭐ Két esemény uniója (a legfontosabb a sorból):**
$$P(A+B)=P(A)+P(B)-P(AB)$$
*Miért igaz? $A+B=A+(B-A)$, és ez a két tag kizáró, tehát $P(A+B)=P(A)+P(B-A)=P(A)+P(B)-P(AB)$.*

**Ez a "ne számold duplán a közös részt" elv** — pontosan úgy, mint amikor két véges halmaz uniójának elemszámát számolod: $|A\cup B|=|A|+|B|-|A\cap B|$.

## Klasszikus valószínűség (Laplace-képlet)

Ha véges sok, **egyformán valószínű** elemi esemény van ($n$ darab), és az $A$ esemény ezek közül $k$-ból áll:
$$P(A)=\frac{\text{kedvező esetek száma}}{\text{összes eset száma}}=\frac{k}{n}$$

**Kidolgozott példa.** Egy 20 db-os tételben 5 selejtes termék van; kiválasztunk (visszatevés nélkül) 6 darabot. Mennyi az esélye, hogy pontosan 2 selejtes van közöttük?

Az összes lehetséges 6-elemű kiválasztás száma $\binom{20}{6}$ — ez az $|\Omega|$. A kedvező esetek: 2-t a selejtesek közül ($\binom{5}{2}$-féleképp) és 4-et a jók közül ($\binom{15}{4}$-féleképp) választunk:
$$P(A)=\frac{\binom{5}{2}\binom{15}{4}}{\binom{20}{6}}\approx 0{,}35$$

Tehát kb. **35%** eséllyel esik pontosan 2 selejtes a mintába. *(Ez a séma — "visszatevés nélküli kiválasztás, hány kedvező van köztük" — a **hipergeometrikus eloszlás** mögötti gondolat is, ha részletesebben a $k$ lehetséges értékei szerint bontjuk fel.)*

## Geometriai valószínűség

Ha az elemi események száma **végtelen**, de egy geometriai tartományon (szakasz, terület, térfogat) **egyenletesen** oszlanak el, akkor a klasszikus képlet arányokra cserélődik:
$$P(A)=\frac{\text{a kedvező tartomány mértéke}}{\text{a teljes tartomány mértéke}}$$

**Kidolgozott példa — buszmegálló.** Egy buszjáratra 10 percenként érkeznek a buszok, a menetrendet nem ismerjük, ezért véletlenszerűen érkezünk a megállóhoz. Mi a valószínűsége, hogy legfeljebb 3 percet kell várnunk?

Az érkezésünk egyenletesen eshet a $[0,10]$ intervallum bármely pontjára (percben mérve a következő buszig hátralevő idő), tehát a "legfeljebb 3 percet várunk" esemény a $[7,10]$ intervallumnak felel meg (ha $7$ és $10$ perc közt érkezünk, a következő buszig már csak legfeljebb 3 perc van hátra):
$$P(A)=\frac{3}{10}=0{,}3$$

**Kidolgozott példa — céltábla.** $R$ sugarú céltáblára lövünk, a becsapódás egyenletesen oszlik el a táblán (terület-arányosan). Egy $r$ sugarú, középpontos körbe találat esélye:
$$P(A)=\frac{r^2\pi}{R^2\pi}=\frac{r^2}{R^2}$$

*(Ezt a példát a [9. témánál](09_valoszinusegek_suruseg_fuggvenybol.md) folytatjuk: ebből vezetjük majd le a találati távolság eloszlás- és sűrűségfüggvényét.)*

## Gyakori hibák

- $P(A+B)=P(A)+P(B)$ **csak akkor** igaz, ha $A$ és $B$ kizáróak! Általános esetben mindig le kell vonni $P(AB)$-t.
- Geometriai valószínűségnél a kulcsfeltétel az **egyenletesség** — ha a pontok nem egyenletesen oszlanak el a tartományon (pl. a céltábla közepe felé sűrűbben találnánk), a terület-arány képlet nem alkalmazható.

## Ellenőrizd magad

1. Vezesd le $P(A+B)=P(A)+P(B)-P(AB)$ képletet a $P(B-A)=P(B)-P(AB)$ azonosságból kiindulva!
2. Mikor használsz klasszikus és mikor geometriai valószínűséget — mi dönti el?
3. A buszmegálló-példában mi lenne a valószínűsége annak, hogy 2 és 5 perc között kell várni?

---
**Előző téma:** [← 2. Kolmogorov-axiómák](02_relativ_gyakorisag_kolmogorov_axiomak.md) · **Következő téma:** [4. Feltételes valószínűség, függetlenség →](04_feltetes_valoszinuseg_fuggetlenseg.md)
