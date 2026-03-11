<script lang="ts">
	import { school } from '$lib/data/school';

	const forms = {
		general: [
			{ name: 'Schulwegsplan' },
			{ name: 'Einverständnis Datenschutz / Veröffentlichung' },
			{ name: 'Weitergabe der Daten an Elternvertreter:innen' },
			{ name: 'Antrag auf Schulbezirkswechsel' },
			{ name: 'Nachweis Pflichtimpfung Masern' }
		],
		care: [
			{ name: 'Anmeldung Kernzeit' },
			{ name: 'Anmeldung Hort' }
		]
	};
</script>

<svelte:head><title>Formulare – {school.name}</title></svelte:head>

<div class="max-w-4xl mx-auto px-4 py-12">
	<div class="mb-8">
		<p class="text-xs text-green-700 font-medium uppercase tracking-wide mb-1">Eltern</p>
		<h1 class="text-3xl font-bold text-slate-800">Formulare & Downloads</h1>
	</div>

	<div class="space-y-8">
		<div>
			<h2 class="text-lg font-semibold text-slate-700 mb-4 flex items-center gap-2">
				<span class="w-1 h-5 bg-green-700 rounded-full"></span>
				Allgemeines
			</h2>
			<div class="space-y-2">
				{#each forms.general as form}
					<div class="flex items-center justify-between bg-white rounded-lg border border-slate-200 px-4 py-3">
						<div class="flex items-center gap-3">
							<div class="w-8 h-8 rounded bg-red-50 flex items-center justify-center shrink-0">
								<span class="text-red-500 text-xs font-bold">PDF</span>
							</div>
							<span class="text-sm font-medium text-slate-700">{form.name}</span>
						</div>
						<span class="text-xs text-slate-400 italic">demnächst verfügbar</span>
					</div>
				{/each}
			</div>
		</div>

		<div>
			<h2 class="text-lg font-semibold text-slate-700 mb-4 flex items-center gap-2">
				<span class="w-1 h-5 bg-green-700 rounded-full"></span>
				Betreuung
			</h2>
			<div class="space-y-2">
				{#each forms.care as form}
					<div class="flex items-center justify-between bg-white rounded-lg border border-slate-200 px-4 py-3">
						<div class="flex items-center gap-3">
							<div class="w-8 h-8 rounded bg-red-50 flex items-center justify-center shrink-0">
								<span class="text-red-500 text-xs font-bold">PDF</span>
							</div>
							<span class="text-sm font-medium text-slate-700">{form.name}</span>
						</div>
						<span class="text-xs text-slate-400 italic">demnächst verfügbar</span>
					</div>
				{/each}
			</div>
		</div>
	</div>
</div>
