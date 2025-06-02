<script lang="ts">
	import { onMount } from 'svelte';
	import '../style/reset.css';

	let el: HTMLDivElement = $state(undefined as unknown as HTMLDivElement);
	let transform = $state({ x: 1, y: 1 });
	let motion = $state({ x: 5, y: 5 });

	function handleCollisions() {
		const rect = el.getBoundingClientRect();

		if (rect.y + rect.height >= window.innerHeight || rect.y <= 0) {
			motion.y *= -1;
		}
		if (rect.x + rect.width >= window.innerWidth || rect.x <= 0) {
			motion.x *= -1;
		}
	}

	function update() {
		handleCollisions();
		transform.x += motion.x;
		transform.y += motion.y;
		requestAnimationFrame(update);
	}

	onMount(() => {
		update();
	});
</script>

<main class="wrapper">
	<div class="logo" bind:this={el} style:translate="{transform.x}px {transform.y}px"></div>
</main>

<style>
	.wrapper {
		background-color: #242424;
		width: 100%;
		height: 100vh;
		overflow: hidden;
	}

	.logo {
		width: 200px;
		height: 150px;
		background: #eee;
		will-change: translate;
	}
</style>
