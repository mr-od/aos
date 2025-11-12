<script setup lang="ts">
import { readItems, updateItem, createItem, deleteItem, readMe } from '@directus/sdk';

definePageMeta({
	middleware: 'auth',
});

const { path } = useRoute();
const toast = useToast();
const { user } = useDirectusAuth();

// Fetch current user with all fields including company
const { data: currentUser } = await useAsyncData('currentUserSolar', async () => {
	const me = await useDirectus(readMe({ fields: ['*', 'company', 'role.name'] }));
	console.log('Solar Quotes - Current user from readMe:', me);
	console.log('Solar Quotes - Company field specifically:', me?.company);
	return me;
});

// Fetch the supplier that matches current user's company
const { data: userSupplier } = await useAsyncData('userSupplierSolar', async () => {
	const company = currentUser.value?.company;
	console.log('Solar Quotes - User company:', company);

	if (!company) {
		console.log('Solar Quotes - No company field found on user');
		return null;
	}

	console.log('Solar Quotes - Looking up supplier with company_id:', company);
	const result = await useDirectus(
		readItems('supplier', {
			filter: { company_id: { _eq: company } },
			fields: ['id', 'company_id', 'company_id.id', 'company_id.name'],
			limit: 1
		})
	);
	console.log('Solar Quotes - Supplier lookup result:', result);
	return result?.[0] || null;
});

// Check if user is admin using the fetched user data
const isAdmin = computed(() => {
	const roleName = currentUser.value?.role?.name;
	const adminCheck = roleName === 'Administrator';
	console.log('Solar Quotes - isAdmin check:', { roleName, adminCheck });
	return adminCheck;
});

// For non-admin users, hide the supplier field and track supplier ID
const currentUserSupplier = computed(() => userSupplier.value?.id);
const isSupplierUser = computed(() => !isAdmin.value);

// State
const search = ref('');
const page = ref(1);
const pageSize = ref(10);
const sortBy = ref<{ column: string; direction: 'asc' | 'desc' }>({ column: 'id', direction: 'asc' });
const isEditModalOpen = ref(false);
const isCreateModalOpen = ref(false);
const editingQuote = ref<any>(null);
const formData = ref({
	scenario_id: null,
	supplier_id: null,
	site_id: null,
	kwp_solar_panels: 0,
	kwh_annual_production: 0,
	solar_equipment_price: 0,
	solar_installation_price: 0,
	solar_inverter_price: 0,
	solar_inverter_rating: 0,
	contingency: 0,
	pricing_status: '',
	quote_ref: '',
	notes: '',
});

// Fetch reference data for dropdowns
const { data: scenarios } = await useAsyncData('scenarios', () =>
	useDirectus(readItems('scenario', { fields: ['id', 'scenario_code'], limit: -1 }))
);

const { data: suppliers } = await useAsyncData('suppliers', () =>
	useDirectus(readItems('supplier', { fields: ['id', 'company_id.id', 'company_id.name'], limit: -1 }))
);

const { data: sites } = await useAsyncData('sites', () =>
	useDirectus(readItems('site', { fields: ['id', 'site_code', 'site_name'], limit: -1 }))
);

// Convert to select options
const scenarioOptions = computed(() =>
	(scenarios.value || []).map(s => ({ value: s.id, label: s.scenario_code }))
);

const supplierOptions = computed(() =>
	(suppliers.value || []).map(s => ({ value: s.id, label: s.company_id?.name || s.company_id }))
);

const siteOptions = computed(() =>
	(sites.value || []).map(s => ({ value: s.id, label: `${s.site_code} - ${s.site_name}` }))
);

const pricingStatusOptions = [
	{ value: 'draft', label: 'Draft' },
	{ value: 'pending', label: 'Pending' },
	{ value: 'approved', label: 'Approved' },
	{ value: 'rejected', label: 'Rejected' },
];

