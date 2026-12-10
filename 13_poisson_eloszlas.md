# 13. ⭐ Poisson-eloszlás

## Hol tartunk

A [12. témában](12_binomialis_eloszlas.md) megismert binomiális eloszlás "sok kísérlet, mindegyiknek jelentős esélye van a sikerre" helyzeteket ír le. A Poisson-eloszlás ennek egy fontos **határesete**: amikor a kísérletek száma hatalmas, de az egyedi siker-esély nagyon kicsi. Ez a két eloszlás kapcsolata (lásd lent a levezetés) a ZH egyik legfontosabb, biztosan előkerülő témája.

## Egyszerűen

A Poisson-eloszlás a **ritka, véletlenszerűen időben (vagy térben) szétszórt események** eloszlása: amikor egy esemény véletlen időpontokban (vagy véletlen helyeken) következik be, és azt számoljuk, hányszor fordul elő egy adott intervallumban/tartományban. Tipikus alkalmazások: térbeli véletlen pontok (sajtóhibák száma egy oldalon, buborékok száma egy üveglapon), időegység alatt beérkező hívások vagy vásárlók száma, radioaktív bomlások száma egy adott időtartam alatt.

## Definíció

$\xi$ $\lambda$ paraméterű ($\lambda>0$) Poisson-eloszlású, ha lehetséges értékei a nemnegatív egészek, és
$$P(\xi=k)=\frac{\lambda^k}{k!}e^{-\lambda},\qquad k=0,1,2,\dots$$

*(Ellenőrzés, hogy ez valóban eloszlás: $\sum_{k=0}^\infty \frac{\lambda^k}{k!}e^{-\lambda}=e^{-\lambda}\sum_{k=0}^\infty\frac{\lambda^k}{k!}=e^{-\lambda}\cdot e^\lambda=1$, felhasználva $e^x$ Maclaurin-sorát.)*

## ⭐ Kulcsképletek

$$M(\xi)=\lambda \qquad D^2(\xi)=\lambda \qquad D(\xi)=\sqrt\lambda$$

**⚠️ Vigyázz:** a Poisson-eloszlásnál a várható érték **és** a szórásnégyzet **is** $\lambda$ — de a **szórás** $\sqrt\lambda$! (Ez az egyetlen nevezetes eloszlás, ahol a várható érték és a szórásnégyzet numerikusan megegyezik — ezt sokszor kérdezik is.)

## ⭐📍 Levezetés — $M(\xi)=\lambda$ (ez pontosan a ZH egyik komplex kérdése!)

$$M(\xi)=\sum_{k=0}^\infty k\cdot\frac{\lambda^k}{k!}e^{-\lambda}$$

A $k=0$ tag $0$ (hiszen $k$-val szorzunk), ezért az összegzés $k=1$-től indulhat. Kiemeljük $\lambda e^{-\lambda}$-t, és felhasználjuk, hogy $\dfrac{k}{k!}=\dfrac{1}{(k-1)!}$:
$$M(\xi)=\sum_{k=1}^\infty k\cdot\frac{\lambda^k}{k!}e^{-\lambda}=\lambda e^{-\lambda}\sum_{k=1}^\infty\frac{\lambda^{k-1}}{(k-1)!}$$

Vezessünk be $j=k-1$ indexet az összegben: $\displaystyle\sum_{j=0}^\infty\frac{\lambda^j}{j!}=e^\lambda$ (ez éppen $e^\lambda$ Maclaurin-sora). Tehát:
$$M(\xi)=\lambda e^{-\lambda}\cdot e^\lambda=\lambda \qquad\blacksquare$$

*(A szórásnégyzet levezetése hasonlóan megy: $M(\xi^2)=\lambda(\lambda+1)$, amiből a Steiner-azonossággal (lásd [11. téma](11_szoras.md)) $D^2(\xi)=\lambda(\lambda+1)-\lambda^2=\lambda$.)*

## ⭐📍 Levezetés — a Poisson-eloszlás mint a binomiális eloszlás határesete (a legfontosabb levezetés a tárgyban!)

