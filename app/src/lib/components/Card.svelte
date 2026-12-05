<script lang="ts">
    let { class: myClass = "", children } = $props();
</script>

<div
    class="flex border-2 border-transparent hover:border-gray-300 transition duration-200 items-center gap-4 p-2 shadow-xl rounded-2xl bg-gray-200 {myClass}"
>
    {@render children()}
</div>
