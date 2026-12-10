# 19. Centrális határeloszlás-tétel (CLT)

## Hol tartunk

Ez a B) fejezet záró, és talán legmélyebb tétele: megmagyarázza, **miért olyan gyakori a normális eloszlás a valóságban** (amit a [15. témában](15_normalis_eloszlas.md) csak kijelentettünk, itt bizonyítjuk is az intuíciót). Egyben áthidalja a valószínűségszámítást és a statisztikát: a C) fejezet (20–27. témák) becslései mind azon az intuíción alapulnak, hogy minták átlagai közelítőleg normális eloszlásúak.

## Egyszerűen

Ha nagyon sok, egymástól független, azonos eloszlású véletlen mennyiséget összeadunk, az összeg (megfelelően standardizálva) **közelítőleg mindig normális eloszlású lesz** — függetlenül attól, milyen volt az **eredeti** eloszlás! Ez meglepő: nem számít, hogy az egyes tagok kockadobásból, selejtszámból vagy bármi másból jönnek — elég sok független, azonos eloszlású tag összeadásával mindig "normálishoz közeli" eredményt kapunk.

## Kiindulás

Legyenek $\xi_1,\xi_2,\dots,\xi_n$ függetlenek, azonos eloszlásúak, $m=M(\xi_i)$, $\sigma=D(\xi_i)$ ($i=1,\dots,n$). Jelölje $\eta_n=\xi_1+\xi_2+\dots+\xi_n$ az összeget. A várható érték és szórás tulajdonságai alapján (ld. [10–11. témák](10_varhato_ertek.md)):
$$M(\eta_n)=nm,\qquad D(\eta_n)=\sigma\sqrt n$$

A standardizált összeg (ld. [16. téma](16_standard_normalis_eloszlas.md) standardizálás fogalma):
$$\eta_n^*=\frac{\eta_n-nm}{\sigma\sqrt n}$$

## ⭐ Tétel (központi/centrális határeloszlás-tétel)

> Ha $\xi_1,\dots,\xi_n$ függetlenek, azonos eloszlásúak, $m=M(\xi_i)$, $\sigma=D(\xi_i)$, akkor összegük standardizáltja $n\to\infty$ esetén **határeloszlásban** standard normális eloszlású-hoz tart:
> $$\forall x\in\mathbb R:\quad \lim_{n\to\infty}P\left(\frac{\xi_1+\dots+\xi_n-nm}{\sigma\sqrt n}<x\right)=\Phi(x)$$

**Gyakorlati alakban**, nagy $n$-re:
$$\xi_1+\dots+\xi_n\ \approx\ N(nm,\ \sigma\sqrt n)$$

## Kapcsolat a binomiális eloszlással (Moivre–Laplace-tétel)

A binomiális eloszlású valószínűségi változó ($\xi\sim B(n,p)$) maga is felírható azonos eloszlású, független indikátorváltozók összegeként (ld. [12. téma](12_binomialis_eloszlas.md) levezetése): $\xi=\eta_1+\dots+\eta_n$. A CLT szerint tehát nagy $n$-re a binomiális eloszlás **jól közelíthető** a normális eloszlással — ez a CLT speciális esete, amit **Moivre–Laplace-tételnek** neveznek. Hasonló okból (sok független, azonos eloszlású tag összege) közelíthető normálissal nagy mintaszám esetén a gamma- és a khí-négyzet eloszlás is.

## Gyakorlati jelentősége — miért fontos ez a téma?

1. **Megmagyarázza a normális eloszlás egyetemességét** ([15. téma](15_normalis_eloszlas.md) bevezetőjében ígért magyarázat): ha egy mennyiséget sok apró, független hatás összegez, az eredmény közelítőleg normális lesz, *akármi* legyen is az egyes hatások saját eloszlása.
2. **A statisztika egész épülete erre támaszkodik:** a C) fejezetben ([20–27. témák](20_statisztika_alapfeladata.md)) a mintaközép ($\bar\xi$) nagy $n$-re közelítőleg normális eloszlású lesz a CLT miatt — ez teszi lehetővé, hogy konfidencia-intervallumokat (ha azokra is készülünk) normális eloszlás alapján számoljunk, még akkor is, ha az eredeti $\xi$ nem normális.
3. **Élesebb becslést ad, mint a Csebisev-alapú [18. téma](18_nagy_szamok_torvenyei.md)** nagy számok törvénye — ezt a `teszt_vizsga_1.md` 4. feladata számszerűen is illusztrálja: ugyanarra a kérdésre a CLT lényegesen kisebb szükséges mintaelemszámot ad, mint a Csebisev-egyenlőtlenség, mert kihasználja az eloszlás *alakjára* vonatkozó plusz információt (hogy az közelítőleg normális), nem csak a szórást.

## Gyakori hibák

- A CLT **határeloszlás-tétel** — azaz csak a $n\to\infty$ határértékről szól, véges $n$-re csak **közelítést** ad (nem pontos eredményt). Minél nagyobb $n$, annál jobb a közelítés.
- Ne keverd össze a nagy számok törvényével ([18. téma](18_nagy_szamok_torvenyei.md)): a nagy számok törvénye azt mondja, az átlag *közel lesz* $m$-hez; a CLT azt mondja meg, **milyen alakú** az átlag körüli ingadozás (normális) — ez utóbbi lényegesen több, pontosabb információ.
- A tétel feltétele a **függetlenség és azonos eloszlás** — ha ezek nem teljesülnek, a CLT alapváltozata nem alkalmazható közvetlenül.

## Ellenőrizd magad

1. Mi a különbség a nagy számok törvénye és a centrális határeloszlás-tétel állítása között?
2. Hogyan kapcsolódik a Moivre–Laplace-tétel a CLT-hez?
3. Miért ad a CLT élesebb (pontosabb) becslést, mint a Csebisev-egyenlőtlenségen alapuló nagy számok törvénye?

---
**Előző téma:** [← 18. Nagy számok törvényei](18_nagy_szamok_torvenyei.md) · **Következő téma:** [20. A statisztika fogalma, feladata, becsléselmélet fogalma →](20_statisztika_alapfeladata.md)
