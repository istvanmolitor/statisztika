# 1. Véletlen kísérlet, esemény, eseménytér, partíció

## Hol tartunk

Ez az egész tárgy első köve: mielőtt számokról (valószínűségekről) beszélhetnénk, tisztázni kell a **nyelvet**, amin a véletlen jelenségeket leírjuk. Minden, ami ezután jön (valószínűség, valószínűségi változó, eloszlás), erre a néhány alapfogalomra épül.

## Egyszerűen

Képzelj el bármilyen helyzetet, aminek nem tudod előre megmondani az eredményét: kockadobás, holnapi időjárás, egy alkatrész selejtes-e. Ez egy **véletlen kísérlet**. A lehetséges kimenetelek összessége az **eseménytér**. Egy **esemény** nem más, mint "a kimenetelek egy csoportja, amire kíváncsiak vagyunk" — pl. "páros számot dobtam", "esni fog", "a termék selejtes".

A trükk, ami az egész tárgyat működővé teszi: az eseményeket **halmazként** kezeljük. Ha egyszer ezt elfogadod, onnantól minden halmazművelet (unió, metszet, komplementer), amit már ismersz, azonnal használható lesz eseményekre is.

## Pontos definíciók

- **Kísérlet (véletlen jelenség):** olyan eljárás vagy megfigyelés, amelynek több lehetséges kimenetele van, és a feltételek rögzítettek, mégsem tudjuk előre megmondani, melyik következik be. (Pl. kockadobás, mintavétel, hívásszám mérése.)
- **Elemi esemény** ($\omega$): a kísérlet egy konkrét, tovább már nem bontható kimenetele.
- **Eseménytér** ($\Omega$): az összes lehetséges elemi esemény halmaza. Lehet véges (kockadobás: $\{1,\dots,6\}$), megszámlálhatóan végtelen (hívásszám: $\{0,1,2,\dots\}$), vagy akár egy teljes intervallum (élettartam: $[0,\infty)$).
- **Esemény** ($A, B, \dots$): az eseménytér egy részhalmaza. Az $A$ esemény **bekövetkezik**, ha a ténylegesen megfigyelt elemi esemény $A$ eleme.
- **Biztos esemény:** maga $\Omega$ — mindig bekövetkezik.
- **Lehetetlen esemény:** az üres halmaz $\emptyset$ — soha nem következik be.

**⭐ Műveletek eseményeken** (mivel halmazok, minden halmazművelet érvényes rájuk):

| Jelölés | Jelentés |
|---|---|
| $A+B$ (vagy $A\cup B$) | $A$ **vagy** $B$ (vagy mindkettő) bekövetkezik |
| $AB$ (vagy $A\cap B$) | $A$ **és** $B$ is bekövetkezik |
| $\bar A$ | $A$ **nem** következik be (komplementer) |
| $A-B$ | $A$ bekövetkezik, de $B$ nem |
| $AB=\emptyset$ | $A$ és $B$ **kizáró** (egyszerre nem következhetnek be) |

**Alapvető algebrai azonosságok** (ugyanazok, mint halmazoknál): kommutativitás ($A+B=B+A$, $AB=BA$), asszociativitás, és a két disztributivitási szabály:
$$A(B+C)=AB+AC \qquad A+BC=(A+B)(A+C)$$

## Konkrét példák (a kockából kiindulva)

Legyen a kísérlet egy szabályos kockadobás: $\Omega=\{1,2,3,4,5,6\}$.
- $A=\{2,4,6\}$ — "páros számot dobtam".
- $B=\{3,5\}$ — ($A+B=\{2,3,4,5,6\}$, $AB=\emptyset$ — $A$ és $B$ kizáróak, hiszen nincs közös elemük).
- Ha $A=\{3,5\}$, akkor $\bar A=\{1,2,4,6\}$ (a komplementer mindig $\Omega$-hoz képest értendő).
- Ha $A=\{3,5\}$ és $B=\{1,2,3,4\}$, akkor $A-B=\{5\}$ (ami benne van $A$-ban, de nincs $B$-ben).

*(Lottónál pl. $\Omega$ mind a $\binom{90}{5}$ lehetséges húzás halmaza — ilyenkor az eseménytér csillagászati méretű, de a fogalom ugyanaz.)*

## ⭐ Az eseménytér partíciója (teljes eseményrendszer)

Ez a fogalom nagyon sokszor előkerül később (teljes valószínűség tétele, Bayes-tétel), ezért külön kiemeljük.

> Az $A_1, A_2, \dots$ események **teljes eseményrendszert** (partíciót) alkotnak, ha
> 1. **páronként kizárók**: $A_iA_j=\emptyset$, ha $i\ne j$, és
> 2. **összegük a biztos esemény**: $A_1+A_2+\dots=\Omega$.

**Egyszerűen:** a kísérletnek **pontosan egy** $A_i$ következik be — nincs átfedés (kizáróak), és nincs "kimaradó" kimenetel (lefedik az egész $\Omega$-t.)

**Tipikus példa:** egy üzem három gépen ($A$, $B$, $C$) állít elő egy terméket; minden egyes legyártott darab *pontosan* az egyik gépről származik — ez a három esemény teljes eseményrendszer. Ez a felállás alapozza meg a teljes valószínűség tételét és a Bayes-tételt (lásd [5. téma](05_teljes_valoszinuseg_bayes_tetel.md)).

## Gyakori hibák

- **Esemény vs. elemi esemény összekeverése.** $\{4\}$ egy elemi eseményt *tartalmazó* esemény, nem azonos a 4-es elemi eseménnyel — de a gyakorlatban egyszerűsítve "a 4-es esemény"-ként szoktunk rá hivatkozni.
- **Kizáró $\ne$ komplementer.** $A$ és $\bar A$ mindig kizáróak és együtt kiadják $\Omega$-t, de két tetszőleges kizáró esemény összege nem feltétlenül $\Omega$ (pl. $\{2\}$ és $\{4\}$ kizáróak, de $\{2\}+\{4\}\ne\Omega$).

## Ellenőrizd magad

1. Mi a különbség esemény és elemi esemény között?
2. Adj meg egy olyan konkrét helyzetet (nem kockadobás), ahol az eseménytér végtelen!
3. Miért teljes eseményrendszer $\{A,\bar A\}$ bármely $A$ eseményre?

---
**Következő téma:** [2. Relatív gyakoriság, Kolmogorov-axiómák →](02_relativ_gyakorisag_kolmogorov_axiomak.md)
