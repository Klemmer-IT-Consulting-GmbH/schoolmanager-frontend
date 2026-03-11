<script lang="ts">
	import { school } from '$lib/data/school';
</script>

<svelte:head><title>Inklusion – {school.name}</title></svelte:head>

<div class="max-w-4xl mx-auto px-4 py-12">
	<div class="mb-8">
		<p class="text-xs text-green-700 font-medium uppercase tracking-wide mb-1">Schule</p>
		<h1 class="text-3xl font-bold text-slate-800">Inklusion</h1>
	</div>

	<div class="bg-white rounded-xl border border-slate-200 p-6 mb-6">
		<p class="text-slate-600 leading-relaxed">
			An der Lindenschule werden seit dem Schuljahr 2022/2023 Schülerinnen und Schüler inklusiv beschult. Einzelne Stunden werden die Lehrkräfte der Lindenschule von der Sonderpädagogin <strong>S. Ritschel</strong> der Albert-Schweizer Schule Linkenheim unterstützt.
		</p>
	</div>

	<div class="bg-white rounded-xl border border-slate-200 p-6 mb-6">
		<h2 class="text-lg font-semibold text-slate-800 mb-3 flex items-center gap-2">
			<span class="w-1 h-5 bg-green-700 rounded-full"></span>
			Was bedeutet Inklusion?
		</h2>
		<p class="text-slate-600 leading-relaxed">
			Schülerinnen und Schüler mit einem Anspruch auf ein sonderpädagogisches Bildungsangebot lernen gemeinsam in einer Klasse mit Kindern einer allgemeinen Schule. Sie werden dort in Verantwortung der allgemeinen Schule <em>„zielgleich oder zieldifferent"</em> nach dem jeweiligen Förderschwerpunkt unterrichtet. Sonderpädagoginnen und Sonderpädagogen des zugehörigen Sonderpädagogischen Bildungs- und Beratungszentrums kommen stundenweise beratend und unterstützend hinzu.
		</p>
		<p class="text-slate-600 leading-relaxed mt-3">
			Regionale Möglichkeiten einer inklusiven Beschulung werden in differenzierten Gesprächs- und Beratungsangeboten mit den Eltern erörtert und bei einer Bildungswegekonferenz mit den Elternwünschen abgeglichen.
		</p>
	</div>

	<div class="bg-green-50 border border-green-200 rounded-xl p-5">
		<h3 class="font-semibold text-green-800 mb-2">Weitere Informationen</h3>
		<a
			href="https://www.bildungsregion-karlsruhe.de/themen/inklusion/inklusion-in-der-grundschule/"
			target="_blank"
			rel="noopener noreferrer"
			class="text-sm text-green-700 hover:text-green-900 underline"
		>
			www.bildungsregion-karlsruhe.de – Inklusion in der Grundschule
		</a>
	</div>
</div>
