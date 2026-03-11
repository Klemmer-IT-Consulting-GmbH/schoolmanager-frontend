<script lang="ts">
	import { schedule, school } from '$lib/data/school';
</script>

<svelte:head><title>Unterrichtszeiten & Ferien – {school.name}</title></svelte:head>

<div class="max-w-4xl mx-auto px-4 py-12">
	<div class="mb-8">
		<p class="text-xs text-green-700 font-medium uppercase tracking-wide mb-1">Eltern</p>
		<h1 class="text-3xl font-bold text-slate-800">Unterrichtszeiten & Ferien</h1>
	</div>

	<div class="grid grid-cols-1 md:grid-cols-2 gap-8">
		<!-- Unterrichtszeiten -->
		<div>
			<h2 class="text-lg font-semibold text-slate-700 mb-4 flex items-center gap-2">
				<span class="w-1 h-5 bg-green-700 rounded-full"></span>
				Unterrichtszeiten
			</h2>
			<div class="bg-white rounded-xl border border-slate-200 overflow-hidden">
				<table class="w-full text-sm">
					<thead>
						<tr class="bg-slate-50 border-b border-slate-200">
							<th class="text-left px-4 py-3 font-semibold text-slate-600">Stunde</th>
							<th class="text-left px-4 py-3 font-semibold text-slate-600">Zeit</th>
						</tr>
					</thead>
					<tbody>
						{#each schedule.lessons as lesson}
							<tr class="border-b border-slate-100 last:border-0 {lesson.period === 'Pause' ? 'bg-green-50' : ''}">
								<td class="px-4 py-3 font-medium text-slate-800">{lesson.period}</td>
								<td class="px-4 py-3 text-slate-600 font-mono text-xs">{lesson.time}</td>
							</tr>
						{/each}
					</tbody>
				</table>
			</div>
			<p class="text-xs text-slate-500 mt-3 leading-relaxed">
				Der 45-Minuten-Takt ist aufgehoben. Die Klassenleitung legt kleine Pausen individuell nach pädagogischem Bedarf ein.
			</p>
		</div>

		<!-- Ferienplan -->
		<div>
			<h2 class="text-lg font-semibold text-slate-700 mb-4 flex items-center gap-2">
				<span class="w-1 h-5 bg-green-700 rounded-full"></span>
				Ferienplan 2024/2025
			</h2>
			<div class="space-y-2">
				{#each schedule.holidays as holiday}
					<div class="bg-white rounded-lg border border-slate-200 px-4 py-3 flex items-center justify-between">
						<span class="font-medium text-slate-800 text-sm">{holiday.name}</span>
						<span class="text-xs text-slate-500 font-mono">{holiday.dates}</span>
					</div>
				{/each}
			</div>
			<div class="mt-4 bg-amber-50 border border-amber-200 rounded-lg px-4 py-3">
				<p class="text-xs font-semibold text-amber-800 mb-1">Brückentage & Feiertage</p>
				<p class="text-xs text-amber-700">{schedule.bridgeDays.join(' · ')}</p>
			</div>
		</div>
	</div>
</div>
