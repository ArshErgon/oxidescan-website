<script>
	const design = "bg-[#0F111A] border border-white/10 rounded-xl px-4 py-2 text-sm overflow-x-auto text-white"
	const Feature_data = [
		{
			icon: `🔍 `,
			title: 'Catch Panic Risks Early',
			message: `Detect <code class=${design}>.unwrap(),</code> <code class=${design}>.expect()</code>, <code class=${design}>todo!(),</code> and other panic-prone patterns before they cause outages—especially helpful for Rust beginners.`
		},
		{
			icon: `🛠️`,
			title: 'Prevent Real-World Failures',
			message: 'Verify unwraps to resolve issues and improve the robustness of your Rust code.'
		},
		{
			icon: `🧹`,
			title: "Improve Code Maintainability",
			message: 'Verify unwraps to resolve issues and improve the robustness of your Rust code.'
		},
		{
			icon: `💡`,
			title: `<code class=${design}>--explain</code> mode`,
			message: `Every warning includes:

    Why it matters (with real examples)
    How to fix it (e.g., use <code class=${design}>?</code>, <code class=${design}>match</code>, or <code class=${design}>unwrap_or()</code>)
    Links to official docs or incident reports`
		},
		{
			icon: `📚`,
			title: 'Interactive --explain Mode',
			message: `Run <code class=${design}>cargo guard --explain unwrap</code> to get a deep-dive guide—just like rustc --explain, but with practical, production-focused advice.`
		}
	];
</script>

<section class="w-full px-6 py-20 lg:px-20">
	<div
		class="max-w-7xl mx-auto bg-[#1A1D2C]/50 backdrop-blur-xl border border-white/10 rounded-2xl p-10 grid grid-cols-1 md:grid-cols-2 gap-12 shadow-xl"
	>
		<!-- LEFT SIDE (FEATURES) -->
		<div class="flex flex-col">
			<!-- Verify Unwraps -->
			{#each Feature_data as data}
				<div class="mt-1">
					<div class="flex items-center gap-3 my-2">
						<span class="text-blue-500 font-bold text-2xl">{@html data.icon}</span>
						<h2 class="Jersey text-4xl font-semibold text-white">{@html data.title}</h2>
					</div>

					<p class="text-white/60 leading-relaxed mb-2">
						{@html data.message}
					</p>
				</div>
				<hr class="border-white/10 my-3" />
			{/each}
		</div>

		<!-- RIGHT SIDE (CODE BLOCK) -->
		<div
			class="relative bg-[#0F1117]/40 rounded-2xl overflow-hidden border border-white/10 shadow-2xl"
		>
			<!-- Code Window Top Bar -->
			<div class="bg-[#0D0F15]/80 px-4 py-3 flex items-center gap-2 border-b border-white/10">
				<span class="h-3 w-3 rounded-full bg-[#FF5F57]"></span>
				<span class="h-3 w-3 rounded-full bg-[#FFBD2E]"></span>
				<span class="h-3 w-3 rounded-full bg-[#28C840]"></span>
			</div>

			<!-- Code Area -->
			<div
				class="p-6 font-mono text-sm text-[#C3C7DB] leading-relaxed whitespace-pre overflow-x-auto"
			>
				{@html `
<pre class="text-[#C3C7DB]">
<span class="text-indigo-300">@src/main.rs</span>
<span class="text-purple-300">func</span> <span class="text-blue-300">manualPlus</span>.<span class="text-pink-300">here</span>(<span class="text-yellow-300">code van ts</span>) {
    <span class="text-purple-300">return</span> detectErrors;
}

<span class="text-purple-300">func</span> <span class="text-blue-300">maeS main</span>() {
    <span class="text-purple-300">if</span> nanKload == warn() {
        scorX.safeDoc == eotir;
        <span class="text-purple-300">let</span> precolabs = to(most[(tctn, tnct, erors)] == "");
    }

    <span class="bg-white/10 px-1 rounded">
        if (lassers.brape == null) {
            return unwraps(tradn, erero);
        }
    </span>
}
</pre>
`}
			</div>
		</div>
	</div>
</section>
