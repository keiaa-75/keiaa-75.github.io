<script lang="ts">
    import Icon from '#lib/components/Icon.svelte';
    import ProjectList from '#lib/components/ProjectList.svelte';
    import { featured, contributed } from '#lib/data/projects.ts';

    const links = [
        { href: 'https://github.com/keiaa-75', label: 'GitHub', icon: 'github' },
        { href: 'https://linkedin.com/in/keiaa0705', label: 'LinkedIn', icon: 'linkedin' },
        { href: 'mailto:confinedrose@duck.com', label: 'Email', icon: 'email' }
    ];
</script>

<div
    class="flex flex-col overflow-hidden rounded-xl border-t-6 border-accent bg-card shadow-card md:flex-row-reverse"
>
    <div class="relative aspect-3/2 md:aspect-auto md:w-[36%]">
        <img
            src="/img/photo.jpg"
            alt="Jill Abarte"
            width="1200"
            height="1200"
            fetchpriority="high"
            class="absolute inset-0 size-full object-cover"
        />
    </div>

    <div class="flex-1 p-6 md:p-8">
        <p class="text-3xl">Hi, Keiaa here!</p>
        <p class="mt-3">
            I'm Jill Abarte, an IT student at Cavite State University. I tinker with Linux, build for the web, and fix what bugs me. When I'm not doing that, I'm probably writing or out taking photos.
        </p>
        <p class="mt-3 font-bold text-accent">Together, let's create our tomorrow.</p>

        <ul class="mt-4 -ml-2 flex gap-2">
            {#each links as { href, label, icon } (label)}
                <li>
                    <a {href} aria-label={label} title={label} class="flex p-2 text-ink hover:text-accent">
                        <Icon name={icon} class="size-6" />
                    </a>
                </li>
            {/each}
        </ul>
    </div>
</div>

<ProjectList title="Featured projects" projects={featured} />
<ProjectList title="Contributed to" projects={contributed} } />

<p class="mt-12 text-sm">
    Articles and photos shown are licensed under
    <a href="https://creativecommons.org/licenses/by-nc-sa/4.0/" class="font-bold">CC BY-NC-SA 4.0</a>
    by the author.
</p>