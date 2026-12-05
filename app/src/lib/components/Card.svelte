<script lang="ts">
    let { class: myClass = "", children } = $props();
</script>

<div
    class="flex items-center gap-4 p-2 shadow-xl rounded-2xl bg-gray-200 {myClass}"
>
    {@render children()}
</div>
