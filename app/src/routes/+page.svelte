<script lang="ts">
    import Card from "#lib/components/Card.svelte";

    const GIORNI_ALLA_SETTIMANA = 7;
    const GIORNI_ALL_ANNO = 364;
    const MESI_ALL_ANNO = 12;
    const MAX_ORE_SETTIMANALI_ORDINARIE = 39;

    const SETTIMANE_ALL_ANNO = GIORNI_ALL_ANNO / GIORNI_ALLA_SETTIMANA; // 52

    const SETTIMANE_AL_MESE = SETTIMANE_ALL_ANNO / MESI_ALL_ANNO; // 4.33

    const maxOreAlMeseTeorici =
        MAX_ORE_SETTIMANALI_ORDINARIE * SETTIMANE_AL_MESE;

    const pagaBaseEuroTeorici = 1914.9;

    const euroLordiOraOrdinaria = pagaBaseEuroTeorici / maxOreAlMeseTeorici;
    const euroLordiOraStraordinaria =
        pagaBaseEuroTeorici / (maxOreAlMeseTeorici - 1);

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
            const selectedGiorno = new Date(
                annoScelto,
                meseScelto - 1,
                thisGiorno + 1,
            ).getDay();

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
        return (
            pagaBaseOreSupplementari * percentualeMaggiorazioneOreSupplementari
        );
    });

    const percentualeMaggiorazioneOreNotteSupplementari = 25 / 100;

    let euroMaggiorazioniOreNotteSupplementari = $derived.by(() => {
        return (
            pagaBaseOreSupplementari *
            percentualeMaggiorazioneOreNotteSupplementari
        );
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
        return (
            euroLordiOreLavorateOrdinarieBeforeTax +
            euroLordiOreLavorateSupplementariBeforeTax
        );
    });

    const percentualeTassaPensioneInps = 9.19 / 100;

    let euroTassaPensioneInps = $derived.by(() => {
        return (
            euroLordiOreLavorateTotaliBeforeTax * percentualeTassaPensioneInps
        );
    });

    const percentualeTassaPossibileFuturaCassaIntegrazione = 0.15 / 100;

    let euroTassaPossibileFuturaCassaIntegrazione = $derived.by(() => {
        return (
            euroLordiOreLavorateTotaliBeforeTax *
            percentualeTassaPossibileFuturaCassaIntegrazione
        );
    });

    let euroTasseTotaliSulLordoDaPagare = $derived.by(() => {
        return (
            euroTassaPensioneInps + euroTassaPossibileFuturaCassaIntegrazione
        );
    });

    let imponibileFiscaleEuroLordiAfterInpsCassaIntegrTax = $derived.by(() => {
        return (
            euroLordiOreLavorateTotaliBeforeTax -
            euroTasseTotaliSulLordoDaPagare
        );
    });

    let previsioneRALannua = $derived.by(() => {
        return (
            imponibileFiscaleEuroLordiAfterInpsCassaIntegrTax * MESI_ALL_ANNO
        );
    });

    // let percentualeTassaIRPEF = 23 / 100; // euroTassaLorda lo ovveride

    const firstScaglione = 15000;
    const secondScaglione = 28000;
    const thirdScaglione = 50000;

    function convertEuroAnnoInMensile(euroAnnui: number) {
        return (euroAnnui / (GIORNI_ALL_ANNO + 1)) * lunghezzaMaxThisMese;
    }

    let euroTassaIRPEFLorda = $derived.by(() => {
        if (previsioneRALannua <= secondScaglione) {
            const percentualeTassaIRPEF = 23 / 100;
            const IRPEFannua = previsioneRALannua * percentualeTassaIRPEF;
            return convertEuroAnnoInMensile(IRPEFannua);
        }

        if (previsioneRALannua <= thirdScaglione) {
            const percentualeTassaIRPEF = 35 / 100;
            const IRPEFannua =
                6440 +
                (previsioneRALannua - secondScaglione) * percentualeTassaIRPEF;
            return convertEuroAnnoInMensile(IRPEFannua);
        }

        const percentualeTassaIRPEF = 43 / 100;
        const IRPEFannua =
            14140 +
            (previsioneRALannua - thirdScaglione) * percentualeTassaIRPEF;
        return convertEuroAnnoInMensile(IRPEFannua);
    });

    let detrazioneMese15K = $derived.by(() => {
        if (previsioneRALannua <= firstScaglione) {
            const detrazioneAnnua = 1955;
            return convertEuroAnnoInMensile(detrazioneAnnua);
        }

        if (previsioneRALannua <= secondScaglione) {
            const detrazioneAnnua =
                1910 + 1190 * ((secondScaglione - previsioneRALannua) / 13000);
            return convertEuroAnnoInMensile(detrazioneAnnua);
        }

        if (previsioneRALannua <= thirdScaglione) {
            const detrazioneAnnua =
                1910 * ((thirdScaglione - previsioneRALannua) / 22000);
            return convertEuroAnnoInMensile(detrazioneAnnua);
        }

        return 0;
    });

    let euroTassaIRPEFNetta = $derived.by(() => {
        return euroTassaIRPEFLorda - detrazioneMese15K;
    });

    let euroLordiAfterPayingIRPEF = $derived.by(() => {
        return (
            imponibileFiscaleEuroLordiAfterInpsCassaIntegrTax -
            euroTassaIRPEFNetta
        );
    });

    let exBonusRenziTrattamentoIntegrativo = $derived.by(() => {
        if (!(previsioneRALannua <= firstScaglione)) return 0;

        const hasDiritto = euroTassaIRPEFLorda > detrazioneMese15K - 75;
        if (!hasDiritto) return 0;
        return (1200 * lunghezzaMaxThisMese) / (GIORNI_ALL_ANNO + 1);
    });

    let indennitaTaglioCuneoFiscale = $derived.by(() => {
        const scaglioniCuneo = [8500, 15000, 20000, 32000, 40000];

        let percentualeCuneo;

        if (previsioneRALannua <= scaglioniCuneo[0]) {
            percentualeCuneo = 7.1 / 100;
            return (percentualeCuneo * imponibileFiscaleEuroLordiAfterInpsCassaIntegrTax);
        }
        if (previsioneRALannua <= scaglioniCuneo[1]) {
            percentualeCuneo= 5.3 / 100;
            return (percentualeCuneo * imponibileFiscaleEuroLordiAfterInpsCassaIntegrTax);
        }
        if(previsioneRALannua<= scaglioniCuneo[2]) {
            percentualeCuneo= 4.8 / 100;
            return (percentualeCuneo * imponibileFiscaleEuroLordiAfterInpsCassaIntegrTax);
        }
        
        if(previsioneRALannua<=scaglioniCuneo[3]) {
          return convertEuroAnnoInMensile(1000);
        }
           
        if(previsioneRALannua<=scaglioniCuneo[4]) {
              const cuneoAnnuo = ((1000)*((40000-previsioneRALannua)/8000));
              return convertEuroAnnoInMensile(cuneoAnnuo);
        };
    
        return 0;
    });

    let euroNettiFinale = $derived.by(() => {
        return (
            euroLordiAfterPayingIRPEF +
            exBonusRenziTrattamentoIntegrativo +
            indennitaTaglioCuneoFiscale
        );
    });

    type typeObjectCalcolo = {
        value: number;
        info: string;
        sign: "+" | "-" | "=";
    };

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
                    (percentualeTassaPensioneInps +
                        percentualeTassaPossibileFuturaCassaIntegrazione) *
                        100 +
                    "%)",
            },
            {
                value: euroTassaIRPEFLorda,
                sign: "-",
                info:
                    "IRPEF lorda da pagare (-" +
                    percentualeTassaIRPEF * 100 +
                    "%)",
            },
            {
                value: detrazioneMese15K,
                sign: "+",
                info: "sconto IRPEF (detrazione per contratti minori di 15K€)",
            },
            {
                value: euroLordiAfterPayingIRPEF,
                sign: "=",
                info:
                    "euro lordi dopo aver pagato IRPEF (-" +
                    euroTassaIRPEFNetta.toFixed(2) +
                    "€)",
            },
            {
                value: exBonusRenziTrattamentoIntegrativo,
                sign: "+",
                info: "trattamento integrativo ovvero ex Bonus Renzi",
            },
            {
                value: indennitaTaglioCuneoFiscale,
                sign: "+",
                info:
                    "indennità taglio cuneo fiscale (+" +
                    percentualeCuneo15Kfino20K * 100 +
                    "% per 15K fino 20K ipotetici in un anno)",
            },
            {
                value: euroNettiFinale,
                sign: "=",
                info: "euro netti in busta paga",
            },
        ];
    });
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
    <div
        class="bg-{thisColor}-100 p-1 px-4 flex items-baseline gap-2 flex-1 {twParent}"
    >
        <span class="font-extrabold text-md text-{thisColor}-600 {twEuro}">
            {prefixEuro}{Number(value).toFixed(2)}€{suffixEuro}
        </span>
        <span class="text-{thisColor}-700 text-xs {twDescription}">
            {descrizione}
        </span>
    </div>
{/snippet}

