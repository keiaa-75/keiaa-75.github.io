<script lang="ts">
    type Project = { name: string; description: string; url?: string };

    let { title, projects, more = [] }: { title: string; projects: Project[]; more?: Project[] } =
        $props();
</script>

{#snippet cards(list: Project[])}
    <ul class="mt-4 space-y-4">
        {#each list as { name, description, url } (name)}
            <li>
                <svelte:element
                    this={url ? 'a' : 'div'}
                    href={url}
                    class={['block rounded-xl border border-rule bg-card p-5 shadow-card', url && 'hover:bg-tint']}
                >
                    <span class={['font-mono', !url && 'text-ink']}>{name}</span>
                    <span class="block text-ink">{description}</span>
                </svelte:element>
            </li>
        {/each}
    </ul>
{/snippet}

<section class="mt-12">
    <h2>{title}</h2>
    {@render cards(projects)}
</section>