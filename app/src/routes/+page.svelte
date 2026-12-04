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
        return annoScelto + "-" + meseScelto;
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
                thisGiorno,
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
            maxFeriali
        }
    });

    console.log(conteggioTipoGiorni);

    let maxGiorniSupplementari = $derived.by(() => {
        const maxGiorniAlMese = lunghezzaMaxThisMese;
        return maxGiorniAlMese - giorniWeekendNotteOrdinariLavorati;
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

    let euroLordiAfterInpsCassaIntegrazioneTax = $derived.by(() => {
        return (
            euroLordiOreLavorateTotaliBeforeTax -
            euroTasseTotaliSulLordoDaPagare
        );
    });

    const percentualeTassaIRPEF = 23 / 100;

    let euroTassaIRPEFLorda = $derived.by(() => {
        return euroLordiAfterInpsCassaIntegrazioneTax * percentualeTassaIRPEF;
    });

    /*     let euroLordiAfterIRPEFtax = $derived.by(() => {
        return euroLordiAfterInpsCassaIntegrazioneTax-euroTassaIRPEF;
    }); */
</script>

{#snippet viewGiorniNumber(key: string, value: number)}
    <div class="flex gap-2">
        <div>
            <div>Gg. lavoro</div>
            <div>{key.toUpperCase()}</div>
        </div>
        <b class="text-5xl">{value}</b>
    </div>
{/snippet}

<main class="p-4 gap-4 grid">
    <Card>
        <input type="month" bind:value={stringaDataScelta} />
    </Card>
    <Card>
        {@render viewGiorniNumber(
            "ordinari",
            giorniWeekendNotteOrdinariLavorati,
        )}

        <input
            type="range"
            min={1}
            max={15}
            class="flex-1"
            bind:value={giorniWeekendNotteOrdinariLavorati}
            oninput={() => {
                const isWrongValue =
                    giorniTurniSupplementariLavorati > maxGiorniSupplementari;
                if (!isWrongValue) return;
                giorniTurniSupplementariLavorati = maxGiorniSupplementari;
            }}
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
            max={maxGiorniSupplementari}
            class="flex-1"
            bind:value={giorniTurniSupplementariLavorati}
            step={1}
        />
    </Card>

    <Card>
        {oreOrdinarieLavorate}
        {euroLordiOraOrdinaria}
        {euroLordiOraStraordinaria}
        {euroMaggiorazioniOreOrdinarie}
    </Card>
</main>
