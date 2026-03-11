<script lang="ts">
	import { school } from '$lib/data/school';

	const entries: { letter: string; items: { title: string; content: string }[] }[] = [
		{
			letter: 'A',
			items: [
				{
					title: 'Arbeitsgemeinschaften',
					content:
						'Arbeitsgemeinschaften sind ein zusätzliches freiwilliges Angebot der Schule. Sollte Ihr Kind angemeldet sein, muss es zuverlässig erscheinen. Aktuelle AGs (teils in Kooperation mit ortsansässigen Vereinen): Chor, Orff-Orchester, Handball-AG.'
				},
				{
					title: 'Antolin – Mit Lesen punkten',
					content:
						'Antolin ist eine web-basierte Plattform für Leseförderung (www.antolin.de). Schüler wählen eigenständig Buchtitel und beantworten nach dem Lesen Fragen dazu. Den Zugangscode erhält Ihr Kind vom Klassenlehrer. Die Gebühren übernimmt die Gemeinde.'
				}
			]
		},
		{
			letter: 'B',
			items: [
				{
					title: 'Beurlaubung und Befreiung',
					content:
						'Eine Beurlaubung ist nur aus zwingenden Gründen zulässig. Bitte beantragen Sie die Befreiung rechtzeitig schriftlich beim Klassenlehrer. Der Klassenlehrer kann für bis zu zwei Tage beurlauben. Eine Beurlaubung zur Ferienverlängerung darf nicht erteilt werden.'
				}
			]
		},
		{
			letter: 'C',
			items: [
				{
					title: 'Computerunterricht',
					content:
						'Alle Kinder lernen in unserem PC-Raum mit 20 Rechnern den Umgang mit dem Computer. Schwerpunkte: einfache Textverarbeitung, Internet-Recherche und Lernsoftware.'
				}
			]
		},
		{
			letter: 'D',
			items: [
				{
					title: 'Dekoration',
					content:
						'Um unserem künstlerischen Profil gerecht zu werden, dekorieren wir unser Schulhaus entsprechend den Themen der Klassen und den Jahreszeiten. Die Werke der Schülerinnen und Schüler sind im gesamten Gebäude zu bewundern.'
				}
			]
		},
		{
			letter: 'E',
			items: [
				{
					title: 'Elternbeirat',
					content:
						'Der Elternbeirat nimmt die Belange der Eltern wahr und wirkt in Angelegenheiten von allgemeiner Bedeutung für die Schule mit.'
				},
				{
					title: 'Entschuldigungen',
					content:
						'Kann Ihr Kind nicht am Unterricht teilnehmen, rufen Sie bitte bis spätestens 7:45 Uhr in der Schule an (Tel.: 78 74 43) oder geben Sie über ein anderes Kind Bescheid. Sie können auch auf den Anrufbeantworter sprechen.'
				}
			]
		},
		{
			letter: 'F',
			items: [
				{
					title: 'Fundsachen',
					content:
						'Fundsachen werden im EG in drei großen Plastikkisten gesammelt. Bitte schauen Sie dort nach, wenn Ihrem Kind etwas fehlen sollte – besonders vor den großen Ferien.'
				},
				{
					title: 'Fahrradprüfung',
					content:
						'Die Schüler der 4. Klassen beschäftigen sich im Sachunterricht intensiv mit dem Thema Verkehr und legen nach theoretischen und praktischen Übungen mit der Jugendverkehrsschule der Polizei eine Fahrradprüfung ab.'
				},
				{
					title: 'Förderverein',
					content:
						'Der Förderverein unterstützt die Schule ideell und finanziell. Dadurch können auch Ideen verwirklicht werden, die von der Gemeinde nicht finanziert werden. Der Jahresbeitrag beträgt 5 €.'
				}
			]
		},
		{
			letter: 'G',
			items: [
				{
					title: 'Gottesdienst',
					content:
						'Ökumenische Gottesdienste finden jeweils zum Schuljahresbeginn, Schuljahresende und vor Weihnachten in der evangelischen Kirche statt. Schüler, die nicht teilnehmen, werden in der Schule betreut.'
				},
				{
					title: 'Gemeinschaftsschule',
					content:
						'Die nächste erreichbare Gemeinschaftsschule für unsere Schülerinnen und Schüler in Eggenstein befindet sich im Buchheimer Weg.'
				}
			]
		},
		{
			letter: 'H',
			items: [
				{
					title: 'Hort',
					content:
						'Seit dem Schuljahr 2012 haben wir einen Schülerhort an der Lindenschule. Kinder werden bei Bedarf vor und nach dem Unterricht und in den Ferien betreut.'
				},
				{
					title: 'Hausaufgaben',
					content:
						'Hausaufgaben dienen der Festigung des Unterrichtsstoffs. Richtwerte: Klasse 1 & 2 ca. 30 Min., Klasse 3 max. 45 Min., Klasse 4 max. 60 Min. Bei Überlastung bitte den Lehrer mit einer kurzen schriftlichen Mitteilung informieren.'
				},
				{
					title: 'Hector Akademie',
					content:
						'Die Lindenschule ist Standort der Hector Kinderakademie zur Förderung besonders begabter Grundschulkinder. Die Teilnahme ist kostenlos. In einigen Kursen fallen Materialkosten an.'
				}
			]
		},
		{
			letter: 'I',
			items: [
				{
					title: 'Informationen',
					content:
						'Wir informieren alle Beteiligten regelmäßig über Elternbriefe (klassenintern und schulintern), Elternabende und Elterngespräche. Wichtige Termine finden Sie auch auf dieser Homepage.'
				}
			]
		},
		{
			letter: 'K',
			items: [
				{
					title: 'Kopfläuse',
					content:
						'Kopfläuse sind meldepflichtig. Bitte informieren Sie die Schule umgehend. Behandeln Sie den Kopf mit einem wirksamen Mittel (rezeptfrei in Apotheken). Der Schulbesuch darf erst nach ärztlichem Attest wieder aufgenommen werden.'
				},
				{
					title: 'Klassenelternvertreter',
					content:
						'Der Klassenelternvertreter und sein Stellvertreter werden zu Beginn des Schuljahres von den Eltern einer Klasse für ein Schuljahr gewählt. Aus ihnen setzt sich der Elternbeirat zusammen.'
				},
				{
					title: 'Kooperationen',
					content:
						'Kooperationen sind ein wichtiger Bestandteil unserer Arbeit. Die Lindenschule kooperiert mit Eltern, Vereinen, ortsansässigen Kindergärten, der Kirche sowie umliegenden Schulen (Realschulen, Gemeinschaftsschule, Gymnasien).'
				}
			]
		},
		{
			letter: 'L',
			items: [
				{
					title: 'Leitbild',
					content:
						'Im Leitbild haben wir zusammengefasst, was uns in unserem Zusammenleben und Lernen an der Lindenschule besonders wichtig ist. Es dient als Orientierung und Kompass für unsere Arbeit.'
				}
			]
		},
		{
			letter: 'M',
			items: [
				{
					title: 'Methodencurriculum',
					content:
						'Das Kollegium hat ein Methodencurriculum erarbeitet, das im "Methodenhaus" dargestellt wird. Dort finden sich die wichtigsten Techniken zur Förderung von Selbständigkeit, Teamfähigkeit, Strukturieren, Präsentieren und Konfliktfähigkeit.'
				}
			]
		},
		{
			letter: 'N',
			items: [
				{
					title: 'Noten',
					content:
						'Noten erhalten Schülerinnen und Schüler ab Klasse 2, zunächst in Mathematik und Deutsch. Alle anderen Fächer kommen ab Klasse 3 hinzu.'
				}
			]
		},
		{
			letter: 'P',
			items: [
				{
					title: 'Pause',
					content:
						'An unserer Schule gibt es eine große Pause von 25 Minuten. Da Kinder frische Luft brauchen, gehen wir auch bei leichtem Regen auf den Schulhof. Bitte achten Sie auf entsprechende Kleidung.'
				}
			]
		},
		{
			letter: 'S',
			items: [
				{
					title: 'Schulkonferenz',
					content:
						'Die Schulkonferenz ist das oberste Beratungs- und Beschlussgremium der Schule. Sie besteht aus dem Schulleiter, drei gewählten Elternvertretern und drei Lehrern.'
				},
				{
					title: 'Schwimmunterricht',
					content:
						'In der dritten Klasse erhalten die Kinder für ein halbes Schuljahr Schwimmunterricht. Nähere Informationen erhalten Sie beim Elternabend zu Beginn der dritten Klasse.'
				},
				{
					title: 'Schulbücher',
					content:
						'Schulbücher werden von der Gemeinde kostenlos zur Verfügung gestellt. Bitte versehen Sie sie mit einem Schutzumschlag. Transportieren Sie keine Trinkflaschen im Schulranzen. Bei Verlust oder Beschädigung sind Sie verpflichtet, den Restwert zu ersetzen.'
				},
				{
					title: 'Selbständigkeit',
					content:
						'Bitte begleiten Sie Ihr Kind maximal bis zur Schultür und vermeiden Sie wenn möglich die Fahrt mit dem Auto. Kinder, die zu Fuß kommen, sind merklich wacher und können dem Unterricht konzentrierter folgen.'
				},
				{
					title: 'Sportkleidung',
					content:
						'Am Sportunterricht dürfen die Kinder nur in passender Sportkleidung teilnehmen. Klasse 1 & 2: Turnschläppchen reichen aus. Klasse 3 & 4: feste Sportschuhe mit hellen Sohlen.'
				}
			]
		},
		{
			letter: 'U',
			items: [
				{
					title: 'Unfälle',
					content:
						'Auf dem Schulweg, während der Unterrichtszeit und bei schulischen Veranstaltungen ist Ihr Kind gesetzlich beim BGV unfallversichert. Bei einem Unfall bitte sofort die Schule informieren und beim Arztbesuch angeben, dass es sich um einen Schulunfall handelt.'
				}
			]
		},
		{
			letter: 'V',
			items: [
				{
					title: 'VERA – Vergleichsarbeiten',
					content:
						'Seit 2008 werden in Klasse 3 Lernstandserhebungen in Deutsch und Mathematik durchgeführt. Diese werden nicht benotet und dienen als Diagnose- und Schulentwicklungsinstrument.'
				}
			]
		},
		{
			letter: 'Z',
			items: [
				{
					title: 'Zeugnisse',
					content:
						'Am Ende von Klasse 1 gibt es einen Schulbericht. Ende Klasse 2, 1. Halbjahr: ausführliches Lernentwicklungsgespräch. Ende Klasse 2: erste Noten in Deutsch und Mathematik. Ab Klasse 3 werden alle Fächer benotet.'
				}
			]
		}
	];

	let search = $state('');

	const filtered = $derived(
		search.trim() === ''
			? entries
			: entries
					.map((group) => ({
						...group,
						items: group.items.filter(
							(item) =>
								item.title.toLowerCase().includes(search.toLowerCase()) ||
								item.content.toLowerCase().includes(search.toLowerCase())
						)
					}))
					.filter((group) => group.items.length > 0)
	);
