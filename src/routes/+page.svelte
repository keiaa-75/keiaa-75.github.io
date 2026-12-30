<script lang="ts">
    import Icon from '#lib/components/Icon.svelte';
    import { featured } from '#lib/data/projects.ts';

    const links = [
        {
            href: 'https://github.com/keiaa-75',
            label: 'GitHub',
            icon: 'github'
        },
        {
            href: 'https://www.linkedin.com/',
            label: 'LinkedIn',
            icon: 'linkedin'
        },
        {
            href: 'mailto:confinedrose@duck.com',
            label: 'Email',
            icon: 'email'
        },
        {
            href: '/cv.pdf',
            label: 'CV',
            icon: 'cv'
        }
    ];
</script>

<div class="rounded-lg border border-rule bg-card p-6 md:p-8">
    <h1>Hi, I'm Keiaa.</h1>
    <p class="mt-3 text-xl">Let's create our tomorrow.</p>

    <ul class="mt-6 flex flex-wrap gap-x-6 gap-y-3">
        {#each links as { href, label, icon } (label)}
            <li>
                <a {href} class="flex items-center gap-2 text-ink hover:text-accent">
                    <Icon name={icon} class="size-5" />
                    {label}
                </a>
            </li>
        {/each}
    </ul>
</div>

<section class="mt-12" aria-labelledby="featured">
    <h2 id="featured">Featured projects</h2>
    <ul class="mt-4 space-y-3">
        {#each featured as { name, description, url } (name)}
            <li>
                <a href={url} class="block rounded-lg border border-rule bg-card p-5 hover:border-accent">
                    <span class="font-mono">{name}</span>
                    <span class="block text-ink">{description}</span>
                </a>
            </li>
        {/each}
    </ul>
</section>

<p class="mt-12 text-sm">
    Articles and photos shown are licensed under
    <a href="https://creativecommons.org/licenses/by-nc-sa/4.0/" class="font-bold">CC BY-NC-SA 4.0</a>
    by the author.
</p>