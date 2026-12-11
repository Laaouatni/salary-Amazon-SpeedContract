<script lang="ts">
   import Card from "#lib/components/Card.svelte";

   const GIORNI_ALLA_SETTIMANA = 7;
   const GIORNI_ALL_ANNO = 364;
   const MESI_ALL_ANNO = 12;
   const MAX_ORE_SETTIMANALI_ORDINARIE = 39;

   const SETTIMANE_ALL_ANNO = GIORNI_ALL_ANNO / GIORNI_ALLA_SETTIMANA; // 52

   const SETTIMANE_AL_MESE = SETTIMANE_ALL_ANNO / MESI_ALL_ANNO; // 4.33

   const maxOreAlMeseTeorici = MAX_ORE_SETTIMANALI_ORDINARIE * SETTIMANE_AL_MESE;

   const pagaBaseEuroTeorici = 1914.9;

   const euroLordiOraOrdinaria = pagaBaseEuroTeorici / maxOreAlMeseTeorici;
   const euroLordiOraStraordinaria = pagaBaseEuroTeorici / (maxOreAlMeseTeorici - 1);

   let giorniWeekendNotteOrdinariLavorati = $state(12);
   let giorniTurniSupplementariLavorati = $state(0);

   const thisDate = new Date();

   const thisMonthDateString = () => {
      const meseScelto = thisDate.getMonth() + 1;
      const annoScelto = thisDate.getFullYear();
      return annoScelto + "-" + (meseScelto <= 9 ? "0" : "") + meseScelto;
   };

   let stringaDataScelta = $state(thisMonthDateString());

   let annoScelto = $derived.by(() => {
      return Number(stringaDataScelta.split("-")[0]);
   });

   let meseScelto = $derived.by(() => {
      return Number(stringaDataScelta.split("-")[1]);
   });

   let lunghezzaMaxThisMese = $derived.by(() => {
      return new Date(annoScelto, meseScelto, 0).getDate();
   });

   let conteggioTipoGiorni = $derived.by(() => {
      let maxWeekend = 0;
      let maxFeriali = 0;

      new Array(lunghezzaMaxThisMese).fill(null).forEach((_, thisGiorno) => {
         const selectedGiorno = new Date(annoScelto, meseScelto - 1, thisGiorno + 1).getDay();

         const VENERDI = 5;
         const SABATO = 6;
         const DOMENICA = 0;

         switch (selectedGiorno) {
            case VENERDI:
            case SABATO:
            case DOMENICA:
               maxWeekend++;
               break;
            default:
               maxFeriali++;
               break;
         }
      });

      return {
         maxWeekend,
         maxFeriali,
      };
   });

   $effect(() => {
      if (giorniTurniSupplementariLavorati > conteggioTipoGiorni.maxFeriali) {
         giorniTurniSupplementariLavorati = conteggioTipoGiorni.maxFeriali;
      }
      if (giorniWeekendNotteOrdinariLavorati > conteggioTipoGiorni.maxWeekend) {
         giorniWeekendNotteOrdinariLavorati = conteggioTipoGiorni.maxWeekend;
      }
   });

   const orePerTurnoNotte = 7.5;

   let oreOrdinarieLavorate = $derived.by(() => {
      return giorniWeekendNotteOrdinariLavorati * orePerTurnoNotte;
   });

   let oreSupplementariLavorati = $derived.by(() => {
      return giorniTurniSupplementariLavorati * orePerTurnoNotte;
   });

   let pagaBaseOreOrdinarie = $derived.by(() => {
      return euroLordiOraOrdinaria * oreOrdinarieLavorate;
   });

   let pagaBaseOreSupplementari = $derived.by(() => {
      return euroLordiOraStraordinaria * oreSupplementariLavorati;
   });

   const percentualeMaggiorazioneOreOrdinarie = 50 / 100;

   let euroMaggiorazioniOreOrdinarie = $derived.by(() => {
      return pagaBaseOreOrdinarie * percentualeMaggiorazioneOreOrdinarie;
   });

   const percentualeMaggiorazioneOreSupplementari = 18 / 100;

   let euroMaggiorazioniOreSupplementari = $derived.by(() => {
      return pagaBaseOreSupplementari * percentualeMaggiorazioneOreSupplementari;
   });

   const percentualeMaggiorazioneOreNotteSupplementari = 25 / 100;

   let euroMaggiorazioniOreNotteSupplementari = $derived.by(() => {
      return pagaBaseOreSupplementari * percentualeMaggiorazioneOreNotteSupplementari;
   });

   let euroLordiOreLavorateOrdinarieBeforeTax = $derived.by(() => {
      return pagaBaseOreOrdinarie + euroMaggiorazioniOreOrdinarie;
   });

   let euroLordiOreLavorateSupplementariBeforeTax = $derived.by(() => {
      return (
         pagaBaseOreSupplementari +
         euroMaggiorazioniOreNotteSupplementari +
         euroMaggiorazioniOreSupplementari
      );
   });

   let euroLordiOreLavorateTotaliBeforeTax = $derived.by(() => {
      return euroLordiOreLavorateOrdinarieBeforeTax + euroLordiOreLavorateSupplementariBeforeTax;
   });

   const percentualeTassaPensioneInps = 9.19 / 100;

   let euroTassaPensioneInps = $derived.by(() => {
      return euroLordiOreLavorateTotaliBeforeTax * percentualeTassaPensioneInps;
   });

   const percentualeTassaPossibileFuturaCassaIntegrazione = 0.15 / 100;

   let euroTassaPossibileFuturaCassaIntegrazione = $derived.by(() => {
      return euroLordiOreLavorateTotaliBeforeTax * percentualeTassaPossibileFuturaCassaIntegrazione;
   });

   let euroTasseTotaliSulLordoDaPagare = $derived.by(() => {
      return euroTassaPensioneInps + euroTassaPossibileFuturaCassaIntegrazione;
   });

   let imponibileFiscaleEuroLordiAfterInpsCassaIntegrTax = $derived.by(() => {
      return euroLordiOreLavorateTotaliBeforeTax - euroTasseTotaliSulLordoDaPagare;
   });

