# CADENȚA

[English](README.md) · **Română**

Versiune: 2.2.0 · Ultima actualizare: 26 decembrie 2026

Rulează direct în browser: [cadenta.chiuta.ro](https://cadenta.chiuta.ro/)

**CADENȚA** este un generator de melodii poliritmice în raportul **1:1 · 1:6 · 1:12**, dintr-un singur fișier, care funcționează offline, cu frecvențe „benefice” opționale (Solfeggio, 432 Hz, OM 136,1 Hz, pulsații Schumann, theta, alpha și gamma). A fost gândit pentru **teatrul imersiv**, dar se potrivește la fel de bine meditației, băilor sonore și relaxării.

Un singur fișier HTML. Fără instalare, fără server, fără cont, fără urmărire. Gratuit și trade-free.

## Pornire rapidă

1. Descarcă [`index.html`](index.html) (sau clonează acest depozit).
2. Deschide-l în orice browser modern (Chrome, Edge, Firefox, Safari), pe calculator sau pe telefon.
3. Apasă **Pornește**. Funcționează și fără conexiune la internet.

Limba interfeței (română sau engleză) urmează limba browserului și se poate schimba în aplicație.

## Trei niveluri de interfață

Poți trece oricând de la unul la altul (tastele `1`, `2`, `3`). Setările se păstrează când schimbi nivelul.

| Nivel | Pentru cine | Ce primești |
|---|---|---|
| **1 · Simplu** | Oricine | Alegi una dintre cele 11 atmosfere gata făcute, apoi intensitatea, durata (10 până la 90 de minute, sau nelimitat) și dacă asculți pe boxe sau în căști. Apeși Pornește. Comutatoare pentru frecvențele benefice, patul de pulsații (unde cerebrale) și parcurgerea automată a spectacolului, un final lin de 8 secunde și descărcarea audio WAV dintr-un clic. |
| **2 · Mediu** | Curioși, designeri de sunet | Ciclul ritmic și rapoartele 1:N, frecvența de bază, scale și progresii de acorduri, până la 8 straturi cu voce, densitate, contur și poziție spațială proprii, patul de pulsații, câmpul de frecvențe, reverberație, ecou, egalizor și compresor, o cronologie de scene, trei vizualizări, presetări, export WAV, cod și link de partajare. |
| **3 · Complex** | Regizori, compozitori, tehnicieni | Tot ce are nivelul 2, plus sincronizare între mai multe telefoane, panou de diagnostic, ritmuri euclidiene, swing și umanizare pe strat, scale proprii (rapoarte, cenți, N-EDO), rată de eșantionare și adâncime în biți, export ZIP cu piste separate, MIDI, fișă de scene CSV și JSON. |

## Ideea 1:1 · 1:6 · 1:12

Fiecare piesă se sprijină pe un **ciclu** (implicit 12 secunde). În interiorul lui cântă trei straturi:

- **1:1**: un sunet-temelie lent, o dată pe ciclu („respirația” de sub tot restul);
- **1:6**: melodia, șase evenimente pe ciclu;
- **1:12**: un arpegiu sau un puls, douăsprezece evenimente pe ciclu.

Cu ciclul implicit de 12 s înseamnă un eveniment la 12 s, la 2 s și, respectiv, la 1 s, așa că straturile se realiniază exact la începutul fiecărui ciclu. Durata ciclului, rapoartele, numărul de straturi (până la 8) și rolurile (temelie, melodie, arpegiu, acorduri, puls/percuție) se pot regla. Ciclul se poate transforma lent într-un alt tempo în timpul unei scene.

Melodia este generată determinist dintr-o **sămânță**: aceeași sămânță dă mereu aceeași muzică, pe orice dispozitiv. Apasă `N` pentru una nouă.

## Atmosfere

Unsprezece presetări, fiecare un „patch” complet (ciclu, notă de bază, scală, armonie, straturi, pat, câmp, reverberație):

*Pragul*, *Respirația*, *Inima*, *Ascensiunea*, *Culminarea*, *Liniștirea*, *Somn profund* (rampă delta de la 8 la 2 Hz în 20 de minute), *Concentrare* (gamma 40 Hz), *Ritual*, *Cosmos* și *Tensiune* (dramatic, frigian).

## Sunet

- **Voci**: pad, sinus, clopot, pluck, orgă, bol tibetan, armonică de sticlă, pian electric FM, cor cu formanți, bătaie de inimă, respirație, tic. Toate sunt sintetizate pe loc cu Web Audio API, fără mostre și fără descărcări.
- **Scale**: aproximativ 20 încorporate, în mare parte în intonație naturală (pentatonice, moduri bisericești, Hirajoshi, In-sen, pitagoreică, seria armonică, Fibonacci, secțiunea de aur, Solfeggio literal, slendro, tonuri întregi, cromatică), plus scale proprii ca rapoarte sau cenți, sau orice N-EDO.
- **Armonie**: static, I–V, I–IV, I–V–vi–IV și alte progresii, sau a ta, cu triade, septimi, acorduri suspendate (sus2, sus4) și altele.
- **Spațiu**: poziționare alternată stânga/dreapta, circulară, în orbită sau aleatorie, o reverberație prin convoluție generată pe loc și un ecou sincronizat cu tempoul.

## Frecvențe benefice

- **Câmpul de frecvențe**: un pat de unsprezece tonuri sinusoidale (OM 136,1 Hz, setul Solfeggio de la 174 la 963 Hz, 432 Hz) cu un nivel care „respiră” în pas cu ciclul.
- **Patul de pulsații (unde cerebrale)**: izocronic (merge pe boxe), monaural (boxe sau căști) sau binaural (doar căști), cu presetări de la 1 la 40 Hz (delta, theta, Schumann 7,83 Hz, alpha, beta, gamma) și, la nivelul 3, orice valoare între 0,5 și 60 Hz. Pulsația poate urca sau coborî în timp, de exemplu pentru adormire.

> Frecvențele Solfeggio, 432 Hz, 136,1 Hz (OM) și pulsațiile Schumann, theta, alpha și gamma țin de tradiția de bunăstare și relaxare. **Efectele terapeutice nu sunt dovedite științific**, iar aplicația nu este un dispozitiv medical și nu înlocuiește îngrijirea medicală. Păstrează un volum moderat, anunță publicul că este o experiență sonoră continuă și setează patul de pulsații pe *Fără* dacă nu i se potrivește cuiva.

## Scene și spectacole

Cardul **Scene** transformă generatorul într-o cronologie: o listă de atmosfere, fiecare cu durata ei, redate una după alta (opțional în buclă), cu tranziție lină a tempoului și a parametrilor. Poți salva starea curentă ca scenă nouă. Alege durata spectacolului și muzica se încheie cu un final lin când se ajunge la ea, sau apasă *Încheie lin* pentru un final de 8 secunde în orice moment.

## Teatru imersiv: telefoanele ca flotă sonoră

La nivelul 3, cardul **Sincronizare** lasă un public întreg, sau o distribuție de telefoane ascunse în decor, să cânte o singură piesă împreună, fără server și fără rețea în timpul spectacolului.

1. Pregătește spectacolul pe un telefon și apasă **Copiază codul de partajare** (sau deschide linkul de partajare).
2. Pe toate celelalte telefoane, **importă codul**. Acum toate telefoanele generează aceeași muzică din aceeași sămânță.
3. Alege **ora de start** (ora de pe ceas, sau „peste 1 / 5 / 15 min”) și pornește modul sincronizat. Fiecare telefon pornește la acea secundă de pe propriul ceas, deci ceasurile trebuie setate automat.
4. Dă fiecărui telefon un **rol**: alege ce straturi redă (de exemplu doar temelia sau doar melodia) și forțează poziția stereo (stânga, dreapta sau centru). Așa muzica se împarte în toată sala.
5. Reglează fin cu **decalajul (ms)** pe telefon și cu **testul de ceas** (un clic la fiecare secundă) până când telefoanele se aliniază după ureche.
6. Cei care întârzie pot **intra din mers**: telefonul sare direct la momentul potrivit din spectacol.

## Export

- **WAV**, 16 sau 24 de biți, 22,05 până la 48 kHz, până la 90 de minute (aplicația te avertizează când se apropie limitele de memorie);
- **ZIP cu piste separate**: un WAV pe strat, plus patul și câmpul (până la 5 minute pe pistă);
- **MIDI** (tip 1, microtonalitate prin pitch-bend);
- **Fișă de scene CSV**, pentru regizorul tehnic;
- Configurație **JSON** și un **cod sau link de partajare** care reface întreaga stare.

## Scurtături de tastatură

| Tastă | Acțiune |
|---|---|
| `Space` | Pornește / oprește |
| `P` | Pauză / reia |
| `F` | Ecran complet |
| `B` | Ecran negru (stinge afișajul, sunetul continuă) |
| `1` `2` `3` | Nivelul interfeței |
| `N` | Sămânță nouă (o altă melodie) |
| `Esc` | Închide panoul de accesibilitate |

## Accesibilitate

Panoul **Aa** oferă mărimea textului, spațierea rândurilor, contrast ridicat, un mod de text prietenos cu dislexia și mișcare redusă (la început urmează setarea sistemului). O bară de zoom și scurtăturile de tastatură sunt mereu la îndemână, iar controalele au etichete ARIA. Aspectul a fost verificat pe ecrane înguste de telefon (320 până la 390 px) cu text mare.

## Confidențialitate

Totul rulează local, în browserul tău. Aplicația **nu face cereri de rețea de la sine**, nu folosește statistici și nu setează cookie-uri. Singura excepție este butonul „Caută versiune nouă” din subsol: numai când îl apeși, aplicația citește `app.json` de pe cadenta.chiuta.ro (serverul vede adresa ta IP), compară versiunile și arată răspunsul. Nu se descarcă și nu se instalează nimic, pagina nu se reîncarcă și sunetul continuă. Setările și presetările se păstrează doar în stocarea locală a browserului, pe dispozitivul tău. Singurele legături către exterior sunt linkuri simple pe care trebuie să le apeși: licența și un buton opțional „Buy Me a Coffee”, care apare după câteva minute de utilizare.

## Note tehnice

- HTML, CSS și JavaScript simplu, într-un singur fișier; Web Audio API pentru tot sunetul; fără biblioteci, fără pas de compilare.
- Motor live cu programare anticipată; același generator determinist și aceleași voci sunt folosite la redarea live și la redarea offline (export).
- Verificările automate în Chrome fără interfață acoperă toate cele trei niveluri, redarea live, schimbarea scenelor, sincronizarea și fiecare format de export (nivelurile, saturația și tăcerea au fost măsurate pe toate cele 11 atmosfere). Nu a fost încă testată pe teren pe o flotă mare de telefoane reale, iar ceasurile telefoanelor nu sunt niciodată perfect aliniate, pentru asta există decalajul pe telefon și testul de ceas. Dacă o folosești într-un spectacol, un mesaj cu impresiile tale este foarte binevenit.

## Licență

Distribuit sub [Licența Apache 2.0](LICENSE). Copyright 2026 Alexandru-Ionuț Chiuță (Alexio).

## Sprijin

Dacă CADENȚA îți este de folos, îi poți susține autorul cu o cafea: <https://buymeacoffee.com/echo.of.the.strings>
