<script>
	import Feature from '$lib/components/Feature.svelte';
	import Feedback from '$lib/components/Feedback.svelte';
	import Footer from '$lib/components/Footer.svelte';
	import Hero from '$lib/components/Hero.svelte';
	import Install from '$lib/components/Install.svelte';
	import Navbar from '$lib/components/Navbar.svelte';
	import Stats from '$lib/components/Stats.svelte';
</script>

<Navbar />

<main class="border-15 border-t-0 border-b-0 border-l-[#2E2E2E] border-r-[#2E2E2E] min-h-screen">
	<Hero />
	<Stats />
	<Feature />
	<Install />
    <Feedback/>
</main>

<Footer />
