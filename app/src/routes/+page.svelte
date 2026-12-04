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

    let maxGiorniSupplementari = $derived.by(() => {
        const maxGiorniAlMese = 31;
        return maxGiorniAlMese - giorniWeekendNotteOrdinariLavorati;
    });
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
        {@render viewGiorniNumber(
            "straord",
            giorniTurniSupplementariLavorati,
        )}

        <input
            type="range"
            min={0}
            max={maxGiorniSupplementari}
            class="flex-1"
            bind:value={giorniTurniSupplementariLavorati}
            step={1}
        />
    </Card>
</main>
