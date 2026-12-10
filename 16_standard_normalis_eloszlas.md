# 16. Standard normális eloszlás, standardizálás

*Ez a téma a `forrás/A normális eloszlás standardizálása.pdf` fő anyaga — a legfontosabb **gyakorlati** képlet az egész tárgyban, mert minden normális eloszlású valószínűségszámítás erre vezethető vissza.*

## Hol tartunk

A [15. témában](15_normalis_eloszlas.md) megismertük az $N(m,\sigma)$ normális eloszlást. A probléma: $F(x)$ integrálja ($\int e^{-t^2/2}\,\mathrm dt$) **nem fejezhető ki zárt alakban** elemi függvényekkel — nincs rá "képlet", amit be lehetne helyettesíteni. A megoldás: mindenkit egyetlen, rögzített esetre ($m=0,\sigma=1$) vezetünk vissza, és **csak ehhez az egy esethez** készítünk (vagy nézünk ki) táblázatot.

## Egyszerűen

Képzeld el, hogy van egy táblázatod, ami csak az $N(0,1)$ eloszlásra vonatkozó valószínűségeket tartalmazza. Ha a te konkrét problémád egy $N(20,\,0{,}4)$ eloszlású mennyiségről szól (pl. egy henger hossza), akkor **nem kell új táblázat** — elég a kérdéses értékeket egy egyszerű átalakítással "áttranszformálni" a standard esetre, és a meglévő táblázatból kiolvasni a választ. Ez az átalakítás a **standardizálás**.

## ⭐ Standard normális eloszlás — definíció

Az $N(0,1)$, azaz $m=0,\sigma=1$ paraméterű normális eloszlás a **standard normális eloszlás**. Sűrűség- és eloszlásfüggvényét külön jelöléssel látjuk el ($\varphi$ és $\Phi$):
$$\varphi(x)=\frac{1}{\sqrt{2\pi}}e^{-x^2/2},\qquad \Phi(x)=\frac{1}{\sqrt{2\pi}}\int_{-\infty}^x e^{-t^2/2}\,\mathrm dt$$

$\Phi$ értékei **táblázatban** vannak megadva (jellemzően csak $x\ge0$-ra, lásd lent a szimmetria miatt) — minden normális eloszlású valószínűséget erre a $\Phi$ függvényre vezetünk vissza.

## ⭐ Standardizálás — definíció és tétel

> **Definíció.** Ha $\xi$ $N(m,\sigma)$ eloszlású valószínűségi változó, akkor **standardizáltja** az
> $$\xi^*=\frac{\xi-M(\xi)}{D(\xi)}=\frac{\xi-m}{\sigma}$$
> valószínűségi változó. Ekkor $M(\xi^*)=0$ és $D(\xi^*)=1$.
>
> **Állítás.** $\xi^*$ standard normális eloszlású, eloszlásfüggvénye $\Phi$.

**Bizonyítás.**
$$P(\xi^*<x)=P\left(\frac{\xi-m}{\sigma}<x\right)=P(\xi<\sigma x+m)=F(\sigma x+m)=\frac{1}{\sigma\sqrt{2\pi}}\int_{-\infty}^{\sigma x+m}e^{-\frac{(t-m)^2}{2\sigma^2}}\,\mathrm dt$$
A $u=\dfrac{t-m}{\sigma}$ helyettesítéssel (ekkor a felső határ $t=\sigma x+m$ esetén $u=x$):
$$P(\xi^*<x)=\frac{1}{\sqrt{2\pi}}\int_{-\infty}^x e^{-u^2/2}\,\mathrm du=\Phi(x) \qquad\blacksquare$$

**⭐ Következmény (a legfontosabb gyakorlati képlet):** ha $\xi\sim N(m,\sigma)$, akkor az $F(x)$ eloszlásfüggvény értékeit a standard $\Phi$ függvénnyel így számítjuk ki:
$$\boxed{F(x)=\Phi\!\left(\frac{x-m}{\sigma}\right),\qquad x\in\mathbb R}$$

## 📍 Kidolgozott példa — henger hossza

Egy henger hossza normális eloszlású, várható értéke $20\text{ cm}$, szórása $0{,}4\text{ cm}$. Jelölje $\xi$ a henger hosszát ($m=20$, $\sigma=0{,}4$). Számítsuk ki:

**a) $P(\xi<20{,}5)$**
$$P(\xi<20{,}5)=F(20{,}5)=\Phi\!\left(\frac{20{,}5-20}{0{,}4}\right)=\Phi(1{,}25)=0{,}8944$$

**b) $P(\xi<19{,}7)$**
$$P(\xi<19{,}7)=F(19{,}7)=\Phi\!\left(\frac{19{,}7-20}{0{,}4}\right)=\Phi(-0{,}75)=1-\Phi(0{,}75)=1-0{,}7734=0{,}2266$$

