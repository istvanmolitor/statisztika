# 5. ⭐ Eseménytér partíciója, a teljes valószínűség tétele, Bayes-tétel

## Hol tartunk

Ez a két tétel az [1. témában](01_veletlen_kiserlet_esemenyter.md) bevezetett **partíció** (teljes eseményrendszer) és a [4. témában](04_feltetes_valoszinuseg_fuggetlenseg.md) tárgyalt **feltételes valószínűség** összekapcsolása. Az egyik a legtöbbet kérdezett ZH-téma — mindkét tételt szó szerint tudni kell kimondani, és tipikusan egy fadiagramos feladatban is elő fog kerülni.

## Egyszerűen

Képzeld el, hogy egy esemény ("a termék selejtes") több különböző "forrásból" (gépről) is bekövetkezhet, és minden forrásra külön ismered a feltételes esélyt. Két kérdés adódik természetesen:

- **Teljes valószínűség tétele:** ha ismered, *honnan* mekkora eséllyel jön a hiba, mennyi a hiba **összesített** (teljes) esélye? → Ez egy *súlyozott átlag*.
- **Bayes-tétel:** ha már tudod, hogy a hiba **bekövetkezett**, és visszafelé kérdezel — *melyik forrásról valószínűbb, hogy jött* —, az a Bayes-tétel. → Ez egy *megfordítás*: az okozatból (hiba) következtetsz vissza az okra (melyik gép).

## ⭐ Teljes valószínűség tétele (mondja ki!)

> Ha $B_1,\dots,B_n$ teljes eseményrendszer, $P(B_i)>0$ minden $i$-re, és $A$ tetszőleges esemény, akkor
> $$P(A)=\sum_{i=1}^n P(A\mid B_i)\,P(B_i)$$

**Miért igaz?** Mivel $B_1,\dots,B_n$ teljes eseményrendszer, $A=AB_1+AB_2+\dots+AB_n$ (az $A$-t éppen azok a részek alkotják, amik egyszerre $A$-ban és valamelyik $B_i$-ben vannak), és ezek a részek páronként kizáróak ($B_iB_j=\emptyset\Rightarrow AB_iAB_j=\emptyset$). A 3. axióma (additivitás) szerint
$$P(A)=\sum_{i=1}^n P(AB_i)$$
A szorzási szabály szerint $P(AB_i)=P(A\mid B_i)P(B_i)$, ebből adódik a tétel. $\blacksquare$

## ⭐ Bayes-tétel (mondja ki!)

> Ha $B_1,\dots,B_n$ teljes eseményrendszer, $P(B_i)>0$ és $P(A)>0$, akkor
> $$P(B_k\mid A)=\frac{P(A\mid B_k)\,P(B_k)}{\sum_{i=1}^n P(A\mid B_i)\,P(B_i)}$$

**Miért igaz?** A feltételes valószínűség definíciója szerint $P(B_k\mid A)=\dfrac{P(B_kA)}{P(A)}$. A számlálóba a szorzási szabályt ($P(B_kA)=P(A\mid B_k)P(B_k)$), a nevezőbe a teljes valószínűség tételét írjuk be. $\blacksquare$

**Mikor melyiket használjuk?**
- **Teljes valószínűség:** ha "az ok mellett mekkora az okozat esélye" ($P(A\mid B_i)$) adott, és $A$ *teljes* esélyét keressük.
- **Bayes:** ha azt tudjuk, hogy **bekövetkezett az okozat** ($A$), és azt kérdezzük: "mi volt valószínűleg az ok" ($B_k\mid A$)? Ezt szokás "inverz" kérdésnek is nevezni — a Bayes-tétel a prior ($P(B_i)$, az előzetes esély) és a feltételes ($P(A\mid B_i)$) ismeretéből számol **posterior** valószínűséget ($P(B_i\mid A)$, a megfigyelés *utáni* esély).

## 📍 Kidolgozott példa (végig vezetve)

Egy üzem három munkahéten állítja elő ugyanazt a terméket. A három hét termelési aránya $30\%, 25\%, 45\%$ ($B_1,B_2,B_3$), a selejtarányuk rendre $7\%, 6\%, 8\%$. Jelölje $A$ azt az eseményt, hogy egy véletlenül kiválasztott termék selejtes.

**a) Teljes valószínűség tétele — mekkora eséllyel selejtes egy véletlen termék?**
$$P(A)=\sum_{i=1}^3 P(A\mid B_i)P(B_i)=0{,}07\cdot0{,}30+0{,}06\cdot0{,}25+0{,}08\cdot0{,}45$$
$$P(A)=0{,}021+0{,}015+0{,}036=0{,}072$$

Tehát a termékek kb. **7,2%**-a selejtes.

**b) Bayes-tétel — ha egy termékről tudjuk, hogy selejtes, mekkora eséllyel készült a 2. héten?**
$$P(B_2\mid A)=\frac{P(A\mid B_2)P(B_2)}{P(A)}=\frac{0{,}06\cdot0{,}25}{0{,}072}=\frac{0{,}015}{0{,}072}\approx0{,}21$$

Tehát a selejtes termék kb. **21%**-os eséllyel a 2. héten készült — jóval *kevesebb*, mint a 2. hét 25%-os termelési aránya, mert a 2. hét selejtaránya (6%) alacsonyabb az átlagosnál.

*(Fadiagramos recept: rajzolj ágakat a $B_i$-khez — ezek valószínűsége $P(B_i)$ —, minden ágból tovább $A$-hoz és $\bar A$-hoz — ezek $P(A\mid B_i)$. Az ágak mentén **szorzol**, a végén az $A$-hoz vezető utakat **összeadod** — ez $P(A)$. Bayes-nél: a keresett egy út valószínűsége osztva az összes $A$-hoz vezető út valószínűségének összegével.)*

*Egy másik, teljesen hasonló felépítésű (de más számokkal kidolgozott) feladat van a `teszt_vizsga_1.md` 1. feladatában — érdemes azt is önállóan végigszámolni gyakorlásként.*

## Gyakori hibák

- A nevezőben a teljes valószínűség tételét kell használni — sokan csak $P(A\mid B_k)P(B_k)$-t írnak a nevezőbe is, ez hibás.
- A $B_i$ eseményeknek **teljes eseményrendszert** kell alkotniuk — ha nem fedik le az összes esetet, vagy átfednek, a tétel nem alkalmazható közvetlenül.
- Ne keverd össze $P(A\mid B_k)$-t (amit a feladat megad) és $P(B_k\mid A)$-t (amit a Bayes-tétel kiszámol) — pont ez a kettő közti **megfordítás** a Bayes-tétel lényege.

## Ellenőrizd magad

1. Ellenőrizd a fenti példában, hogy $P(B_1\mid A)+P(B_2\mid A)+P(B_3\mid A)=1$!
2. Miért kell a $B_i$ eseményeknek teljes eseményrendszert alkotniuk a tétel alkalmazásához?
3. Fogalmazd meg szóban, mi a különbség $P(A\mid B_2)$ és $P(B_2\mid A)$ jelentése között a fenti példában!

---
**Előző téma:** [← 4. Feltételes valószínűség, függetlenség](04_feltetes_valoszinuseg_fuggetlenseg.md) · **Következő téma:** [6. Valószínűségi változó és függetlenségük →](06_valoszinusegi_valtozo.md)
