<script lang="ts">
	let { name, class: className = 'size-4' }: { name: string; class?: string } = $props();
</script>

<span
	aria-hidden="true"
	class="inline-block shrink-0 bg-current {className}"
	style="mask: url('/icons/{name}.svg') center / contain no-repeat"
></span>
