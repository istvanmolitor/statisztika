# 18. Nagy számok törvényei

## Hol tartunk

A [2. témában](02_relativ_gyakorisag_kolmogorov_axiomak.md) elfogadtuk a megfigyelést, hogy a relatív gyakoriság "stabilizálódik" — de ott ez csak tapasztalati megfigyelés volt. Most, a [17. téma](17_csebisev_egyenlotlenseg.md) Csebisev-egyenlőtlenségét felhasználva, ezt **matematikailag bizonyítjuk**.

## Egyszerűen

Ezek azok a tételek, amik matematikailag igazolják azt a tapasztalatot, hogy sok kísérlet átlaga stabilizálódik a várható érték körül. Más szóval: nagy számok törvénye **minden olyan matematikai tétel**, amely bizonyos feltételek mellett valószínűségi változók **számtani közepének stabilitását** mondja ki, ha a változók száma minden határon túl nő.

## ⭐ Bernoulli-tétel (a relatív gyakoriságra)

> Ha egy $p$ valószínűségű eseményre $n$ független kísérletet végzünk, és az esemény bekövetkezéseinek száma $\eta_n$, akkor bármely $\varepsilon>0$-ra
> $$P\left(\left|\frac{\eta_n}{n}-p\right|\ge\varepsilon\right)\le\frac{pq}{n\varepsilon^2}\qquad(q=1-p)$$

**📍 Levezetés.** A kétkimenetelű kísérletet $n$-szer egymástól függetlenül végrehajtva, az $A$ esemény bekövetkezéseinek száma $\eta_n$, egy $n,p$ paraméterű binomiális eloszlású változó (ld. [12. téma](12_binomialis_eloszlas.md)):
$$M(\eta_n)=np,\qquad D(\eta_n)=\sqrt{npq}$$

Alkalmazzuk a Csebisev-egyenlőtlenséget ([17. téma](17_csebisev_egyenlotlenseg.md)) a $\xi=\dfrac1n\eta_n$ valószínűségi változóra. Felhasználva a várható érték és szórás tulajdonságait (ld. [10–11. témák](10_varhato_ertek.md)):
$$M\left(\frac1n\eta_n\right)=\frac1nM(\eta_n)=p,\qquad D\left(\frac1n\eta_n\right)=\frac1nD(\eta_n)=\frac{\sqrt{npq}}{n}=\sqrt{\frac{pq}{n}}$$

A Csebisev-egyenlőtlenség szerint, $\lambda>0$-ra:
$$P\left(\left|\frac{\eta_n}{n}-p\right|\ge\lambda\sqrt{\frac{pq}n}\right)\le\frac1{\lambda^2}$$

Ha $\varepsilon=\lambda\sqrt{pq/n}$-et helyettesítünk (azaz $\lambda=\varepsilon\sqrt{n/(pq)}$):
$$P\left(\left|\frac{\eta_n}{n}-p\right|\ge\varepsilon\right)\le\frac{pq}{n\varepsilon^2}\qquad\blacksquare$$

**Következmény 1.** Rögzített $\varepsilon>0$ és elég nagy $n$ mellett $P\left(\left|\dfrac{\eta_n}{n}-p\right|\ge\varepsilon\right)$ tetszőlegesen kicsivé tehető — vagyis nagy valószínűséggel az esemény relatív gyakorisága legfeljebb $\varepsilon$-nal tér el a valódi valószínűségétől. **Ez adja a matematikai alapot** a [2. témában](02_relativ_gyakorisag_kolmogorov_axiomak.md) tapasztalati megfigyeléshez.

**Következmény 2.** Mivel $pq=p(1-p)\le\dfrac14$ minden $p\in[0,1]$-re (ez a $p=1/2$-nél felvett maximum), ezért
$$P\left(\left|\frac{\eta_n}{n}-p\right|\ge\varepsilon\right)\le\frac{1}{4n\varepsilon^2}$$
— egy $p$-től **teljesen független**, csak $n$-től és $\varepsilon$-tól függő korlát.

## ⭐ Nagy számok törvénye — a számtani közép stabilitása (általános eset)

> Ha $\xi_1,\dots,\xi_n$ függetlenek, azonos várható értékűek és szórásúak ($M(\xi_i)=m$, $D(\xi_i)=\sigma$ minden $i$-re), akkor bármely $\varepsilon>0$-ra
> $$P\left(\left|\frac{\xi_1+\dots+\xi_n}{n}-m\right|\ge\varepsilon\right)\le\frac{\sigma^2}{\varepsilon^2n}$$

**Ez a Bernoulli-tétel direkt általánosítása** — a Csebisev-egyenlőtlenséget alkalmazzuk a mintaközépre (ld. [22. téma](22_statisztikai_fuggveny_mintakozep.md)): az átlag várható értéke $m$, szórása $\sigma/\sqrt n$ (ld. ugyanott), és ugyanazt a helyettesítéses lépést végezzük el, mint fent.

**Jelentés:** elég sok független mérés **átlaga** nagy valószínűséggel közel van a várható értékhez — minél nagyobb $n$, annál szűkebb korlátot kapunk az eltérésre.

## Gyakori hibák

- A Bernoulli-tétel és az általános nagy számok törvénye **ugyanarra az elvre** épül (Csebisev + átlag szórásának $1/\sqrt n$ csökkenése) — ha az egyiket érted, a másik csak "ugyanaz, más jelölésekkel".
- Ne feledd: ez egy **Csebisev-alapú**, tehát durva, de **univerzális** becslés — a [19. téma](19_centralis_hataroszlas_tetel.md) CLT-je ugyanerre a helyzetre sokkal élesebb (pontosabb) becslést ad, ha $n$ elég nagy.

## Ellenőrizd magad

1. Vezesd le önállóan a Bernoulli-tételt, a Csebisev-egyenlőtlenségből kiindulva!
2. Miért igaz, hogy $pq\le\dfrac14$ minden $p\in[0,1]$-re?
3. Mi a gyakorlati jelentése annak, hogy a nagy számok törvénye a mintaközép szórásának $\sigma/\sqrt n$-es csökkenését használja ki?

---
**Előző téma:** [← 17. Csebisev-egyenlőtlenség](17_csebisev_egyenlotlenseg.md) · **Következő téma:** [19. Centrális határeloszlás-tétel →](19_centralis_hataroszlas_tetel.md)
