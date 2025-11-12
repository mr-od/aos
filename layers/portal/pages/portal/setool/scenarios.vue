<script setup lang="ts">
import { readItems, updateItem, createItem, deleteItem } from '@directus/sdk';

definePageMeta({
	middleware: 'auth',
});

const { path } = useRoute();
const toast = useToast();

// State
const search = ref('');
const page = ref(1);
const pageSize = ref(10);
const sortBy = ref<{ column: string; direction: 'asc' | 'desc' }>({ column: 'id', direction: 'asc' });
const isEditModalOpen = ref(false);
const isCreateModalOpen = ref(false);
const editingScenario = ref<any>(null);
const formData = ref({
	site_code: '',
	scenario_code: '',
	spot_code: '',
	consumption_code: '',
	consumption_scale: '',
	solar_code: '',
	solar_scale: '',
	battery_code: '',
	scenario_preferred: false,
	solar_capacity_kw: 0,
	solar_production_yr_kwh: 0,
	inverter_max_charge_kw: 0,
	inverter_max_discharge_kw: 0,
	battery_initial_capacity_kwh: 0,
	battery_usable_capacity_kwh: 0,
	connection_import_capacity_kw: 0,
	connection_export_capacity_kw: 0,
});

// Fetch reference data for dropdowns
const { data: sites } = await useAsyncData('sites', () =>
	useDirectus(readItems('site', { fields: ['site_code', 'site_name'], limit: -1 }))
);

const { data: spotDatasets } = await useAsyncData('spot_datasets', () =>
	useDirectus(readItems('spot_dataset', { fields: ['spot_code', 'description'], limit: -1 }))
);

const { data: solarDatasets } = await useAsyncData('solar_datasets', () =>
	useDirectus(readItems('solar_dataset', { fields: ['solar_code', 'description'], limit: -1 }))
);

const { data: batteryDatasets } = await useAsyncData('battery_datasets', () =>
	useDirectus(readItems('battery_dataset', { fields: ['battery_code', 'description'], limit: -1 }))
);

const { data: consumptionDatasets } = await useAsyncData('consumption_datasets', () =>
	useDirectus(readItems('consumption_dataset', { fields: ['consumption_code', 'description'], limit: -1 }))
);

// Convert to select options
const siteOptions = computed(() =>
	(sites.value || []).map(s => ({ value: s.site_code, label: `${s.site_code} - ${s.site_name}` }))
);

const spotOptions = computed(() =>
	(spotDatasets.value || []).map(s => ({ value: s.spot_code, label: `${s.spot_code} - ${s.description || ''}` }))
);

const solarOptions = computed(() =>
	(solarDatasets.value || []).map(s => ({ value: s.solar_code, label: `${s.solar_code} - ${s.description || ''}` }))
);

const batteryOptions = computed(() =>
	(batteryDatasets.value || []).map(s => ({ value: s.battery_code, label: `${s.battery_code} - ${s.description || ''}` }))
);

const consumptionOptions = computed(() =>
	(consumptionDatasets.value || []).map(s => ({ value: s.consumption_code, label: `${s.consumption_code} - ${s.description || ''}` }))
);

// Fetch scenarios with pagination and sorting
const { data: scenariosData, refresh } = await useAsyncData(
	`${path}-${page.value}-${pageSize.value}-${sortBy.value.column}-${sortBy.value.direction}`,
	async () => {
		const query: any = {
			fields: ['*'],
			limit: pageSize.value,
			offset: (page.value - 1) * pageSize.value,
			sort: [`${sortBy.value.direction === 'desc' ? '-' : ''}${sortBy.value.column}`],
		};

		if (search.value) {
			query.search = search.value;
		}

		const result = await useDirectus(readItems('scenario', query));

		// Get total count
		const countQuery: any = {
			aggregate: { count: '*' },
		};

		if (search.value) {
			countQuery.search = search.value;
		}

		const count = await useDirectus(readItems('scenario', countQuery));

		return {
			items: result || [],
			total: Number(count?.[0]?.count || 0),
		};
	}
);

const scenarios = computed(() => scenariosData.value?.items || []);
const totalItems = computed(() => scenariosData.value?.total || 0);
const totalPages = computed(() => Math.ceil(totalItems.value / pageSize.value));

