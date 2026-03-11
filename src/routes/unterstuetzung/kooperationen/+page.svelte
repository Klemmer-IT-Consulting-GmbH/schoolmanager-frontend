<script lang="ts">
	import { school } from '$lib/data/school';

	const partners = [
		{ name: 'Badisches Staatstheater Karlsruhe', desc: 'Kooperation seit Schuljahr 2012/13 — regelmäßige Besuche und kulturelle Projekte', icon: '🎭' },
		{ name: 'Kindergärten & Bildungshaus', desc: 'Enge Zusammenarbeit mit den ortsansässigen Kindergärten zur Vorbereitung der Schulanfänger', icon: '🏡' },
		{ name: 'Sonderpädagogische Bildungs- und Beratungszentren (SBBZ)', desc: 'Unterstützung bei inklusiver Beschulung durch sonderpädagogische Fachkräfte', icon: '🤝' },
		{ name: 'Staatliches Seminar Pforzheim', desc: 'Ausbildungsschule für Lehreranwärterinnen und Lehreranwärter', icon: '🎓' },
		{ name: 'Bildung für nachhaltige Entwicklung – Stiftung Kinder forschen', desc: 'Förderung von naturwissenschaftlichem und nachhaltigkeitsorientiertem Lernen', icon: '🌱' },
		{ name: 'SoLaWi-Egg-Leo e.V.', desc: 'Solidarische Landwirtschaft — Kooperation zur Umweltbildung und Naturerfahrung', icon: '🌾' },
		{ name: 'Pädagogische Hochschulen Karlsruhe & Heidelberg', desc: 'Ausbildungsschule für Studierende in der Lehrerausbildung', icon: '📚' },
		{ name: 'Gemeinschaftsschule Eggenstein', desc: 'Kooperation mit der weiterführenden Schule im Buchheimer Weg', icon: '🏫' }
	];
</script>

<svelte:head><title>Kooperationen – {school.name}</title></svelte:head>

<div class="max-w-4xl mx-auto px-4 py-12">
	<div class="mb-8">
		<p class="text-xs text-green-700 font-medium uppercase tracking-wide mb-1">Unterstützung</p>
		<h1 class="text-3xl font-bold text-slate-800">Kooperationen</h1>
		<p class="text-slate-500 mt-2">
			Kooperationen sind ein wichtiger Bestandteil unserer Arbeit. Ob mit Eltern, Vereinen, Kindergärten oder der Kirche — der Austausch ist für das Wohl unserer Schülerinnen und Schüler besonders wertvoll.
		</p>
	</div>

	<div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
		{#each partners as partner}
			<div class="bg-white rounded-xl border border-slate-200 p-5 flex items-start gap-4">
				<span class="text-2xl shrink-0">{partner.icon}</span>
				<div>
					<h3 class="font-semibold text-slate-800 text-sm">{partner.name}</h3>
					<p class="text-xs text-slate-500 mt-1 leading-relaxed">{partner.desc}</p>
				</div>
			</div>
		{/each}
	</div>
</div>
