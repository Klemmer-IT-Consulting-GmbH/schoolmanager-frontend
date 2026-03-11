<script lang="ts">
	import { school } from '$lib/data/school';
</script>

<svelte:head><title>Kernzeit – {school.name}</title></svelte:head>

<div class="max-w-4xl mx-auto px-4 py-12">
	<div class="mb-8">
		<p class="text-xs text-green-700 font-medium uppercase tracking-wide mb-1">Betreuung</p>
		<h1 class="text-3xl font-bold text-slate-800">Kernzeit & Hort</h1>
	</div>

	<div class="grid grid-cols-1 md:grid-cols-2 gap-6 mb-8">
		<div class="bg-white rounded-xl border border-slate-200 p-5">
			<div class="flex items-center gap-3 mb-3">
				<span class="text-2xl">🌅</span>
				<h2 class="font-semibold text-slate-800">Kernzeit (Früh)</h2>
			</div>
			<div class="space-y-2 text-sm text-slate-600">
				<div class="flex justify-between py-1 border-b border-slate-100">
					<span>Betreuungszeit</span>
					<span class="font-medium">07:00 – 08:45 Uhr</span>
				</div>
				<div class="flex justify-between py-1 border-b border-slate-100">
					<span>Zielgruppe</span>
					<span class="font-medium">Klassen 1–4</span>
				</div>
				<div class="flex justify-between py-1">
					<span>Anmeldung</span>
					<span class="font-medium">über Sekretariat</span>
				</div>
			</div>
		</div>

		<div class="bg-white rounded-xl border border-slate-200 p-5">
			<div class="flex items-center gap-3 mb-3">
				<span class="text-2xl">🌇</span>
				<h2 class="font-semibold text-slate-800">Hort (Nachmittag)</h2>
			</div>
			<div class="space-y-2 text-sm text-slate-600">
				<div class="flex justify-between py-1 border-b border-slate-100">
					<span>Betreuungszeit</span>
					<span class="font-medium">bis 17:00 Uhr</span>
				</div>
				<div class="flex justify-between py-1 border-b border-slate-100">
					<span>Mittagessen</span>
					<span class="font-medium">inklusive</span>
				</div>
				<div class="flex justify-between py-1">
					<span>Hausaufgaben</span>
					<span class="font-medium">Betreuung inklusive</span>
				</div>
			</div>
		</div>
	</div>

	<div class="bg-white rounded-xl border border-slate-200 p-5 mb-6">
		<h3 class="font-semibold text-slate-800 mb-2">Leitung Kernzeit & Hort</h3>
		<p class="text-sm text-slate-600">
			<strong>S. Flaig</strong><br />
			E-Mail Kernzeit: <a href="mailto:kernzeit@lindenschule.egg-leo.de" class="text-green-700 hover:underline">kernzeit@lindenschule.egg-leo.de</a><br />
			E-Mail Hort: <a href="mailto:hort@lindenschule.egg-leo.de" class="text-green-700 hover:underline">hort@lindenschule.egg-leo.de</a>
		</p>
	</div>

	<div class="bg-amber-50 border border-amber-200 rounded-xl p-5">
		<p class="text-sm text-amber-800">
			<strong>Anmeldung:</strong> Für die Anmeldung zur Kernzeit oder zum Hort wenden Sie sich bitte direkt an das Sekretariat oder an die Hort-/Kernzeitleiterin.
		</p>
	</div>
</div>
