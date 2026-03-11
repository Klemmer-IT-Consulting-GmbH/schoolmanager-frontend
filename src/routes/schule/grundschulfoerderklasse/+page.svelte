<script lang="ts">
	import { school } from '$lib/data/school';

	const facts = [
		{ label: 'Wer entscheidet?', value: 'Schulleiter/in der zuständigen Grundschule (Schulbezirk)' },
		{ label: 'Kriterien', value: 'Eltern, Erzieher, Kooperationslehrkraft der GS, Gesundheitsamt' },
		{ label: 'Wann?', value: 'Anmeldung der Schulanfänger (i.d.R. Februar/März)' },
		{ label: 'Schulweg', value: 'Kostenloser Schulbustransport hin und zurück' },
		{ label: 'Dauer', value: '1 Schuljahr' },
		{ label: 'Unterrichtszeit', value: 'Täglich 08:35 bis 12:10 oder 13:00 Uhr (je nach Gruppenzuteilung)' },
		{ label: 'Leitung', value: 'Fr. L. Steinert' }
	];
</script>

<svelte:head><title>Grundschulförderklasse – {school.name}</title></svelte:head>

<div class="max-w-4xl mx-auto px-4 py-12">
	<div class="mb-8">
		<p class="text-xs text-green-700 font-medium uppercase tracking-wide mb-1">Schule</p>
		<h1 class="text-3xl font-bold text-slate-800">Grundschulförderklasse</h1>
	</div>

	<div class="bg-white rounded-xl border border-slate-200 p-6 mb-6">
		<p class="text-slate-600 leading-relaxed">
			Die Grundschulförderklasse stellt für Kinder, die aufgrund verschiedenster Ursachen noch nicht über die notwendigen Voraussetzungen für den erfolgreichen Besuch der Grundschule verfügen, eine äußerst sinnvolle Möglichkeit dar, ihre Entwicklungsverzögerungen aufzuholen und somit die erforderlichen Voraussetzungen zu einem gelingenden Schulstart im nächsten Schuljahr zu erwerben.
		</p>
	</div>

	<div class="grid grid-cols-1 md:grid-cols-2 gap-6 mb-6">
		<div>
			<h2 class="text-lg font-semibold text-slate-700 mb-4 flex items-center gap-2">
				<span class="w-1 h-5 bg-green-700 rounded-full"></span>
				Eckdaten
			</h2>
			<div class="bg-white rounded-xl border border-slate-200 overflow-hidden">
				{#each facts as fact}
					<div class="flex px-4 py-3 border-b border-slate-100 last:border-0">
						<span class="text-xs font-semibold text-slate-500 w-36 shrink-0">{fact.label}</span>
						<span class="text-sm text-slate-700">{fact.value}</span>
					</div>
				{/each}
			</div>
		</div>

		<div>
			<h2 class="text-lg font-semibold text-slate-700 mb-4 flex items-center gap-2">
				<span class="w-1 h-5 bg-green-700 rounded-full"></span>
				Was wird gefördert?
			</h2>
			<div class="space-y-3">
				{#each [
					{ icon: '🧠', text: 'Förderung der geistigen, emotionalen und körperlichen Entwicklung' },
					{ icon: '🎮', text: 'Lern- und Spielklasse, die auf die Anforderungen der Grundschule vorbereitet, aber keine Lerninhalte der 1. Klasse vorwegnimmt' },
					{ icon: '🔄', text: 'Häufiger Wechsel zwischen Spiel-, Bewegungs- und Lernphasen' }
				] as item}
					<div class="bg-white rounded-lg border border-slate-200 p-4 flex items-start gap-3">
						<span class="text-xl shrink-0">{item.icon}</span>
						<p class="text-sm text-slate-600 leading-relaxed">{item.text}</p>
					</div>
				{/each}
			</div>
		</div>
	</div>

	<div class="bg-amber-50 border border-amber-200 rounded-xl p-4">
		<p class="text-sm text-amber-800">
			<strong>Hinweis:</strong> Die Anmeldung verpflichtet zu regelmäßigem Besuch.
		</p>
	</div>
</div>
