<script lang="ts">
	import { school } from '$lib/data/school';
</script>

<svelte:head><title>Ferienbetreuung – {school.name}</title></svelte:head>

<div class="max-w-4xl mx-auto px-4 py-12">
	<div class="mb-8">
		<p class="text-xs text-green-700 font-medium uppercase tracking-wide mb-1">Betreuung</p>
		<h1 class="text-3xl font-bold text-slate-800">Ferienbetreuung</h1>
	</div>

	<div class="bg-white rounded-xl border border-slate-200 p-6">
		<p class="text-slate-500 italic">
			Informationen zur Ferienbetreuung werden in Kürze hier bereitgestellt. Bitte wenden Sie sich bei Fragen direkt an das Sekretariat oder die Hort-/Kernzeitleiterin.
		</p>
		<div class="mt-4 flex gap-3">
			<a href="mailto:{school.email}" class="text-sm text-green-700 hover:underline">✉️ {school.email}</a>
			<a href="tel:{school.phone}" class="text-sm text-green-700 hover:underline">📞 {school.phone}</a>
		</div>
	</div>
</div>
