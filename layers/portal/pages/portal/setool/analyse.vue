<script setup lang="ts">
import { readItems } from '@directus/sdk';

definePageMeta({
	middleware: 'auth',
});

const { path } = useRoute();
const toast = useToast();

// State
const loading = ref(false);
const running = ref(false);
const selectedScenario = ref<string | null>(null);
const scenarioData = ref<any>(null);
const results = ref<any[]>([]);
const lastRunTime = ref<string>('');
const lastRunMs = ref<number | null>(null);
const parametersExpanded = ref(true);

// Years for columns
const yearColumns = [
	'2024','2025','2026','2027','2028','2029','2030',
	'2031','2032','2033','2034','2035','2036'
];

// Fetch scenarios
const { data: scenariosData } = await useAsyncData(
	`${path}-scenarios`,
	async () => {
		const result = await useDirectus(
			readItems('scenario', {
				fields: ['scenario_code', 'scenario_preferred'],
				sort: ['scenario_code'],
				limit: -1,
			})
		);
		return result || [];
	}
);

const scenarios = computed(() => scenariosData.value || []);
const scenarioOptions = computed(() =>
	scenarios.value.map(s => ({
		value: s.scenario_code,
		label: s.scenario_code,
	}))
);

// Set preferred scenario as default
const preferredScenario = computed(() =>
	scenarios.value.find(s => s.scenario_preferred)
);

// Initialize with preferred scenario
onMounted(() => {
	if (preferredScenario.value) {
		selectedScenario.value = preferredScenario.value.scenario_code;
		loadScenarioData();
	}
});

// Load scenario data when selection changes
async function loadScenarioData() {
	if (!selectedScenario.value) {
		scenarioData.value = null;
		return;
	}

	try {
		const result = await useDirectus(
			readItems('scenario', {
				filter: { scenario_code: { _eq: selectedScenario.value } },
				limit: 1,
				fields: ['*'],
			})
		);
		scenarioData.value = result?.[0] || null;
	} catch (error) {
		console.warn('Failed to load scenario data:', error);
	}
}

watch(selectedScenario, loadScenarioData);

// Helper functions for SQL building
function toNum(x: any): number | null {
	if (x === null || x === undefined || x === '') return null;
	const n = typeof x === 'number' ? x : parseFloat(String(x));
	return Number.isFinite(n) ? n : null;
}

function q(v: any) {
	if (v == null) return 'NULL';
	return `'${String(v).replace(/'/g, "''")}'`;
}

function n(v: any) {
	const num = toNum(v);
	return num == null ? 'NULL' : String(num);
}

function b(v: any) {
	return v ? 'true' : 'false';
}

// Run analysis
async function runAnalysis() {
	if (!selectedScenario.value || !scenarioData.value) return;

	running.value = true;
	results.value = [];
	lastRunMs.value = null;

	try {
		const t0 = performance.now();
		const row = scenarioData.value;

		if (!row.consumption_code) {
			throw new Error('consumption_code not found in scenario');
		}

		// Build SQL function call
		const sql = `
			SELECT * FROM public.f_summary_year(
				_consumption_code := ${q(row.consumption_code)},
				_num_houses := ${n(row.num_houses)},
				_solar_scale := ${n(row.solar_scale)},
				_yearly_bill := ${n(row.yearly_bill)},
				_solar_code := ${q(row.solar_code)},
				_lcc_code := ${q(row.lcc_code)},
				_lcr_code := ${q(row.lcr_code)},
				_pcr_code := ${q(row.pcr_code)},
				_spot_vs_ave_lower := ${n(row.spot_vs_ave_lower)},
				_spot_vs_ave_upper := ${n(row.spot_vs_ave_upper)},
				_charge_max := ${n(row.inverter_max_charge_kw)},
				_discharge_max := ${n(row.inverter_max_discharge_kw)},
				_rte := ${n(row.rte)},
				_capacity := ${n(row.battery_usable_capacity_kwh)},
				_round_trip_pct := ${n(row.round_trip_pct)},
				_total := ${n(row.total)},
				_moving_ave_row_count := ${n(row.moving_ave_row_count)},
				_separate_meter := ${b(!!row.separate_meter)},
				_ppc_code := ${q(row.ppc_code)}
			)
		`.trim();

		// Execute via SQL runner endpoint
		const response = await $fetch('/api/proxy/endpoint-sql-runner/run-sql', {
			method: 'POST',
			body: {
				query: sql,
				parameters: { limit: 1000 }
			}
		});

		if (!response?.success) {
			throw new Error(response?.error || 'Query execution failed');
		}

		results.value = response.data || [];
		lastRunTime.value = new Date().toLocaleString();
		lastRunMs.value = Math.round(performance.now() - t0);

		toast.add({
			title: 'Success',
			description: 'Analysis completed successfully',
			color: 'green',
		});
	} catch (error: any) {
		toast.add({
			title: 'Error',
			description: error.message || 'Failed to run analysis',
			color: 'red',
		});
	} finally {
		running.value = false;
	}
}