let mensilita = $state(13);

let previsioneRALannua = $derived(imponibileFiscaleEuroLordiAfterInpsCassaIntegrTax * mensilita,
);

   function convertEuroAnnoInMensile(euroAnnui: number) {
      return (euroAnnui / (GIORNI_ALL_ANNO + 1)) * lunghezzaMaxThisMese;
   }

   const scaglioniIRPEF = [28000, 50000];
   let thisChoosedScaglioneIRPEF = [0, scaglioniIRPEF[0]];

   let euroTassaIRPEFLorda = $derived.by(() => {
// la ritenuta mensile usa gli scaglioni annui / 12 anche con 13 o 14 mensilità
const previsioneRALannua = imponibileFiscaleEuroLordiAfterInpsCassaIntegrTax * MESI_ALL_ANNO;

      if (previsioneRALannua <= scaglioniIRPEF[0]) {
         thisChoosedScaglioneIRPEF = [0, scaglioniIRPEF[0]];
         const percentualeTassaIRPEF = 23 / 100;
         const IRPEFannua = previsioneRALannua * percentualeTassaIRPEF;
         return convertEuroAnnoInMensile(IRPEFannua);
      }

      if (previsioneRALannua <= scaglioniIRPEF[1]) {
         thisChoosedScaglioneIRPEF = [scaglioniIRPEF[0], scaglioniIRPEF[1]];
         const percentualeTassaIRPEF = 33 / 100;
         const IRPEFannua = 6440 + (previsioneRALannua - scaglioniIRPEF[0]) * percentualeTassaIRPEF;
         return convertEuroAnnoInMensile(IRPEFannua);
      }

      thisChoosedScaglioneIRPEF = [scaglioniIRPEF[1], Infinity];
      const percentualeTassaIRPEF = 43 / 100;
      const IRPEFannua = 13700 + (previsioneRALannua - scaglioniIRPEF[1]) * percentualeTassaIRPEF;
      return convertEuroAnnoInMensile(IRPEFannua);
   });

   const scaglioniDetr = [15000, 28000, 50000];
   let thisChoosedScaglioneDetrazione = [0, scaglioniDetr[0]];

   let detrazioneMese = $derived.by(() => {
      if (previsioneRALannua <= scaglioniDetr[0]) {
         thisChoosedScaglioneDetrazione = [0, scaglioniDetr[0]];
         const detrazioneAnnua = 1955;
         return convertEuroAnnoInMensile(detrazioneAnnua);
      }

      const extra = previsioneRALannua > 25000 && previsioneRALannua <= 35000 ? 65 : 0;

      if (previsioneRALannua <= scaglioniDetr[1]) {
         thisChoosedScaglioneDetrazione = [scaglioniDetr[0], scaglioniDetr[1]];
         const detrazioneAnnua = 1910 + 1190 * ((scaglioniDetr[1] - previsioneRALannua) / 13000);
         return convertEuroAnnoInMensile(detrazioneAnnua + extra);
      }

      if (previsioneRALannua <= scaglioniDetr[2]) {
         thisChoosedScaglioneDetrazione = [scaglioniDetr[1], scaglioniDetr[2]];
         const detrazioneAnnua = 1910 * ((scaglioniDetr[2] - previsioneRALannua) / 22000);
         return convertEuroAnnoInMensile(detrazioneAnnua + extra);
      }

      thisChoosedScaglioneDetrazione = [scaglioniDetr[2], Infinity];

      const detrazioneAnnuaSupra50K = 0;
      return detrazioneAnnuaSupra50K;
   });

   let detrazioneUsata = $derived(Math.min(detrazioneMese, euroTassaIRPEFLorda));

   let euroTassaIRPEFNetta = $derived(euroTassaIRPEFLorda - detrazioneUsata);

   let euroLordiAfterPayingIRPEF = $derived.by(() => {
      return imponibileFiscaleEuroLordiAfterInpsCassaIntegrTax - euroTassaIRPEFNetta;
   });

   const scaglioniCuneo = [8500, 15000, 20000, 32000, 40000];
   let thisChoosedScaglioneCuneo = [0, scaglioniCuneo[0]];

   let indennitaTaglioCuneoFiscale = $derived.by(() => {
      const arrayPercentualiCuneoPrimiScaglioni = [7.1, 5.3, 4.8].map((thisNumber) => {
         return thisNumber / 100;
      });

      for (
         let thisScaglioneIndex = 0;
         thisScaglioneIndex < arrayPercentualiCuneoPrimiScaglioni.length;
         thisScaglioneIndex++
      ) {
         const thisPercentualeCuneo = arrayPercentualiCuneoPrimiScaglioni[thisScaglioneIndex];
         const thisScaglione = scaglioniCuneo[thisScaglioneIndex];

         if (previsioneRALannua <= thisScaglione) {
            thisChoosedScaglioneCuneo = [
               thisScaglioneIndex == 0 ? 0 : scaglioniCuneo[thisScaglioneIndex - 1],
               thisScaglioneIndex == scaglioniCuneo.length - 1 ? Infinity : thisScaglione,
            ];
            return thisPercentualeCuneo * imponibileFiscaleEuroLordiAfterInpsCassaIntegrTax;
         }
      }

      if (previsioneRALannua <= scaglioniCuneo[3]) {
         thisChoosedScaglioneCuneo = [scaglioniCuneo[2], scaglioniCuneo[3]];
         return convertEuroAnnoInMensile(1000);
      }

      if (previsioneRALannua <= scaglioniCuneo[4]) {
         thisChoosedScaglioneCuneo = [scaglioniCuneo[3], scaglioniCuneo[4]];
         const cuneoAnnuo = 1000 * ((40000 - previsioneRALannua) / 8000);
         return convertEuroAnnoInMensile(cuneoAnnuo);
      }

      thisChoosedScaglioneCuneo = [scaglioniCuneo[4], Infinity];

      const cuneoAnnuoSupra40k = 0;
      return cuneoAnnuoSupra40k;
   });

   let exBonusRenziTrattamentoIntegrativo = $derived.by(() => {
      const isRalBassa = previsioneRALannua <= 15000;
      if (!isRalBassa) return 0;

      const hasDiritto = euroTassaIRPEFLorda > detrazioneMese - convertEuroAnnoInMensile(75);
      if (!hasDiritto) return 0;

      return (1200 * lunghezzaMaxThisMese) / (GIORNI_ALL_ANNO + 1);
   });

   let euroNettiFinale = $derived.by(() => {
      return (
         euroLordiAfterPayingIRPEF +
         exBonusRenziTrattamentoIntegrativo +
         indennitaTaglioCuneoFiscale
      );
   });

   let euroTasseTotaleNettePagate = $derived.by(() => {
      return euroLordiOreLavorateTotaliBeforeTax - euroNettiFinale;
   });

   let percentualeEuroRimastiNettiDalLordo = $derived.by(() => {
      return (euroNettiFinale / euroLordiOreLavorateTotaliBeforeTax) * 100;
   });

   let euroOraNetteFinali = $derived.by(() => {
      const oreTot = oreOrdinarieLavorate + oreSupplementariLavorati;
      return euroNettiFinale / oreTot;
   });

   type typeObjectCalcolo = {
      value: number;
      info: string;
      sign: "+" | "-" | "=";
   };

   let fraseFinaleNetto = $derived.by(() => {
      return (
         "euro netti in busta paga (paghi " +
         euroTasseTotaleNettePagate.toFixed(2) +
         "€ di tasse ovvero ti rimane il " +
         percentualeEuroRimastiNettiDalLordo.toFixed(2) +
         "% del tuo stipendio lordo quindi sei pagato " +
         euroOraNetteFinali.toFixed(2) +
         "€/ora)"
      );
   });

   let listaCalcoli: typeObjectCalcolo[] = $derived.by(() => {
      return [
         {
            value: pagaBaseOreOrdinarie,
            info:
               "paga base per " +
               oreOrdinarieLavorate +
               "ore ordinarie lavorate (" +
               giorniWeekendNotteOrdinariLavorati +
               " giorni) a " +
               euroLordiOraOrdinaria.toFixed(2) +
               "€ ogni ora",
            sign: "+",
         },
         {
            value: euroMaggiorazioniOreOrdinarie,
            sign: "+",
            info: "maggiorazione turno notte ordinario (venerdi, sabato, domenica) al 50%",
         },
         {
            value: euroLordiOreLavorateOrdinarieBeforeTax,
            sign: "=",
            info: "euro lordi ore ordinarie con maggiorazioni incluse",
         },
         {
            value: pagaBaseOreSupplementari,
            sign: "+",
            info:
               "paga base per " +
               oreSupplementariLavorati +
               "ore supplementari (" +
               +giorniTurniSupplementariLavorati +
               " giorni) a " +
               euroLordiOraStraordinaria.toFixed(2) +
               "€ ogni ora",
         },
         {
            value: euroMaggiorazioniOreSupplementari,
            sign: "+",
            info: "maggiorazione per turno supplementare (18%)",
         },
         {
            value: euroMaggiorazioniOreNotteSupplementari,
            sign: "+",
            info: "maggiorazione per turno notte nei giorni supplementari (25%)",
         },
         {
            value: euroLordiOreLavorateTotaliBeforeTax,
            sign: "=",
            info:
               "euro lordi totali ore lavorate (" +
               (
                  pagaBaseOreSupplementari +
                  euroMaggiorazioniOreSupplementari +
                  euroMaggiorazioniOreNotteSupplementari
               ).toFixed(2) +
               "€ in più a causa delle " +
               oreSupplementariLavorati +
               " ore supplementari)",
         },
         {
            value: euroTassaPensioneInps,
            sign: "-",
            info:
               "INPS tassa pensione (-" +
               percentualeTassaPensioneInps * 100 +
               "% sull'imponibile ovvero euro lordi totale ore lavorate)",
         },
         {
            value: euroTassaPossibileFuturaCassaIntegrazione,
            sign: "-",
            info:
               "FSBS ovvero tassa su una possibile 'Cassa Integrazione' in futuro (-" +
               percentualeTassaPossibileFuturaCassaIntegrazione * 100 +
               "%)",
         },
         {
            value: imponibileFiscaleEuroLordiAfterInpsCassaIntegrTax,
            sign: "=",
            info:
               "euro lordi rimasti dopo aver pagato INPS e FSBS (circa -" +
               (percentualeTassaPensioneInps + percentualeTassaPossibileFuturaCassaIntegrazione) * 100 +
               "% ovvero -" +
               euroTasseTotaliSulLordoDaPagare.toFixed(2) +
               "€) quindi RAL stimata a " +
               (previsioneRALannua / 1000).toFixed(0) +
               "K euro",
         },
         {
            value: euroTassaIRPEFLorda,
            sign: "-",
            info:
               "IRPEF lorda: scaglione RAL scelto è da [" +
               (thisChoosedScaglioneIRPEF[0] / 1000).toFixed(0) +
               "K€ a " +
               (thisChoosedScaglioneIRPEF[1] / 1000).toFixed(0) +
               "K€] ...invece, lo scaglione migliore è [da 0K€ a " +
               (scaglioniIRPEF[0] / 1000).toFixed(0) +
               "K]",
         },
         {
            value: detrazioneUsata,
            sign: "+",
            info:
               "sconto IRPEF (detrazione): scaglione RAL scelto è da [" +
               (thisChoosedScaglioneDetrazione[0] / 1000).toFixed(0) +
               "K€ a " +
               (thisChoosedScaglioneDetrazione[1] / 1000).toFixed(0) +
               "K€] ...invece, lo scaglione migliore è [da 0K€ a " +
               (scaglioniDetr[0] / 1000).toFixed(0) +
               "K] quindi ti spetta " + detrazioneMese.toFixed(2) + "€ di cui in usi solo " + detrazioneUsata.toFixed(2) + "€ visto che la somma tra IRPEF lorda e Sconto deve essere sempre negativo o uguale a zero (quindi non usi circa " + (detrazioneMese-detrazioneUsata).toFixed(2) + "€ perché molto probabilmente hai lavorato pochi giorni)",
         },
         {
            value: euroLordiAfterPayingIRPEF,
            sign: "=",
            info: "euro lordi dopo aver pagato IRPEF (-" + euroTassaIRPEFNetta.toFixed(2) + "€)",
         },
         {
            value: indennitaTaglioCuneoFiscale,
            sign: "+",
            info:
               "indennità taglio cuneo fiscale: scaglione RAL scelto è da [" +
               (thisChoosedScaglioneCuneo[0] / 1000).toFixed(0) +
               "K€ a " +
               (thisChoosedScaglioneCuneo[1] / 1000).toFixed(0) +
               "K€] ...invece, lo scaglione migliore è [da 0K€ a " +
               (scaglioniCuneo[0] / 1000).toFixed(0) +
               "K]",
         },
         {
            value: exBonusRenziTrattamentoIntegrativo,
            sign: "+",
            info: "trattamento integrativo ovvero ex Bonus Renzi",
         },
         {
            value: euroNettiFinale,
            sign: "=",
            info: fraseFinaleNetto,
         },
      ];
   });



