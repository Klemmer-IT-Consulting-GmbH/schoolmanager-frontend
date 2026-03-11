<script lang="ts">
	import { school } from '$lib/data/school';
</script>

<footer class="bg-slate-800 text-slate-300 mt-16">
	<div class="max-w-6xl mx-auto px-4 py-10 grid grid-cols-1 sm:grid-cols-3 gap-8">
		<div>
			<div class="flex items-center gap-2 mb-3">
				<div class="w-7 h-7 rounded bg-green-700 flex items-center justify-center text-white font-bold text-sm">L</div>
				<span class="font-semibold text-white text-sm">{school.name}</span>
			</div>
			<p class="text-xs text-slate-400 leading-relaxed">
				{school.address}<br />
				{school.city}
			</p>
		</div>
		<div>
			<h4 class="text-xs font-semibold text-white uppercase tracking-wide mb-3">Kontakt</h4>
			<ul class="space-y-1 text-xs text-slate-400">
				<li>📞 {school.phone}</li>
				<li>📠 {school.fax}</li>
				<li>✉️ {school.email}</li>
			</ul>
		</div>
		<div>
			<h4 class="text-xs font-semibold text-white uppercase tracking-wide mb-3">Rechtliches</h4>
			<ul class="space-y-1 text-xs">
				<li><a href="/impressum" class="text-slate-400 hover:text-white transition-colors">Impressum</a></li>
				<li><a href="/datenschutz" class="text-slate-400 hover:text-white transition-colors">Datenschutz</a></li>
			</ul>
		</div>
	</div>
	<div class="border-t border-slate-700 text-center py-4 text-xs text-slate-500">
		© {new Date().getFullYear()} {school.name}
	</div>
</footer>
