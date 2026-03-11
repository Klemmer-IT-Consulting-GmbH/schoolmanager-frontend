<script lang="ts">
	import { page } from '$app/stores';
	import { navigation, school } from '$lib/data/school';

	let mobileOpen = $state(false);
	let openDropdown = $state<string | null>(null);
</script>

<header class="bg-white border-b border-slate-200 sticky top-0 z-50 shadow-sm">
	<div class="max-w-6xl mx-auto px-4">
		<div class="flex items-center justify-between h-16">
			<!-- Logo / Name -->
			<a href="/" class="flex items-center gap-3 group">
				<div class="w-9 h-9 rounded-lg bg-green-700 flex items-center justify-center text-white font-bold text-lg select-none">
					L
				</div>
				<span class="font-semibold text-slate-800 text-sm leading-tight hidden sm:block">
					{school.name}
				</span>
			</a>

			<!-- Desktop Nav -->
			<nav class="hidden md:flex items-center gap-1">
				<a href="/" class="px-3 py-2 text-sm rounded-md text-slate-600 hover:text-green-700 hover:bg-green-50 transition-colors">
					Home
				</a>
				{#each navigation as item}
					<div class="relative">
						<button
							onclick={() => openDropdown = openDropdown === item.label ? null : item.label}
							class="flex items-center gap-1 px-3 py-2 text-sm rounded-md text-slate-600 hover:text-green-700 hover:bg-green-50 transition-colors"
						>
							{item.label}
							<svg class="w-3.5 h-3.5 opacity-60" fill="none" stroke="currentColor" viewBox="0 0 24 24">
								<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"/>
							</svg>
						</button>
						{#if openDropdown === item.label}
							<div
								class="absolute top-full left-0 mt-1 w-52 bg-white rounded-lg shadow-lg border border-slate-100 py-1 z-50"
								role="menu"
							>
								{#each item.children as child}
									<a
										href={child.href}
										onclick={() => openDropdown = null}
										class="block px-4 py-2 text-sm text-slate-600 hover:text-green-700 hover:bg-green-50 transition-colors"
									>
										{child.label}
									</a>
								{/each}
							</div>
						{/if}
					</div>
				{/each}
			</nav>

			<!-- Contact pill -->
			<a
				href="tel:{school.phone}"
				class="hidden lg:flex items-center gap-2 text-xs text-slate-500 hover:text-green-700 transition-colors"
			>
				<svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
					<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 8V5z"/>
				</svg>
				{school.phone}
			</a>

			<!-- Mobile burger -->
			<button
				class="md:hidden p-2 rounded-md text-slate-600 hover:bg-slate-100"
				onclick={() => mobileOpen = !mobileOpen}
				aria-label="Menü"
			>
				{#if mobileOpen}
					<svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/>
					</svg>
				{:else}
					<svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"/>
					</svg>
				{/if}
			</button>
		</div>
	</div>

	<!-- Mobile menu -->
	{#if mobileOpen}
		<div class="md:hidden border-t border-slate-100 bg-white px-4 pb-4">
			<a href="/" onclick={() => mobileOpen = false} class="block py-2 text-sm text-slate-600 hover:text-green-700">Home</a>
			{#each navigation as item}
				<div class="pt-2">
					<p class="text-xs font-semibold text-slate-400 uppercase tracking-wide pb-1">{item.label}</p>
					{#each item.children as child}
						<a href={child.href} onclick={() => mobileOpen = false} class="block py-1.5 pl-2 text-sm text-slate-600 hover:text-green-700">
							{child.label}
						</a>
					{/each}
				</div>
			{/each}
		</div>
	{/if}
</header>

<!-- Close dropdown on outside click -->
{#if openDropdown}
	<!-- svelte-ignore a11y_click_events_have_key_events -->
	<!-- svelte-ignore a11y_no_static_element_interactions -->
	<div class="fixed inset-0 z-40" onclick={() => openDropdown = null}></div>
{/if}
