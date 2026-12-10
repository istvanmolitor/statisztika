# 12. ⭐ Binomiális eloszlás

## Hol tartunk

Az eddigi témák (6–11) az általános fogalmakat adták (valószínűségi változó, eloszlás-/sűrűségfüggvény, várható érték, szórás). Most jönnek a **nevezetes, konkrét eloszlások** — ezek azok a "sablonok", amikbe a valós problémák nagy része beilleszthető. A binomiális az első és az egyik legfontosabb.

## Egyszerűen

Ha egy kísérletet $n$-szer egymástól **függetlenül** megismétlünk, mindegyiknek csak **két kimenetele** van ("siker"/"kudarc" — pl. "selejtes"/"jó", "fej"/"írás"), és a siker esélye **mindig ugyanaz** marad, akkor a **sikerek száma** binomiális eloszlású. Gondolj rá úgy, mint "$n$ érmefeldobás, hányszor jön fej" — csak az érme nem feltétlenül szabályos (a siker esélye $p$, nem feltétlenül $0{,}5$).

## ⭐ A 4 feltétel, aminek teljesülnie kell (sorolja fel!)

> 1. **Rögzített számú**, $n$ kísérletet végzünk.
> 2. Mindegyik kísérletnek **két kimenetele** van (siker / kudarc, azaz 0/1).
> 3. A "siker" valószínűsége ($p$) **minden** kísérletben **ugyanaz**.
> 4. A kísérletek **egymástól függetlenek**.

($\xi$ = a sikerek száma $n$ kísérletből. Tipikus példa: visszatevéses mintavétel selejtszáma — *visszatevéses*, mert ettől marad állandó $p$ minden húzásnál; visszatevés **nélkül** a selejtarány húzásonként változna, és már nem binomiális, hanem hipergeometrikus eloszlást kapnánk.)

## Definíció

$\xi$ $n,p$ paraméterű binomiális eloszlású (jelölés: $\xi\sim B(n,p)$), ha lehetséges értékei $0,1,\dots,n$, és
$$P(\xi=k)=\binom{n}{k}p^k q^{n-k},\qquad q=1-p$$

*(Ellenőrzés, hogy ez valóban eloszlás: a binomiális tétel szerint $\sum_{k=0}^n\binom nk p^kq^{n-k}=(p+q)^n=1^n=1$.)*

## ⭐ Kulcsképletek

$$M(\xi)=np \qquad D^2(\xi)=npq \qquad D(\xi)=\sqrt{npq}$$

**Miért igaz (levezetés indikátorváltozókkal)?** Legyen $\eta_i=1$, ha az $i$-edik kísérletben a siker bekövetkezik, különben $0$ (ez pont az indikátorváltozó a [6. témából](06_valoszinusegi_valtozo.md)). Ekkor
$$\xi=\eta_1+\eta_2+\dots+\eta_n$$
ahol az $\eta_i$-k **függetlenek és azonos eloszlásúak**: $P(\eta_i=1)=p$, $P(\eta_i=0)=q$, tehát
$$M(\eta_i)=1\cdot p+0\cdot q=p,\qquad D^2(\eta_i)=M(\eta_i^2)-M^2(\eta_i)=p-p^2=p(1-p)=pq$$

Mivel az **összeg várható értéke mindig az egyes várható értékek összege** (ld. [10. téma](10_varhato_ertek.md), ehhez nem kell függetlenség):
$$M(\xi)=M(\eta_1)+\dots+M(\eta_n)=np$$

Mivel a tagok **függetlenek**, a szórásnégyzetek is összeadódnak (ld. [11. téma](11_szoras.md)):
$$D^2(\xi)=D^2(\eta_1)+\dots+D^2(\eta_n)=npq$$

*(Ez a bizonyítási minta — "bontsuk fel indikátorváltozók összegére" — nagyon tipikus trükk, érdemes megjegyezni, más eloszlásoknál is előkerülhet.)*

## 📍 Kidolgozott példa — selejtes termékek egy csomagban

Egy gyártási folyamat selejtaránya $p=0{,}1$. Egy 4 darabos csomagban $\xi$ a hibás termékek száma, $\xi\sim B(4;\,0{,}1)$. A lehetséges értékek valószínűségei:

| $k$ | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| $P(\xi=k)$ | 0,6561 | 0,2916 | 0,0486 | 0,0036 | 0,0001 |

(Pl. $P(\xi=1)=\binom41(0{,}1)^1(0{,}9)^3=4\cdot0{,}1\cdot0{,}729=0{,}2916$.)

**Kérdés:** mennyi az esélye, hogy a csomagban **legalább egy** selejtes termék van?
$$P(\xi\ge1)=1-P(\xi=0)=1-\binom40(0{,}1)^0(0{,}9)^4=1-0{,}6561=0{,}3439$$

Tehát a csomagok kb. **34,39%**-ában van legalább egy selejtes termék. *(Megjegyzés: $M(\xi)=np=4\cdot0{,}1=0{,}4$, $D^2(\xi)=npq=4\cdot0{,}1\cdot0{,}9=0{,}36$.)*

*További, részletesen levezetett binomiális feladat (12 elemű minta, "legfeljebb 2 hibás" és módusz-kérdés) található a `teszt_vizsga_1.md` 2. feladatában.*

## Gyakori hibák

- Ha a mintavétel **visszatevés nélkül** történik egy véges sokaságból, a próbák **nem** függetlenek (a korábbi húzás megváltoztatja a következő esélyét) — ilyenkor **nem** binomiális, hanem hipergeometrikus eloszlásról van szó (bár nagy sokaságnál a kettő közelítőleg megegyezik).
- $q=1-p$, ne feledkezz meg róla a képletben — gyakori számolási hiba, hogy valaki $p^k p^{n-k}=p^n$-t ír $p^kq^{n-k}$ helyett.
- A 4 feltétel **mindegyikét** fel kell sorolni a ZH-n (a mintavizsga külön kéri "mind a 4"-et) — nem elég csak kettőt-hármat mondani.

## Ellenőrizd magad

1. Sorold fel a binomiális eloszlás 4 feltételét saját szavaiddal!
2. Vezesd le önállóan (a füzetedből), hogy miért $M(\xi)=np$ indikátorváltozós felbontással!
3. Mi változna a selejt-példában, ha a mintavétel visszatevés nélkül történne egy 100 darabos tételből?

---
**Előző téma:** [← 11. Szórás](11_szoras.md) · **Következő téma:** [13. Poisson-eloszlás →](13_poisson_eloszlas.md)
