# 22. Statisztikai függvény fogalma, tapasztalati jellemzők, mintaközép várható értéke és szórásnégyzete

## Hol tartunk

A [21. témában](21_tapasztalati_eloszlasfuggveny.md) a teljes eloszlást közelítettük a mintából. Most leszűkítjük a kérdést: ha csak **egyetlen jellemző számot** (pl. a várható értéket) akarunk becsülni, milyen mennyiséget számoljunk a mintából, és hogyan viselkedik ez a mennyiség? Ez a kérdés közvetlenül megalapozza a [23–27. témákat](23_empirikus_szorasnegyzet.md) (empirikus szórásnégyzet, becsléselmélet, ML módszer).

## Egyszerűen

Szórás, várható érték stb. — ezekre az **elméleti** jellemzőkre a mintaelemekből próbálunk következtetni úgy, hogy a $\xi_1,\dots,\xi_n$ mintán különböző ($n$-változós) függvényeket értelmezünk. Mivel a mintaelemek maguk is valószínűségi változók, az ezekből képzett függvény **is** valószínűségi változó — ennek van saját eloszlása, várható értéke, szórása, és pont ezeket a tulajdonságokat fogjuk vizsgálni.

## Definíció — statisztikai függvény (statisztika)

A mintaelemek bármely
$$\alpha_n=\alpha_n(\xi_1,\dots,\xi_n)$$
függvényét **statisztikai függvénynek** nevezzük. Mivel a mintaelemek maguk is valószínűségi változók, **a statisztika is valószínűségi változó** — van eloszlása, várható értéke, szórása.

**Megjegyzés:** a konkrét mintából (a megfigyelt $x_1,\dots,x_n$ számokból) kapott $\alpha_n(x_1,\dots,x_n)$ numerikus érték viszont már nem valószínűségi változó, hanem egy konkrét szám — ezt (a kapott konkrét értéket) nevezzük **statisztikának** a szűkebb (hétköznapi) értelemben.

## Tapasztalati jellemzők

Ugyanúgy, ahogy az elméleti eloszlásnak van várható értéke, szórása, módusza, mediánja, a **mintából** is számolhatunk ezeknek megfelelő, "tapasztalati" (empirikus) megfelelőket:
- **mintaközép** ($\bar\xi$) — a várható érték tapasztalati megfelelője,
- **empirikus szórás(négyzet)** ($S_n^2$, $S_n$) — a szórás(négyzet) tapasztalati megfelelője (részletesen: [23. téma](23_empirikus_szorasnegyzet.md)),
- tapasztalati módusz, medián — a leggyakoribb, illetve a mintát két egyenlő részre osztó érték.

## ⭐ Mintaközép (átlag)

$$\bar\xi=\frac{\xi_1+\xi_2+\dots+\xi_n}{n}$$

Ez az **elméleti várható érték közelítésére szolgáló** statisztika (ne feledd: $\bar\xi$ maga is valószínűségi változó, hiszen a $\xi_i$-k is azok).

## ⭐ Tétel — a mintaközép várható értéke és szórása

> Ha $M(\xi)=m$ és $D^2(\xi)=\sigma^2$, akkor az $n$ elemű, $\xi$-re vonatkozó statisztikai mintából számolt $\bar\xi$ mintaközép
> $$M(\bar\xi)=m,\qquad D^2(\bar\xi)=\frac{\sigma^2}{n},\qquad D(\bar\xi)=\frac{\sigma}{\sqrt n}$$

**Bizonyítás.** A várható érték tulajdonságai alapján (ld. [10. téma](10_varhato_ertek.md), ehhez nem kell függetlenség):
$$M(\bar\xi)=\frac1n\big[M(\xi_1)+M(\xi_2)+\dots+M(\xi_n)\big]=\frac1n\cdot nm=m$$

A szórásnégyzetnél kihasználjuk a mintaelemek **függetlenségét** (ld. [11. téma](11_szoras.md), a négyzetek összeadási szabálya csak függetlenségnél igaz):
$$D^2(\bar\xi)=\frac{1}{n^2}\big[D^2(\xi_1)+D^2(\xi_2)+\dots+D^2(\xi_n)\big]=\frac{1}{n^2}\cdot n\sigma^2=\frac{\sigma^2}{n}\qquad\blacksquare$$

*(A $\dfrac{1}{n^2}$ onnan jön, hogy $D^2(c\xi)=c^2D^2(\xi)$ — itt $c=\dfrac1n$, és ezt minden tagra alkalmazzuk, mielőtt összeadnánk a szórásnégyzeteket.)*

## Jelentés

A mintaközép a valódi várható érték körül ingadozik, és a szórása $n$ növelésével $\sqrt n$ ütemben csökken — **minél nagyobb a minta, annál pontosabb a becslés**. Ez pontosan az a mennyiségi összefüggés, amit a [18. téma](18_nagy_szamok_torvenyei.md) (nagy számok törvénye) és a [19. téma](19_centralis_hataroszlas_tetel.md) (CLT) is felhasznál: a CLT szerint, nagy $n$-re, $\bar\xi$ közelítőleg $N\!\left(m,\ \dfrac{\sigma}{\sqrt n}\right)$ eloszlású — akkor is, ha az eredeti $\xi$ egyáltalán nem normális eloszlású!

## Gyakori hibák

- A szórásnégyzetre vonatkozó képletben az osztó $n^2$ (nem $n$) a zárójel *előtt* — ez okozza végül az $n$-es (és nem $n^2$-es) osztót a végeredményben, mert a zárójelben $n$ db $\sigma^2$ összege $n\sigma^2$.
- $D(\bar\xi)=\sigma/\sqrt n$ **csökken** $n$ növelésével, de **sosem lesz nulla** véges $n$-re — csak a határértékben ($n\to\infty$) tart 0-hoz.

## Ellenőrizd magad

1. Miért kell a mintaelemek **függetlensége** a $D^2(\bar\xi)=\sigma^2/n$ képlet bizonyításához, de a $M(\bar\xi)=m$ képletéhez nem?
2. Ha egy mérés szórása $\sigma=8$, hány elemű mintával érhető el, hogy a mintaközép szórása legfeljebb $1$ legyen?
3. Milyen kapcsolat van a mintaközép viselkedése és a centrális határeloszlás-tétel ([19. téma](19_centralis_hataroszlas_tetel.md)) között?

---
**Előző téma:** [← 21. Tapasztalati eloszlásfüggvény](21_tapasztalati_eloszlasfuggveny.md) · **Következő téma:** [23. Empirikus és korrigált empirikus szórásnégyzet →](23_empirikus_szorasnegyzet.md)
