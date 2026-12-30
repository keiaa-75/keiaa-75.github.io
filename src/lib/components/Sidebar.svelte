<script lang="ts">
    import { afterNavigate } from '$app/navigation';
    import SidebarContent from './SidebarContent.svelte';

    let menu: HTMLDialogElement;

    afterNavigate(() => menu?.close());
</script>

<header class="flex items-center justify-between border-b border-rule px-5 py-3 lg:hidden">
    <a href="/" class="font-heading text-xl">Keiaa</a>
    <button type="button" aria-haspopup="dialog" onclick={() => menu.showModal()}>Menu</button>
</header>

<dialog
    bind:this={menu}
    aria-label="Menu"
    class="m-0 h-dvh max-h-none w-72 max-w-[85vw] bg-paper text-ink backdrop:bg-ink/50"
    onclick={(event) => event.target === menu && menu.close()}
>
    <div class="relative h-full">
        <button type="button" class="absolute top-4 right-5" onclick={() => menu.close()}>Close</button>
        <SidebarContent />
    </div>
</dialog>

<aside class="sticky top-0 hidden h-dvh w-72 shrink-0 overflow-y-auto border-r border-rule lg:block">
    <SidebarContent />
</aside>