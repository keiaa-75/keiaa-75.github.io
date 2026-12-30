<script lang="ts">
    import { page } from '$app/state';

    const sections = [
        { href: '/projects', label: 'Projects' },
        { href: '/articles', label: 'Articles' },
        { href: '/photos', label: 'Photos' },
        { href: '/about', label: 'About' }
    ];

    const socials = [
        { href: 'https://github.com/keiaa-75', label: 'GitHub' },
        { href: 'mailto:confinedrose@duck.com', label: 'Email' },
        { href: '/etc/cv.pdf', label: 'CV' }
    ];

    const isCurrent = (href: string) =>
        page.url.pathname === href || page.url.pathname.startsWith(`${href}/`);
</script>

<div class="flex min-h-full flex-col gap-10 p8 p-8">
    <a href="/" class="flex items-center gap-3 font-heading text-2xl">
        <img src="/img/avatar.jpg" alt="" width="48" height="48" class="size-12 rounded-full object-cover">
        Keiaa
    </a>

    <nav aria-label="Main">
        <ul class="space-y-2">
            {#each sections as { href, label } (href)}
                <li>
                    <a
                        {href}
                        aria-current={isCurrent(href) ? 'page' : undefined}
                        class="block border-1-3 border-transparent py-1 pl-3 hover:text-accent aria-[current=page]:border-accent aria-[current=page]:text-accent"
                    >
                        {label}
                    </a>
                </li>
            {/each}
        </ul>
    </nav>

    <ul class="mt-auto flex gap-5 text-base">
        {#each socials as { href, label } (href)}
            <li>
                <a {href} class="hover:text-accent">{label}</a>
            </li>
        {/each}
    </ul>
</div>