// Fetch solar quotes with pagination and sorting
const { data: quotesData, refresh } = await useAsyncData(
	`${path}-${page.value}-${pageSize.value}-${sortBy.value.column}-${sortBy.value.direction}`,
	async () => {
		const query: any = {
			fields: ['*', 'scenario_id.id', 'scenario_id.scenario_code', 'supplier_id.id', 'supplier_id.company_id.id', 'supplier_id.company_id.name', 'site_id.id', 'site_id.site_code'],
			limit: pageSize.value,
			offset: (page.value - 1) * pageSize.value,
			sort: [`${sortBy.value.direction === 'desc' ? '-' : ''}${sortBy.value.column}`],
		};

		if (search.value) {
			query.search = search.value;
		}

		const result = await useDirectus(readItems('solar_quote', query));

		// Get total count
		const countQuery: any = {
			aggregate: { count: '*' },
		};

		if (search.value) {
			countQuery.search = search.value;
		}

		const count = await useDirectus(readItems('solar_quote', countQuery));

		return {
			items: result || [],
			total: Number(count?.[0]?.count || 0),
		};
	}
);

const quotes = computed(() => quotesData.value?.items || []);
const totalItems = computed(() => quotesData.value?.total || 0);
const totalPages = computed(() => Math.ceil(totalItems.value / pageSize.value));