import { onMount, tick } from "svelte";
import { Tween, prefersReducedMotion } from "svelte/motion";
import { cubicInOut } from "svelte/easing";
import { fly } from "svelte/transition";

let pagina: HTMLElement;
let riquadro: HTMLElement;

function adattaZoom() {
   let min = 0.4;
   let max = 1.2;
   for (let i = 0; i < 8; i++) {
      const prova = (min + max) / 2;
      pagina.style.zoom = String(prova);
      // altezza con lo scroll <= altezza visibile: ci sta
      if (riquadro.scrollHeight <= riquadro.clientHeight) min = prova;
      else max = prova;
   }
   pagina.style.zoom = String(min);
}

let pronto = $state(false);

onMount(async () => {
   pronto = true;
   await tick();
   adattaZoom();
});

function suggerisciScroll(box: HTMLElement) {
   if (prefersReducedMotion.current) return;

   const y = new Tween(0, { duration: 1200, easing: cubicInOut });
   let finito = false;
   const ferma = () => (finito = true);
   box.addEventListener("pointerdown", ferma);
   box.addEventListener("wheel", ferma);

   $effect(() => {
      const posizione = y.current;
      if (!finito) box.scrollTop = posizione;
   });

   const timer = setTimeout(async () => {
      await y.set(box.scrollHeight - box.clientHeight);
      await y.set(0);
      ferma();
   }, 1000);

   return () => clearTimeout(timer);
}
</script>

