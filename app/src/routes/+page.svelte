<script lang="ts">
    import Card from "#lib/components/Card.svelte";
    import { constantsCalendario } from "#lib/constants/constantsCalendario.ts";

    const pagaBaseEuro = 1914.9;
    const oreAlMese = constantsCalendario.ore.ordinarie.maxMensili;

    const euroLordiOraOrdinaria = pagaBaseEuro / oreAlMese;
    const euroLordiOraStraordinaria = pagaBaseEuro / (oreAlMese - 1);

    let giorniWeekendNotteOrdinariLavorati = $state(12);
    let giorniTurniSupplementariLavorati = $state(0);

    const date = new Date();

    const thisMonthDateString = () => {
        const meseScelto = date.getMonth() + 1;
        const annoScelto = date.getFullYear();
        return annoScelto + "-" + meseScelto;
    };

    let stringaDataScelta = $state(thisMonthDateString());
    
    let meseScelto = $derived.by(() => {
        // dopo facciamo split e prendiamo il secondo numero
    })
    let annoScelto = $state(); // qua il primo

    $effect(() => {
        console.log(stringaDataScelta);
    })

    let thisStipendioMonth = 0;
    let giorniQuestoMese = 30;

    let maxGiorniSupplementari = $derived.by(() => {
        const maxGiorniAlMese = 31;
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
