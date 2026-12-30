<script lang="ts">
    import { afterNavigate } from '$app/navigation';
    import { page } from '$app/state';

    const sections = [
        { href: '/projects', label: 'Projects' },
        { href: '/articles', label: 'Articles' },
        { href: '/photos', label: 'Photos' },
        { href: '/about', label: 'About' }
    ];

    const menuSections = [{ href: '/', label: 'Home' }, ...sections];

    let menu: HTMLDialogElement;

    const isCurrent = (href: string) =>
        page.url.pathname === href || page.url.pathname.startsWith(`${href}/`);

    afterNavigate(() => menu?.close());
</script>

<svelte:window onresize={() => window.matchMedia('(min-width: 48rem)').matches && menu.close()} />

{#snippet brand()}
    <a href="/" onclick={() => menu.close()} class="justify-self-center font-heading text-lg font-bold">
        Keiaa
    </a>
{/snippet}

{#snippet links(items: typeof sections, listClass: string, linkClass: string)}
    <ul class={listClass}>
        {#each items as { href, label } (href)}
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
    <div class="mx-auto grid h-14 max-w-5xl grid-cols-[2.5rem_1fr_2.5rem] items-center px-3 md:flex md:justify-between md:px-5">
        <button
            type="button"
            class="p-2 text-ink/60 md:hidden"
            aria-label="Open menu"
            aria-haspopup="dialog"
            onclick={() => menu.showModal()}
        >
            <svg viewBox="0 0 24 24" class="size-5" stroke="currentColor" stroke-width="2" aria-hidden="true">
                <path d="M4 6h16M4 12h16M4 18h16" />
            </svg>
        </button>

        {@render brand()}

        <nav aria-label="Main" class="hidden md:block">
            {@render links(sections, 'flex gap-6', 'py-1 text-base')}
        </nav>
    </div>
</header>

<dialog
    bind:this={menu}
    aria-label="Menu"
    class="m-0 h-dvh max-h-none w-full max-w-none bg-paper text-ink"
>
    <div class="border-b border-rule">
        <div class="grid h-14 grid-cols-[2.5rem_1fr_2.5rem] items-center px-3">
            <button type="button" class="p-2 text-ink/60" aria-label="Close menu" onclick={() => menu.close()}>
                <svg viewBox="0 0 24 24" class="size-5" stroke="currentColor" stroke-width="2" aria-hidden="true">
                    <path d="M5 5l14 14M19 5L5 19" />
                </svg>
            </button>
            {@render brand()}
        </div>
    </div>

    <nav aria-label="Main" class="px-5 py-6">
        {@render links(menuSections, 'space-y-3', 'py-1 text-lg')}
    </nav>
</dialog>