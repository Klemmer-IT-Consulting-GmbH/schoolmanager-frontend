<script lang="ts">
	import { school } from '$lib/data/school';
</script>

<svelte:head><title>Hort – {school.name}</title></svelte:head>

<div class="max-w-4xl mx-auto px-4 py-12">
	<div class="mb-8">
		<p class="text-xs text-green-700 font-medium uppercase tracking-wide mb-1">Betreuung</p>
		<h1 class="text-3xl font-bold text-slate-800">Schülerhort</h1>
	</div>

	<div class="bg-white rounded-xl border border-slate-200 p-6 mb-6">
		<p class="text-slate-600 leading-relaxed">
			Seit über 11 Jahren gibt es an der Lindenschule einen Schülerhort. Er befindet sich im <strong>Erdgeschoss</strong> der Lindenschule mit direktem Zugang zum Schulhof. Die Adler- und Wolfgruppe erledigen Hausaufgaben in Klassenzimmern. Bei Freizeitaktivitäten können die Turnhalle und die Räume der Kernzeitbetreuung genutzt werden.
		</p>
	</div>

	<h2 class="text-lg font-semibold text-slate-700 mb-4 flex items-center gap-2">
		<span class="w-1 h-5 bg-green-700 rounded-full"></span>
		Tagesablauf
	</h2>
	<div class="space-y-3 mb-8">
		{#each [
			{ time: 'ab 07:00 Uhr', text: 'Betreuung vor dem Unterricht — frühstücken, spielen, lesen oder basteln' },
			{ time: 'nach Unterricht', text: 'Kinder finden sich in den Hortzimmern ein. Freie Wahl von Spielort (Hof oder Zimmer), Spielmaterialien und Spielpartnern' },
			{ time: '13:15 – 14:00 Uhr', text: 'Gemeinsames Mittagessen' },
			{ time: 'nach Mittagessen', text: 'Bewegung im Schulhof' },
			{ time: 'ab 14:15 Uhr', text: 'Hausaufgabenzeit in ruhiger Atmosphäre' },
			{ time: 'bis 16:00 Uhr', text: 'Ende der Hausaufgabenzeit, Freizeitbetreuung bis Abholung' }
		] as item}
			<div class="flex gap-4 bg-white rounded-lg border border-slate-200 p-4">
				<div class="shrink-0 w-28 text-xs font-mono text-green-700 font-semibold pt-0.5">{item.time}</div>
				<p class="text-sm text-slate-600">{item.text}</p>
			</div>
		{/each}
	</div>

	<div class="bg-white rounded-xl border border-slate-200 p-5 mb-6">
		<h3 class="font-semibold text-slate-800 mb-3">Ferienprogramm</h3>
		<p class="text-sm text-slate-600 leading-relaxed">
			In allen Schulferien findet ein von und mit den Kindern geplantes Ferienprogramm statt. Hier bleibt viel Raum für größere Aktionen wie Tagesausflüge, Turniere und mehr.
		</p>
	</div>

	<div class="bg-green-50 border border-green-200 rounded-xl p-5">
		<h3 class="font-semibold text-green-800 mb-3">Kontakt Schülerhort</h3>
		<p class="text-sm text-green-700 mb-1">Kirchenstr. 17-19, 76344 Eggenstein-Leopoldshafen</p>
		<div class="space-y-1 mt-2">
			<a href="tel:072178159546" class="flex items-center gap-2 text-sm text-green-700 hover:underline">📞 0721 78 159 546</a>
			<a href="tel:07217817644" class="flex items-center gap-2 text-sm text-green-700 hover:underline">📞 0721 78 17 644</a>
			<a href="mailto:hort@lindenschule.egg-leo.de" class="flex items-center gap-2 text-sm text-green-700 hover:underline">✉️ hort@lindenschule.egg-leo.de</a>
		</div>
	</div>
</div>