// Formatting helpers
function formatNumber(value: number | null | undefined): string {
	if (value == null) return '—';
	return Number(value).toLocaleString('en-US', {
		minimumFractionDigits: 0,
		maximumFractionDigits: 2,
	});
}

function formatValue(value: any, summaryId: number): string {
	if (value === null || value === undefined || Number(value) === 0) return '—';
	const num = Number(value);
	if (Number.isNaN(num)) return String(value);
	if (summaryId === 1) {
		return num.toLocaleString('en-US', { maximumFractionDigits: 0 }) + ' kWh';
	}
	const formatted = Math.abs(num).toLocaleString('en-US', { maximumFractionDigits: 0 });
	return num < 0 ? `$(${formatted})` : `$${formatted}`;
}

function getRowClass(summaryId: number): string {
	if (summaryId <= 2) return 'row-group-energy';
	if (summaryId <= 5) return 'row-group-cost';
	if (summaryId <= 9) return 'row-group-revenue';
	return '';
}

// Export scenario parameters
function exportScenario() {
	if (!scenarioData.value) return;
	const row = scenarioData.value;

	const formatValue = (value: any): string => {
		if (value === null || value === undefined) return '';
		if (typeof value === 'boolean') return value.toString();
		if (typeof value === 'object') return JSON.stringify(value);
		return String(value);
	};

	const scenarioRows = ['Section,Parameter,Value'];

	// Add all fields from the scenario row
	Object.keys(row).forEach(key => {
		const value = formatValue(row[key]);
		const displayKey = key.replace(/_/g, ' ').replace(/\b\w/g, l => l.toUpperCase());
		scenarioRows.push(`All Scenario Data,${displayKey},${value}`);
	});

	scenarioRows.push('');

	// Function parameters
	const functionParams = [
		{ key: 'consumption_code', param: '_consumption_code' },
		{ key: 'num_houses', param: '_num_houses' },
		{ key: 'solar_scale', param: '_solar_scale' },
		{ key: 'yearly_bill', param: '_yearly_bill' },
		{ key: 'solar_code', param: '_solar_code' },
		{ key: 'lcc_code', param: '_lcc_code' },
		{ key: 'lcr_code', param: '_lcr_code' },
		{ key: 'pcr_code', param: '_pcr_code' },
		{ key: 'spot_vs_ave_lower', param: '_spot_vs_ave_lower' },
		{ key: 'spot_vs_ave_upper', param: '_spot_vs_ave_upper' },
		{ key: 'inverter_max_charge_kw', param: '_charge_max' },
		{ key: 'inverter_max_discharge_kw', param: '_discharge_max' },
		{ key: 'rte', param: '_rte' },
		{ key: 'battery_usable_capacity_kwh', param: '_capacity' },
		{ key: 'round_trip_pct', param: '_round_trip_pct' },
		{ key: 'total', param: '_total' },
		{ key: 'moving_ave_row_count', param: '_moving_ave_row_count' },
		{ key: 'separate_meter', param: '_separate_meter', transform: (v: any) => !!v },
		{ key: 'ppc_code', param: '_ppc_code' }
	];

	functionParams.forEach(({ key, param, transform }) => {
		let value = row[key];
		if (transform) value = transform(value);
		scenarioRows.push(`Function Parameters,${param},${formatValue(value)}`);
	});

	const csv = scenarioRows.join('\n');
	const blob = new Blob([csv], { type: 'text/csv' });
	const link = document.createElement('a');
	link.href = URL.createObjectURL(blob);
	link.download = `scenario_${selectedScenario.value}_complete_${Date.now()}.csv`;
	link.click();
	URL.revokeObjectURL(link.href);
}