// Table columns
const columns = [
	{
		key: 'id',
		label: 'ID',
		sortable: true,
	},
	{
		key: 'scenario_code',
		label: 'Scenario Code',
		sortable: true,
	},
	{
		key: 'site_code',
		label: 'Site Code',
		sortable: true,
	},
	{
		key: 'scenario_preferred',
		label: 'Preferred',
		sortable: true,
	},
	{
		key: 'solar_capacity_kw',
		label: 'Solar (kW)',
		sortable: true,
	},
	{
		key: 'battery_usable_capacity_kwh',
		label: 'Battery (kWh)',
		sortable: true,
	},
	{
		key: 'actions',
		label: 'Actions',
	},
];

// Handle search
const handleSearch = useDebounceFn(() => {
	page.value = 1;
	refresh();
}, 300);

watch(search, handleSearch);

// Handle page change
watch(page, () => {
	refresh();
});

// Handle sort
const handleSort = (column: any) => {
	if (sortBy.value.column === column.key) {
		sortBy.value.direction = sortBy.value.direction === 'asc' ? 'desc' : 'asc';
	} else {
		sortBy.value = { column: column.key, direction: 'asc' };
	}
	refresh();
};

// Open edit modal
const openEditModal = (scenario: any) => {
	editingScenario.value = scenario;
	formData.value = {
		site_code: scenario.site_code || '',
		scenario_code: scenario.scenario_code,
		spot_code: scenario.spot_code,
		consumption_code: scenario.consumption_code,
		consumption_scale: scenario.consumption_scale,
		solar_code: scenario.solar_code,
		solar_scale: scenario.solar_scale,
		battery_code: scenario.battery_code,
		scenario_preferred: scenario.scenario_preferred,
		solar_capacity_kw: scenario.solar_capacity_kw,
		solar_production_yr_kwh: scenario.solar_production_yr_kwh,
		inverter_max_charge_kw: scenario.inverter_max_charge_kw,
		inverter_max_discharge_kw: scenario.inverter_max_discharge_kw,
		battery_initial_capacity_kwh: scenario.battery_initial_capacity_kwh,
		battery_usable_capacity_kwh: scenario.battery_usable_capacity_kwh,
		connection_import_capacity_kw: scenario.connection_import_capacity_kw,
		connection_export_capacity_kw: scenario.connection_export_capacity_kw,
	};
	isEditModalOpen.value = true;
};

// Open create modal
const openCreateModal = () => {
	formData.value = {
		site_code: '',
		scenario_code: '',
		spot_code: '',
		consumption_code: '',
		consumption_scale: '',
		solar_code: '',
		solar_scale: '',
		battery_code: '',
		scenario_preferred: false,
		solar_capacity_kw: 0,
		solar_production_yr_kwh: 0,
		inverter_max_charge_kw: 0,
		inverter_max_discharge_kw: 0,
		battery_initial_capacity_kwh: 0,
		battery_usable_capacity_kwh: 0,
		connection_import_capacity_kw: 0,
		connection_export_capacity_kw: 0,
	};
	isCreateModalOpen.value = true;
};

// Save edited scenario
const saveScenario = async () => {
	try {
		await useDirectus(
			updateItem('scenario', editingScenario.value.id, formData.value)
		);
		toast.add({
			title: 'Success',
			description: 'Scenario updated successfully',
			color: 'green',
		});
		isEditModalOpen.value = false;
		refresh();
	} catch (error: any) {
		toast.add({
			title: 'Error',
			description: error.message || 'Failed to update scenario',
			color: 'red',
		});
	}
};

// Create new scenario
const createScenario = async () => {
	try {
		await useDirectus(
			createItem('scenario', formData.value)
		);
		toast.add({
			title: 'Success',
			description: 'Scenario created successfully',
			color: 'green',
		});
		isCreateModalOpen.value = false;
		refresh();
	} catch (error: any) {
		toast.add({
			title: 'Error',
			description: error.message || 'Failed to create scenario',
			color: 'red',
		});
	}
};

// Delete scenario
const deleteScenario = async (scenario: any) => {
	if (!confirm(`Are you sure you want to delete scenario ${scenario.scenario_code}?`)) return;

	try {
		await useDirectus(deleteItem('scenario', scenario.id));
		toast.add({
			title: 'Success',
			description: 'Scenario deleted successfully',
			color: 'green',
		});
		refresh();
	} catch (error: any) {
		toast.add({
			title: 'Error',
			description: error.message || 'Failed to delete scenario',
			color: 'red',
		});
	}
};

