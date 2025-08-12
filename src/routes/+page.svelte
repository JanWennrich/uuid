<script lang="ts">
	import { onMount } from 'svelte';

	let uuid: string;

	onMount(() => {
		uuid = window.crypto.randomUUID();
	});
</script>

<p>{uuid}</p>
