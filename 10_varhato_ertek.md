# 10. Várható érték

## Hol tartunk

Eddig az eloszlást (eloszlás-/sűrűségfüggvény) írtuk le teljes részletességgel. Most rátérünk azokra a **jellemző számokra**, amik egyetlen számmal összefoglalják az eloszlás legfontosabb tulajdonságait. A várható érték az eloszlás "helyét" (középpontját) jellemzi; a [11. témában](11_szoras.md) jövő szórás pedig a "szélességét" (ingadozását).

## Egyszerűen

Ha egy szerencsejátékot (vagy bármilyen véletlen kísérletet) nagyon sokszor megismételnél, és minden alkalommal feljegyeznéd az eredményt, a végén vett **átlag** egy adott szám körül stabilizálódna. Ez a szám a várható érték — az eloszlás "súlypontja". Mechanikai hasonlattal: ha az eloszlást egységnyi tömegként képzeled el a számegyenesen (ahol az "anyag" ott sűrűbb, ahol az érték valószínűbb), a várható érték pontosan ennek a tömegeloszlásnak a **súlypontja** — fizikailag ott "billenne egyensúlyba" egy mérleg.

## Definíciók

**Diszkrét eset:** a lehetséges értékek valószínűségekkel súlyozott átlaga:
$$M(\xi)=\sum_i x_i\,p_i$$

**Folytonos eset:**
$$M(\xi)=\int_{-\infty}^{+\infty} x\,f(x)\,\mathrm dx$$

*(Mindkét definíció ugyanazt a logikát követi: "érték × annak súlya/valószínűsége", összesítve.)*

## 📍 Kidolgozott példa — kockadobás (diszkrét)

Legyen $\xi$ egy szabályos kockadobás eredménye, minden érték $\dfrac16$ valószínűséggel:
$$M(\xi)=1\cdot\frac16+2\cdot\frac16+3\cdot\frac16+4\cdot\frac16+5\cdot\frac16+6\cdot\frac16=\frac{21}{6}=3{,}5$$

Ez azt jelenti: ha a kockát egyre többször dobjuk, és minden dobás után kiszámítjuk az addigi dobott pontszámok átlagát, ez az átlag egyre inkább **3,5 körül fog ingadozni** (annak ellenére, hogy a kocka maga sosem mutat 3,5-öt — ez csak az *átlag* stabilizálódási pontja, nem egy lehetséges dobási érték).

## 📍 Kidolgozott példa — céltábla (folytonos)

A [9. témában](09_valoszinusegek_suruseg_fuggvenybol.md) sűrűségfüggvénnyel ($f(x)=\tfrac{2}{R^2}x$, $0<x<R$):
$$M(\xi)=\int_0^R x\cdot\frac{2}{R^2}x\,\mathrm dx=\frac{2}{R^2}\left[\frac{x^3}{3}\right]_0^R=\frac{2}{3}R$$

Tehát a találatok átlagosan $\dfrac23R$ távolságra esnek a középponttól — érdemes megjegyezni, hogy ez **nem** $R/2$ (ami naiv módon elsőre adódhatna); a találatok a tábla szélei felé "sűrűbbek" (nagyobb $x$-nél nagyobb a sűrűség, hiszen nagyobb körgyűrűkbe nagyobb terület esik), ezért húzza az átlagot a középponttól kifelé.

## Tulajdonságai

$$M(c)=c \qquad M(c\xi)=c\,M(\xi)$$
$$M(\xi+\eta)=M(\xi)+M(\eta) \quad\text{(mindig igaz, függetlenség nélkül is!)}$$
$$\text{ha }\xi,\eta\text{ függetlenek: } M(\xi\eta)=M(\xi)\,M(\eta)$$

**Fontos tudnivaló:** az összeg várható értékére vonatkozó azonosság ($M(\xi+\eta)=M(\xi)+M(\eta)$) **mindig** igaz, akkor is, ha $\xi$ és $\eta$ nem függetlenek! Ez az, ami lehetővé teszi, hogy a [12. témánál](12_binomialis_eloszlas.md) a binomiális eloszlás várható értékét indikátorváltozók összegeként, egyszerű összeadással vezessük le. A szorzatra vonatkozó azonosság viszont **csak függetlenség** esetén igaz — ez a két szabály közti aszimmetria gyakori vizsgakérdés.

## Gyakori hibák

- $M(\xi+\eta)=M(\xi)+M(\eta)$ mindig igaz — ezt *nem* szabad összekeverni a szórásnégyzet összeadási szabályával ($D^2(\xi+\eta)=D^2(\xi)+D^2(\eta)$), ami **csak** független változókra igaz (lásd [11. téma](11_szoras.md)).
- A várható érték **nem feltétlenül** olyan érték, amit $\xi$ ténylegesen fel is tud venni (lásd a kockapélda 3,5-ös eredménye) — ez teljesen normális, nem hiba a számolásban.

## Ellenőrizd magad

1. Miért nem probléma, hogy a kockadobás várható értéke (3,5) nem lehetséges dobási eredmény?
2. Mi a különbség $M(\xi+\eta)=M(\xi)+M(\eta)$ és $M(\xi\eta)=M(\xi)M(\eta)$ érvényességi feltételei között?
3. Ha $\xi$ egy alkatrész hossza centiméterben, és $\eta=2{,}54\xi$ ugyanaz hüvelykben kifejezve, mi $M(\eta)$ a $M(\xi)$ tulajdonságai alapján?

---
**Előző téma:** [← 9. Valószínűségek a sűrűségfüggvényből](09_valoszinusegek_suruseg_fuggvenybol.md) · **Következő téma:** [11. Szórás és szórásnégyzet →](11_szoras.md)
