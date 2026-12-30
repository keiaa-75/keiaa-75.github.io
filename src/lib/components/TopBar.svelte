<script lang="ts">
    import { afterNavigate } from '$app/navigation';
    import { page } from '$app/state';

    const sections = [
        { href: '/projects', label: 'Projects' },
        { href: '/articles', label: 'Articles' },
        { href: '/photos', label: 'Photos' },
        { href: '/about', label: 'About' }
    ];

    let menu: HTMLDialogElement;

    const isCurrent = (href: string) =>
        page.url.pathname === href || page.url.pathname.startsWith(`${href}/`);

    afterNavigate(() => menu?.close());
</script>

<svelte:window onresize={() => window.matchMedia('(min-width: 48rem)').matches && menu.close()} />

{#snippet brand()}
    <a href="/" onclick={() => menu.close()} class="flex items-center gap-3 font-heading text-2xl">
        <img src="/img/avatar.jpg" alt="" width="36" height="36" class="size-9 rounded-full object-cover" />
        Keiaa
    </a>
{/snippet}

{#snippet links(listClass: string, linkClass: string)}
    <ul class={listClass}>
        {#each sections as { href, label } (href)}
            <li>
                <a
                    {href}
                    onclick={() => menu.close()}
                    aria-current={isCurrent(href) ? 'page' : undefined}
                    class="inline-block border-b-2 border-transparent hover:text-accent aria-[current=page]:border-accent aria-[current=page]:text-accent {linkClass}"
                >
                    {label}
                </a>
            </li>
        {/each}
    </ul>
{/snippet}

<header class="border-b border-rule">
    <div class="mx-auto flex h-16 max-w-5xl items-center justify-between px-5">
        {@render brand()}

        <nav aria-label="Main" class="hidden md:block">
            {@render links('flex gap-8', 'py-1')}
        </nav>

        <button
            type="button"
            class="-mr-2 p-2 md:hidden"
            aria-label="Open menu"
            aria-haspopup="dialog"
            onclick={() => menu.showModal()}
        >
            <svg viewBox="0 0 24 24" class="size-6" stroke="currentColor" stroke-width="2" aria-hidden="true">
                <path d="M3 6h18M3 12h18M3 18h18" />
            </svg>
        </button>
    </div>
</header>

<dialog
    bind:this={menu}
    aria-label="Menu"
    class="m-0 h-dvh max-h-none w-full max-w-none bg-paper text-ink"
>
    <div class="flex h-16 items-center justify-between border-b border-rule px-5">
        {@render brand()}
        <button type="button" class="-mr-2 p-2" aria-label="Close menu" onclick={() => menu.close()}>
            <svg viewBox="0 0 24 24" class="size-6" stroke="currentColor" stroke-width="2" aria-hidden="true">
                <path d="M5 5l14 14M19 5L5 19" />
            </svg>
        </button>
    </div>

    <nav aria-label="Main" class="px-5 py-8">
        {@render links('space-y-4', 'py-1 font-heading text-3xl')}
    </nav>
</dialog>