// Export to CSV
const exportToCSV = () => {
	if (!scenarios.value.length) return;

	const exportColumns = columns.filter(c => c.key !== 'actions');
	const headers = exportColumns.map(col => col.label).join(',');
	const rows = scenarios.value.map(scenario =>
		exportColumns.map(col => {
			const value = scenario[col.key];
			return typeof value === 'string' && (value.includes(',') || value.includes('"'))
				? `"${value.replace(/"/g, '""')}"`
				: value;
		}).join(',')
	);

	const csv = [headers, ...rows].join('\n');
	const blob = new Blob([csv], { type: 'text/csv' });
	const url = URL.createObjectURL(blob);
	const link = document.createElement('a');
	link.href = url;
	link.download = `scenarios-${new Date().toISOString().split('T')[0]}.csv`;
	link.click();
	URL.revokeObjectURL(url);
};
</script>

<template>
	<div>
		<PortalPageHeader
			title="Scenarios"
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
					title: 'Scenarios',
				},
			]"
		>
			<template #actions>
				<UButton
					icon="i-heroicons-plus"
					color="primary"
					@click="openCreateModal"
				>
					Add Scenario
				</UButton>
				<UButton
					icon="i-heroicons-arrow-down-tray"
					color="white"
					@click="exportToCSV"
					:disabled="!scenarios.length"
				>
					Export CSV
				</UButton>
			</template>
		</PortalPageHeader>

		<UCard class="mt-6">
			<!-- Filters -->
				<template #header>
					<div class="flex items-center justify-between gap-4">
						<UInput
							v-model="search"
							icon="i-heroicons-magnifying-glass-20-solid"
							placeholder="Search scenarios..."
							class="w-full max-w-xs"
						/>
						<div class="text-sm text-gray-500">
							{{ totalItems }} {{ totalItems === 1 ? 'scenario' : 'scenarios' }}
					</div>
				</div>
			</template>

			<!-- Table -->
			<UTable
				:columns="columns"
				:rows="scenarios"
				@update:sort="handleSort"
			>
				<template #id-data="{ row }">
					<span class="font-mono text-sm">{{ row.id }}</span>
				</template>

				<template #scenario_code-data="{ row }">
					<span class="font-semibold">{{ row.scenario_code }}</span>
				</template>

				<template #scenario_preferred-data="{ row }">
					<UBadge :color="row.scenario_preferred ? 'green' : 'gray'" variant="soft">
						{{ row.scenario_preferred ? 'Yes' : 'No' }}
					</UBadge>
				</template>

				<template #solar_capacity_kw-data="{ row }">
					<span class="font-mono text-sm">{{ row.solar_capacity_kw }}</span>
				</template>

				<template #battery_usable_capacity_kwh-data="{ row }">
					<span class="font-mono text-sm">{{ row.battery_usable_capacity_kwh }}</span>
				</template>

				<template #actions-data="{ row }">
					<div class="flex gap-2">
						<UButton
							icon="i-heroicons-pencil"
							size="xs"
							color="primary"
							variant="soft"
							@click="openEditModal(row)"
						/>
						<UButton
							icon="i-heroicons-trash"
							size="xs"
							color="red"
							variant="soft"
							@click="deleteScenario(row)"
						/>
					</div>
				</template>
			</UTable>

			<!-- Pagination -->
			<template #footer>
				<div class="flex items-center justify-between">
					<div class="flex items-center gap-2">
						<span class="text-sm text-gray-500">Rows per page:</span>
						<USelect
							v-model="pageSize"
							:options="[10, 25, 50, 100]"
							class="w-20"
							@update:model-value="page = 1; refresh()"
						/>
					</div>

					<UPagination
						v-model="page"
						:page-count="pageSize"
						:total="totalItems"
						:max="7"
					/>
				</div>
			</template>
		</UCard>

		<!-- Edit/Create Modal -->
		<UModal v-model="isEditModalOpen" :ui="{ width: 'sm:max-w-4xl' }">
			<UCard>
				<template #header>
					<h3 class="text-lg font-semibold">Edit Scenario</h3>
				</template>

				<div class="space-y-6">
					<!-- Basic Info -->
					<div>
						<h4 class="text-sm font-semibold mb-3">Basic Information</h4>
						<div class="grid grid-cols-2 gap-4">
							<UFormGroup label="Scenario Code" required>
								<UInput v-model="formData.scenario_code" />
							</UFormGroup>

							<UFormGroup label="Site">
								<USelect
									v-model="formData.site_code"
									:options="siteOptions"
									placeholder="Select a site"
								/>
							</UFormGroup>

							<UFormGroup label="Spot Dataset" required>
								<USelect
									v-model="formData.spot_code"
									:options="spotOptions"
									placeholder="Select spot dataset"
								/>
							</UFormGroup>

							<UFormGroup label="Preferred">
								<UToggle v-model="formData.scenario_preferred" />
							</UFormGroup>
						</div>
					</div>

					<!-- Consumption -->
					<div>
						<h4 class="text-sm font-semibold mb-3">Consumption</h4>
						<div class="grid grid-cols-2 gap-4">
							<UFormGroup label="Consumption Dataset" required>
								<USelect
									v-model="formData.consumption_code"
									:options="consumptionOptions"
									placeholder="Select consumption dataset"
								/>
							</UFormGroup>

							<UFormGroup label="Consumption Scale" required>
								<UInput v-model="formData.consumption_scale" />
							</UFormGroup>
						</div>
					</div>

					<!-- Solar -->
					<div>
						<h4 class="text-sm font-semibold mb-3">Solar</h4>
						<div class="grid grid-cols-2 gap-4">
							<UFormGroup label="Solar Dataset" required>
								<USelect
									v-model="formData.solar_code"
									:options="solarOptions"
									placeholder="Select solar dataset"
								/>
							</UFormGroup>

							<UFormGroup label="Solar Scale" required>
								<UInput v-model="formData.solar_scale" />
							</UFormGroup>

							<UFormGroup label="Solar Capacity (kW)" required>
								<UInput v-model.number="formData.solar_capacity_kw" type="number" step="0.01" />
							</UFormGroup>

							<UFormGroup label="Solar Production (kWh/yr)" required>
								<UInput v-model.number="formData.solar_production_yr_kwh" type="number" step="0.01" />
							</UFormGroup>
						</div>
					</div>

					<!-- Battery -->
					<div>
						<h4 class="text-sm font-semibold mb-3">Battery</h4>
						<div class="grid grid-cols-2 gap-4">
							<UFormGroup label="Battery Dataset" required>
								<USelect
									v-model="formData.battery_code"
									:options="batteryOptions"
									placeholder="Select battery dataset"
								/>
							</UFormGroup>

							<UFormGroup label="Initial Capacity (kWh)" required>
								<UInput v-model.number="formData.battery_initial_capacity_kwh" type="number" step="0.01" />
							</UFormGroup>

							<UFormGroup label="Usable Capacity (kWh)" required>
								<UInput v-model.number="formData.battery_usable_capacity_kwh" type="number" step="0.01" />
							</UFormGroup>
						</div>
					</div>

					<!-- Inverter -->
					<div>
						<h4 class="text-sm font-semibold mb-3">Inverter</h4>
						<div class="grid grid-cols-2 gap-4">
							<UFormGroup label="Max Charge (kW)" required>
								<UInput v-model.number="formData.inverter_max_charge_kw" type="number" step="0.01" />
							</UFormGroup>

							<UFormGroup label="Max Discharge (kW)" required>
								<UInput v-model.number="formData.inverter_max_discharge_kw" type="number" step="0.01" />
							</UFormGroup>
						</div>
					</div>

					<!-- Connection -->
					<div>
						<h4 class="text-sm font-semibold mb-3">Grid Connection</h4>
						<div class="grid grid-cols-2 gap-4">
							<UFormGroup label="Import Capacity (kW)" required>
								<UInput v-model.number="formData.connection_import_capacity_kw" type="number" step="0.01" />
							</UFormGroup>

							<UFormGroup label="Export Capacity (kW)" required>
								<UInput v-model.number="formData.connection_export_capacity_kw" type="number" step="0.01" />
							</UFormGroup>
						</div>
					</div>
				</div>

				<template #footer>
					<div class="flex justify-end gap-2">
						<UButton color="gray" variant="ghost" @click="isEditModalOpen = false">
							Cancel
						</UButton>
						<UButton color="primary" @click="saveScenario">
							Save Changes
						</UButton>
					</div>
				</template>
			</UCard>
		</UModal>

		<!-- Create Modal -->
		<UModal v-model="isCreateModalOpen" :ui="{ width: 'sm:max-w-4xl' }">
			<UCard>
				<template #header>
					<h3 class="text-lg font-semibold">Add New Scenario</h3>
				</template>

				<div class="space-y-6">
					<!-- Basic Info -->
					<div>
						<h4 class="text-sm font-semibold mb-3">Basic Information</h4>
						<div class="grid grid-cols-2 gap-4">
							<UFormGroup label="Scenario Code" required>
								<UInput v-model="formData.scenario_code" />
							</UFormGroup>

							<UFormGroup label="Site">
								<USelect
									v-model="formData.site_code"
									:options="siteOptions"
									placeholder="Select a site"
								/>
							</UFormGroup>

							<UFormGroup label="Spot Dataset" required>
								<USelect
									v-model="formData.spot_code"
									:options="spotOptions"
									placeholder="Select spot dataset"
								/>
							</UFormGroup>

							<UFormGroup label="Preferred">
								<UToggle v-model="formData.scenario_preferred" />
							</UFormGroup>
						</div>
					</div>

					<!-- Consumption -->
					<div>
						<h4 class="text-sm font-semibold mb-3">Consumption</h4>
						<div class="grid grid-cols-2 gap-4">
							<UFormGroup label="Consumption Dataset" required>
								<USelect
									v-model="formData.consumption_code"
									:options="consumptionOptions"
									placeholder="Select consumption dataset"
								/>
							</UFormGroup>

							<UFormGroup label="Consumption Scale" required>
								<UInput v-model="formData.consumption_scale" />
							</UFormGroup>
						</div>
					</div>

					<!-- Solar -->
					<div>
						<h4 class="text-sm font-semibold mb-3">Solar</h4>
						<div class="grid grid-cols-2 gap-4">
							<UFormGroup label="Solar Dataset" required>
								<USelect
									v-model="formData.solar_code"
									:options="solarOptions"
									placeholder="Select solar dataset"
								/>
							</UFormGroup>

							<UFormGroup label="Solar Scale" required>
								<UInput v-model="formData.solar_scale" />
							</UFormGroup>

							<UFormGroup label="Solar Capacity (kW)" required>
								<UInput v-model.number="formData.solar_capacity_kw" type="number" step="0.01" />
							</UFormGroup>

							<UFormGroup label="Solar Production (kWh/yr)" required>
								<UInput v-model.number="formData.solar_production_yr_kwh" type="number" step="0.01" />
							</UFormGroup>
						</div>
					</div>

					<!-- Battery -->
					<div>
						<h4 class="text-sm font-semibold mb-3">Battery</h4>
						<div class="grid grid-cols-2 gap-4">
							<UFormGroup label="Battery Dataset" required>
								<USelect
									v-model="formData.battery_code"
									:options="batteryOptions"
									placeholder="Select battery dataset"
								/>
							</UFormGroup>

							<UFormGroup label="Initial Capacity (kWh)" required>
								<UInput v-model.number="formData.battery_initial_capacity_kwh" type="number" step="0.01" />
							</UFormGroup>

							<UFormGroup label="Usable Capacity (kWh)" required>
								<UInput v-model.number="formData.battery_usable_capacity_kwh" type="number" step="0.01" />
							</UFormGroup>
						</div>
					</div>

					<!-- Inverter -->
					<div>
						<h4 class="text-sm font-semibold mb-3">Inverter</h4>
						<div class="grid grid-cols-2 gap-4">
							<UFormGroup label="Max Charge (kW)" required>
								<UInput v-model.number="formData.inverter_max_charge_kw" type="number" step="0.01" />
							</UFormGroup>

							<UFormGroup label="Max Discharge (kW)" required>
								<UInput v-model.number="formData.inverter_max_discharge_kw" type="number" step="0.01" />
							</UFormGroup>
						</div>
					</div>

					<!-- Connection -->
					<div>
						<h4 class="text-sm font-semibold mb-3">Grid Connection</h4>
						<div class="grid grid-cols-2 gap-4">
							<UFormGroup label="Import Capacity (kW)" required>
								<UInput v-model.number="formData.connection_import_capacity_kw" type="number" step="0.01" />
							</UFormGroup>

							<UFormGroup label="Export Capacity (kW)" required>
								<UInput v-model.number="formData.connection_export_capacity_kw" type="number" step="0.01" />
							</UFormGroup>
						</div>
					</div>
				</div>

				<template #footer>
					<div class="flex justify-end gap-2">
						<UButton color="gray" variant="ghost" @click="isCreateModalOpen = false">
							Cancel
						</UButton>
						<UButton color="primary" @click="createScenario">
							Create Scenario
						</UButton>
					</div>
				</template>
			</UCard>
		</UModal>
	</div>
</template>
