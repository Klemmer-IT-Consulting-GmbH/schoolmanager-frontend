<script lang="ts">
	import { school } from '$lib/data/school';

	const profile = [
		{
			icon: '🎨',
			title: 'Musisch-kulturelle Ausrichtung',
			content: `Eine wesentliche Profillinie unserer Schule ist ihre musisch-kulturelle Ausrichtung. Dies manifestiert sich vor allem in den wöchentlichen Kunsthallenbesuchen, in der – durch viele Schülerarbeiten – künstlerischen Gestaltung unseres Schulhauses und durch regelmäßige Teilnahme am Europäischen Wettbewerb, bei dem wir erst kürzlich wieder sehr erfolgreich waren (Bundes-, Landes- und Ortspreise). Außerdem findet seit dem Schuljahr 2012/13 eine Kooperation mit dem Badischen Staatstheater statt.`
		},
		{
			icon: '🎵',
			title: 'Musik',
			content: `Schülerchor und Orff-AG zeigen ihr Können bei verschiedenen Veranstaltungen und repräsentieren die Schule nach außen. Seit einigen Jahren nimmt die Lindenschule am Chorprojekt 6K-united teil. Im Jahr 2023 sangen über 100 Kinder der Lindenschule gemeinsam mit rund 6.000 Kindern vor einem begeisterten Publikum in der SAP-Arena.`
		},
		{
			icon: '⚽',
			title: 'Sport und Bewegung',
			content: `Unsere Sport-AGs Handball und Tennis, die in Kooperation mit den entsprechenden Vereinen laufen, erfreuen sich großer Beliebtheit.`
		},
		{
			icon: '🤝',
			title: 'Förderung sozialer Kompetenz',
			content: `Die Förderung des respektvollen Umgangs miteinander ist uns ein großes Anliegen. Daher hat jede Klasse den "Klassenrat" als feste Institution eingeführt. Einmal wöchentlich haben die Schülerinnen und Schüler die Möglichkeit, über Konflikte, Probleme und vieles mehr zu beraten. Die vierten Klassen führen den Klassenrat in Beisein der Klassenleitung selbstständig durch.`
		},
		{
			icon: '🏫',
			title: 'Verlässliche Grundschule',
			content: `Die verlässliche Grundschule wird umschlossen von dem Angebot der Kernzeit und dem Hort, so dass eine umfangreiche Betreuung der Kinder gewährleistet ist.`
		},
		{
			icon: '🎓',
			title: 'Ausbildungsschule',
			content: `Unsere Schule fungiert als Ausbildungsschule der Pädagogischen Hochschulen Karlsruhe und Heidelberg. Auch Lehreranwärter des Staatlichen Seminars Pforzheim werden bei uns betreut und ausgebildet.`
		}
	];
</script>

<svelte:head><title>Schulprofil – {school.name}</title></svelte:head>

<div class="max-w-4xl mx-auto px-4 py-12">
	<div class="mb-8">
		<p class="text-xs text-green-700 font-medium uppercase tracking-wide mb-1">Schule</p>
		<h1 class="text-3xl font-bold text-slate-800">Schulprofil</h1>
	</div>

	<div class="space-y-5">
		{#each profile as item}
			<div class="bg-white rounded-xl border border-slate-200 p-6">
				<div class="flex items-center gap-3 mb-3">
					<span class="text-2xl">{item.icon}</span>
					<h2 class="text-lg font-semibold text-slate-800">{item.title}</h2>
				</div>
				<p class="text-slate-600 leading-relaxed">{item.content}</p>
			</div>
		{/each}
	</div>
</div>
