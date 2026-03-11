<script lang="ts">
	import { school } from '$lib/data/school';
</script>

<svelte:head><title>Unsere Schule – {school.name}</title></svelte:head>

<div class="max-w-4xl mx-auto px-4 py-12">
	<div class="mb-8">
		<p class="text-xs text-green-700 font-medium uppercase tracking-wide mb-1">Schule</p>
		<h1 class="text-3xl font-bold text-slate-800">Unsere Schule</h1>
	</div>

	<div class="bg-white rounded-xl border border-slate-200 p-6 mb-6">
		<p class="text-slate-600 leading-relaxed">
			Zur Lindenschule Eggenstein kommen zur Zeit ca. <strong>200 Schülerinnen und Schüler</strong>. Sie werden unterrichtet in acht Regelklassen und einer Grundschulförderklasse. Seit dem Schuljahr 2018/19 ist eine klassenübergreifende VKL (Vorbereitungsklasse) für Kinder mit wenig Deutschkenntnissen eingerichtet.
		</p>
		<p class="text-slate-600 leading-relaxed mt-3">
			<strong>20 Lehrkräfte</strong> in Voll- bzw. Teilzeit arbeiten für das Wohl der Lindenschülerinnen und Lindenschüler. (Stand: Schuljahr 2024/2025)
		</p>
	</div>

	<h2 class="text-xl font-bold text-slate-800 mb-4 flex items-center gap-2">
		<span class="w-1 h-5 bg-green-700 rounded-full"></span>
		Geschichte der Lindenschule
	</h2>

	<div class="space-y-4">
		{#each [
			{ year: '1869', text: 'Bau des ersten reinen Schulgebäudes. Zuvor hatten die Eggensteiner Kinder im Rathaus bei der Kirche auf der Hauptstraße Unterricht. Eine große Linde beschattete den Schulhof — ihr lieblicher Blütenduft prägte die Schulräume im Frühjahr.' },
			{ year: '1911', text: 'Mit der größer gewordenen Gemeinde wurde ein zweiter Schulbau mit vier großen Lehrsälen angebaut. Dieser fiel jedoch im September 1944 den Bomben zum Opfer.' },
			{ year: '1949', text: 'Wiederaufbau des zweiten Schulhaustrakts mit neun Schulräumen, um genug Platz für die Kinder der gewachsenen Gemeinde zu bieten.' },
			{ year: '1991', text: 'Die alte Linde — über 100 Jahre alt — musste gefällt werden. Rektor Roland Morlock sorgte dafür, dass sogleich eine junge Linde nachgepflanzt wurde.' },
			{ year: '1999', text: 'Auf Initiative von Rektor Herlan beschloss der Gemeinderat, der Schule den Namen "Lindenschule Eggenstein" zu geben — in Anlehnung an die Lindentradition des Schulhofs.' }
		] as event}
			<div class="flex gap-4 bg-white rounded-xl border border-slate-200 p-5">
				<div class="shrink-0 w-14 h-14 rounded-lg bg-green-50 flex items-center justify-center">
					<span class="text-green-700 font-bold text-sm">{event.year}</span>
				</div>
				<p class="text-sm text-slate-600 leading-relaxed">{event.text}</p>
			</div>
		{/each}
	</div>
</div>
