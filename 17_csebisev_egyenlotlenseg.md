# 17. ⭐ Csebisev-egyenlőtlenség

## Hol tartunk

Eddig **konkrét, nevezetes eloszlásokról** (binomiális, Poisson, normális stb.) volt szó, és mindegyiknél pontosan ki tudtuk számolni a valószínűségeket. Mi van akkor, ha az eloszlás **típusát egyáltalán nem ismerjük**, csak a várható értéket és a szórást? A Csebisev-egyenlőtlenség erre ad választ — ez vezet át minket a [18–19. témákra](18_nagy_szamok_torvenyei.md) (nagy számok törvényei, centrális határeloszlás-tétel).

## Egyszerűen

Ez egy "biztonsági" egyenlőtlenség: **bármely** eloszlásra (aminek van szórása) ad egy felső becslést arra, mennyire térhet el a változó a várható értékétől — anélkül, hogy ismernénk a pontos eloszlást. Az ára: mivel semmit nem tesz fel az eloszlás alakjáról, a becslése **nagyon pesszimista** (durva) — de pont ez a durvaság az, ami miatt *univerzálisan*, bármilyen eloszlásra alkalmazható.

## ⭐ Kimondás (mondja ki!)

> **Tétel (Csebisev-egyenlőtlenség).** Ha $\xi$ valószínűségi változó szórása létezik, akkor bármely $\lambda>0$-ra
> $$P\big(|\xi-M(\xi)|\ge\lambda D(\xi)\big)\le\frac{1}{\lambda^2}$$

Szóban: annak a valószínűsége, hogy a változó a várható értékétől **legalább $\lambda$-szoros szórásnyira** tér el, **legfeljebb** $\dfrac{1}{\lambda^2}$.

## 📍 Bizonyítás (diszkrét esetre)

Legyen $\xi$ az $x_1,\dots,x_n$ értékeket $p_1,\dots,p_n$ valószínűséggel felvevő változó, $M(\xi)=m$, $D(\xi)=\sigma$. A szórásnégyzet definíció szerint:
$$\sigma^2=\sum_{i=1}^n(x_i-m)^2p_i$$

Rögzítsünk egy $\lambda>0$-t, és vizsgáljuk **csak azokat** az indexeket, amelyekre $|x_i-m|\ge\lambda\sigma$ — ezeknél a tagoknál $(x_i-m)^2\ge\lambda^2\sigma^2$. Ha ezekre az indexekre $\sum'$ jelöli az összegzést, akkor (mivel minden tag nemnegatív, az összes tagra vett összeg legalább akkora, mint a csak ezekre a tagokra vett részösszeg):
$$\sigma^2\ge\sum{}'(x_i-m)^2p_i\ge\lambda^2\sigma^2\sum{}'p_i$$

Mivel $\sum'p_i$ éppen annak a valószínűsége, hogy $\xi$ az $m$-től legalább $\lambda\sigma$-ra eltér:
$$\sigma^2\ge\lambda^2\sigma^2\,P\big(|\xi-m|\ge\lambda\sigma\big)$$

Ha $\sigma\ne0$, mindkét oldalt $\lambda^2\sigma^2$-tel osztva:
$$P\big(|\xi-m|\ge\lambda\sigma\big)\le\frac{1}{\lambda^2}\qquad\blacksquare$$

(Ha $\sigma=0$, az egyenlőtlenség triviálisan teljesül, hiszen $\xi$ ekkor konstans, és a bal oldal $0$.)

## Előny és hátrány

- **Előny:** bármilyen eloszlásra igaz, amelynek van szórása — nem kell ismerni az eloszlás típusát, elég a várható érték és a szórás.
- **Hátrány:** éppen ezért elég **durva** (pesszimista) becslés. Például normális eloszlásnál a valódi $P(|\xi-m|\ge2\sigma)\approx0{,}046$ (lásd [16. téma](16_standard_normalis_eloszlas.md), "$k\sigma$-szabály"), míg Csebisev csak $\le\dfrac{1}{2^2}=0{,}25$-öt garantál — ez közel **ötször** akkora, mint a valódi érték!
- $0<\lambda\le1$ esetén az egyenlőtlenség **triviálisan** teljesül, hiszen $\dfrac1{\lambda^2}\ge1$, és minden valószínűség $\le1$ — a Csebisev-egyenlőtlenség csak $\lambda>1$-re ad valódi (nem triviális) információt.

## Gyakorlati alkalmazás — mintaelemszám becslése

A Csebisev-egyenlőtlenség gyakran arra használatos, hogy megbecsüljük, **mekkora minta** kell egy adott pontosság/biztonság eléréséhez — ezt a `teszt_vizsga_1.md` 4. feladata dolgozza ki részletesen (összevetve a centrális határeloszlás-tétel, [19. téma](19_centralis_hataroszlas_tetel.md), sokkal élesebb becslésével).

## Gyakori hibák

- A ZH-n a tételt **pontosan** így kell kimondani, a $\lambda D(\xi)$ formával (nem pedig egy általános $\varepsilon$-nal) — érdemes szó szerint megjegyezni, hogy "legalább $\lambda$-szoros szórásnyi eltérés".
- Ne feledd a feltételt: **a szórásnak léteznie kell** — ha egy eloszlásnak nincs véges szórása, a Csebisev-egyenlőtlenség nem alkalmazható.
- Csebisev **felső korlátot** ad a nagy eltérés valószínűségére, nem a *pontos* valószínűséget — ne mondd, hogy "$P(\dots)=\frac{1}{\lambda^2}$", csak azt, hogy $P(\dots)\le\frac1{\lambda^2}$.

## Ellenőrizd magad

1. Mondd ki pontosan a Csebisev-egyenlőtlenséget, és magyarázd el, miért igaz $\lambda\le1$-re triviálisan!
2. Vezesd le önállóan a bizonyítást, a füzetedből eltakarva a fenti levezetést!
3. Ha egy változó szórása $\sigma=4$, legfeljebb mekkora a valószínűsége, hogy a várható értékétől legalább 10-zel eltér?

---
**Előző téma:** [← 16. Standard normális eloszlás](16_standard_normalis_eloszlas.md) · **Következő téma:** [18. Nagy számok törvényei →](18_nagy_szamok_torvenyei.md)
