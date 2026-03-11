<script lang="ts">
	import { school } from '$lib/data/school';
</script>

<svelte:head><title>Elternbeirat – {school.name}</title></svelte:head>

<div class="max-w-4xl mx-auto px-4 py-12">
	<div class="mb-8">
		<p class="text-xs text-green-700 font-medium uppercase tracking-wide mb-1">Eltern</p>
		<h1 class="text-3xl font-bold text-slate-800">Elternbeirat</h1>
	</div>

	<div class="bg-white rounded-xl border border-slate-200 p-6 mb-6">
		<p class="text-slate-600 leading-relaxed">
			Der Elternbeirat vertritt die Interessen der Eltern gegenüber der Schule und unterstützt das Schulleben durch aktive Mitarbeit bei Veranstaltungen, Projekten und der Kommunikation zwischen Elternhaus und Schule.
		</p>
	</div>

	<div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
		{#each [
			{ role: 'Vorsitzender', name: 'N.N.', info: 'Wird jährlich neu gewählt' },
			{ role: 'Stellv. Vorsitzende', name: 'N.N.', info: 'Wird jährlich neu gewählt' },
			{ role: 'Schriftführerin', name: 'N.N.', info: 'Wird jährlich neu gewählt' },
			{ role: 'Kassenwartin', name: 'N.N.', info: 'Wird jährlich neu gewählt' }
		] as member}
			<div class="bg-white rounded-xl border border-slate-200 p-4 flex items-start gap-3">
				<div class="w-9 h-9 rounded-full bg-slate-100 flex items-center justify-center shrink-0 text-slate-400">
					<svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z"/>
					</svg>
				</div>
				<div>
					<p class="font-semibold text-slate-800 text-sm">{member.name}</p>
					<p class="text-xs text-green-700 font-medium">{member.role}</p>
					<p class="text-xs text-slate-400 mt-0.5">{member.info}</p>
				</div>
			</div>
		{/each}
	</div>

	<div class="mt-8 bg-green-50 border border-green-200 rounded-xl p-5">
		<h3 class="font-semibold text-green-800 mb-2">Kontakt</h3>
		<p class="text-sm text-green-700">
			Für Anliegen an den Elternbeirat wenden Sie sich bitte über das Sekretariat an uns:
			<a href="mailto:{school.email}" class="font-medium underline hover:text-green-900 transition-colors">{school.email}</a>
		</p>
	</div>
</div>
