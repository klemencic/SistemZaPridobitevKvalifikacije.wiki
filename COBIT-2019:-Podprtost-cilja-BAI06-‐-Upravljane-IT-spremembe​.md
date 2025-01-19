
**Katere prakse  cilja BAI06 so podprte s storitvijo GitHub in v kolikšni meri so podprti?**

1. Upravljanje sprememb
Praksa: Dokumentiranje in sledenje sprememb (change management).

GitHub omogoča uporabo Pull Requestov (PR) za predlog sprememb, kjer je celotna sprememba dokumentirana, pregledana in odobrena.
Vsaka sprememba je povezana z edinstvenim identifikatorjem, opisom in zgodovino, kar omogoča sledljivost.
Stopnja podpore: Visoka

2. Pregled sprememb
Praksa: Zagotavljanje, da spremembe pregleda več oseb pred implementacijo.

GitHub omogoča Code Reviews, kjer lahko sodelavci pregledajo predlagane spremembe in dodajo komentarje ali zahtevajo popravke.
Podpora za zahtevo odobritve (Approval Required) pred združitvijo v glavno vejo.
Stopnja podpore: Visoka

3. Testiranje sprememb
Praksa: Preverjanje sprememb prek testiranja pred implementacijo.

GitHub omogoča integracijo s sistemi za avtomatizirano testiranje, kot so GitHub Actions, Jenkins, CircleCI ipd.
Avtomatski testi se sprožijo ob vsaki predlagani spremembi (CI/CD pipeline), kar omogoča zgodnje odkrivanje napak.
Stopnja podpore: Visoka

4. Odobritev sprememb
Praksa: Formalna odobritev sprememb pred implementacijo.

GitHub omogoča nastavitev pravil za obvezne odobritve Pull Requestov s strani določenih oseb ali ekip.
Pravila za zaščito glavnih vej (Branch Protection Rules) preprečijo združitev sprememb brez potrebnih odobritev.
Stopnja podpore: Visoka

5. Komunikacija sprememb
Praksa: Obveščanje vseh zainteresiranih strani o spremembah.

GitHub omogoča komunikacijo prek komentarjev v Pull Requestih, povezovanje sprememb z odprtimi Issues in obveščanje ekip prek @mentions.
Integracija z orodji, kot so Slack ali Microsoft Teams, omogoča samodejno obveščanje o spremembah.
Stopnja podpore: Srednja


**Katere metrike cilja BAI06 so na storitvi GitHub podprte samodejno?**

1. Sledenje sprememb (Change Tracking)
Metrika: Število in narava sprememb (Commiti, Pull Requesti).

GitHub beleži vse spremembe v repozitoriju prek Commitov.
Vsak Commit je povezan z avtorjem, časovnim žigom in opisom.
Pull Requesti vključujejo celotno zgodovino sprememb, ki so predlagane za združitev.

2. Skladnost sprememb (Compliance Tracking)
Metrika: Število sprememb, ki izpolnjujejo zahteve za odobritev (npr. pregled kode, testi).

Branch Protection Rules zagotavljajo, da so vse spremembe pregledane in odobrene, preden so združene v glavno vejo.
Zahteve za odobritve in status testov so vidne v Pull Requestih.

3. Učinkovitost pregleda sprememb (Review Efficiency)
Metrika: Povprečni čas za pregled spremembe (Pull Request).
GitHub samodejno beleži čas od ustvarjanja Pull Requesta do njegovega zaprtja (odprt, zavrnjen, združen).
Časovni podatki so dostopni v zgodovini PR in v poročilih.

4. Testna pokritost (Test Coverage)
Metrika: Delež sprememb, ki so bile preizkušene.

GitHub omogoča integracijo z orodji za testiranje (npr. GitHub Actions, Jenkins, Travis CI).
Rezultati testov so prikazani kot statusi v Pull Requestih.

5. Število napak zaradi sprememb (Incidents Due to Changes)
Metrika: Število napak ali incidentov, ki so jih povzročile spremembe.

GitHub omogoča povezovanje sprememb z Issues, kjer se dokumentirajo napake.
Zgodovina Commitov in Pull Requestov omogoča analizo, katera sprememba je povzročila težavo.

