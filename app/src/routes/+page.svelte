<script lang="ts">
    import Card from "#lib/components/Card.svelte";
    import { constantsCalendario } from "#lib/constants/constantsCalendario.ts";
    import { constantsMaggiorazioniPercentuali } from "#lib/constants/constantsMaggiorazioniPercentuali.ts";

    const pagaBaseEuro = 1914.9;
    const oreAlMese = constantsCalendario.ore.ordinarie.maxMensili;

    const euroLordiOraOrdinaria = pagaBaseEuro / oreAlMese;
    const euroLordiOraStraordinaria = pagaBaseEuro / (oreAlMese - 1);

    let giorniWeekendNotteOrdinariLavorati = $state(12);
    let giorniTurniSupplementariLavorati = $state(0);
</script>

<main class="p-4 gap-4 grid">
    <Card>
        <div>
            <span>Giorni ordinari lavorati:</span>
            <b>{giorniWeekendNotteOrdinariLavorati}</b>
        </div>

        <input
            type="range"
            min={1}
            max={15}
            class="flex-1"
            bind:value={giorniWeekendNotteOrdinariLavorati}
            step={1}
            list="giorniWeekendNotteOrdinariLavorati"
        />

        <datalist id="giorniWeekendNotteOrdinariLavorati">
            {#each [3,6,9,12,13,14,15] as thisTickNumber}
                <option value={thisTickNumber}></option>
            {/each}
        </datalist>
    </Card>
</main>
