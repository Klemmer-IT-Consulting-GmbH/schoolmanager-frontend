<script lang="ts">
	import { school } from '$lib/data/school';

	const principles = [
		{
			title: 'Wir öffnen unsere Schule',
			icon: '🌍',
			items: [
				'Kooperation mit Experten, Eltern und Institutionen als wichtige Partner im Bildungsauftrag',
				'Begegnungen im Klassenzimmer und an außerschulischen Lernorten (Kunsthalle, Staatstheater, Museum, Autorenlesungen, …)',
				'Förderung von Weltoffenheit und Lebenserfahrung unserer Schüler'
			]
		},
		{
			title: 'Wir fördern die Persönlichkeitsentwicklung',
			icon: '🌱',
			items: [
				'Stärkung des Selbstwertgefühls durch wertschätzenden und respektvollen Umgang',
				'Anstrengungsbereitschaft durch Teilnahme an Wettbewerben (Sport, Vorlesen, Malen, Mathematik, …)',
				'Eigenverantwortung durch Klassenrat, Klassendienste, Patensystem',
				'Toleranz gegenüber anderen Kulturen und Denkweisen'
			]
		},
		{
			title: 'Wir fördern soziale Kompetenzen',
			icon: '🤝',
			items: [
				'Soziales Miteinander durch gegenseitige Rücksichtnahme und Respekt',
				'Gemeinsames Aufstellen von Regeln und Ritualen',
				'Hilfsbereitschaft durch kooperative Lernformen und Patensystem'
			]
		},
		{
			title: 'Unsere Schule als Lebensraum',
			icon: '🏡',
			items: [
				'Alle Beteiligten sind willkommen und werden akzeptiert',
				'Begegnungen zwischen Schülern, Lehrern und Eltern bei Festen und Projekten',
				'Regeln und Rituale schaffen Halt und Sicherheit im Schulalltag'
			]
		},
		{
			title: 'Wir fördern eine Kultur des Lernens',
			icon: '📚',
			items: [
				'Förderung der Selbständigkeit und individueller Lernvoraussetzungen',
				'Vielfältige Methoden und kooperatives Lernen',
				'Nutzung digitaler Medien als Lernchance'
			]
		},
		{
			title: 'Respektvoller Umgang mit der Umwelt',
			icon: '🌿',
			items: [
				'Natur erleben und erforschen: Exkursionen, Schulgarten, Naturschutzprojekte',
				'Sensibilisierung für die Schönheit und Bedrohung unserer Umwelt',
				'Umweltbewusstes Verhalten vermitteln'
			]
		}
	];
</script>

<svelte:head><title>Leitbild – {school.name}</title></svelte:head>

<div class="max-w-4xl mx-auto px-4 py-12">
	<div class="mb-8">
		<p class="text-xs text-green-700 font-medium uppercase tracking-wide mb-1">Schule</p>
		<h1 class="text-3xl font-bold text-slate-800">Leitbild</h1>
		<p class="text-slate-500 mt-2 leading-relaxed max-w-2xl">
			In den Leitsätzen steckt unsere gemeinsame pädagogische Vision von Bildung und Erziehung. Sie sind der Kern unseres Schulprogramms und Grundlage für unsere schulische Arbeit.
		</p>
	</div>

	<div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
		{#each principles as p}
			<div class="bg-white rounded-xl border border-slate-200 p-5">
				<div class="flex items-center gap-3 mb-3">
					<span class="text-2xl">{p.icon}</span>
					<h3 class="font-semibold text-slate-800 text-sm leading-snug">{p.title}</h3>
				</div>
				<ul class="space-y-1.5">
					{#each p.items as item}
						<li class="flex items-start gap-2 text-xs text-slate-600 leading-relaxed">
							<span class="text-green-600 mt-0.5 shrink-0">•</span>
							{item}
						</li>
					{/each}
				</ul>
			</div>
		{/each}
	</div>
</div>
