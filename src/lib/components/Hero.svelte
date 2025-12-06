<script>
	const GitHub_Link = 'https://github.com/ArshErgon/oxidescan';
</script>

<!-- HERO SECTION -->
<div
	class="w-full bg-[#0F1117] bg-linear-to-br from-[#0F1117] via-[#141622] to-[#1A1D2F] text-white px-6 lg:px-20 py-24"
>
	<div class="max-w-7xl mx-auto grid grid-cols-1 lg:grid-cols-2 gap-20 items-center">
		<!-- LEFT CONTENT -->
		<div class="space-y-8">
			<!-- Main Heading (optimized Jersey font spacing) -->
			<h1 class="Jersey text-[64px] md:text-[88px] leading-[0.85] tracking-tight max-w-3xl">
				Ship confident Rust<br />
				code — not panics.
			</h1>

			<!-- Sub text -->
			<p class="text-lg md:text-xl text-white/70 max-w-xl leading-relaxed">
				The essential Rust CLI tool for catching mistakes early — unwraps, panics, deep nesting, and
				more.
			</p>

			<!-- Buttons -->
			<div class="flex flex-row gap-4 pt-2">
				
				<a href="#installation">
					<button
					class="px-6 py-3 rounded-xl bg-indigo-500 hover:bg-indigo-600 transition font-medium shadow"
				>
					Get Started
				</button>
				</a>

				<a href={GitHub_Link}><button
					class="px-6 py-3 rounded-xl bg-white/10 hover:bg-white/20 transition font-medium text-white"
				>
					View on GitHub
				</button></a>
			</div>
		</div>

		<!-- RIGHT SIDE TERMINAL MOCKUP -->
		<div
			class="rounded-xl bg-[#1A1D2C] border border-white/10 shadow-[0_0_60px_-10px_rgba(120,53,255,0.45)] overflow-hidden"
		>
			<!-- Terminal top bar -->
			<div class="flex items-center gap-2 px-4 py-3 bg-[#10121A] border-b border-white/10">
				<span class="h-3 w-3 rounded-full bg-[#FF5F57]"></span>
				<span class="h-3 w-3 rounded-full bg-[#FFBD2E]"></span>
				<span class="h-3 w-3 rounded-full bg-[#28C840]"></span>
			</div>

			<!-- Terminal content -->
			<div class="px-6 py-5 font-mono text-sm leading-relaxed text-[#C3C7DB]">
				<p class="text-indigo-400">$ cargo-guard check</p>
				<p class="text-white/80">Analyzing package…</p>

				<div class="mt-4 text-green-400">
					<p>
						Health Score: <span class="text-yellow-300 font-bold">62/100</span> (Needs Improvement)
					</p>
				</div>

				<div class="mt-4">
					<p class="text-red-400">Found: 4 issues</p>
					<p class="mt-1">
						• <span class="text-white/70">src/main.rs:32 → .unwrap() found. Handle</span><br />
						&nbsp;&nbsp;<span class="text-white/70">potential errors gracefully.</span>
					</p>
				</div>
			</div>
		</div>
	</div>
</div>