**c) $P(19{,}5<\xi<20{,}5)$**

Itt felhasználjuk, hogy $P(a<\xi<b)=F(b)-F(a)$ (ld. [7. téma](07_eloszlasfuggveny.md)):
$$P(19{,}5<\xi<20{,}5)=F(20{,}5)-F(19{,}5)=\Phi(1{,}25)-\Phi(-1{,}25)=\Phi(1{,}25)-(1-\Phi(1{,}25))=2\Phi(1{,}25)-1$$
$$=2\cdot0{,}8944-1=0{,}7888$$

*(Ez az "a) feladat eredménye, kétszerezve, mínusz egy" trükk — $2\Phi(\lambda)-1$ alakban — nagyon gyakran előjön szimmetrikus intervallumoknál, érdemes megjegyezni.)*

## A $\Phi$ függvény tulajdonságai és a sűrűségfüggvény szimmetriája

A sűrűségfüggvény kapcsolata az eloszlásfüggvénnyel (deriválással, ld. [8. téma](08_suruseg_fuggveny.md)):
$$f(x)=\frac1\sigma\varphi\!\left(\frac{x-m}\sigma\right)$$

$\varphi$ **páros függvény** (a grafikonja szimmetrikus az $y$-tengelyre), ebből következik:
- a standard normális eloszlás szimmetrikus a $0$-ra;
- $\varphi$-nek $0$-ban van maximuma: $\varphi_{\max}=\varphi(0)=\dfrac{1}{\sqrt{2\pi}}$;
- $\varphi$-nek $\pm1$-nél vannak inflexiós pontjai (ennek megfelelően egy általános $N(m,\sigma)$ sűrűségfüggvénynek $m\pm\sigma$-nál).

**⭐ Nagyon hasznos azonosság** (mert a táblázatok jellemzően csak pozitív $x$-re adják meg $\Phi$-t):
$$\Phi(-x)=1-\Phi(x)$$

*Bizonyítás a sűrűségfüggvény párossága alapján:*
$$\Phi(-x)=\int_{-\infty}^{-x}\varphi(t)\,\mathrm dt=\int_x^{+\infty}\varphi(t)\,\mathrm dt=\int_{-\infty}^{+\infty}\varphi(t)\,\mathrm dt-\int_{-\infty}^x\varphi(t)\,\mathrm dt=1-\Phi(x)$$

**Következmény:** a $y=F(x)$ görbe az $(m,\,\tfrac12)$ pontra szimmetrikus, és $F(m)=\tfrac12$ — vagyis a normális eloszlás **mediánja pontosan $m$** (ugyanúgy, mint a módusza és várható értéke).

## ⭐ A "$k\sigma$-szabály"

A várható érték körüli $\lambda\sigma$ hosszú intervallumba esés valószínűsége:
$$P(|\xi-m|\le\lambda\sigma)=2\Phi(\lambda)-1$$

Ebből a gyakorlatban nagyon sokszor hivatkozott számok:
$$P(|\xi-m|\le\sigma)\approx0{,}683\qquad P(|\xi-m|\le2\sigma)\approx0{,}954\qquad P(|\xi-m|\le3\sigma)\approx0{,}997$$

Vagyis egy normális eloszlású változó **gyakorlatilag biztosan** (99,7% eséllyel) a várható értékétől számított 3 szóráson belül van — ez az alapja pl. a minőségbiztosításban elterjedt "$3\sigma$" gondolkodásnak.

## Gyakori hibák

- Standardizáláskor mindig **ugyanazt** a $\dfrac{x-m}{\sigma}$ átalakítást alkalmazzuk az összes határra — ha egy intervallum mindkét végét standardizálod, két *külön* $z$-értéket kapsz, ne keverd össze őket.
- $\Phi(-x)=1-\Phi(x)$, **nem** $-\Phi(x)$! Ez a leggyakoribb előjelhiba a témában.
- Figyelj, hogy $\sigma$-t (szórást) vagy $\sigma^2$-et (szórásnégyzetet) adott-e meg a feladat — a standardizálási képletben mindig $\sigma$ (a szórás) szerepel a nevezőben.

## Ellenőrizd magad

1. Vezesd le önállóan, miért $\Phi(-x)=1-\Phi(x)$!
2. A henger-példában mennyi $P(\xi>20{,}8)$?
3. Mit jelent gyakorlatilag, hogy egy normális eloszlású mennyiség "$3\sigma$-n belül van 99,7% eséllyel"? Hozz egy saját (nem henger) példát minőségbiztosítási kontextusból!

---
**Előző téma:** [← 15. Normális eloszlás](15_normalis_eloszlas.md) · **Következő téma:** [17. Csebisev-egyenlőtlenség →](17_csebisev_egyenlotlenseg.md)
