# 4. Feltételes valószínűség, események függetlensége

## Hol tartunk

Eddig "feltétel nélküli" valószínűségekről beszéltünk. Most megengedjük, hogy **információnk legyen** — tudjuk, hogy egy másik esemény már bekövetkezett —, és megnézzük, ez hogyan módosítja (vagy nem módosítja) egy esemény esélyét. Ez a fogalom alapozza meg közvetlenül az [5. témát](05_teljes_valoszinuseg_bayes_tetel.md) (teljes valószínűség tétele, Bayes-tétel).

## Egyszerűen

Ha azt kérdezem, "mekkora eséllyel selejtes egy véletlen termék", és azt is tudom, hogy "ez a termék a B gépen készült", akkor a B gép ismeretében *más* (jellemzően pontosabb) becslést tudok adni, mint ha semmit sem tudnék a gép eredetéről. A feltételes valószínűség pontosan ezt méri: **az esély, miután egy másik esemény bekövetkezését már tudjuk**.

## ⭐ Definíció — Feltételes valószínűség

Ha $P(B)>0$:
$$P(A\mid B)=\frac{P(AB)}{P(B)}$$

**Honnan jön ez a képlet?** Gyakorisággal gondolkodva: ha $n$ kísérletből $k_B$-ben következik be $B$, és ezek közül $k_{AB}$-ben $A$ is, akkor "$B$ bekövetkezése *mellett*" $A$ relatív gyakorisága
$$\frac{k_{AB}}{k_B}=\frac{k_{AB}/n}{k_B/n}\approx\frac{P(AB)}{P(B)}$$
— tehát a definíció a $B$-re "leszűkített" eseménytéren vett relatív gyakoriság határértékét formalizálja.

**Kidolgozott példa.** Egy üzem két gépen gyárt egy alkatrészt. Az 1. gép 200, a 2. gép 250 darabot gyárt; az 1. gépen 10, a 2. gépen 15 selejtes termék készül. Egy véletlenül kiválasztott termék selejtes. Mennyi az esélye, hogy az 1. gépről származik?

Jelölje $A_1$="az 1. géptől származik", $B$="selejtes". Összesen $200+250=450$ termék van, ebből $10+15=25$ selejtes.
$$P(A_1\mid B)=\frac{P(A_1B)}{P(B)}=\frac{10/450}{25/450}=\frac{10}{25}=0{,}4$$

Tehát a 25 selejtes közül 10 az 1. géphez tartozik — **40%**.

## Szorzási szabály

A definíciót átrendezve kapjuk az egyik leghasznosabb gyakorlati képletet:
$$P(AB)=P(A\mid B)\,P(B)=P(B\mid A)\,P(A)$$

**Láncszabály** (ismételt alkalmazás, több eseményre):
$$P(A_1A_2\cdots A_n)=P(A_1)\,P(A_2\mid A_1)\,P(A_3\mid A_1A_2)\cdots P(A_n\mid A_1\cdots A_{n-1})$$

**Kidolgozott példa (visszatevés nélküli húzás).** $N$ termék közül $s$ selejtes; 4 egymás utáni húzás, visszatevés nélkül. Mennyi az esélye, hogy a sorrend jó–selejtes–selejtes–jó ($A_1\bar A_2\bar A_3 A_4$, ahol $A_i$="az $i$. húzás jó")?

Minden húzás után a feltétel *frissül* (eggyel kevesebb termék van, és a selejtek/jók száma is változik a korábbi húzásoktól függően):
$$P(A_1)=\frac{N-s}{N},\quad P(\bar A_2\mid A_1)=\frac{s}{N-1},\quad P(\bar A_3\mid A_1\bar A_2)=\frac{s-1}{N-2},\quad P(A_4\mid A_1\bar A_2\bar A_3)=\frac{N-s-1}{N-3}$$
$$P(A_1\bar A_2\bar A_3A_4)=\frac{N-s}{N}\cdot\frac{s}{N-1}\cdot\frac{s-1}{N-2}\cdot\frac{N-s-1}{N-3}$$

Ez a séma (feltételek egymás utáni "frissítése") mindig visszatevés nélküli mintavételnél jön elő.

## ⭐ Események függetlensége

**Definíció:** $A$ és $B$ **függetlenek**, ha
$$P(AB)=P(A)\,P(B)$$

**Ekvivalens megfogalmazás** (ha $P(B)>0$): $A$ és $B$ pontosan akkor függetlenek, ha $P(A\mid B)=P(A)$ — azaz $B$ ismerete **nem változtat** $A$ esélyén.

**Tulajdonságok:**
- Ha $A,B$ függetlenek, akkor $\bar A,B$ is, $A,\bar B$ is, és $\bar A,\bar B$ is azok.
- **Teljes függetlenség** (több eseményre): minden nemüres $I$ indexhalmazra $P\big(\bigcap_{i\in I}A_i\big)=\prod_{i\in I}P(A_i)$ — ez erősebb, mint a páronkénti függetlenség (lehet, hogy $A,B,C$ páronként függetlenek, de együttesen mégsem).

**Kidolgozott példa.** Két, egymástól független készülék egyórás meghibásodási valószínűsége rendre $P(A)=0{,}2$ és $P(B)=0{,}15$. Mennyi az esélye, hogy mindkettő egy órán belül hibátlanul működik?

$$P(\bar A\bar B)=P(\bar A)P(\bar B)=(1-0{,}2)(1-0{,}15)=0{,}8\cdot0{,}85=0{,}68$$

## ⚠️ Gyakori csapda: Független $\neq$ kizáró

Ez a leggyakoribb tévedés a témában. Ha $A$ és $B$ **pozitív** valószínűségűek és **kizáróak** ($P(AB)=0$), akkor **nem lehetnek függetlenek**! Ha ugyanis tudom, hogy $A$ bekövetkezett, akkor *biztosan* tudom, hogy $B$ nem (hiszen kizáróak) — ez éppen a legerősebb fajta "befolyásolás", az ellenkezője a függetlenségnek. Formálisan: $P(AB)=0\ne P(A)P(B)$, ha mindkettő pozitív valószínűségű.

## Ellenőrizd magad

1. Miért nem lehet két pozitív valószínűségű, kizáró esemény független?
2. Igaz-e, hogy ha $A$ és $B$ függetlenek, akkor $\bar A$ és $\bar B$ is azok? Indokold a tulajdonságok alapján!
3. A géppéldában mennyi $P(A_2\mid B)$ (a 2. géptől való származás valószínűsége a selejtesség ismeretében)?

---
**Előző téma:** [← 3. Valószínűségek közti összefüggések](03_valoszinusegek_osszefuggesei.md) · **Következő téma:** [5. Teljes valószínűség tétele, Bayes-tétel →](05_teljes_valoszinuseg_bayes_tetel.md)