// Table columns
const columns = [
	{
		key: 'id',
		label: 'ID',
		sortable: true,
	},
	{
		key: 'quote_ref',
		label: 'Quote Ref',
		sortable: true,
	},
	{
		key: 'scenario_id',
		label: 'Scenario',
		sortable: true,
	},
	{
		key: 'supplier_id',
		label: 'Supplier',
		sortable: true,
	},
	{
		key: 'kwp_solar_panels',
		label: 'Capacity (kWp)',
		sortable: true,
	},
	{
		key: 'solar_equipment_price',
		label: 'Equipment Price',
		sortable: true,
	},
	{
		key: 'pricing_status',
		label: 'Status',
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
const openEditModal = (quote: any) => {
	editingQuote.value = quote;
	formData.value = {
		scenario_id: quote.scenario_id?.id || quote.scenario_id,
		supplier_id: quote.supplier_id?.id || quote.supplier_id,
		site_id: quote.site_id?.id || quote.site_id,
		kwp_solar_panels: quote.kwp_solar_panels || 0,
		kwh_annual_production: quote.kwh_annual_production || 0,
		solar_equipment_price: quote.solar_equipment_price || 0,
		solar_installation_price: quote.solar_installation_price || 0,
		solar_inverter_price: quote.solar_inverter_price || 0,
		solar_inverter_rating: quote.solar_inverter_rating || 0,
		contingency: quote.contingency || 0,
		pricing_status: quote.pricing_status || '',
		quote_ref: quote.quote_ref || '',
		notes: quote.notes || '',
	};
	isEditModalOpen.value = true;
};

// Open create modal
const openCreateModal = () => {
	formData.value = {
		scenario_id: null,
		supplier_id: currentUserSupplier.value || null, // Auto-fill for non-admin users
		site_id: null,
		kwp_solar_panels: 0,
		kwh_annual_production: 0,
		solar_equipment_price: 0,
		solar_installation_price: 0,
		solar_inverter_price: 0,
		solar_inverter_rating: 0,
		contingency: 0,
		pricing_status: '',
		quote_ref: '',
		notes: '',
	};
	isCreateModalOpen.value = true;
};

// Save edited quote
const saveQuote = async () => {
	try {
		await useDirectus(
			updateItem('solar_quote', editingQuote.value.id, formData.value)
		);
		toast.add({
			title: 'Success',
			description: 'Solar quote updated successfully',
			color: 'green',
		});
		isEditModalOpen.value = false;
		refresh();
	} catch (error: any) {
		toast.add({
			title: 'Error',
			description: error.message || 'Failed to update solar quote',
			color: 'red',
		});
	}
};

// Create new quote
const createQuote = async () => {
	try {
		// For non-admin users, supplier_id is required but hidden
		// We need to get it from their profile or show an error
		if (isSupplierUser.value && !formData.value.supplier_id) {
			toast.add({
				title: 'Error',
				description: 'Your user account is not linked to a supplier. Please contact the administrator.',
				color: 'red',
			});
			return;
		}

		await useDirectus(
			createItem('solar_quote', formData.value)
		);
		toast.add({
			title: 'Success',
			description: 'Solar quote created successfully',
			color: 'green',
		});
		isCreateModalOpen.value = false;
		refresh();
	} catch (error: any) {
		toast.add({
			title: 'Error',
			description: error.message || 'Failed to create solar quote',
			color: 'red',
		});
	}
};

// Delete quote
const deleteQuote = async (quote: any) => {
	if (!confirm(`Are you sure you want to delete this solar quote?`)) return;

	try {
		await useDirectus(deleteItem('solar_quote', quote.id));
		toast.add({
			title: 'Success',
			description: 'Solar quote deleted successfully',
			color: 'green',
		});
		refresh();
	} catch (error: any) {
		toast.add({
			title: 'Error',
			description: error.message || 'Failed to delete solar quote',
			color: 'red',
		});
	}
};

// Export to CSV
const exportToCSV = () => {
	if (!quotes.value.length) return;

	const exportColumns = columns.filter(c => c.key !== 'actions');
	const headers = exportColumns.map(col => col.label).join(',');
	const rows = quotes.value.map(quote =>
		exportColumns.map(col => {
			let value = quote[col.key];
			if (col.key === 'scenario_id') value = quote.scenario_id?.scenario_code || '';
			if (col.key === 'supplier_id') value = quote.supplier_id?.company_id?.name || '';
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
	link.download = `solar-quotes-${new Date().toISOString().split('T')[0]}.csv`;
	link.click();
	URL.revokeObjectURL(url);
};
</script>

<template>
	<div>
		<PortalPageHeader
			title="Solar Quotes"
			:breadcrumbs="[
				{
					title: 'Portal',
					href: '/portal',
				},
				{
					title: 'Solar Quotes',
				},
			]"
		>
			<template #actions>
				<UButton
					icon="i-heroicons-plus"
					color="primary"
					@click="openCreateModal"
				>
					Add Solar Quote
				</UButton>
				<UButton
					icon="i-heroicons-arrow-down-tray"
					color="white"
					@click="exportToCSV"
					:disabled="!quotes.length"
				>
					Export CSV
				</UButton>
			</template>
		</PortalPageHeader>

		<!-- Warning banner for non-admin users without supplier link -->
		<UAlert
			v-if="isSupplierUser && !currentUserSupplier"
			icon="i-heroicons-exclamation-triangle"
			color="amber"
			variant="soft"
			title="Account Not Linked to Supplier"
			class="mt-6"
		>
			<template #description>
				<div class="space-y-1">
					<p>Your user account is not linked to a supplier. You will not be able to create quotes until an administrator links your account.</p>
					<p v-if="currentUser?.company" class="text-sm">
						Your company field is set to: <strong class="font-mono">{{ currentUser.company }}</strong>
					</p>
					<p v-else class="text-sm">
						Your company field is <strong>not set</strong>. An administrator needs to set this field to match a supplier company name.
					</p>
					<p class="text-sm">Please contact the administrator to resolve this issue.</p>
				</div>
			</template>
		</UAlert>

		<UCard class="mt-6">
			<!-- Filters -->
				<template #header>
					<div class="flex items-center justify-between gap-4">
						<UInput
							v-model="search"
							placeholder="Search solar quotes..."
							class="w-full max-w-xs"
						/>
						<div class="text-sm text-gray-500">
							{{ totalItems }} {{ totalItems === 1 ? 'quote' : 'quotes' }}
					</div>
				</div>
			</template>

			<!-- Table -->
			<UTable
				:columns="columns"
				:rows="quotes"
				@update:sort="handleSort"
			>
				<template #id-data="{ row }">
					<span class="font-mono text-sm">{{ row.id }}</span>
				</template>

				<template #scenario_id-data="{ row }">
					<span class="font-semibold">{{ row.scenario_id?.scenario_code || row.scenario_id }}</span>
				</template>

				<template #supplier_id-data="{ row }">
					<span>{{ row.supplier_id?.company_id?.name || row.supplier_id }}</span>
				</template>

				<template #kwp_solar_panels-data="{ row }">
					<span class="font-mono text-sm">{{ row.kwp_solar_panels }}</span>
				</template>

				<template #solar_equipment_price-data="{ row }">
					<span class="font-mono text-sm">${{ Number(row.solar_equipment_price || 0).toLocaleString() }}</span>
				</template>

				<template #pricing_status-data="{ row }">
					<UBadge
						v-if="row.pricing_status"
						:color="row.pricing_status === 'approved' ? 'green' : row.pricing_status === 'rejected' ? 'red' : 'gray'"
						variant="soft"
					>
						{{ row.pricing_status }}
					</UBadge>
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
							@click="deleteQuote(row)"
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
							class="w-20 [&_.iconify]:!hidden"
							@update:model-value="page = 1; refresh()"
						/>
					</div>

					<UPagination
						v-model="page"
						:page-count="pageSize"
						:total="totalItems"
						:max="7"
						class="[&_.iconify]:!hidden"
					/>
				</div>
			</template>
		</UCard>

		<!-- Edit Modal -->
		<UModal v-model="isEditModalOpen" :ui="{ width: 'sm:max-w-4xl' }">
			<UCard>
				<template #header>
					<h3 class="text-lg font-semibold">Edit Solar Quote</h3>
				</template>

				<div class="space-y-6">
					<!-- Basic Info -->
					<div>
						<h4 class="text-sm font-semibold mb-3">Basic Information</h4>
						<div class="grid grid-cols-3 gap-4">
							<UFormGroup label="Scenario" required>
								<USelect
									v-model="formData.scenario_id"
									:options="scenarioOptions"
									placeholder="Select scenario"
								/>
							</UFormGroup>

							<UFormGroup label="Supplier" required>
								<USelect
									v-model="formData.supplier_id"
									:options="supplierOptions"
									placeholder="Select supplier"
									:disabled="isSupplierUser"
								/>
							</UFormGroup>

							<UFormGroup label="Site">
								<USelect
									v-model="formData.site_id"
									:options="siteOptions"
									placeholder="Select site"
								/>
							</UFormGroup>

							<UFormGroup label="Quote Reference">
								<UInput v-model="formData.quote_ref" />
							</UFormGroup>

							<UFormGroup label="Pricing Status">
								<USelect
									v-model="formData.pricing_status"
									:options="pricingStatusOptions"
									placeholder="Select status"
								/>
							</UFormGroup>
						</div>
					</div>

					<!-- Solar Specs -->
					<div>
						<h4 class="text-sm font-semibold mb-3">Solar Specifications</h4>
						<div class="grid grid-cols-3 gap-4">
							<UFormGroup label="Solar Panels Capacity (kWp)">
								<UInput v-model.number="formData.kwp_solar_panels" type="number" step="0.01" />
							</UFormGroup>

							<UFormGroup label="Annual Production (kWh)">
								<UInput v-model.number="formData.kwh_annual_production" type="number" step="0.01" />
							</UFormGroup>

							<UFormGroup label="Inverter Rating (kW)">
								<UInput v-model.number="formData.solar_inverter_rating" type="number" step="0.01" />
							</UFormGroup>
						</div>
					</div>

					<!-- Pricing -->
					<div>
						<h4 class="text-sm font-semibold mb-3">Pricing</h4>
						<div class="grid grid-cols-3 gap-4">
							<UFormGroup label="Equipment Price">
								<UInput v-model.number="formData.solar_equipment_price" type="number" step="0.01" />
							</UFormGroup>

							<UFormGroup label="Installation Price">
								<UInput v-model.number="formData.solar_installation_price" type="number" step="0.01" />
							</UFormGroup>

							<UFormGroup label="Inverter Price">
								<UInput v-model.number="formData.solar_inverter_price" type="number" step="0.01" />
							</UFormGroup>

							<UFormGroup label="Contingency">
								<UInput v-model.number="formData.contingency" type="number" step="0.01" />
							</UFormGroup>
						</div>
					</div>

					<!-- Notes -->
					<div>
						<UFormGroup label="Notes">
							<UTextarea v-model="formData.notes" :rows="3" />
						</UFormGroup>
					</div>
				</div>

				<template #footer>
					<div class="flex justify-end gap-2">
						<UButton color="gray" variant="ghost" @click="isEditModalOpen = false">
							Cancel
						</UButton>
						<UButton color="primary" @click="saveQuote">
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
					<h3 class="text-lg font-semibold">Add New Solar Quote</h3>
				</template>

				<div class="space-y-6">
					<!-- Basic Info -->
					<div>
						<h4 class="text-sm font-semibold mb-3">Basic Information</h4>
						<div class="grid grid-cols-3 gap-4">
							<UFormGroup label="Scenario" required>
								<USelect
									v-model="formData.scenario_id"
									:options="scenarioOptions"
									placeholder="Select scenario"
								/>
							</UFormGroup>

							<UFormGroup label="Supplier" required>
								<USelect
									v-model="formData.supplier_id"
									:options="supplierOptions"
									placeholder="Select supplier"
									:disabled="isSupplierUser"
								/>
							</UFormGroup>

							<UFormGroup label="Site">
								<USelect
									v-model="formData.site_id"
									:options="siteOptions"
									placeholder="Select site"
								/>
							</UFormGroup>

							<UFormGroup label="Quote Reference">
								<UInput v-model="formData.quote_ref" />
							</UFormGroup>

							<UFormGroup label="Pricing Status">
								<USelect
									v-model="formData.pricing_status"
									:options="pricingStatusOptions"
									placeholder="Select status"
								/>
							</UFormGroup>
						</div>
					</div>

					<!-- Solar Specs -->
					<div>
						<h4 class="text-sm font-semibold mb-3">Solar Specifications</h4>
						<div class="grid grid-cols-3 gap-4">
							<UFormGroup label="Solar Panels Capacity (kWp)">
								<UInput v-model.number="formData.kwp_solar_panels" type="number" step="0.01" />
							</UFormGroup>

							<UFormGroup label="Annual Production (kWh)">
								<UInput v-model.number="formData.kwh_annual_production" type="number" step="0.01" />
							</UFormGroup>

							<UFormGroup label="Inverter Rating (kW)">
								<UInput v-model.number="formData.solar_inverter_rating" type="number" step="0.01" />
							</UFormGroup>
						</div>
					</div>

					<!-- Pricing -->
					<div>
						<h4 class="text-sm font-semibold mb-3">Pricing</h4>
						<div class="grid grid-cols-3 gap-4">
							<UFormGroup label="Equipment Price">
								<UInput v-model.number="formData.solar_equipment_price" type="number" step="0.01" />
							</UFormGroup>

							<UFormGroup label="Installation Price">
								<UInput v-model.number="formData.solar_installation_price" type="number" step="0.01" />
							</UFormGroup>

							<UFormGroup label="Inverter Price">
								<UInput v-model.number="formData.solar_inverter_price" type="number" step="0.01" />
							</UFormGroup>

							<UFormGroup label="Contingency">
								<UInput v-model.number="formData.contingency" type="number" step="0.01" />
							</UFormGroup>
						</div>
					</div>

					<!-- Notes -->
					<div>
						<UFormGroup label="Notes">
							<UTextarea v-model="formData.notes" :rows="3" />
						</UFormGroup>
					</div>
				</div>

				<template #footer>
					<div class="flex justify-end gap-2">
						<UButton color="gray" variant="ghost" @click="isCreateModalOpen = false">
							Cancel
						</UButton>
						<UButton color="primary" @click="createQuote">
							Create Solar Quote
						</UButton>
					</div>
				</template>
			</UCard>
		</UModal>
	</div>
</template>
