# Amazon Speed Contract — Salary Calculator

<div align="center">

**Simulatore interattivo dello stipendio mensile netto per il contratto Amazon Speed**

[![Vedi demo](https://img.shields.io/badge/Vedi%20demo-Sito%20live-7c3aed?style=for-the-badge&logo=vercel&logoColor=white)](https://salary-amazon-speed-contract.vercel.app)
[![Svelte](https://img.shields.io/badge/Svelte-5-ff3e00?style=for-the-badge&logo=svelte&logoColor=white)](https://svelte.dev/)
[![SvelteKit](https://img.shields.io/badge/SvelteKit-3-ff3e00?style=for-the-badge&logo=svelte&logoColor=white)](https://svelte.dev/docs/kit)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-4-38b2ac?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)

</div>



https://github.com/user-attachments/assets/f6477c87-ebfd-4f44-87b1-8b7ad58a2726


-----

[![Architecture diagram of laaouatni/salary-amazon-speedcontract](https://gitdiagram.com/laaouatni/salary-amazon-speedcontract/diagram.png)](https://gitdiagram.com/laaouatni/salary-amazon-speedcontract?utm_source=readme&utm_medium=picture)

-----

<img width="1600" height="2383" alt="Anteprima del simulatore Amazon Speed Contract" src="https://github.com/user-attachments/assets/946184fc-d99d-4c25-8841-6d568744dbc7" />



> **Nota importante:** questa applicazione è uno **strumento di stima personale** basato sui dati inseriti e sulle percentuali configurate nel codice. Non è una busta paga ufficiale, non sostituisce consulenti fiscali o paghe, e non deve essere utilizzata come dichiarazione fiscale definitiva.

## Indice

- [Perché esiste](#perché-esiste)
- [Che cosa fa](#che-cosa-fa)
- [Come leggere i risultati](#come-leggere-i-risultati)
- [Funzionamento dei calcoli](#funzionamento-dei-calcoli)
- [Da dove derivano i dati](#da-dove-derivano-i-dati)
- [Interfaccia e architettura](#interfaccia-e-architettura)
- [Stack tecnologico](#stack-tecnologico)
- [Struttura del repository](#struttura-del-repository)
- [Come funziona il codice](#come-funziona-il-codice)
- [Limiti e assunzioni](#limiti-e-assunzioni)
- [Sviluppo locale](#sviluppo-locale)
- [Build e controlli](#build-e-controlli)
- [Storia del progetto](#storia-del-progetto)
- [Possibili evoluzioni](#possibili-evoluzioni)

## Perché esiste

Un contratto di lavoro con turni notturni, turni supplementari e mensilità aggiuntive può rendere difficile stimare a mano:

- quante ore ordinarie verranno pagate;
- quante ore supplementari verranno pagate;
- quanto incide la maggiorazione del turno notturno;
- come differiscono i giorni feriali e i giorni del fine settimana;
- quale sarà il lordo mensile prima delle tasse;
- quale sarà la RAL stimata;
- quali saranno INPS, IRPEF, detrazioni e cuneo fiscale;
- quanto resterà realmente in busta paga;
- quanto vale l'ora una volta sottratte le trattenute.

Questa applicazione nasce per rendere quel percorso visibile. Ogni passaggio viene mostrato separatamente in una lista di calcoli: aggiunte, detrazioni, risultati intermedi e netto finale sono tutti leggibili senza dover aprire il codice.

È un progetto personale nato da un'esperienza reale. L'applicazione non vuole nascondere i calcoli dietro un unico numero finale: aiuta a capire perché il netto cambia.

## Che cosa fa

L'applicazione permette di:

1. scegliere il mese di stipendio;
2. scegliere il numero di giorni lavorati nei fine settimana/notturni;
3. scegliere il numero di turni supplementari feriali;
4. scegliere 12, 13 o 14 mensilità;
5. vedere il numero effettivo di giorni feriali e di fine settimana presenti nel mese selezionato;
6. ricevere una stima del lordo mensile;
7. vedere separatamente:
   - paga base;
   - maggiorazioni ordinarie;
   - maggiorazioni supplementari;
   - maggiorazioni notturne;
   - INPS;
   - eventuali trattenute FSBS;
   - imponibile stimato;
   - IRPEF;
   - detrazioni;
   - cuneo fiscale;
   - trattamento integrativo/ex Bonus Renzi;
   - netto finale;
8. stimare la RAL annuale;
9. vedere quanti euro vengono trattenuti;
10. vedere la percentuale dello stipendio lordo che resta al netto;
11. stimare il valore netto di ogni ora lavorata.

## Come leggere i risultati

L'interfaccia usa tre colori coerenti con il significato del calcolo:

| Colore | Significato |
| --- | --- |
| Verde | Importo aggiunto o maggiorazione positiva |
| Rosso | Importo sottratto o trattenuta |
| Blu | Totale, imponibile o risultato intermedio |

Le due principali sezioni sono:

- una lista completa dei passaggi fiscali e retributivi;
- un riquadro blu finale con il netto stimato e il valore netto all'ora.

L'interfaccia viene adattata automaticamente allo schermo disponibile. In particolare, il codice usa `onresize` e calcola uno zoom compreso tra `0.3` e `1.7` fino a far stare il contenuto nello spazio visibile.

## Funzionamento dei calcoli

### 1. Base mensile e calcolo orario

Il codice parte da una paga base teorica di **1914.90 euro**.

L'anno viene trattato come:

- 364 giorni;
- 7 giorni alla settimana;
- 52 settimane;
- 12 mesi;
- 4.333 settimane circa per mese.

Da questi dati viene ottenuto un numero teorico di ore mensili ordinarie:

Il valore preciso dipende dalla costante configurata nel sorgente:

```text
39 ore settimanali × 52/12
= 169 ore mensili teoriche
```

La paga base viene divisa per queste ore per ottenere:

- valore lordo teorico dell'ora ordinaria;
- valore lordo teorico dell'ora straordinaria.

Ogni turno viene considerato di **7.5 ore**.

### 2. Giorni ordinari notturni e turni supplementari

Il codice seleziona i giorni del mese tramite `Date`.

Vengono separati:

- venerdì;
- sabato;
- domenica;
- tutti gli altri giorni feriali.

I primi tre tipi vengono contati come giorni di fine settimana/notturni. Gli altri come giorni feriali disponibili per turni supplementari.

Gli intervalli dello slider sono limitati automaticamente:

- il numero di turni weekend/notturni non può superare i weekend presenti nel mese;
- il numero di turni supplementari non può superare i feriali presenti nel mese.

Il valore predefinito è:

- 12 turni ordinarie/notturni;
- 0 turni supplementari;
- 13 mensilità.

### 3. Paga base delle ore

Le ore ordinarie sono calcolate come:

```text
giorni ordinari/notturni × 7.5 ore
```

Le ore supplementari sono calcolate come:

```text
giorni supplementari × 7.5 ore
```

La paga base viene ottenuta moltiplicando:

- ore ordinarie × tariffa ordinaria;
- ore supplementari × tariffa supplementare.

### 4. Maggiorazioni

Le percentuali configurate sono:

| Tipo | Percentuale nel codice |
| --- | ---: |
| Turno ordinario venerdì, sabato o domenica | 50% |
| Turno supplementare feriale | 18% |
| Turno supplementare notturno | 25% |

Il lordo delle ore ordinarie comprende:

```text
paga base ordinaria
+ maggiorazione del turno notte ordinario
```

Il lordo dei supplementari comprende:

```text
paga base supplementare
+ maggiorazione supplementare
+ maggiorazione supplementare notturna
```

### 5. Trattenute previdenziali

La prima trattenuta configurata è INPS:

- 9.19% sull'imponibile lordo determinato dall'applicazione.

Il secondo importo configurato è l'FSBS:

- 0.15% sul lordo lavorato.

Il codice lo descrive come una possibile trattenuta futura collegata alla cassa integrazione.

La somma delle due trattenute viene sottratta dal lordo.

```text
imponibile stimato
= lordo delle ore
- INPS
- eventuale componente FSBS
```

### 6. RAL stimata

L'applicazione usa l'imponibile mensile rimanente e lo moltiplica per:

- 12 mensilità;
- 13 mensilità;
- 14 mensilità.

La selezione è indipendente dal lordo mensile. Il codice aggiorna i calcoli fiscali usando la RAL stimata.

### 7. IRPEF mensile stimata

Il codice usa questi scaglioni annui:

| RAL annua | Aliquota utilizzata |
| --- | ---: |
| Fino a 28.000 euro | 23% |
| Da 28.001 a 50.000 euro | 33% |
| Oltre 50.000 euro | 43% |

La formula ricostruisce l'IRPEF come importo annuale e poi la distribuisce sul mese selezionato.

Il calcolo usa il numero di giorni del mese, seguendo questa logica:

```text
importo annuale / 365 × giorni del mese
```

Nel codice, `GIORNI_ALL_ANNO + 1` viene usato come denominatore 365.

### 8. Detrazioni

Il progetto contiene scaglioni per le detrazioni da lavoro dipendente:

- fino a 15.000 euro;
- da 15.000 a 28.000 euro;
- da 28.001 a 50.000 euro;
- oltre 50.000 euro.

L'importo viene convertito da annuale a mensile usando il mese selezionato.

La detrazione utilizzata viene limitata a:

```text
min(detrazione mensile, IRPEF lorda mensile)
```

Questo evita di mostrare una detrazione maggiore dell'IRPEF disponibile nel mese.

### 9. Cuneo fiscale

Il codice contiene una parte dedicata al taglio del cuneo fiscale.

Gli importi configurati sono semplificati e dipendono dalla RAL stimata:

- fino a 8.500 euro;
- da 8.500 a 15.000 euro;
- da 15.000 a 20.000 euro;
- da 20.000 a 32.000 euro;
- da 32.000 a 40.000 euro;
- oltre 40.000 euro.

I primi scaglioni usano percentuali mensili o massimali configurati nel progetto. Il codice arriva a un'indennità mensile stimata che viene aggiunta al lordo al netto dell'IRPEF.

### 10. Trattamento integrativo / ex Bonus Renzi

Il progetto contiene una condizione semplificata per il trattamento integrativo.

Il codice controlla principalmente:

- RAL stimata non superiore a 15.000 euro;
- presenza di un importo disponibile tra IRPEF e detrazioni.

Se entrambe le condizioni sono soddisfatte, calcola un valore mensile proporzionale ai giorni del mese.

### 11. Risultato finale

Il netto stimato è ottenuto sommando:

```text
lordo dopo IRPEF
+ trattamento integrativo
+ indennità del taglio del cuneo fiscale
```

La lista finale mostra anche:

- tasse nette totali pagate;
- percentuale del lordo rimasta netta;
- ore nette effettive;
- euro netti stimati per ora.

## Da dove derivano i dati

Alcuni valori sono esempi o assunzioni configurate nel codice:

| Dato | Valore attuale |
| --- | --- |
| Paga base teorica | 1914.90 euro |
| Ore ordinarie settimanali | 39 |
| Giorni nell'anno considerato | 364 giorni lavorabili teorici |
| Durata turno | 7.5 ore |
| Maggiorazione fine settimana/notte | 50% |
| Maggiorazione supplementare | 18% |
| Maggiorazione supplementare notturna | 25% |
| INPS | 9.19% |
| FSBS configurata | 0.15% |

Questi numeri devono essere verificati rispetto al contratto e alle norme vigenti. Possono cambiare nel tempo.

## Interfaccia e architettura

L'applicazione è una SPA SvelteKit minimale:

```text
+page.svelte
   contiene stato, calcoli, array dei risultati e markup principale

+layout.svelte
   importa il foglio globale e configura <head>

layout.css
   importa Tailwind CSS, form plugin e typography plugin

Card.svelte
   contenitore riutilizzabile per input e risultati

app.html
   documento HTML iniziale
```

### Stato reattivo con Svelte 5

Il progetto usa:

- `$state` per i valori modificabili;
- `$derived` e `$derived.by` per i calcoli dipendenti;
- `$effect` per limitare gli slider;
- snippet e `{@render}` per ridurre il markup ripetuto;
- `bind:value` per collegare input e stato;
- `onMount` per adattare lo zoom;
- `svelte:window` per ricalcolare lo zoom al resize.

Gli anni, i mesi e il numero dei giorni vengono ricalcolati dal selettore `input[type="month"]`.

### Card riutilizzabile

`Card.svelte` è un componente di presentazione composto da:

- stato di base;
- bordi trasparenti;
- bordo grigio all'hover;
- ombra;
- angoli arrotondati;
- contenitore flessibile;
- proprietà `myClass`;
- `children` renderizzato tramite snippet.

### Lista dei calcoli

`listaCalcoli` è un array derivato di oggetti con questa forma:

```ts
type typeObjectCalcolo = {
   value: number;
   info: string;
   sign: "+" | "-" | "=";
};
```

Ogni elemento contiene:

- il valore numerico;
- la spiegazione visibile;
- il tipo di operazione.

Il componente usa `#if`, `#else if` e snippet per scegliere il colore e il simbolo da mostrare.

### Adattamento dello schermo

La funzione `adattaZoom()` prova 8 valori di zoom con ricerca binaria tra `0.3` e `1.7`.

Il criterio è:

- se il contenuto sta nello spazio disponibile, lo zoom può aumentare;
- se supera l'altezza disponibile, lo zoom viene ridotto;
- alla fine viene applicato il valore massimo che entra nello schermo.

Il riquadro dei risultati è inoltre scrollabile verticalmente, mantenendo il contenuto finale separato dalla lista.

## Stack tecnologico

- Svelte 5.
- SvelteKit 3.
- TypeScript 6.
- Vite 8.
- Tailwind CSS 4.
- Tailwind Forms.
- Tailwind Typography.
- pnpm.
- Vercel come hosting descritto nel repository.

## Struttura del repository

```text
salary-Amazon-SpeedContract/
├── README.md
├── package.json
├── pnpm-lock.yaml
├── assets/
│   └── salary-calculator-preview.jpg
└── app/
    ├── package.json
    ├── pnpm-lock.yaml
    ├── pnpm-workspace.yaml
    ├── vite.config.ts
    ├── tsconfig.json
    └── src/
        ├── app.html
        └── routes/
            ├── +layout.svelte
            ├── +page.svelte
            └── layout.css
        └── lib/
            ├── index.ts
            ├── assets/
            │   └── favicon.svg
            └── components/
                └── Card.svelte
```

## Come funziona il codice

Il percorso principale segue questo schema:

```text
Mese selezionato
      ↓
Numero giorni ferie, weekend e mese
      ↓
Turni ordinari/notturni
      ↓
Turni supplementari
      ↓
Ore ordinarie e supplementari
      ↓
Paga base e maggiorazioni
      ↓
Lordo totale
      ↓
INPS e FSBS
      ↓
Imponibile stimato
      ↓
RAL stimata
      ↓
IRPEF + detrazioni
      ↓
Cuneo fiscale
      ↓
Trattamento integrativo
      ↓
Netto finale
```

La maggior parte dello stato è derivata. Una modifica a:

- mese;
- giorni ordinari;
- turni supplementari;
- mensilità;

viene automaticamente propagata ai lordo, tasse e netto.

## Limiti e assunzioni

Questo progetto non è una simulazione fiscale certificata.

Deve essere verificato rispetto a:

- contratto collettivo applicabile;
- retribuzione contrattuale effettiva;
- regole INPS vigenti;
- aliquote IRPEF vigenti;
- detrazioni vigenti;
- cuneo fiscale;
- trattamento integrativo;
- ferie;
- permessi;
- malattia;
- straordinari legali;
- altre indennità;
- ritenute aziendali;
- quota pensionistica;
- data di entrata in vigore delle norme;
- mensilità contrattuali;
- tredicesima o quattordicesima;
- calendario effettivo dei turni;
- ore effettivamente lavorate;
- arretrati;
- bonus o premi aziendali.

Alcuni dati sono stati inseriti come costanti di esempio. La schermata può quindi essere utile per confrontare scenari, ma non per decidere l'importo reale di una busta paga.

Il repository mostra anche che il progetto è stato sviluppato rapidamente e iterativamente. Non contiene test automatici, un modello fiscale separato da un modulo dedicato, né un sistema di configurazione esterno.

## Sviluppo locale

Prerequisiti:

- Node.js;
- pnpm;
- un terminale.

Dopo aver clonato il repository:

```bash
cd app
pnpm install
pnpm dev
```

Aprire l'indirizzo indicato da Vite, normalmente:

```text
http://localhost:5173
```

## Build e controlli

Dal progetto `app`:

```bash
pnpm check
pnpm build
```

I comandi disponibili nel package sono:

```bash
pnpm dev
pnpm check
pnpm check:watch
pnpm build
pnpm preview
```

Non sono presenti script automatici di test nel package attuale.

## Storia del progetto

Il repository contiene circa 89 commit. La storia non è stata pensata come una serie ordinata di release, ma come un percorso reale di apprendimento e refactoring.

Il primo commit, `19817e8`, ha creato il progetto iniziale SvelteKit, Tailwind, pnpm e Vite.

I primi passi sono stati principalmente esplorativi:

- familiarità con lo stato reattivo di Svelte 5;
- `$state`, `$derived`, `$effect` e reattività;
- snippet e `{@render}`;
- componenti;
- binding degli input;
- studi sui commit successivi.

Commit successivi hanno introdotto:

- costanti e maggiorazioni;
- orari dei turni;
- calcolo delle ore;
- conteggio dei giorni del calendario;
- range slider;
- calcolo delle tasse;
- IRPEF;
- detrazioni;
- cuneo fiscale;
- trattamento integrativo;
- netto finale;
- logica finale della busta paga.

Il codice passa da una fase iniziale basata su più tentativi a una versione più pratica, con un unico componente principale che mostra tutti i risultati.

Alcuni commit dichiarano esplicitamente che:

- una soluzione è stata inizialmente troppo ingegnerizzata;
- una parte complessa è stata riscritta in modo più semplice;
- una parte di refactoring era stata iniziata ma non ancora completata;
- il layout è stato adattato per i telefoni;
- sono stati corretti bug.

Commit rilevanti nella cronologia includono:

- `6e97e2c`: studio della nuova reattività Svelte 5.
- `52bf627`: scelta consapevole di semplificare prima del refactoring.
- `a47e7a9`: calcolo dei venerdì, sabati e domeniche.
- `3523c3c`: introduzione del conteggio dei tipi di giorno.
- `986814e`: completamento dei calcoli principali.
- `13732b6`: stato descritto come “App finita”.
- `7ad846b`: riduzione delle dimensioni del testo per i telefoni.
- `05f1f23`: completamento della frase che descrive il netto.
- `57adc90`: ultimo aggiornamento registrato del componente principale.

Questa storia dimostra un processo iterativo: imparare uno strumento, prototipare, semplificare, correggere il layout e completare i calcoli.

## Possibili evoluzioni

Le evoluzioni più utili e sicure sarebbero:

1. separare il motore fiscale in moduli TypeScript indipendenti;
2. creare una configurazione centralizzata per salari e percentuali;
3. distinguere lordo base, maggiorazioni, tasse e benefici;
4. aggiungere dati storici e contrattuali verificabili;
5. supportare più contratti;
6. aggiungere ferie, permessi e malattia;
7. supportare tredicesima e quattordicesima;
8. aggiungere test unitari per IRPEF, detrazioni e cuneo;
9. aggiungere test per anni bisestili e mesi diversi;
10. correggere o rimodellare i riferimenti fiscali secondo l'anno selezionato;
11. separare il modello fiscale dal mese in corso;
12. salvare uno scenario o consentire il confronto tra due mesi;
13. aggiungere una modalità di stampa;
14. creare una versione PWA;
15. migliorare accessibilità, tastiera e screen reader;
16. aggiungere un indicatore sulle percentuali approvate rispetto alle stime;
17. aggiungere una validazione visiva quando i dati cambiano;
18. includere disclaimer fiscali più evidenti;
19. usare una pagina di configurazione editabile;
20. sostituire i calcoli generali con una versione contrattuale documentata.

---

<div align="center">

**Uno strumento personale per esplorare lo stipendio mensile del contratto Amazon Speed**

[Apri la demo](https://salary-amazon-speed-contract.vercel.app)
·
[Repository GitHub](https://github.com/Laaouatni/salary-Amazon-SpeedContract)

</div>
