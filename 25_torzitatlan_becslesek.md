# 25. Torzítatlan becslések

## Hol tartunk

A [24. témában](24_jo_becsles_kriteriumai.md) bevezetett négy kritérium közül az elsőt dolgozzuk ki részletesen, konkrét példákkal. Ez a legkönnyebben ellenőrizhető tulajdonság — gyakorlatilag mindig csak egy várható érték kiszámítását igényli.

## Egyszerűen

Egy becslés torzítatlan, ha "átlagosan eltalálja" a valódi értéket — azaz ha sokszor megismételnénk a mintavételt és minden alkalommal kiszámolnánk a becslést, ezeknek a becsléseknek az átlaga pontosan a keresett paraméterhez tartana.

## Definíció

Ha az $\alpha_n=\alpha_n(\xi_1,\dots,\xi_n)$ statisztika az $a$ paraméter becslése, és
$$M(\alpha_n)=a$$
akkor $\alpha_n$ az $a$ **torzítatlan** becslése. Ha $M(\alpha_n)\ne a$, a becslés **torzított**.

## Fontos példák

- A **mintaközép** $\bar\xi$ torzítatlan becslése $M(\xi)$-nek: $M(\bar\xi)=M(\xi)$ (ld. [22. téma](22_statisztikai_fuggveny_mintakozep.md)).
- A **relatív gyakoriság** $k/n$ torzítatlan becslése $P(A)=p$-nek (ld. [18. téma](18_nagy_szamok_torvenyei.md): $M(\eta_n/n)=p$).
- A **korrigált** empirikus szórásnégyzet $S_n^{*2}$ torzítatlan becslése $\sigma^2$-nek (ld. [23. téma](23_empirikus_szorasnegyzet.md)).
- **Csapda:** a (nem korrigált) empirikus szórásnégyzet $S_n^2$ **torzított**! $M(S_n^2)=\dfrac{n-1}{n}\sigma^2\ne\sigma^2$ — de **aszimptotikusan torzítatlan**, mert $\lim_{n\to\infty}\dfrac{n-1}{n}\sigma^2=\sigma^2$.

## Definíció — aszimptotikusan torzítatlan becsléssorozat

Az $a$ paraméternek egy $\alpha_1,\alpha_2,\dots$ becsléssorozata **aszimptotikusan torzítatlan**, ha
$$\lim_{n\to\infty}M(\alpha_n)=a$$

**Egyszerűen:** a becslés maga lehet torzított véges $n$-re, de ahogy nő a mintaelemszám, a torzítás eltűnik — ez egy "gyengébb", de még mindig hasznos garancia egy becslésre.

## Nincs egyetlen torzítatlan becslés — tétel

Fontos tudni: a várható értéknek **nem csak** a mintaközép a torzítatlan becslése. Bármilyen
$$\alpha_n'=p_1\xi_1+p_2\xi_2+\dots+p_n\xi_n,\qquad\text{ahol }\sum_{i=1}^np_i=1$$
súlyozott számtani közép szintén torzítatlan becslése $M(\xi)$-nek (hiszen $M(\alpha_n')=\sum p_iM(\xi_i)=m\sum p_i=m$). A mintaközép csak az **egyik** (a leggyakrabban használt, és — mint a [24. témában](24_jo_becsles_kriteriumai.md) látott hatásossági kritérium szerint — általában a legkisebb szórású, tehát legjobb) torzítatlan becslés a sok lehetséges közül.

## Gyakori hibák

- A torzítatlanság **nem** garantálja, hogy egy *konkrét* becslés közel lesz a valódi értékhez — csak azt, hogy sok ismételt becslés *átlaga* lesz közel. Egy torzítatlan, de nagy szórású becslés egyedi esetben messze is eshet $a$-tól.
- Ne keverd össze a torzítatlanságot ("nulla a szisztematikus elcsúszás") az aszimptotikus torzítatlansággal ("a torzítás eltűnik, ahogy $n\to\infty$") — $S_n^2$ pont erre a megkülönböztetésre a tankönyvi példa.

## Ellenőrizd magad

1. Definiáld a torzítatlan becslést, és mondj két konkrét példát rá!
2. Miért torzított az $S_n^2$, és milyen értelemben mégis "majdnem jó" nagy $n$-re?
3. Igaz-e, hogy a mintaközép az egyetlen torzítatlan becslése a várható értéknek? Indokold!

---
**Előző téma:** [← 24. A "jó" becslés kritériumai](24_jo_becsles_kriteriumai.md) · **Következő téma:** [26. Konzisztens becslések →](26_konzisztens_becslesek.md)
