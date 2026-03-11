<script lang="ts">
	import { school } from '$lib/data/school';

	const times = [
		{ day: 'Montag', morning: '07:00 – 08:35 Uhr', afternoon: '12:10 – 13:00 bzw. 14:00 Uhr' },
		{ day: 'Dienstag', morning: '07:00 – 08:35 Uhr', afternoon: '12:10 – 13:00 bzw. 14:00 Uhr' },
		{ day: 'Mittwoch', morning: '07:00 – 08:35 Uhr', afternoon: '12:10 – 13:00 bzw. 14:00 Uhr' },
		{ day: 'Donnerstag', morning: '07:00 – 08:35 Uhr', afternoon: '12:10 – 13:00 bzw. 14:00 Uhr' },
		{ day: 'Freitag', morning: '07:00 – 08:35 Uhr', afternoon: '12:10 – 13:00 bzw. 14:00 Uhr' }
	];
</script>

<svelte:head><title>Kernzeit – {school.name}</title></svelte:head>

<div class="max-w-4xl mx-auto px-4 py-12">
	<div class="mb-8">
		<p class="text-xs text-green-700 font-medium uppercase tracking-wide mb-1">Betreuung</p>
		<h1 class="text-3xl font-bold text-slate-800">Kernzeit</h1>
	</div>

	<div class="bg-white rounded-xl border border-slate-200 p-6 mb-6">
		<p class="text-slate-600 leading-relaxed">
			Die verlässliche Grundschule wird zuverlässig umschlossen von unserem Angebot der „Kernzeitbetreuung". So haben unsere Schülerinnen und Schüler die Möglichkeit, vor und nach dem Unterricht sich in den schön eingerichteten Räumen im Dachgeschoss aufzuhalten.
		</p>
		<p class="text-slate-600 leading-relaxed mt-3">
			Dort haben die Kinder in verschiedenen Bereichen vielfältige Beschäftigungsmöglichkeiten: <strong>Lesezimmer, Bauecke, Puppenecke, Legoecke, Mal- und Bastelecke, Tischspiele</strong> sowie ein <strong>Hausaufgabenzimmer</strong>. Die Kinder haben viel Freude bei gemeinsamen Kreisspielen, beim Vorlesetag, beim Feste feiern (Geburtstage, Fasching) und saisonalen Bastelaktionen. Von Montag bis Donnerstag können die Kinder ihre Hausaufgaben erledigen.
		</p>
	</div>

	<h2 class="text-lg font-semibold text-slate-700 mb-4 flex items-center gap-2">
		<span class="w-1 h-5 bg-green-700 rounded-full"></span>
		Betreuungszeiten
	</h2>
	<div class="bg-white rounded-xl border border-slate-200 overflow-hidden mb-6">
		<table class="w-full text-sm">
			<thead>
				<tr class="bg-slate-50 border-b border-slate-200">
					<th class="text-left px-4 py-3 font-semibold text-slate-600">Wochentag</th>
					<th class="text-left px-4 py-3 font-semibold text-slate-600">Vormittags</th>
					<th class="text-left px-4 py-3 font-semibold text-slate-600">Nachmittags</th>
				</tr>
			</thead>
			<tbody>
				{#each times as row}
					<tr class="border-b border-slate-100 last:border-0">
						<td class="px-4 py-3 font-medium text-slate-800">{row.day}</td>
						<td class="px-4 py-3 text-slate-600 font-mono text-xs">{row.morning}</td>
						<td class="px-4 py-3 text-slate-600 font-mono text-xs">{row.afternoon}</td>
					</tr>
				{/each}
			</tbody>
		</table>
	</div>

	<div class="grid grid-cols-1 sm:grid-cols-2 gap-4 mb-6">
		<div class="bg-white rounded-xl border border-slate-200 p-5">
			<h3 class="font-semibold text-slate-800 mb-2">Monatlicher Beitrag</h3>
			<div class="space-y-2 text-sm text-slate-600">
				<div class="flex justify-between border-b border-slate-100 pb-2">
					<span>1. Kind (bis 13:00 Uhr)</span>
					<span class="font-semibold text-slate-800">83 €</span>
				</div>
				<div class="flex justify-between border-b border-slate-100 pb-2">
					<span>1. Kind (bis 14:00 Uhr)</span>
					<span class="font-semibold text-slate-800">90 €</span>
				</div>
				<div class="flex justify-between border-b border-slate-100 pb-2">
					<span>2. Kind (bis 13:00 Uhr)</span>
					<span class="font-semibold text-slate-800">50 €</span>
				</div>
				<div class="flex justify-between border-b border-slate-100 pb-2">
					<span>2. Kind (bis 14:00 Uhr)</span>
					<span class="font-semibold text-slate-800">54 €</span>
				</div>
				<div class="flex justify-between">
					<span>3. Geschwisterkind</span>
					<span class="font-semibold text-green-700">kostenlos</span>
				</div>
			</div>
			<p class="text-xs text-slate-400 mt-3">Stand: Januar 2023 · Geschwisterkindregelung der Gemeinde</p>
		</div>

		<div class="bg-white rounded-xl border border-slate-200 p-5">
			<h3 class="font-semibold text-slate-800 mb-3">Anmeldung & Kontakt</h3>
			<p class="text-sm text-slate-600 mb-3">
				Die Anmeldung Ihres Kindes erfolgt über die <strong>Gemeinde Eggenstein</strong>.
			</p>
			<p class="text-sm font-medium text-slate-700">Leiterin: S. Flaig</p>
			<div class="mt-2 space-y-1">
				<a href="tel:072178 17644" class="flex items-center gap-2 text-sm text-green-700 hover:underline">
					📞 0721 – 78 17 644
				</a>
				<a href="mailto:kernzeit@lindenschule.egg-leo.de" class="flex items-center gap-2 text-sm text-green-700 hover:underline">
					✉️ kernzeit@lindenschule.egg-leo.de
				</a>
			</div>
		</div>
	</div>
</div>