{#snippet aggiungi(value: number | string, descrizione: string)}
    {@render baseEuroSnippet(
        value,
        descrizione,
        "green",
        "+",
        ":",
        "ml-6",
        "",
        "",
    )}
{/snippet}

{#snippet sottrai(value: number | string, descrizione: string)}
    {@render baseEuroSnippet(
        value,
        descrizione,
        "red",
        ":-",
        "",
        "ml-6 flex-row-reverse",
        "",
        "",
    )}
{/snippet}

{#snippet uguale(value: number | string, descrizione: string)}
    {@render baseEuroSnippet(value, descrizione, "blue", "=", ":", "", "", "")}
{/snippet}

<main class="p-2 gap-3 grid">
    <Card>
        <span class="text-md">mese stipendio: </span>
        <input
            type="month"
            bind:value={stringaDataScelta}
            oninput={() => {
                const isWrongValue =
                    giorniTurniSupplementariLavorati >
                    conteggioTipoGiorni.maxFeriali;
                if (!isWrongValue) return;
                giorniTurniSupplementariLavorati =
                    conteggioTipoGiorni.maxFeriali;
            }}
        />
    </Card>

    <Card>
        {@render viewGiorniNumber(
            "ordinari",
            giorniWeekendNotteOrdinariLavorati,
        )}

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
            step={1}
        />
    </Card>

    <Card class="grid gap-1! overflow-y-scroll">
        {#each listaCalcoli as thisObj, i}
            <div
                class="hover:scale-x-[1.01] hover:brightness-95 transition duration-200"
            >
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

    <div
        class="border-2 border-blue-500 rounded-2xl overflow-hidden shadow-2xl shadow-blue-500"
    >
        {@render uguale(euroNettiFinale, "euro Netti in busta paga")}
    </div>
</main>

<style>
    :global(html, body, main) {
        height: 100%;
    }
</style>