// Export results CSV
function exportResults() {
	if (results.value.length === 0) return;

	const headers = ['Metric', ...yearColumns];
	const rows = results.value.map((r) => [
		`"${r.summary_id}. ${r.metric}"`,
		...yearColumns.map((y) => r[y] ?? 0)
	]);

	const csv = [headers.join(','), ...rows.map((r) => r.join(','))].join('\n');
	const blob = new Blob([csv], { type: 'text/csv' });
	const link = document.createElement('a');
	link.href = URL.createObjectURL(blob);
	link.download = `scenario_${selectedScenario.value}_results_${Date.now()}.csv`;
	link.click();
	URL.revokeObjectURL(link.href);
}
</script>

<template>
	<div>
		<PortalPageHeader
			title="Analyse Scenarios"
			:breadcrumbs="[
				{
					title: 'Portal',
					href: '/portal',
				},
				{
					title: 'SE Tool',
					href: '/portal/setool',
				},
				{
					title: 'Analyse Scenarios',
				},
			]"
		/>

		<UCard class="mt-6">
			<!-- Control Bar -->
			<template #header>
				<div class="flex flex-col gap-4 sm:flex-row sm:items-center sm:justify-between">
					<div class="flex flex-col gap-4 sm:flex-row sm:items-end">
						<UFormGroup label="Scenario" class="min-w-[320px]">
							<USelect
								v-model="selectedScenario"
								:options="scenarioOptions"
								placeholder="Select a scenario..."
								:disabled="loading"
							/>
						</UFormGroup>

						<UButton
							@click="runAnalysis"
							:loading="running"
							:disabled="!selectedScenario || loading"
							color="primary"
							icon="i-heroicons-play"
						>
							Run Analysis
						</UButton>
					</div>

					<div class="flex gap-2">
						<UButton
							v-if="scenarioData"
							@click="exportScenario"
							size="sm"
							color="white"
							icon="i-heroicons-document-arrow-down"
						>
							Export Scenario
						</UButton>
						<UButton
							v-if="results.length > 0"
							@click="exportResults"
							size="sm"
							color="white"
							icon="i-heroicons-arrow-down-tray"
						>
							Export Results
						</UButton>
					</div>
				</div>
			</template>

			<!-- Parameters Panel -->
			<div v-if="scenarioData" class="mb-6">
				<UButton
					@click="parametersExpanded = !parametersExpanded"
					variant="ghost"
					color="gray"
					block
					class="mb-4"
				>
					<template #leading>
						<UIcon :name="parametersExpanded ? 'i-heroicons-chevron-up' : 'i-heroicons-chevron-down'" />
					</template>
					Parameters
					<template #trailing v-if="!parametersExpanded && selectedScenario">
						<UBadge size="sm">{{ selectedScenario }}</UBadge>
					</template>
				</UButton>

				<div v-show="parametersExpanded" class="grid gap-6 sm:grid-cols-2 lg:grid-cols-4">
					<!-- Site Configuration -->
					<div class="rounded-lg border-2 border-primary/25 bg-gray-50 p-4 dark:bg-gray-800/50">
						<h4 class="mb-3 text-sm font-bold uppercase tracking-wide text-gray-700 dark:text-gray-300">
							Site Configuration
						</h4>
						<div class="space-y-2">
							<div class="flex justify-between border-b border-gray-200 pb-2 dark:border-gray-700">
								<span class="text-sm text-gray-600 dark:text-gray-400">Scenario Code</span>
								<span class="font-mono text-sm font-semibold">{{ scenarioData.scenario_code }}</span>
							</div>
							<div class="flex justify-between border-b border-gray-200 pb-2 dark:border-gray-700">
								<span class="text-sm text-gray-600 dark:text-gray-400">Consumption Code</span>
								<span class="font-mono text-sm font-semibold">{{ scenarioData.consumption_code }}</span>
							</div>
							<div class="flex justify-between border-b border-gray-200 pb-2 dark:border-gray-700">
								<span class="text-sm text-gray-600 dark:text-gray-400">Number of Houses</span>
								<span class="font-mono text-sm font-semibold">{{ scenarioData.num_houses }}</span>
							</div>
							<div class="flex justify-between border-b border-gray-200 pb-2 dark:border-gray-700">
								<span class="text-sm text-gray-600 dark:text-gray-400">Yearly Bill</span>
								<span class="font-mono text-sm font-semibold">${{ formatNumber(scenarioData.yearly_bill) }}</span>
							</div>
							<div class="flex justify-between">
								<span class="text-sm text-gray-600 dark:text-gray-400">Separate Meter</span>
								<span class="font-mono text-sm font-semibold">{{ scenarioData.separate_meter ? 'Yes' : 'No' }}</span>
							</div>
						</div>
					</div>

					<!-- Solar Configuration -->
					<div class="rounded-lg border-2 border-yellow-400/25 bg-gray-50 p-4 dark:bg-gray-800/50">
						<h4 class="mb-3 text-sm font-bold uppercase tracking-wide text-gray-700 dark:text-gray-300">
							Solar Configuration
						</h4>
						<div class="space-y-2">
							<div class="flex justify-between border-b border-gray-200 pb-2 dark:border-gray-700">
								<span class="text-sm text-gray-600 dark:text-gray-400">Solar Code</span>
								<span class="font-mono text-sm font-semibold">{{ scenarioData.solar_code }}</span>
							</div>
							<div class="flex justify-between">
								<span class="text-sm text-gray-600 dark:text-gray-400">Solar Scale</span>
								<span class="font-mono text-sm font-semibold">{{ scenarioData.solar_scale }}</span>
							</div>
						</div>
					</div>

					<!-- Battery Configuration -->
					<div class="rounded-lg border-2 border-green-400/25 bg-gray-50 p-4 dark:bg-gray-800/50">
						<h4 class="mb-3 text-sm font-bold uppercase tracking-wide text-gray-700 dark:text-gray-300">
							Battery Configuration
						</h4>
						<div class="space-y-2">
							<div class="flex justify-between border-b border-gray-200 pb-2 dark:border-gray-700">
								<span class="text-sm text-gray-600 dark:text-gray-400">Charge Max</span>
								<span class="font-mono text-sm font-semibold">{{ scenarioData.inverter_max_charge_kw }} kW</span>
							</div>
							<div class="flex justify-between border-b border-gray-200 pb-2 dark:border-gray-700">
								<span class="text-sm text-gray-600 dark:text-gray-400">Discharge Max</span>
								<span class="font-mono text-sm font-semibold">{{ scenarioData.inverter_max_discharge_kw }} kW</span>
							</div>
							<div class="flex justify-between border-b border-gray-200 pb-2 dark:border-gray-700">
								<span class="text-sm text-gray-600 dark:text-gray-400">Usable Capacity</span>
								<span class="font-mono text-sm font-semibold">{{ scenarioData.battery_usable_capacity_kwh }} kWh</span>
							</div>
							<div class="flex justify-between">
								<span class="text-sm text-gray-600 dark:text-gray-400">RTE</span>
								<span class="font-mono text-sm font-semibold">{{ (Number(scenarioData.rte || 0) * 100).toFixed(1) }}%</span>
							</div>
						</div>
					</div>

					<!-- Reference Codes -->
					<div class="rounded-lg border-2 border-purple-400/25 bg-gray-50 p-4 dark:bg-gray-800/50">
						<h4 class="mb-3 text-sm font-bold uppercase tracking-wide text-gray-700 dark:text-gray-300">
							Reference Codes
						</h4>
						<div class="space-y-2">
							<div class="flex justify-between border-b border-gray-200 pb-2 dark:border-gray-700">
								<span class="text-sm text-gray-600 dark:text-gray-400">LCC Code</span>
								<span class="font-mono text-sm font-semibold">{{ scenarioData.lcc_code }}</span>
							</div>
							<div class="flex justify-between border-b border-gray-200 pb-2 dark:border-gray-700">
								<span class="text-sm text-gray-600 dark:text-gray-400">LCR Code</span>
								<span class="font-mono text-sm font-semibold">{{ scenarioData.lcr_code }}</span>
							</div>
							<div class="flex justify-between border-b border-gray-200 pb-2 dark:border-gray-700">
								<span class="text-sm text-gray-600 dark:text-gray-400">PCR Code</span>
								<span class="font-mono text-sm font-semibold">{{ scenarioData.pcr_code }}</span>
							</div>
							<div class="flex justify-between">
								<span class="text-sm text-gray-600 dark:text-gray-400">PPC Code</span>
								<span class="font-mono text-sm font-semibold">{{ scenarioData.ppc_code }}</span>
							</div>
						</div>
					</div>
				</div>
			</div>

			<!-- Results Section -->
			<div v-if="results.length > 0" class="overflow-x-auto">
				<div class="mb-4 flex items-center justify-between">
					<h3 class="text-lg font-semibold">Analysis Results</h3>
					<div class="flex items-center gap-3 text-sm text-gray-500">
						<span v-if="lastRunTime">Generated: {{ lastRunTime }}</span>
						<UBadge v-if="lastRunMs !== null" size="sm">{{ lastRunMs }} ms</UBadge>
					</div>
				</div>

				<table class="min-w-full divide-y divide-gray-200 dark:divide-gray-700">
					<thead class="bg-gray-50 dark:bg-gray-800">
						<tr>
							<th scope="col" class="sticky left-0 z-10 bg-gray-50 px-6 py-3 text-left text-xs font-medium uppercase tracking-wider text-gray-500 dark:bg-gray-800 dark:text-gray-400">
								Metric
							</th>
							<th
								v-for="year in yearColumns"
								:key="year"
								scope="col"
								class="px-6 py-3 text-right text-xs font-medium uppercase tracking-wider text-gray-500 dark:text-gray-400"
							>
								{{ year }}
							</th>
						</tr>
					</thead>
					<tbody class="divide-y divide-gray-200 bg-white dark:divide-gray-700 dark:bg-gray-900">
						<tr
							v-for="row in results"
							:key="row.summary_id"
							:class="{
								'bg-blue-50 dark:bg-blue-900/20': row.summary_id <= 2,
								'bg-yellow-50 dark:bg-yellow-900/20': row.summary_id > 2 && row.summary_id <= 5,
								'bg-green-50 dark:bg-green-900/20': row.summary_id > 5 && row.summary_id <= 9,
							}"
						>
							<td class="sticky left-0 z-10 whitespace-nowrap px-6 py-4 text-sm font-medium text-gray-900 dark:text-gray-100"
								:class="{
									'bg-blue-50 dark:bg-blue-900/20': row.summary_id <= 2,
									'bg-yellow-50 dark:bg-yellow-900/20': row.summary_id > 2 && row.summary_id <= 5,
									'bg-green-50 dark:bg-green-900/20': row.summary_id > 5 && row.summary_id <= 9,
								}"
							>
								<span class="text-gray-500">{{ row.summary_id }}.</span>
								{{ row.metric }}
							</td>
							<td
								v-for="year in yearColumns"
								:key="year"
								class="whitespace-nowrap px-6 py-4 text-right font-mono text-sm"
								:class="{
									'text-green-600 dark:text-green-400': Number(row[year]) > 0,
									'text-red-600 dark:text-red-400': Number(row[year]) < 0,
									'text-gray-500': Number(row[year]) === 0,
								}"
							>
								{{ formatValue(row[year], row.summary_id) }}
							</td>
						</tr>
					</tbody>
				</table>
			</div>

			<!-- Empty State -->
			<div v-else-if="!running" class="flex flex-col items-center justify-center py-12 text-gray-500">
				<UIcon name="i-heroicons-chart-bar" class="mb-4 h-12 w-12" />
				<p class="text-lg">Select a scenario and click "Run Analysis" to see results</p>
			</div>

			<!-- Loading State -->
			<div v-if="running" class="flex flex-col items-center justify-center py-12">
				<UIcon name="i-heroicons-arrow-path" class="mb-4 h-12 w-12 animate-spin text-primary" />
				<p class="text-gray-500">Running analysis...</p>
			</div>
		</UCard>
	</div>
</template>
