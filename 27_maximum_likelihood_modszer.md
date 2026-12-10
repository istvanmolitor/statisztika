# 27. Becslés módszerei — a maximum likelihood módszer

## Hol tartunk

Ez a sorozat záró témája. A [24–26. témákban](24_jo_becsles_kriteriumai.md) azt tárgyaltuk, *milyen tulajdonságai* legyenek egy jó becslésnek, de nem mondtuk meg, **honnan** kapjuk magát a becslő statisztikát. A maximum likelihood (ML) módszer egy **általános recept**, ami konkrét képletet ad bármilyen paraméterre, bármilyen eloszlás esetén.

## Egyszerűen

Azt a paraméterértéket választjuk, amely mellett a **ténylegesen megfigyelt** mintánk a **legvalószínűbb** lett volna. Más szóval: "ha ismernénk a paramétert, mennyire valószínű lenne, hogy pont ezt a mintát kapjuk? Válasszuk azt a paraméterértéket, amelyikre ez a legnagyobb!"

## Likelihood-függvény

Legyen $\xi$ folytonos valószínűségi változó, sűrűségfüggvénye $f(x;a)$, ahol $a$ ismeretlen paraméter. Legyen $\xi_1,\dots,\xi_n$ a $\xi$-re vonatkozó minta, és $x_1,\dots,x_n$ a megfigyelt (mért) értékek. Mivel a mintaelemek függetlenek és azonos eloszlásúak, együttes sűrűségfüggvényük szorzat:
$$L(x_1,\dots,x_n;a)=f(x_1;a)\,f(x_2;a)\cdots f(x_n;a)$$

Az $L$ függvényt **likelihood-függvénynek** nevezzük — a mintaelemek *együttes* sűrűségfüggvénye, de a megfigyelt (mért), konkrét számokat beírva, így már csak az ismeretlen $a$ paraméter függvénye.

## ⭐ Definíció — ML-becslés

Az $a$ paraméter **maximum likelihood (ML) becslése** az a $\hat a$ statisztika, amelyre a mintaelemek együttes sűrűségfüggvénye (a likelihood-függvény) **maximális**:
$$L(x_1,\dots,x_n;\hat a)=\max_a L(x_1,\dots,x_n;a)$$

## Recept lépésről lépésre

1. Írd fel $L$-et: a sűrűségfüggvény (diszkrétnél a valószínűség) szorzata a mintaelemekre.
2. Vedd a logaritmusát: $\ln L=\sum\ln f(x_i;a)$ *(a logaritmus a szorzatból összeget csinál, ami könnyebben deriválható, és — mivel a logaritmus szigorúan monoton növő — a maximumhely ugyanott van, mint $L$-nek)*.
3. Deriváld $a$ szerint (több paraméternél mindegyik szerint **parciálisan**).
4. Tedd egyenlővé 0-val, fejezd ki $a$-t: $\dfrac{\mathrm d\ln L}{\mathrm d\hat a}=0$.
5. *(Igényesebb vizsgán:)* ellenőrizd a második derivált előjelével, hogy valóban **maximumot**, nem minimumot találtál.

## 📍 Teljes levezetés 1 — Exponenciális eloszlás, $\lambda$ becslése

Legyen $\xi_1,\dots,\xi_n$ független, $\lambda$ paraméterű exponenciális eloszlású minta, $f(x;\lambda)=\lambda e^{-\lambda x}$ ($x>0$). A likelihood-függvény:
$$L(\lambda)=\prod_{i=1}^n\lambda e^{-\lambda x_i}=\lambda^n e^{-\lambda\sum x_i}$$
Logaritmálva:
$$\ln L=n\ln\lambda-\lambda\sum_{i=1}^n x_i$$
Deriválva $\lambda$ szerint, és 0-val egyenlővé téve:
$$\frac{\mathrm d\ln L}{\mathrm d\lambda}=\frac{n}{\lambda}-\sum x_i=0\quad\Rightarrow\quad\boxed{\hat\lambda=\frac{n}{\sum x_i}=\frac{1}{\bar x}}$$
*(Ellenőrzés, hogy ez tényleg maximum: a második derivált $-n/\lambda^2<0$, tehát konkáv.)* Mivel $M(\xi)=1/\lambda$, a várható érték ML-becslése itt éppen a mintaközép. *(Egy konkrét számokkal végigszámolt verziója ennek a feladatnak a `teszt_vizsga_1.md` 5. feladatában található.)*

## 📍 Teljes levezetés 2 — Normális eloszlás, $m$ és $\sigma$ becslése (két paraméter egyszerre)

$f(x;m,\sigma)=\dfrac{1}{\sigma\sqrt{2\pi}}e^{-\frac{(x-m)^2}{2\sigma^2}}$. A likelihood és logaritmusa:
$$L=\frac{1}{(\sigma\sqrt{2\pi})^n}\,e^{-\frac{1}{2\sigma^2}\sum(x_i-m)^2},\qquad\ln L=n\ln\frac{1}{\sigma\sqrt{2\pi}}-\frac{1}{2\sigma^2}\sum(x_i-m)^2$$
Mivel két ismeretlen paraméter van, **mindkettő szerint parciálisan** deriválunk.

*Derivált $m$ szerint:*
$$\frac{\partial\ln L}{\partial m}=\frac{1}{\sigma^2}\sum(x_i-\hat m)=0\quad\Rightarrow\quad\sum x_i-n\hat m=0\quad\Rightarrow\quad\boxed{\hat m=\bar x}$$

