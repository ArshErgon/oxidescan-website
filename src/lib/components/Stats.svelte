<script>
	const stats_map = {
		Downloads: '0',
		Stars: '0',
		Contributors: '1',
		'Issues Caught': '20'
	};
</script>

<section class="w-full px-6 py-16 lg:px-20">
	<div class="max-w-6xl mx-auto grid grid-cols-2 md:grid-cols-4 gap-6">
		{#each Object.entries(stats_map) as [key, value]}
			<div
				class="group bg-[#1A1D2C]/60 backdrop-blur-xl border border-white/10 rounded-2xl p-6 shadow-lg transition hover:scale-[1.02] hover:border-indigo-400/40"
			>
				<div class="text-indigo-400 mb-2 font-mono Jersey text-xl">{key}</div>
				<div class="text-3xl font-bold text-white group-hover:text-indigo-300 transition">
					{value}
				</div>
			</div>
		{/each}
	</div>
</section>
