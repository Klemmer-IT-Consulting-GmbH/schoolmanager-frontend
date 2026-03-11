<script lang="ts">
	import { school } from '$lib/data/school';
</script>

<svelte:head><title>Förderverein – {school.name}</title></svelte:head>

<div class="max-w-4xl mx-auto px-4 py-12">
	<div class="mb-8">
		<p class="text-xs text-green-700 font-medium uppercase tracking-wide mb-1">Unterstützung</p>
		<h1 class="text-3xl font-bold text-slate-800">Förderverein</h1>
	</div>

	<div class="bg-white rounded-xl border border-slate-200 p-6 mb-6">
		<p class="text-slate-600 leading-relaxed">
			Der Förderverein unterstützt die Lindenschule ideell und finanziell. Dadurch ist es möglich, auch Ideen zu verwirklichen, die vom Sachkostenträger der Schule (Gemeinde) nicht finanziert werden.
		</p>
	</div>

	<div class="grid grid-cols-1 sm:grid-cols-3 gap-4 mb-8">
		<div class="bg-green-700 rounded-xl p-5 text-white text-center">
			<p class="text-3xl font-bold">5 €</p>
			<p class="text-green-100 text-sm mt-1">Jahresbeitrag</p>
		</div>
		<div class="bg-white rounded-xl border border-slate-200 p-5 text-center">
			<p class="text-2xl">🤝</p>
			<p class="text-slate-500 text-xs mt-2">Ideelle Unterstützung</p>
		</div>
		<div class="bg-white rounded-xl border border-slate-200 p-5 text-center">
			<p class="text-2xl">💶</p>
			<p class="text-slate-500 text-xs mt-2">Finanzielle Unterstützung</p>
		</div>
	</div>

	<div class="bg-green-50 border border-green-200 rounded-xl p-6">
		<h3 class="font-semibold text-green-800 mb-2">Mitglied werden</h3>
		<p class="text-sm text-green-700 leading-relaxed">
			Wir würden uns freuen, wenn alle Eltern Mitglied im Förderverein würden. Der Jahresbeitrag beträgt lediglich <strong>5 €</strong>. Für weitere Informationen wenden Sie sich bitte an das Sekretariat:
		</p>
		<div class="mt-3 space-y-1">
			<a href="tel:{school.phone}" class="flex items-center gap-2 text-sm text-green-700 hover:underline">📞 {school.phone}</a>
			<a href="mailto:{school.email}" class="flex items-center gap-2 text-sm text-green-700 hover:underline">✉️ {school.email}</a>
		</div>
	</div>
</div>