*Derivált $\sigma$ szerint* (ide már behelyettesítjük $\hat m=\bar x$-et):
$$\frac{\partial\ln L}{\partial\sigma}=-\frac{n}{\sigma}+\frac{1}{\sigma^3}\sum(x_i-\bar x)^2=0$$
$$\Rightarrow\quad-n\hat\sigma^2+\sum(x_i-\bar x)^2=0\quad\Rightarrow\quad\boxed{\hat\sigma^2=\frac{\sum(x_i-\bar x)^2}{n}=S_n^2}$$

Tehát normális eloszlásnál az ML-módszer a várható értékre a **mintaközepet**, a szórásnégyzetre a **(nem korrigált) empirikus szórásnégyzetet** adja. *(Ez utóbbi torzított — $M(S_n^2)=\frac{n-1}{n}\sigma^2$ —, de aszimptotikusan torzítatlan, ld. [23. és 25. téma](23_empirikus_szorasnegyzet.md).)*

## 📍 Teljes levezetés 3 — Poisson-eloszlás, $\lambda$ becslése (diszkrét eset)

Diszkrét eloszlásnál $L$ a mintaelemek **együttes valószínűsége**: ha a lehetséges $0,1,\dots,r$ értékek a mintában rendre $k_0,\dots,k_r$ alkalommal fordulnak elő ($\sum k_i=n$), akkor
$$L=\prod_{i=0}^r\left(\frac{\lambda^i}{i!}e^{-\lambda}\right)^{k_i}$$
Logaritmálva:
$$\ln L=\sum_{i=0}^r k_i\big(i\ln\lambda-\ln i!\big)-n\lambda$$
Deriválva $\lambda$ szerint:
$$\frac{\mathrm d\ln L}{\mathrm d\lambda}=\frac{1}{\lambda}\sum_{i=0}^r i\,k_i-n=0\quad\Rightarrow\quad\boxed{\hat\lambda=\frac{1}{n}\sum_{i=0}^r i\,k_i=\bar x}$$
*(Ez valóban maximum, mert a második derivált $-\frac{1}{\lambda^2}\sum ik_i<0$.)* Mivel $M(\xi)=\lambda$ (ld. [13. téma](13_poisson_eloszlas.md)), az ML-becslés itt a mintaközép — és ez torzítatlan becslése $\lambda$-nak.

## 📍 Teljes levezetés 4 — Esemény valószínűsége ($p$), diszkrét/indikátoros eset

$n$ független kísérletben $A$ esemény $k$-szor következik be; a minta $k$ darab 1-esből és $n-k$ darab 0-ból áll ($\xi_i$ indikátorok, ld. [6. téma](06_valoszinusegi_valtozo.md)).
$$L=\hat p^{\,k}(1-\hat p)^{\,n-k},\qquad\ln L=k\ln\hat p+(n-k)\ln(1-\hat p)$$
$$\frac{\mathrm d\ln L}{\mathrm d\hat p}=\frac{k}{\hat p}-\frac{n-k}{1-\hat p}=0\quad\Rightarrow\quad\boxed{\hat p=\frac kn}$$
Tehát a valószínűség ML-becslése a **relatív gyakoriság** — ami egyszerre torzítatlan, konzisztens, hatásos **és** elégséges (ld. [24–26. témák](24_jo_becsles_kriteriumai.md)).

## Az ML-módszer tulajdonságai (tétel, bizonyítás nélkül)

Elég általános feltételek mellett az ML-becslés
- konzisztens, és nagy $n$-re közelítőleg normális eloszlású;
- torzítatlan vagy legalább aszimptotikusan torzítatlan;
- ha létezik elégséges statisztika, az ML-módszer éppen azt adja.

*(A momentumok módszere egy másik, önálló becslési eljárás: az elméleti és a mintából számolt empirikus momentumokat tesszük egyenlővé — normális és exponenciális eloszlásnál ugyanazt az eredményt adja, mint az ML.)*

## Gyakori hibák

- A **logaritmus** felvétele előtt ellenőrizd, hogy a likelihood-függvény valóban szorzat alakú-e (független minta esetén igen) — logaritmus nélkül a deriválás sokkal nehezebb.
- Több paraméter esetén (pl. normális eloszlásnál $m$ és $\sigma$) a deriválás sorrendje számít: előbb $m$ szerint deriválunk és kapjuk meg $\hat m=\bar x$-et, **azután** helyettesítjük be ezt a $\sigma$ szerinti deriváltba — fordítva nem működik ilyen egyszerűen.
- Ne felejtsd el (igényesebb válasznál) ellenőrizni a második deriváltat — enélkül csak azt tudjuk, hogy *szélsőérték*, nem hogy *maximum*.

## Ellenőrizd magad

1. Vezesd le önállóan (a füzetedbe, a fentieket eltakarva) az exponenciális eloszlás $\lambda$ paraméterének ML-becslését!
2. Miért kell a normális eloszlásnál **parciálisan** deriválni, és miért kell $\hat m=\bar x$-et behelyettesíteni a $\sigma$ szerinti derivált előtt?
3. Mi a kapcsolat a relatív gyakoriság ML-becslése és a [18. téma](18_nagy_szamok_torvenyei.md) Bernoulli-tétele között?

---
**Előző téma:** [← 26. Konzisztens becslések](26_konzisztens_becslesek.md) · **Vissza a tartalomjegyzékhez:** [00. Tartalomjegyzék](00_tartalomjegyzek.md)

*Gratulálok, ezzel a 27 témát végigvettük! Ha további gyakorlásra van szükség, lásd a `teszt_vizsga_1.md` és `vizsga_szamitasos_feladatok.md` számolós feladatait.*
