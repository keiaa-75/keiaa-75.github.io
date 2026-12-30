<script lang="ts">
    import Icon from '#lib/components/Icon.svelte';
    import ProjectList from '#lib/components/ProjectList.svelte';
    import { featured, contributed } from '#lib/data/projects.ts';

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

<div class="rounded-xl border border-rule bg-card p-6 shadow-card md:p-8">
    <p class="text-3xl">Hi, I'm Keiaa!</p>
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

<ProjectList title="Featured projects" projects={featured} />
<ProjectList title="Contributed to" projects={contributed} />

<p class="mt-12 text-sm">
    Articles and photos shown are licensed under
    <a href="https://creativecommons.org/licenses/by-nc-sa/4.0/" class="font-bold">CC BY-NC-SA 4.0</a>
    by the author.
</p>