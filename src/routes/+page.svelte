<script lang="ts">
	import { onMount } from 'svelte';
	import '../style/reset.css';

	let el: HTMLDivElement = $state(undefined as unknown as HTMLDivElement);
	let transform = $state({ x: 1, y: 1 });
	let motion = $state({ x: 2, y: 2 });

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

<svelte:head>
	<title>Coimbra.js — JavaScript Community in Coimbra</title>
	<meta name="description" content="Coimbra.js is a JavaScript community based in Coimbra, Portugal. Join us for meetups, talks, and everything JS." />
	<meta property="og:title" content="Coimbra.js — JavaScript Community in Coimbra" />
	<meta property="og:description" content="Coimbra.js is a JavaScript community based in Coimbra, Portugal. Join us for meetups, talks, and everything JS." />
	<meta property="og:image" content="https://coimbrajs.dev/logo.png" />
	<meta property="og:url" content="https://coimbrajs.dev" />
	<meta property="og:type" content="website" />
	<meta name="twitter:card" content="summary_large_image" />
	<meta name="twitter:title" content="Coimbra.js — JavaScript Community in Coimbra" />
	<meta name="twitter:description" content="Coimbra.js is a JavaScript community based in Coimbra, Portugal. Join us for meetups, talks, and everything JS." />
	<meta name="twitter:image" content="https://coimbrajs.dev/logo.png" />
</svelte:head>

<main class="wrapper">
	<div class="logo" bind:this={el} style:translate="{transform.x}px {transform.y}px">
		<img src="/logo.png" alt="Coimbra.js" />
	</div>
</main>

<style>
	.wrapper {
		background-color: #181818;
		width: 100%;
		height: 100vh;
		overflow: hidden;
	}

	.logo {
		width: fit-content;
		height: fit-content;
		will-change: translate;
		max-width: 70vw;
	}
</style>
