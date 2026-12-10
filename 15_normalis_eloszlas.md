# 15. Normális eloszlás

## Hol tartunk

Ez a tárgy legfontosabb folytonos eloszlása — rengeteg más téma épül rá: a [16. téma](16_standard_normalis_eloszlas.md) (standardizálás), a [19. téma](19_centralis_hataroszlas_tetel.md) (centrális határeloszlás-tétel, ami megmagyarázza, *miért* ilyen gyakori), és a `teszt_vizsga_1.md` 3. feladata is erre épül.

## Egyszerűen

A normális eloszlás ("haranggörbe", "Gauss-görbe") a **mérési hibák és sok apró véletlen hatás eloszlása**. Akkor jelenik meg, ha egy mennyiséget (1) sok, (2) egymástól független, (3) egyenként kis hatású, (4) **összeadódó** véletlen tényező alakít ki — ezt majd szigorúan is igazolja a centrális határeloszlás-tétel ([19. téma](19_centralis_hataroszlas_tetel.md)). Gyakorlati példák: gyártott alkatrészek mérete (sok apró gyártási ingadozás összege), mérési hibák, emberek testmagassága.

## Definíció

$\xi$ $m,\sigma$ paraméterű ($m\in\mathbb R$, $\sigma>0$) normális eloszlású, jele $N(m,\sigma)$, ha a sűrűségfüggvénye
$$f(x)=\frac{1}{\sigma\sqrt{2\pi}}\,e^{-\frac{(x-m)^2}{2\sigma^2}},\qquad x\in\mathbb R$$

Ez a jellegzetes "harang alakú" görbe: $m$-nél van a csúcsa (szimmetriatengelye), és $\sigma$ szabja meg, milyen "széles"/"lapos" a harang.

## Kulcsképlet — a paraméterek közvetlen jelentése

$$\xi\sim N(m,\sigma)\quad\Rightarrow\quad M(\xi)=m,\qquad D(\xi)=\sigma$$

Tehát a két paraméter jelentése **közvetlen**: $m$ pontosan a várható érték, $\sigma$ pontosan a szórás — nincs köztük bonyolultabb összefüggés, mint a legtöbb más eloszlásnál.

## 📍 Vázlatos levezetés — $M(\xi)=m$

$$M(\xi)=\int_{-\infty}^{+\infty}x\cdot\frac{1}{\sigma\sqrt{2\pi}}e^{-\frac{(x-m)^2}{2\sigma^2}}\,\mathrm dx$$

A $u=\dfrac{x-m}{\sigma}$ helyettesítéssel ($x=\sigma u+m$, $\mathrm dx=\sigma\,\mathrm du$):
$$M(\xi)=\int_{-\infty}^{+\infty}(\sigma u+m)\cdot\frac{1}{\sqrt{2\pi}}e^{-u^2/2}\,\mathrm du=\underbrace{\sigma\int_{-\infty}^{+\infty}u\cdot\frac{1}{\sqrt{2\pi}}e^{-u^2/2}\,\mathrm du}_{=0}+\ m\underbrace{\int_{-\infty}^{+\infty}\frac{1}{\sqrt{2\pi}}e^{-u^2/2}\,\mathrm du}_{=1}$$

Az első integrál **0**, mert egy páratlan függvényt ($u\cdot e^{-u^2/2}$) integrálunk szimmetrikusan $-\infty$-től $+\infty$-ig; a második integrál **1**, mert ez éppen a standard normális sűrűségfüggvény (lásd [16. téma](16_standard_normalis_eloszlas.md)) teljes területe. Tehát $M(\xi)=m\cdot1=m$. $\blacksquare$

*(A $D^2(\xi)=\sigma^2$ levezetése hasonlóan megy, parciális integrálással — a lényeg ugyanaz a helyettesítéses trükk.)*

## Gyakori hibák

- Ne keverd össze $\sigma$ (a szórás, a sűrűségfüggvény képletében) és $\sigma^2$ (a szórásnégyzet) szerepét — időnként a feladat a szórásnégyzetet adja meg paraméterként, ilyenkor figyelni kell, melyiket kell gyökvonni.
- A normális eloszlás sűrűségfüggvénye **sosem ér el nullát**, de minden véges $x$-re pozitív — az eloszlás elméletileg a teljes számegyenesen értelmezett, bár a gyakorlatban a $3\sigma$-n túli értékek elhanyagolhatóan ritkák (lásd [16. téma](16_standard_normalis_eloszlas.md), "$k\sigma$-szabály").

## Ellenőrizd magad

1. Miért $0$ az $M(\xi)=m$ levezetésben szereplő első integrál?
2. Mi a kapcsolat $m,\sigma$ paraméterek és a várható érték/szórás között?
3. Két normális eloszlású mennyiség közül melyik "szélesebb" haranggörbéjű: az, amelyiknek $\sigma=2$, vagy amelyiknek $\sigma=5$?

---
**Előző téma:** [← 14. Egyenletes eloszlás](14_egyenletes_eloszlas.md) · **Következő téma:** [16. Standard normális eloszlás, standardizálás →](16_standard_normalis_eloszlas.md)
