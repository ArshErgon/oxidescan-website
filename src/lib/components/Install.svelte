<section class="w-full px-6 py-10 lg:px-20" id="installation">
	<div
		class="max-w-7xl mx-auto bg-[#1A1D2C]/50 backdrop-blur-xl border border-white/10 rounded-2xl p-10
        grid grid-cols-1 md:grid-cols-2 gap-12 shadow-xl"
	>
		<!-- Left column -->
		<div>
			<h2 class="text-4xl font-bold mb-4 text-white Jersey">Get Started</h2>

			<h3 class="text-3xl font-bold mb-4 text-white Jersey">Installation</h3>
			<pre
				class="bg-[#0F111A] border border-white/10 rounded-xl px-4 py-2 text-sm overflow-x-auto text-white">
<code>
# Install using Cargo
$ cargo install oxidescan

# OR clone the repo

$ git clone https://github.com/user/oxidescan
$ cd oxidescan
$ cargo install --path .
</code>
	</pre>
		</div>

		<!-- Right column -->
		<div class="text-white">
            <h2 class="text-2xl font-bold mb-4 text-white Jersey">Let's help you install something which can save you time!</h2>
            <h3 class="text-4xl font-bold mb-4 text-white Jersey">Use Cases</h3>
            <h3 class="text-4xl font-bold mb-4 text-white Jersey">Scan your project</h3>
            <pre
				class="bg-[#0F111A] border border-white/10 rounded-xl px-4 py-2 text-sm overflow-x-auto text-white">
<code>
$ cargo oxidescan        # scans ./src
$ cargo oxidescan path/to/code
    </code>
    </pre>
            <h3 class="text-4xl font-bold my-4 text-white Jersey">Explain a rule</h3>
                        <pre
				class="bg-[#0F111A] border border-white/10 rounded-xl px-4 py-2 text-sm overflow-x-auto text-white">
<code>
$ cargo oxidescan --explain unwrap
$ cargo oxidescan --explain clone
</code>
</pre>
        </div>
	</div>
</section>
