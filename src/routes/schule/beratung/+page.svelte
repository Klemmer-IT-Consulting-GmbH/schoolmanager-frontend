<script lang="ts">
	import { school } from '$lib/data/school';
</script>

<svelte:head><title>Beratung – {school.name}</title></svelte:head>

<div class="max-w-4xl mx-auto px-4 py-12">
	<div class="mb-8">
		<p class="text-xs text-green-700 font-medium uppercase tracking-wide mb-1">Schule</p>
		<h1 class="text-3xl font-bold text-slate-800">Beratung</h1>
	</div>

	<div class="space-y-6">
		<div class="bg-white rounded-xl border border-slate-200 p-6">
			<h2 class="text-lg font-semibold text-slate-800 mb-3 flex items-center gap-2">
				<span class="w-1 h-5 bg-green-700 rounded-full"></span>
				Beratungslehrerin
			</h2>
			<p class="text-slate-600 leading-relaxed">
				<strong>Frau Engelhardt</strong> ist an unserer Schule tätig. In ihrer Funktion als Beratungslehrerin berät sie Schüler, Eltern und Lehrer, z.B. bei Lernschwierigkeiten. Für nähere Informationen sowie Kontaktdaten steht ein Flyer zum Download zur Verfügung.
			</p>
			<div class="mt-4 inline-flex items-center gap-2 text-sm text-slate-400 border border-slate-200 bg-slate-50 px-4 py-2 rounded-lg">
				<svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
					<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-4l-4 4m0 0l-4-4m4 4V4"/>
				</svg>
				Flyer Beratungslehrerin (demnächst verfügbar)
			</div>
		</div>

		<div class="bg-white rounded-xl border border-slate-200 p-6">
			<h2 class="text-lg font-semibold text-slate-800 mb-3 flex items-center gap-2">
				<span class="w-1 h-5 bg-green-700 rounded-full"></span>
				Offene Sprechstunde der psychologischen Beratungsstelle
			</h2>
			<p class="text-slate-600 leading-relaxed">
				Die psychologische Beratungsstelle des Landkreises Karlsruhe bietet allen Eltern der Gemeinde Eggenstein-Leopoldshafen eine <strong>offene Sprechstunde</strong> an.
			</p>
			<p class="text-slate-600 leading-relaxed mt-3">
				Ohne Voranmeldung können Sie sich dort zu Fragen im Umgang mit Ihren Kindern, zu allgemeinen Erziehungsfragen oder Erziehungsproblemen beraten lassen. Das Angebot der Beratungsstelle ist <strong>kostenlos</strong>.
			</p>
			<div class="mt-4 bg-slate-50 rounded-lg p-3">
				<p class="text-xs text-slate-500">Weitere Informationen finden Sie auf den Seiten der Gemeinde Eggenstein-Leopoldshafen.</p>
			</div>
		</div>
	</div>
</div>
