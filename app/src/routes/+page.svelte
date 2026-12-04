<script lang="ts">
    import Card from "#lib/components/Card.svelte";
    import { constantsCalendario } from "#lib/constants/constantsCalendario.ts";
    import { constantsMaggiorazioniPercentuali } from "#lib/constants/constantsMaggiorazioniPercentuali.ts";

    const pagaBaseEuro = 1914.9;
    const oreAlMese = constantsCalendario.ore.ordinarie.maxMensili;

    const euroLordiOraOrdinaria = pagaBaseEuro / oreAlMese;
    const euroLordiOraStraordinaria = pagaBaseEuro / (oreAlMese - 1);
</script>

<main class="p-4 gap-4 grid">
    
</main>
