# 23. ⭐ Empirikus szórásnégyzet és várható értéke (bizonyítással); korrigált empirikus szórásnégyzet

## Hol tartunk

A [22. témában](22_statisztikai_fuggveny_mintakozep.md) a mintaközéppel (a várható érték becslésével) foglalkoztunk. Most a **szórásnégyzet** tapasztalati megfelelőjét vizsgáljuk — és itt bukkan fel a téma legfontosabb, legmeglepőbb eredménye: a "naiv" becslés **torzított**, és ki is számoljuk, pontosan mennyivel. Ez vezet át közvetlenül a [24–25. témákra](24_jo_becsles_kriteriumai.md) (torzítatlanság fogalma).

## Egyszerűen

A szórásnégyzet definíció szerint "az eltérések négyzetének átlaga a várható értéktől" (ld. [11. téma](11_szoras.md)). A mintából a legtermészetesebb módon úgy próbálnánk ezt megbecsülni, hogy a mintaelemek **mintaközéptől** vett eltéréseinek négyzetét átlagoljuk. A meglepő eredmény: ez **szisztematikusan alulbecsüli** az igazi szórásnégyzetet — mert a mintaközép mindig "ahhoz a konkrét mintához igazodik", amiből számoltuk, ezért az eltérések tőle kisebbek, mint a (nem ismert) valódi várható értéktől vett eltérések lennének.

## Definíció — empirikus (tapasztalati) szórásnégyzet

$$S_n^2=\frac1n\sum_{i=1}^n(\xi_i-\bar\xi)^2$$

## ⭐📍 Tétel és bizonyítás — az empirikus szórásnégyzet várható értéke

$$M(S_n^2)=\frac{n-1}{n}\,\sigma^2$$

**Bizonyítás.** Legyen $m=M(\xi)$. Alakítsuk át az eltérést úgy, hogy az ismeretlen $m$-et "beiktatjuk":
$$S_n^2=\frac1n\sum_{i=1}^n\big[(\xi_i-m)-(\bar\xi-m)\big]^2$$
$$=\frac1n\sum_{i=1}^n(\xi_i-m)^2-\frac2n(\bar\xi-m)\sum_{i=1}^n(\xi_i-m)+(\bar\xi-m)^2$$

Mivel $\sum_{i=1}^n(\xi_i-m)=n\bar\xi-nm=n(\bar\xi-m)$, a középső tag:
$$\frac2n(\bar\xi-m)\cdot n(\bar\xi-m)=2(\bar\xi-m)^2$$
tehát
$$S_n^2=\frac1n\sum_{i=1}^n(\xi_i-m)^2-2(\bar\xi-m)^2+(\bar\xi-m)^2=\frac1n\sum_{i=1}^n(\xi_i-m)^2-(\bar\xi-m)^2$$

Most vegyük mindkét oldal várható értékét. A várható érték additivitása miatt:
$$M(S_n^2)=\frac1n\sum_{i=1}^n M\big((\xi_i-m)^2\big)-M\big((\bar\xi-m)^2\big)$$

Az első tag minden egyes $M((\xi_i-m)^2)=D^2(\xi_i)=\sigma^2$ (ez a szórásnégyzet *definíciója*, ld. [11. téma](11_szoras.md)), tehát az $n$ darab $\sigma^2$ átlaga **is** $\sigma^2$. A második tag pedig éppen $D^2(\bar\xi)=\sigma^2/n$ (ld. [22. téma](22_statisztikai_fuggveny_mintakozep.md)). Tehát:
$$M(S_n^2)=\sigma^2-\frac{\sigma^2}{n}=\frac{n-1}{n}\sigma^2\qquad\blacksquare$$

**Miért kisebb, mint $\sigma^2$?** Mert az eltéréseket nem a valódi $m$-től, hanem a **mintából számolt** $\bar\xi$-től mérjük — és $\bar\xi$ definíció szerint éppen a mintához igazodik, ahhoz van a "legközelebb" (ez ugyanaz a jelenség, mint amit a bizonyítás fenti lépésében láttunk: a $\bar\xi$-től vett eltérések négyzetösszege mindig *legfeljebb akkora*, mint bármely más ponttól vett eltérésé — beleértve a valódi $m$-et is). Ezért az $S_n^2$ **torzított** (szisztematikusan alulbecsli $\sigma^2$-et).

## ⭐ Definíció — korrigált empirikus szórásnégyzet (definiálja!)

Mivel nagy $n$ esetén $\dfrac{n-1}{n}$ kevéssé tér el 1-től, nagy elemszámú mintából számolt empirikus szórásnégyzet várható értéke közelítőleg egyezik az elméleti szórásnégyzettel. Kisebb minta esetén azonban célszerűbb $\sigma^2$ közelítésére az ún. **korrigált empirikus szórásnégyzetet** használni:
$$S_n^{*2}=\frac{n}{n-1}S_n^2=\frac{\sum_{i=1}^n(\xi_i-\bar\xi)^2}{n-1}$$

**Tétel.** $M(S_n^{*2})=\sigma^2$ — ez **torzítatlan** becslése az elméleti szórásnégyzetnek.

**Bizonyítás.**
$$M(S_n^{*2})=\frac{n}{n-1}M(S_n^2)=\frac{n}{n-1}\cdot\frac{n-1}{n}\sigma^2=\sigma^2\qquad\blacksquare$$

*(A fenti korrigáló tényezőt a **nevező** cseréjével is megkaphatod: $S_n^2$ nevezője $n$; cseréld $n-1$-re, és automatikusan megkapod $S_n^{*2}$-et a $\sum(\xi_i-\bar\xi)^2$ számlálóból.)*

**Gyakorlati ökölszabály:** kis mintánál ($n$ kicsi) a korrigált alakot érdemes használni; nagy $n$-nél a kettő gyakorlatilag ugyanaz, mert $\dfrac{n-1}{n}\to1$.

## Gyakori hibák

- A bizonyításban a $-2(\bar\xi-m)^2+(\bar\xi-m)^2=-(\bar\xi-m)^2$ lépés könnyen elszámolható — érdemes lépésről lépésre, a füzetben is végigszámolni legalább egyszer.
- Ne keverd össze $S_n^2$-et (a "naiv", $n$ nevezős, **torzított** empirikus szórásnégyzetet) és $S_n^{*2}$-et (a **korrigált**, $n-1$ nevezős, torzítatlan alakot) — a ZH tipikusan a korrigáltat kérdezi "definiálja!" formában.
- $M(S_n^2)\ne\sigma^2$, de $M(S_n^2)\to\sigma^2$, ha $n\to\infty$ — ezt a tulajdonságot **aszimptotikus torzítatlanságnak** nevezzük (részletesen: [25. téma](25_torzitatlan_becslesek.md)).

## Ellenőrizd magad

1. Vezesd le önállóan, lépésről lépésre, a füzetedbe, hogy $M(S_n^2)=\frac{n-1}{n}\sigma^2$!
2. Miért torzított az $S_n^2$, és milyen irányban (túl- vagy alulbecsli $\sigma^2$-et)?
3. Definiáld pontosan a korrigált empirikus szórásnégyzetet, és mondd el, miért torzítatlan!

---
**Előző téma:** [← 22. Statisztikai függvény, mintaközép](22_statisztikai_fuggveny_mintakozep.md) · **Következő téma:** [24. A "jó" becslés kritériumai →](24_jo_becsles_kriteriumai.md)
