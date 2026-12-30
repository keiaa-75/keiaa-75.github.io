<script lang="ts">
	import { afterNavigate } from '$app/navigation';
	import { page } from '$app/state';
	import Icon from './Icon.svelte';

	const sections = [
		{ href: '/', label: 'Home', icon: 'home' },
		{ href: '/projects', label: 'Projects', icon: 'projects' },
		{ href: '/articles', label: 'Articles', icon: 'articles' },
		{ href: '/photos', label: 'Photos', icon: 'photos' },
		{ href: '/about', label: 'About', icon: 'about' }
	];

	// Replace the two placeholder URLs
	const socials = [
		{ href: 'https://github.com/keiaa-75', label: 'GitHub', icon: 'github' },
		{ href: 'https://www.linkedin.com/', label: 'LinkedIn', icon: 'linkedin' }
	];

	let menu: HTMLDialogElement;

	const isCurrent = (href: string) =>
		page.url.pathname === href || page.url.pathname.startsWith(`${href}/`);

	afterNavigate(() => menu?.close());
</script>

<svelte:window onresize={() => window.matchMedia('(min-width: 64rem)').matches && menu.close()} />

{#snippet brand()}
	<a href="/" onclick={() => menu.close()} class="justify-self-center font-heading text-lg font-bold">
		Keiaa
	</a>
{/snippet}

{#snippet links(listClass: string, linkClass: string)}
	<ul class={listClass}>
		{#each sections as { href, label, icon } (href)}
			<li class="flex">
				<a
					{href}
					onclick={() => menu.close()}
					aria-current={isCurrent(href) ? 'page' : undefined}
					class="flex w-full items-center gap-3 font-bold tracking-wide uppercase hover:text-accent aria-[current=page]:bg-accent aria-[current=page]:text-paper {linkClass}"
				>
					<Icon name={icon} />
					{label}
				</a>
			</li>
		{/each}
	</ul>
{/snippet}

{#snippet actions()}
	<div class="flex items-center gap-3">
		{#each socials as { href, label, icon } (label)}
			<a {href} aria-label={label} class="grid size-8 place-items-center rounded-full bg-ink text-paper hover:bg-accent">
				<Icon name={icon} />
			</a>
		{/each}
		<a
			href="mailto:confinedrose@duck.com"
			class="flex items-center gap-2 border-2 border-ink px-3 py-1 text-sm font-bold tracking-wide uppercase hover:bg-ink hover:text-paper"
		>
			<Icon name="contact" class="size-3.5" />
			Contact
		</a>
	</div>
{/snippet}

<header class="border-b border-rule">
	<div class="grid h-14 grid-cols-[2.5rem_1fr_2.5rem] items-center px-3 lg:flex lg:items-stretch lg:pr-5 lg:pl-0">
		<button
			type="button"
			class="flex p-2 text-ink/60 lg:hidden"
			aria-label="Open menu"
			aria-haspopup="dialog"
			onclick={() => menu.showModal()}
		>
			<Icon name="menu" class="size-5" />
		</button>

		<div class="flex items-center justify-center lg:hidden">
			{@render brand()}
		</div>

		<nav aria-label="Main" class="hidden lg:flex">
			{@render links('flex', 'px-4 text-sm')}
		</nav>

		<div class="ml-auto hidden items-center lg:flex">
			{@render actions()}
		</div>
	</div>
</header>

<dialog bind:this={menu} aria-label="Menu" class="m-0 h-dvh max-h-none w-full max-w-none bg-paper text-ink">
	<div class="flex min-h-full flex-col">
		<div class="border-b border-rule">
			<div class="grid h-14 grid-cols-[2.5rem_1fr_2.5rem] items-center px-3">
				<button type="button" class="flex p-2 text-ink/60" aria-label="Close menu" onclick={() => menu.close()}>
					<Icon name="close" class="size-5" />
				</button>
				{@render brand()}
			</div>
		</div>

		<nav aria-label="Main" class="pb-3">
			{@render links('', 'px-5 py-3 text-base')}
		</nav>

		<div class="mt-auto px-5 py-6">
			{@render actions()}
		</div>
	</div>
</dialog>
