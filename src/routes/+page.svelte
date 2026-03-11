<script lang="ts">
	import { school, news, navigation } from '$lib/data/school';
</script>

<svelte:head>
	<title>{school.name}</title>
</svelte:head>

<!-- Hero -->
<section class="bg-gradient-to-br from-green-800 to-green-600 text-white">
	<div class="max-w-6xl mx-auto px-4 py-16 flex flex-col md:flex-row items-center gap-10">
		<div class="flex-1">
			<div class="inline-block bg-white/20 text-white text-xs font-medium px-3 py-1 rounded-full mb-4">
				Grundschule · Eggenstein-Leopoldshafen
			</div>
			<h1 class="text-4xl md:text-5xl font-bold leading-tight mb-4">
				{school.name}
			</h1>
			<p class="text-green-100 text-lg leading-relaxed max-w-lg">
				{school.welcome}
			</p>
			<div class="flex flex-wrap gap-3 mt-8">
				<a href="/schule/unsere-schule" class="bg-white text-green-800 font-semibold px-5 py-2.5 rounded-lg hover:bg-green-50 transition-colors text-sm">
					Unsere Schule
				</a>
				<a href="/schule/schulteam" class="border border-white/40 text-white px-5 py-2.5 rounded-lg hover:bg-white/10 transition-colors text-sm">
					Schulteam
				</a>
			</div>
		</div>
		<!-- Decorative visual -->
		<div class="hidden md:flex flex-col items-center justify-center w-56 h-56 rounded-2xl bg-white/10 border border-white/20 backdrop-blur-sm">
			<div class="w-20 h-20 rounded-full bg-white/20 flex items-center justify-center mb-3">
				<span class="text-5xl">🌳</span>
			</div>
			<p class="text-white/80 text-sm font-medium">Seit 1869</p>
			<p class="text-white/60 text-xs">Kirchenstraße · Eggenstein</p>
		</div>
	</div>
</section>

<!-- Quick info bar -->
<section class="bg-white border-b border-slate-200">
	<div class="max-w-6xl mx-auto px-4 py-4 flex flex-wrap gap-6 items-center text-sm text-slate-600">
		<div class="flex items-center gap-2">
			<svg class="w-4 h-4 text-green-700" fill="none" stroke="currentColor" viewBox="0 0 24 24">
				<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 8V5z"/>
			</svg>
			<a href="tel:{school.phone}" class="hover:text-green-700 transition-colors">{school.phone}</a>
		</div>
		<div class="flex items-center gap-2">
			<svg class="w-4 h-4 text-green-700" fill="none" stroke="currentColor" viewBox="0 0 24 24">
				<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"/>
			</svg>
			<a href="mailto:{school.email}" class="hover:text-green-700 transition-colors">{school.email}</a>
		</div>
		<div class="flex items-center gap-2">
			<svg class="w-4 h-4 text-green-700" fill="none" stroke="currentColor" viewBox="0 0 24 24">
				<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"/>
				<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"/>
			</svg>
			<span>{school.address}, {school.city}</span>
		</div>
		<div class="flex items-center gap-2 ml-auto">
			<span class="text-xs text-slate-400">Sekretariat:</span>
			<span class="text-xs font-medium text-slate-700">täglich 08:00 – 12:00 Uhr</span>
		</div>
	</div>
</section>

<!-- Main content -->
<div class="max-w-6xl mx-auto px-4 py-12 grid grid-cols-1 lg:grid-cols-3 gap-8">

	<!-- News -->
	<div class="lg:col-span-2">
		<h2 class="text-xl font-bold text-slate-800 mb-5 flex items-center gap-2">
			<span class="w-1 h-6 bg-green-700 rounded-full inline-block"></span>
			Neuigkeiten
		</h2>
		<div class="space-y-4">
			{#each news as item}
				<article class="bg-white rounded-xl border border-slate-200 p-5 hover:border-green-200 hover:shadow-sm transition-all">
					<div class="flex items-center gap-2 mb-2">
						<span class="text-xs font-medium text-green-700 bg-green-50 px-2 py-0.5 rounded-full">{item.date}</span>
					</div>
					<h3 class="font-semibold text-slate-800 mb-1">{item.title}</h3>
					<p class="text-sm text-slate-600 leading-relaxed">{item.content}</p>
				</article>
			{/each}
		</div>
	</div>

	<!-- Sidebar -->
	<div class="space-y-5">
		<!-- Schnelllinks -->
		<div class="bg-white rounded-xl border border-slate-200 p-5">
			<h3 class="font-semibold text-slate-800 mb-3 text-sm uppercase tracking-wide text-slate-400">Schnellzugriff</h3>
			<ul class="space-y-1">
				{#each navigation as section}
					{#each section.children as link}
						<li>
							<a href={link.href} class="flex items-center gap-2 text-sm text-slate-600 hover:text-green-700 py-1.5 hover:translate-x-0.5 transition-all">
								<svg class="w-3.5 h-3.5 text-green-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
									<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"/>
								</svg>
								{link.label}
							</a>
						</li>
					{/each}
				{/each}
			</ul>
		</div>

		<!-- Schulleitung -->
		<div class="bg-green-700 rounded-xl p-5 text-white">
			<h3 class="font-semibold mb-3 text-sm">Schulleitung</h3>
			<p class="text-green-100 text-sm">Rektor: <span class="text-white font-medium">{school.rector}</span></p>
			<p class="text-green-100 text-xs mt-1">Sprechzeiten nach Vereinbarung</p>
			<div class="mt-4 pt-3 border-t border-green-600">
				<p class="text-xs text-green-200">Sekretariat</p>
				<p class="text-xs text-green-100 mt-0.5">täglich 08:00 – 12:00 Uhr</p>
				<a href="tel:{school.phone}" class="text-xs text-white font-medium hover:underline mt-1 block">{school.phone}</a>
			</div>
		</div>
	</div>
</div>
