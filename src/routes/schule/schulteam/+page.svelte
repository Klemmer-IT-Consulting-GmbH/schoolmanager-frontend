<script lang="ts">
	import { team, school } from '$lib/data/school';
</script>

<svelte:head><title>Schulteam – {school.name}</title></svelte:head>

<div class="max-w-4xl mx-auto px-4 py-12">
	<div class="mb-8">
		<p class="text-xs text-green-700 font-medium uppercase tracking-wide mb-1">Schule</p>
		<h1 class="text-3xl font-bold text-slate-800">Schulteam</h1>
	</div>

	<h2 class="text-lg font-semibold text-slate-700 mb-4 flex items-center gap-2">
		<span class="w-1 h-5 bg-green-700 rounded-full"></span>
		Schulleitung & Verwaltung
	</h2>
	<div class="grid grid-cols-1 sm:grid-cols-2 gap-4 mb-10">
		{#each team.leadership as person}
			<div class="bg-white rounded-xl border border-slate-200 p-4 flex items-start gap-4">
				<div class="w-10 h-10 rounded-full bg-green-100 flex items-center justify-center shrink-0">
					<span class="text-green-700 font-bold text-sm">{person.name.charAt(0)}</span>
				</div>
				<div>
					<p class="font-semibold text-slate-800 text-sm">{person.name}</p>
					<p class="text-xs text-green-700 font-medium">{person.role}</p>
					{#if person.hours}
						<p class="text-xs text-slate-500 mt-0.5">⏱ {person.hours}</p>
					{/if}
					{#if person.email}
						<a href="mailto:{person.email}" class="text-xs text-slate-400 hover:text-green-700 transition-colors mt-0.5 block truncate">
							✉ {person.email}
						</a>
					{/if}
				</div>
			</div>
		{/each}
	</div>

	<h2 class="text-lg font-semibold text-slate-700 mb-4 flex items-center gap-2">
		<span class="w-1 h-5 bg-green-700 rounded-full"></span>
		Kollegium
	</h2>
	<div class="bg-white rounded-xl border border-slate-200 overflow-hidden">
		<table class="w-full text-sm">
			<thead>
				<tr class="bg-slate-50 border-b border-slate-200">
					<th class="text-left px-4 py-3 font-semibold text-slate-600">Name</th>
					<th class="text-left px-4 py-3 font-semibold text-slate-600">Tätigkeit</th>
					<th class="text-left px-4 py-3 font-semibold text-slate-600 hidden sm:table-cell">Sprechzeiten</th>
				</tr>
			</thead>
			<tbody>
				{#each team.teachers as teacher, i}
					<tr class="border-b border-slate-100 last:border-0 hover:bg-slate-50 transition-colors">
						<td class="px-4 py-3 font-medium text-slate-800">{teacher.name}</td>
						<td class="px-4 py-3 text-slate-600">{teacher.role}</td>
						<td class="px-4 py-3 text-slate-500 hidden sm:table-cell">{teacher.hours}</td>
					</tr>
				{/each}
			</tbody>
		</table>
	</div>
</div>
