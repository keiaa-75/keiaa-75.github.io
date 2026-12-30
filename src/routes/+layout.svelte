<script lang="ts">
	import './layout.css';
	import favicon from '#lib/assets/favicon.svg';
	import Sidebar from '#lib/components/Sidebar.svelte';
	import type { LayoutProps } from './$types';

	let { children }: LayoutProps = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

<div class="lg:flex">
	<Sidebar />
	<main class="min-w-0 flex-1 px-5 py-10 lg:px-20 lg:py-16">
		{@render children()}
	</main>
</div>