<script lang="ts">
	import { school } from '$lib/data/school';

	const tasks = [
		'Die Anteilnahme der Eltern am Leben und an der Arbeit der Schule zu fördern',
		'Wünsche und Anregungen aus Elternkreisen zu beraten und an die Schule weiterzuleiten',
		'Das Verständnis der Erziehungsberechtigten für Fragen des Schullebens zu fördern',
		'Für die Belange der Schule beim Schulträger und in der Öffentlichkeit einzutreten',
		'An der Beseitigung von Störungen der Schularbeit durch Mängel der äußeren Schulverhältnisse mitzuwirken',
		'Bei Maßnahmen des Jugendschutzes und der Freizeitgestaltung mitzuwirken',
		'Maßnahmen zu beraten, die eine Erweiterung oder Einschränkung der Schule bewirken',
		'Die Festlegung der schuleigenen Stundentafel und die Entwicklung schuleigener Curricula zu beraten'
	];
</script>

<svelte:head><title>Elternbeirat – {school.name}</title></svelte:head>

<div class="max-w-4xl mx-auto px-4 py-12">
	<div class="mb-8">
		<p class="text-xs text-green-700 font-medium uppercase tracking-wide mb-1">Eltern</p>
		<h1 class="text-3xl font-bold text-slate-800">Elternbeirat</h1>
	</div>

	<div class="grid grid-cols-1 sm:grid-cols-2 gap-4 mb-8">
		<div class="bg-white rounded-xl border border-slate-200 p-5 flex items-start gap-4">
			<div class="w-10 h-10 rounded-full bg-green-100 flex items-center justify-center shrink-0">
				<span class="text-green-700 font-bold">F</span>
			</div>
			<div>
				<p class="font-semibold text-slate-800">Franziska Rehme</p>
				<p class="text-xs text-green-700 font-medium">1. Vorsitzende (SJ 23/24)</p>
			</div>
		</div>
		<div class="bg-white rounded-xl border border-slate-200 p-5 flex items-start gap-4">
			<div class="w-10 h-10 rounded-full bg-green-100 flex items-center justify-center shrink-0">
				<span class="text-green-700 font-bold">T</span>
			</div>
			<div>
				<p class="font-semibold text-slate-800">Tamara Handy</p>
				<p class="text-xs text-green-700 font-medium">2. Vorsitzende (SJ 23/24)</p>
			</div>
		</div>
	</div>

	<div class="bg-white rounded-xl border border-slate-200 p-6 mb-6">
		<p class="text-slate-600 leading-relaxed mb-4">
			Der Elternbeirat ist die Vertretung der Eltern der Schüler einer Schule. Ihm obliegt es, das Interesse und die Verantwortung der Eltern für die Aufgaben der Erziehung zu wahren und zu pflegen, der Elternschaft Gelegenheit zur Information und Aussprache zu geben sowie Wünsche, Anregungen und Vorschläge der Eltern zu beraten und der Schule zu unterbreiten.
		</p>

		<h3 class="font-semibold text-slate-800 mb-3">Aufgaben des Elternbeirats</h3>
		<ul class="space-y-2">
			{#each tasks as task}
				<li class="flex items-start gap-2 text-sm text-slate-600">
					<span class="text-green-600 mt-0.5 shrink-0">•</span>
					{task}
				</li>
			{/each}
		</ul>
	</div>

	<div class="bg-slate-50 border border-slate-200 rounded-xl p-4">
		<p class="text-xs text-slate-500">
			Quelle: Schulgesetz für Baden-Württemberg (SchG) in der Fassung vom 1. August 1983, § 57 Elternbeirat
		</p>
	</div>
</div>
