<script lang="ts">
	import { school } from '$lib/data/school';
</script>

<svelte:head><title>Lesekonzept – BiSS – {school.name}</title></svelte:head>

<div class="max-w-4xl mx-auto px-4 py-12">
	<div class="mb-8">
		<p class="text-xs text-green-700 font-medium uppercase tracking-wide mb-1">Schule</p>
		<h1 class="text-3xl font-bold text-slate-800">Lesekonzept: BiSS-Transfer</h1>
	</div>

	<div class="grid grid-cols-1 sm:grid-cols-3 gap-4 mb-8">
		{#each [
			{ icon: '📖', label: 'Lesecurriculum', value: 'Klassen 1–4' },
			{ icon: '⏱', label: 'Lesetraining', value: 'Mind. 2× wöchentlich, 20 Minuten' },
			{ icon: '👩‍🏫', label: 'BiSS-Lehrkraft', value: 'Isabelle Bernhardt' }
		] as stat}
			<div class="bg-white rounded-xl border border-slate-200 p-4 text-center">
				<span class="text-3xl">{stat.icon}</span>
				<p class="text-xs text-slate-400 mt-2">{stat.label}</p>
				<p class="font-semibold text-slate-800 text-sm mt-0.5">{stat.value}</p>
			</div>
		{/each}
	</div>

	<div class="bg-white rounded-xl border border-slate-200 p-6 mb-6">
		<h2 class="text-lg font-semibold text-slate-800 mb-3 flex items-center gap-2">
			<span class="w-1 h-5 bg-green-700 rounded-full"></span>
			Warum BiSS-Transfer?
		</h2>
		<p class="text-slate-600 leading-relaxed">
			Sprachliche Kompetenzen sind der Schlüssel, um in Schule, Beruf und Gesellschaft zu bestehen. Die Ergebnisse des Bildungstrends des IQB für Baden-Württemberg haben gezeigt, dass 19,1 Prozent der Schülerinnen und Schüler im Bereich „Lesen" den Mindeststandard nicht erreichen.
		</p>
		<p class="text-slate-600 leading-relaxed mt-3">
			Das Ministerium für Kultus, Jugend und Sport hat darauf reagiert und führt für alle Grundschulen ein verbindliches Lesetraining ein: künftig soll an allen Grundschulen zweimal wöchentlich 20 Minuten aktiv laut gelesen werden.
		</p>
		<p class="text-slate-600 leading-relaxed mt-3">
			<strong>BiSS-Transfer</strong> steht für „Bildung in Sprache und Schrift" und ist eine gemeinsame Initiative des BMBF und der Länder. Es verfolgt den wissenschaftsbasierten Transfer von erprobten Konzepten zur Sprachbildung, Lese- und Schreibförderung.
		</p>
		<p class="text-slate-600 leading-relaxed mt-3">
			BiSS-Transfer ist ein wichtiger Bestandteil des landesweiten Programms <strong>„Starke BASIS!"</strong>, welches die Basiskompetenzen in den Klassen 1–8 in den Fächern Deutsch und Mathematik sichern soll.
		</p>
	</div>
</div>