**Állítás (tétel):** ha $n\to\infty$ és $p\to0$ úgy, hogy közben $np=\lambda$ **állandó** marad, akkor
$$\lim_{n\to\infty}\binom{n}{k}p^kq^{n-k}=\frac{\lambda^k}{k!}e^{-\lambda}$$

**A levezetés lépésről lépésre** (a ZH explicit kéri: "minden matematikai részletre térjen ki"):

**1. lépés — a feltételek rögzítése.** Legyen $p=\dfrac{\lambda}{n}$ (ez biztosítja, hogy $np=\lambda$ állandó maradjon), $q=1-p=1-\dfrac{\lambda}{n}$.

**2. lépés — $\binom nk p^k$ kifejtése.**
$$\binom{n}{k}p^k=\frac{n(n-1)\cdots(n-k+1)}{k!}\left(\frac{\lambda}{n}\right)^k=\frac{\lambda^k}{k!}\cdot\underbrace{\frac{n(n-1)\cdots(n-k+1)}{n^k}}_{=:A_n}$$

**3. lépés — $A_n$ határértéke.** Írjuk fel szorzat alakban:
$$A_n=\left(1-\frac1n\right)\left(1-\frac2n\right)\cdots\left(1-\frac{k-1}{n}\right)$$
Itt $k$ **rögzített**, és $n\to\infty$ esetén minden egyes tényező $1$-hez tart (hiszen $\frac{i}{n}\to0$ bármely rögzített $i$-re), ezért véges sok tényező szorzata is $1$-hez tart:
$$\lim_{n\to\infty}A_n=1$$

**4. lépés — $q^{n-k}$ határértéke.** Jelölje $B_n=q^{n-k}=\left(1-\dfrac\lambda n\right)^{n-k}$. Ezt bontsuk fel:
$$B_n=\left(1-\frac{\lambda}{n}\right)^n\cdot\left(1-\frac{\lambda}{n}\right)^{-k}$$
Az első tényező a klasszikus Euler-féle (kamatos kamat) határértékre vezet: $\left(1-\dfrac\lambda n\right)^n\to e^{-\lambda}$, a második tényező pedig ($k$ rögzített, $n\to\infty$) $1$-hez tart. Tehát:
$$\lim_{n\to\infty}B_n=e^{-\lambda}$$

**5. lépés — összerakás.**
$$P(\xi=k)=\binom nk p^kq^{n-k}=\frac{\lambda^k}{k!}\cdot A_n\cdot B_n \;\longrightarrow\; \frac{\lambda^k}{k!}\cdot1\cdot e^{-\lambda}=\frac{\lambda^k}{k!}e^{-\lambda}$$

**Ez pontosan a Poisson-eloszlás képlete** $\lambda=np$ paraméterrel. $\blacksquare$

**Gyakorlati tanulság:** nagy $n$, kicsi $p$ esetén (ökölszabály: $np\ge5$ és $n\ge30$) a binomiális eloszlás jól közelíthető a $\lambda=np$ paraméterű Poisson-eloszlással — ezért hívják a Poisson-eloszlást "a ritka események eloszlásának".

## Gyakori hibák

- A ZH explicit "minden matematikai részletre" kitér kérés esetén **mind az 5 lépést** le kell írni, nem elég csak a végeredményt leírni — főleg a 3. és 4. lépés (a két tényező, $A_n$ és $B_n$, külön-külön vett határértéke) szokott kimaradni.
- Ne keverd össze: a Poisson-közelítés feltétele **nem** az, hogy $n$ nagy *önmagában*, hanem hogy **egyszerre** $n$ nagy **és** $p$ kicsi **úgy**, hogy $np$ egy mérsékelt, állandó érték maradjon.

## Ellenőrizd magad

1. Mi a Poisson-eloszlás gyakorlati jelentése (milyen helyzetekben alkalmazzuk)?
2. Miért tart $A_n\to1$, miközben $B_n\to e^{-\lambda}$ (és nem $1$-hez)?
3. Ha egy telefonközpontba óránként átlagosan $\lambda=12$ hívás érkezik Poisson-eloszlás szerint, mennyi a szórás?

---
**Előző téma:** [← 12. Binomiális eloszlás](12_binomialis_eloszlas.md) · **Következő téma:** [14. Egyenletes eloszlás →](14_egyenletes_eloszlas.md)
