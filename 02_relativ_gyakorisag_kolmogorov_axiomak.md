# 2. Relatív gyakoriság, a valószínűség tulajdonságai, Kolmogorov-axiómák ⭐

## Hol tartunk

Az [1. témában](01_veletlen_kiserlet_esemenyter.md) megállapodtunk a nyelvben (esemény, eseménytér). Most jön a kérdés: **mi az a szám**, amivel egy esemény "esélyét" mérjük? Ez a valószínűség fogalma — és ennek a ZH-n szó szerint kimondandó, axiomatikus definíciója.

## Egyszerűen

Dobj fel egy pénzérmét 20-szor, és minden dobás után számítsd ki, hány százalékban jött eddig fej. Az arány eleinte ugrál, de ahogy egyre többször dobsz, egyre inkább egy szám (itt: 0,5) körül fog ingadozni, és egyre kevésbé fog attól eltávolodni. Ez a megfigyelés — hogy a relatív gyakoriság **stabilizálódik** — a valószínűség szemléletes tartalma. Kolmogorov ebből az intuícióból csinált szigorú matematikai definíciót: nem azt mondja meg, *miért* stabilizálódik, hanem lefekteti, milyen **tulajdonságokkal** kell rendelkeznie annak a számnak, amit valószínűségnek hívunk.

## Relatív gyakoriság

- **Gyakoriság:** ha a kísérletet $n$-szer megismételjük, és $A$ ebből $k_A$-szor következik be, akkor $k_A$ az $A$ gyakorisága.
- **Relatív gyakoriság:** $f_n(A)=\dfrac{k_A}{n}$.

**Példa:** 100 dobásból egy szabálytalan érmén 7-szer jött fej egy adott 100-as sorozatban lévő 10-ből kiválasztva (vagy egyszerűbben: $n=100$, $k_A=7$ esetén $f_n(A)=0{,}07$). Minél nagyobb $n$, annál inkább "beáll" egy érték körül $f_n(A)$ — ez a **valószínűség** szemléletes tartalma.

Mivel $0\le k_A\le n$, nyilvánvaló, hogy
$$0\le f_n(A)\le 1, \qquad f_\Omega(n)=1 \text{ (a biztos esemény mindig bekövetkezik)}$$

és ha $A,B$ kizáró események, a gyakoriságaik összeadódnak: $k_{A+B}=k_A+k_B$, tehát $f_n(A+B)=f_n(A)+f_n(B)$.

**Ez pontosan az a három tulajdonság, amit Kolmogorov a valószínűség axiómáivá emelt** — csak már nem a véges mintára, hanem az elméleti határértékre kimondva.

## ⭐ Kolmogorov-axiómák (mondja ki pontosan!)

> 1. **(Nemnegativitás)** Minden $A$ eseményhez tartozik egy $P(A)$ valós szám, és $0\le P(A)\le 1$.
> 2. **(Normáltság)** A biztos esemény valószínűsége 1: $P(\Omega)=1$.
> 3. **($\sigma$-additivitás)** Ha $A_1,A_2,\dots$ páronként kizáró események ($A_iA_j=\emptyset$, ha $i\ne j$), akkor
> $$P(A_1+A_2+\dots+A_n+\dots)=P(A_1)+P(A_2)+\dots+P(A_n)+\dots$$

Ez a három axióma a valószínűség **matematikai definíciója** — nem kell (és nem is lehet) "bebizonyítani" őket, ez a kiindulópont. Minden további tétel (a komplementer valószínűsége, az unió valószínűsége, stb.) ezekből az axiómákból vezethető le.

## Gyakori hibák

- Az axiómákat sokan csak "érzésből" mondják el, pedig a ZH pontosan ezt a három kijelentést kéri, ebben a sorrendben, a kizáróság feltételével együtt a 3. axiómánál — **a kizáróság feltétele nem hagyható el**, enélkül az axióma hamis lenne (ld. [3. téma](03_valoszinusegek_osszefuggesei.md): $P(A+B)=P(A)+P(B)$ csak kizáró eseményekre igaz, különben le kell vonni $P(AB)$-t).
- $\sigma$-additivitás **végtelen** sok páronként kizáró eseményre is érvényes, nem csak kettőre — ez az, ami lehetővé teszi, hogy diszkrét valószínűségi változóknál (pl. Poisson-eloszlás) végtelen sok lehetséges érték valószínűségét összeadhassuk.

## Ellenőrizd magad

1. Miért kell a 3. axiómában kikötni, hogy az események páronként kizáróak legyenek?
2. Ha egy kísérletnek csak egyetlen lehetséges kimenetele volna, mit mond a 2. axióma $P(\Omega)$-ra?
3. Gondolj egy valós szituációra, ahol a relatív gyakoriság szemléltetését te magad is megfigyelhetnéd (pl. mennyi idő alatt stabilizálódna egy kockadobás "hatos" aránya)!

---
**Előző téma:** [← 1. Véletlen kísérlet, esemény, eseménytér](01_veletlen_kiserlet_esemenyter.md) · **Következő téma:** [3. Valószínűségek közti összefüggések →](03_valoszinusegek_osszefuggesei.md)
