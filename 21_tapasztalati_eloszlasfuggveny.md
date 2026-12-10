# 21. Tapasztalati eloszlásfüggvény

## Hol tartunk

A [20. témában](20_statisztika_alapfeladata.md) megfogalmaztuk, hogy a statisztika adatokból indul ki. Most megmutatjuk az **első konkrét eszközt**: hogyan "építünk" egy közelítő eloszlásfüggvényt közvetlenül a megfigyelt mintából, elméleti eloszlás ismerete nélkül. Ez az elgondolás ("a minta reprezentálja az elméleti eloszlást") az egész statisztikai következtetés alapja — ezért nevezik a hozzá tartozó tételt "a statisztika alaptételének".

## Egyszerűen

Ha nem ismerjük az elméleti $F(x)$ eloszlásfüggvényt, a mintából tudunk rá egy közelítést adni: egyszerűen megszámoljuk, **hány mintaelem esik $x$ alá**, és ezt osztjuk a minta elemszámával. Minél nagyobb a minta, annál pontosabb ez a közelítés — ezt mondja ki szigorúan a Glivenko-tétel.

## Mi a minta?

**Definíció.** A *statisztikai minta* valamely valószínűségi változóra vonatkozó **véges számú független kísérlet vagy megfigyelés (mérés)** eredménye, azaz **véges sok, azonos eloszlású, független** valószínűségi változó együttese. Az egyes megfigyelési eredményeket a minta **elemeinek**, a megfigyelések számát a minta **nagyságának** (elemszámának) nevezzük.

Ha egy $\xi$ valószínűségi változót figyelünk meg, a minta elemei $\xi_1,\xi_2,\dots,\xi_n$ — ezek **maguk is valószínűségi változók** (amíg meg nem figyeljük őket), amiknek két alapvető tulajdonságuk van:
- **a) Reprezentativitás:** minden mintaelem eloszlása megegyezik a vizsgált $\xi$ eloszlásával: $P(\xi_i<x)=F(x)$ minden $i$-re.
- **b) Függetlenség:** a mintaelemeket összességükben független valószínűségi változóknak tekintjük.

A megfigyelés *után* ezek konkrét értékeket vesznek fel: $\xi_1=x_1,\dots,\xi_n=x_n$ — ez a **mintavektor**, $(x_1,\dots,x_n)$.

## Definíció — tapasztalati (empirikus) eloszlásfüggvény

$$F_n(x)=\frac{\text{az }x\text{-nél kisebb mintaelemek száma}}{n}=\frac1n\sum_{\xi_i<x}1$$

$F_n$ tehát egy **lépcsős függvény**: minden mintaelem helyén $\dfrac1n$-nel ugrik felfelé (ha több mintaelem egyenlő, az ugrás nagyobb).

## ⭐ Glivenko-tétel (a statisztika alaptétele)

> Legyen $F$ a $\xi$ elméleti eloszlásfüggvénye, $F_n$ az $n$ elemű minta tapasztalati eloszlásfüggvénye, és
> $$\Delta_n=\max_x|F_n(x)-F(x)|$$
> Ekkor $\Delta_n$ **1 valószínűséggel egyenletesen 0-hoz tart**, ha $n\to\infty$.

**Jelentés:** elég nagy mintánál $F_n(x)$ **mindenhol** (egyenletesen, minden $x$-re egyszerre) tetszőlegesen közel van $F(x)$-hez. Ez az a matematikai garancia, ami miatt egyáltalán jogos a mintából eloszlásra/paraméterre következtetni — **ezen alapul az egész statisztikai eljárás**.

## Kapcsolat a nagy számok törvényével

Egy rögzített $x$-re a $F_n(x)$ éppen a $\{\xi<x\}$ esemény **relatív gyakorisága** az $n$ elemű mintában — tehát a [18. témában](18_nagy_szamok_torvenyei.md) tárgyalt nagy számok törvénye (Bernoulli-tétel) szerint $F_n(x)\to F(x)$ egy adott $x$-re. A Glivenko-tétel ennél **erősebb** állítás: nemcsak pontonként, hanem **egyenletesen** (minden $x$-re egyszerre, a legnagyobb eltérést véve) garantálja a konvergenciát.

## Gyakori hibák

- $F_n$ egy **konkrét mintából számolt**, megfigyelhető (kiszámolható) függvény — szemben $F$-fel, ami az **elméleti**, általában ismeretlen eloszlásfüggvény. Ne keverd össze a kettőt.
- A Glivenko-tétel **egyenletes** konvergenciát mond ki (a legnagyobb eltérésre, $\Delta_n$), nem csak egy adott pontra vonatkozó konvergenciát — ez a különbség a tétel erejének lényege.

## Ellenőrizd magad

1. Hogyan épül fel $F_n(x)$ egy konkrét, pl. 5 elemű mintából?
2. Mi a különbség $F$ és $F_n$ között?
3. Miért "a statisztika alaptétele" a Glivenko-tétel — milyen gyakorlati következménye van?

---
**Előző téma:** [← 20. A statisztika alapfeladata](20_statisztika_alapfeladata.md) · **Következő téma:** [22. Statisztikai függvény, mintaközép →](22_statisztikai_fuggveny_mintakozep.md)
