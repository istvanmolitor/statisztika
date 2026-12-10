# 6. ⭐ Valószínűségi változó és függetlenségük

## Hol tartunk

Az A) fejezetben (1–5. téma) **eseményekkel** dolgoztunk ("selejtes-e", "páros-e"). Most áttérünk arra, hogy a kísérlet kimeneteléhez **számot** rendelünk — ez nyitja meg az utat az eloszlásfüggvény, a várható érték, a szórás és a nevezetes eloszlások felé (7–19. témák).

## Egyszerűen

A legtöbb valós probléma nem azt kérdezi, "bekövetkezett-e valami", hanem egy **számot** akar: hányat dobtunk, hány hibás termék van egy mintában, mekkora egy alkatrész élettartama. A valószínűségi változó nem más, mint egy **szabály**, ami minden lehetséges kimenetelhez egyértelműen hozzárendel egy számot. Fontos: ez egy **függvény**, nem egy konkrét szám — csak a kísérlet lezajlása után, a tényleges kimenetelt behelyettesítve kapunk belőle egy konkrét (megfigyelt) számértéket.

## ⭐ Definíció (definiálja!)

> Ha a kísérlethez tartozó **minden** elemi eseményhez **egyértelműen** hozzárendelünk egy valós számot, akkor az elemi események halmazán ($\Omega$-n) értelmezett függvényt kapunk: ez a **valószínűségi változó**. Jele általában görög kisbetű: $\xi,\eta,\zeta$.
>
> Formálisan: $\xi:\Omega\to\mathbb R$, minden $\omega\in\Omega$-hoz egy $\xi(\omega)\in\mathbb R$ számot rendel.

**Kulcsmondat, amit érdemes megjegyezni:** a valószínűségi változó **egy függvény** (a véletlen kimenetelhez rendel számot), nem egy konkrét szám. Amikor azt mondjuk, "$\xi=4$", ez egy **eseményt** jelöl (azon elemi események halmazát, amikre $\xi$ értéke 4), nem egy egyenletet egy ismeretlenre.

## Típusok

- **Indikátorváltozó:** egy $A$ esemény bekövetkezését jelző változó:
$$\xi=\mathbf 1_A=\begin{cases}1,&\text{ha }A\text{ bekövetkezik}\\0,&\text{ha }A\text{ nem következik be}\end{cases}$$
  Ez a legegyszerűbb valószínűségi változó, és nagyon fontos segédeszköz lesz: a [12. témánál](12_binomialis_eloszlas.md) a binomiális eloszlás várható értékét és szórását pont indikátorváltozók összegeként vezetjük le.
- **Diszkrét:** véges sok értéket vesz fel, vagy az értékei sorozatba rendezhetők (pl. egy kockadobás eredménye $\xi\in\{1,\dots,6\}$, egy selejtszám $\eta\in\{0,1,\dots,n\}$).
- **Folytonos:** a lehetséges értékei egy (esetleg végtelen) intervallumot töltenek ki (pl. élettartam, mért hossz, a [3. téma](03_valoszinusegek_osszefuggesei.md) céltábla-példájában a találat távolsága).
- **Kevert:** diszkrét és folytonos részt is tartalmaz egyszerre.

**Kidolgozott példa.** Legyen a kísérlet egy szabályos kockadobás, $\xi$ a dobott pontszám. Ekkor $\xi\in\{1,2,3,4,5,6\}$, diszkrét valószínűségi változó, és minden lehetséges értéke $\dfrac16$ valószínűséggel következik be. Ha $A=\{4,5,6\}$ ("legalább 4-et dobtam"), akkor $\xi$ ehhez az eseményhez a $\{\xi\ge4\}$ jelölést rendeli, és $P(\xi\ge4)=\dfrac36=\dfrac12$.

## ⭐ Két valószínűségi változó függetlensége

$\xi$ és $\eta$ **függetlenek**, ha minden $x,y$ valós számra a $\{\xi<x\}$ és $\{\eta<y\}$ események függetlenek (lásd [4. téma](04_feltetes_valoszinuseg_fuggetlenseg.md)):
$$P(\xi<x,\ \eta<y)=P(\xi<x)\,P(\eta<y)\qquad\forall(x,y)\in\mathbb R^2$$

**Egyszerűen:** két valószínűségi változó független, ha az egyik megfigyelt értéke semmilyen (tetszőleges küszöb alatti/feletti) formában sem ad információt a másikról. Ez a feltétel teszi lehetővé később, hogy pl. független minta-elemek szórásnégyzeteit egyszerűen összeadjuk (lásd [11. téma](11_szoras.md)).

**Teljes függetlenség** $n$ darab valószínűségi változóra: $\xi_1,\dots,\xi_n$ függetlenek, ha minden $x_1,\dots,x_n\in\mathbb R$ esetén a $\{\xi_1<x_1\},\dots,\{\xi_n<x_n\}$ események (teljesen) függetlenek.

## Gyakori hibák

- Ne keverd össze a valószínűségi változót (a **függvényt**, $\xi$) és annak egy konkrét **megfigyelt értékét** ($\xi_1=x_1$, egy mért/tapasztalt szám) — ez a különbségtétel válik élesen fontossá a statisztikai résznél ([20–27. témák](20_statisztika_alapfeladata.md)), ahol a minta elemei ($\xi_1,\dots,\xi_n$) maguk is valószínűségi változók, amíg meg nem figyeljük őket.
- Indikátorváltozónál $\xi=1$ **nem** azt jelenti, hogy $A$ biztosan bekövetkezik — azt jelenti, hogy *ebben a konkrét kísérletben* bekövetkezett.

## Ellenőrizd magad

1. Mondj egy példát diszkrét és egy példát folytonos valószínűségi változóra a mindennapi életből!
2. Mi az indikátorváltozó, és miért hasznos segédeszköz?
3. Ha $\xi$ és $\eta$ két független kockadobás eredménye, mit jelent konkrétan $P(\xi<3,\eta<5)=P(\xi<3)P(\eta<5)$?

---
**Előző téma:** [← 5. Teljes valószínűség tétele, Bayes-tétel](05_teljes_valoszinuseg_bayes_tetel.md) · **Következő téma:** [7. Eloszlásfüggvény és tulajdonságai →](07_eloszlasfuggveny.md)
