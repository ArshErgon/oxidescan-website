
<script>
	let issue_link = "https://github.com/ArshErgon/oxidescan/issues";
	let discussion = "https://github.com/ArshErgon/oxidescan/issues/new/choose";
</script>

<section class="w-full px-6 py-16 lg:px-20">
	<div
		class="max-w-7xl mx-auto bg-[#1A1D2C]/50 backdrop-blur-xl 
        border border-white/10 rounded-2xl p-10 shadow-xl 
        grid grid-cols-1 md:grid-cols-2 gap-12"
	>
		<!-- Left Column -->
		<div>
			<h2 class="text-4xl font-bold mb-4 text-white Jersey">
				Help Us Improve
			</h2>

			<p class="text-white/70 leading-relaxed mb-6">
				Found a bug? Have feature ideas?  
                Want to help shape the future of <span class="text-indigo-400 font-semibold">oxidescan</span>?  
				Your feedback makes the tool better for the entire Rust community.
			</p>

			<ul class="space-y-2 text-white/80">
				<li class="flex items-start gap-2">
					<span class="text-indigo-400 text-lg">•</span>
					Report bugs or edge cases
				</li>
				<li class="flex items-start gap-2">
					<span class="text-indigo-400 text-lg">•</span>
					Suggest new detection features
				</li>
				<li class="flex items-start gap-2">
					<span class="text-indigo-400 text-lg">•</span>
					Contribute improvements or docs
				</li>
				<li class="flex items-start gap-2">
					<span class="text-indigo-400 text-lg">•</span>
					Share performance results or benchmarks
				</li>
			</ul>
		</div>

		<!-- Right Column -->
		<div class="flex flex-col justify-center space-y-4">
			<a
				href={issue_link}
				class="w-full text-center bg-indigo-600/80 hover:bg-indigo-600 
                text-white font-semibold py-3 rounded-xl transition-all"
			>
				Open a GitHub Issue
			</a>

			<a
				href={discussion}
				class="w-full text-center bg-[#0F111A] hover:bg-[#13151f] 
                border border-white/10 text-white font-semibold py-3 
                rounded-xl transition-all"
			>
				Join Discussions
			</a>

			<div class="text-white/50 text-sm text-center pt-2">
				We respond quickly — your feedback matters 🚀
			</div>
		</div>
	</div>
</section>
