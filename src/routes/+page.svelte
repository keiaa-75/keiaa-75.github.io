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

<h1>Hi, I'm Keiaa!</h1>
<p class="mt-3 text-xl">Let's create our tomorrow.</p>

<ul class="mt-6 flex flex-wrap gap-x-6 gap-y-3">
    {#each links as { href, label, icon } (label)}
        <li>
            <a {href} class="flex items-center gap-2 text-ink no-underline hover:text-accent">
                <Icon name={icon} class="size-5" />
                {label}
            </a>
        </li>
    {/each}
</ul>

<section class="mt-14" aria-labelledby="featured">
    <h2 id="featured">Featured projects</h2>
    <ul class="mt-4 border-t border-rule">
        {#each featured as { name, description, url } (name)}
            <li class="border-b border-rule py-4">
                <a href={url} class="font-mono">{name}</a>
                <p>{description}</p>
            </li>
        {/each}
    </ul>
</section>

<p class="mt-14 text-sm">
    Articles and photos shown are licensed under
    <a href="https://creativecommons.org/licenses/by-nc-sa/4.0/">CC BY-NC-SA 4.0</a> by the author.
</p>