{#snippet dontUseIsNeededForTailwind()}
   <span class="bg-green-100"></span>
   <span class="bg-red-100"></span>
   <span class="bg-blue-100"></span>

   <span class="text-green-600"></span>
   <span class="text-red-600"></span>
   <span class="text-blue-600"></span>

   <span class="text-green-700"></span>
   <span class="text-red-700"></span>
   <span class="text-blue-700"></span>
{/snippet}

{#snippet viewGiorniNumber(key: string, value: number)}
   <div class="flex gap-2">
      <div class="text-xs">
         <div>Gg. lavoro</div>
         <div>{key.toUpperCase()}</div>
      </div>
      <b class="text-3xl">{value}</b>
   </div>
{/snippet}

{#snippet baseEuroSnippet(
   value: number | string,
   descrizione: string,
   thisColor: "green" | "red" | "blue",
   prefixEuro: string,
   suffixEuro: string,
   twParent: string,
   twEuro: string,
   twDescription: string,
)}
   <div class="bg-{thisColor}-100 p-1 px-4 flex items-baseline gap-2 flex-1 {twParent}">
      <span class="font-extrabold text-md text-{thisColor}-600 {twEuro}">
         {prefixEuro}{Number(value).toFixed(2)}€{suffixEuro}
      </span>
      <span class="text-{thisColor}-700 text-xs {twDescription}">
         {descrizione}
      </span>
   </div>
{/snippet}

{#snippet aggiungi(value: number | string, descrizione: string)}
   {@render baseEuroSnippet(value, descrizione, "green", "+", ":", "ml-6", "", "")}
{/snippet}

{#snippet sottrai(value: number | string, descrizione: string)}
   {@render baseEuroSnippet(value, descrizione, "red", "-", ":", "ml-6", "", "")}
{/snippet}

{#snippet uguale(value: number | string, descrizione: string)}
   {@render baseEuroSnippet(value, descrizione, "blue", "=", ":", "", "", "")}
{/snippet}

<svelte:window onresize={adattaZoom} />

<main bind:this={pagina} class="p-2 gap-3 flex flex-col zoom-[0.67]">
   <Card>
      <span class="text-md">mese stipendio: </span>
      <input
         type="month"
         bind:value={stringaDataScelta}
      />
      <span>di {lunghezzaMaxThisMese} giorni</span>
   </Card>

   <Card>
      {@render viewGiorniNumber("ordinari", giorniWeekendNotteOrdinariLavorati)}

      <input
         type="range"
         min={1}
         max={conteggioTipoGiorni.maxWeekend}
         class="flex-1"
         bind:value={giorniWeekendNotteOrdinariLavorati}
         step={1}
         list="giorniWeekendNotteOrdinariLavorati"
      />

      <datalist id="giorniWeekendNotteOrdinariLavorati">
         {#each [3, 6, 9, 12, 13, 14, 15] as thisTickNumber}
            <option value={thisTickNumber}></option>
         {/each}
      </datalist>
   </Card>

   <Card>
      {@render viewGiorniNumber("straord", giorniTurniSupplementariLavorati)}

      <input
         type="range"
         min={0}
         max={conteggioTipoGiorni.maxFeriali}
         class="flex-1"
         bind:value={giorniTurniSupplementariLavorati}
         list="giorniTurniSupplementariLavorati"
         step={1}
      />

      <datalist id="giorniTurniSupplementariLavorati">
         {#each [2, 4, 6, 8, 10, 12, 14, 16, 18] as thisTickNumber}
            <option value={thisTickNumber}></option>
         {/each}
      </datalist>
   </Card>

<Card>
   <div class="flex gap-2">
      <div class="text-xs">
         <div>Mensilità</div>
         <div>ALL'ANNO</div>
      </div>
      <b class="text-3xl">{mensilita}</b>
   </div>

   <input
      type="range"
      min={12}
      max={14}
      step={1}
      class="flex-1"
      bind:value={mensilita}
      list="mensilita"
   />

   <datalist id="mensilita">
      <option value={12}></option>
      <option value={13}></option>
      <option value={14}></option>
   </datalist>
</Card>

<Card class="flex flex-col flex-1 min-h-0">
   <div
      class="flex flex-col gap-1 flex-1 min-h-0 w-full overflow-y-auto overflow-x-hidden"
      {@attach suggerisciScroll} bind:this={riquadro}
   >
      {#if pronto}
         {#each listaCalcoli as thisObj, i}
            <div
               class="w-full hover:scale-x-[1.01] hover:brightness-95 transition duration-200"
               in:fly|global={{
                  x: -30,
                  duration: prefersReducedMotion.current ? 0 : 300,
                  delay: prefersReducedMotion.current ? 0 : i * 40,
               }}
            >
               {#if thisObj.sign == "+"}
                  {@render aggiungi(thisObj.value, thisObj.info)}
               {:else if thisObj.sign == "-"}
                  {@render sottrai(thisObj.value, thisObj.info)}
               {:else}
                  {@render uguale(thisObj.value, thisObj.info)}
               {/if}
            </div>
         {/each}
      {/if}
   </div>
</Card>




<!--
   <Card class="flex flex-col overflow-y-scroll flex-1 gap-1!">
      {#each listaCalcoli as thisObj, i}
         <div class="w-full hover:scale-x-[1.01] hover:brightness-95 transition duration-200">
            {#if thisObj.sign == "+"}
               {@render aggiungi(thisObj.value, thisObj.info)}
            {:else if thisObj.sign == "-"}
               {@render sottrai(thisObj.value, thisObj.info)}
            {:else if thisObj.sign == "="}
               {@render uguale(thisObj.value, thisObj.info)}
            {/if}
         </div>
      {/each}
   </Card>

-->

   <div class="border-2 border-blue-500 rounded-2xl overflow-hidden shadow-2xl shadow-blue-500">
      {@render uguale(euroNettiFinale, fraseFinaleNetto)}
   </div>
</main>

<style>
   :global(html, body, main) {
      height: 100%;
   }
</style>