</script>

<svelte:head><title>Schul-ABC – {school.name}</title></svelte:head>

<div class="max-w-4xl mx-auto px-4 py-12">
	<div class="mb-8">
		<p class="text-xs text-green-700 font-medium uppercase tracking-wide mb-1">Eltern</p>
		<h1 class="text-3xl font-bold text-slate-800">Schul-ABC</h1>
		<p class="text-slate-500 mt-2">Antworten auf häufige Fragen rund um den Schulalltag</p>
	</div>

	<div class="mb-6">
		<input
			type="search"
			placeholder="Suchen…"
			bind:value={search}
			class="w-full sm:w-80 px-4 py-2.5 rounded-lg border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-green-500 focus:border-transparent"
		/>
	</div>

	<div class="space-y-8">
		{#each filtered as group}
			<div>
				<div class="flex items-center gap-3 mb-3">
					<span class="w-9 h-9 rounded-lg bg-green-700 text-white font-bold text-lg flex items-center justify-center shrink-0">
						{group.letter}
					</span>
					<div class="flex-1 h-px bg-slate-200"></div>
				</div>
				<div class="space-y-3">
					{#each group.items as item}
						<div class="bg-white rounded-xl border border-slate-200 p-5">
							<h3 class="font-semibold text-slate-800 mb-2">{item.title}</h3>
							<p class="text-sm text-slate-600 leading-relaxed">{item.content}</p>
						</div>
					{/each}
				</div>
			</div>
		{/each}

		{#if filtered.length === 0}
			<p class="text-slate-400 text-sm">Keine Einträge gefunden für „{search}".</p>
		{/if}
	</div>
</div>
