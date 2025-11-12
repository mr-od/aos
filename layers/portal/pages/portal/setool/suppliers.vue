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
const editingSupplier = ref<any>(null);
const formData = ref({
	company_id: null,
	supplier_type: '',
	representative_name: '',
	representative_email: '',
	representative_phone: '',
});

// Fetch suppliers with pagination and sorting
const { data: suppliersData, refresh } = await useAsyncData(
	`${path}-${page.value}-${pageSize.value}-${sortBy.value.column}-${sortBy.value.direction}`,
	async () => {
		const query: any = {
			fields: ['*', 'company_id.id', 'company_id.name', 'company_id.email', 'company_id.phone', 'company_id.location'],
			limit: pageSize.value,
			offset: (page.value - 1) * pageSize.value,
			sort: [`${sortBy.value.direction === 'desc' ? '-' : ''}${sortBy.value.column}`],
		};

		if (search.value) {
			query.search = search.value;
		}

		const result = await useDirectus(readItems('supplier', query));

		// Get total count
		const countQuery: any = {
			aggregate: { count: '*' },
		};

		if (search.value) {
			countQuery.search = search.value;
		}

		const count = await useDirectus(readItems('supplier', countQuery));

		return {
			items: result || [],
			total: Number(count?.[0]?.count || 0),
		};
	}
);

const suppliers = computed(() => suppliersData.value?.items || []);
const totalItems = computed(() => suppliersData.value?.total || 0);
const totalPages = computed(() => Math.ceil(totalItems.value / pageSize.value));

// Table columns
const columns = [
	{
		key: 'id',
		label: 'ID',
		sortable: true,
	},
	{
		key: 'company_id',
		label: 'Company Name',
		sortable: true,
	},
	{
		key: 'supplier_type',
		label: 'Type',
		sortable: true,
	},
	{
		key: 'representative_name',
		label: 'Representative',
		sortable: true,
	},
	{
		key: 'representative_email',
		label: 'Email',
		sortable: true,
	},
	{
		key: 'representative_phone',
		label: 'Phone',
		sortable: true,
	},
	{
		key: 'actions',
		label: 'Actions',
	},
];

// Fetch companies for dropdown
const { data: companies } = await useAsyncData('companies', () =>
	useDirectus(readItems('company', { fields: ['id', 'name'], limit: -1 }))
);

const companyOptions = computed(() =>
	(companies.value || []).map(c => ({ value: c.id, label: c.name }))
);

// Supplier type options
const supplierTypeOptions = [
	{ value: 'battery', label: 'Battery' },
	{ value: 'solar', label: 'Solar' },
	{ value: 'both', label: 'Battery & Solar' },
	{ value: 'other', label: 'Other' },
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
const openEditModal = (supplier: any) => {
	editingSupplier.value = supplier;
	formData.value = {
		company_id: supplier.company_id?.id || supplier.company_id,
		supplier_type: supplier.supplier_type || '',
		representative_name: supplier.representative_name || '',
		representative_email: supplier.representative_email || '',
		representative_phone: supplier.representative_phone || '',
	};
	isEditModalOpen.value = true;
};

// Open create modal
const openCreateModal = () => {
	formData.value = {
		company_id: null,
		supplier_type: '',
		representative_name: '',
		representative_email: '',
		representative_phone: '',
	};
	isCreateModalOpen.value = true;
};

// Save edited supplier
const saveSupplier = async () => {
	try {
		await useDirectus(
			updateItem('supplier', editingSupplier.value.id, formData.value)
		);
		toast.add({
			title: 'Success',
			description: 'Supplier updated successfully',
			color: 'green',
		});
		isEditModalOpen.value = false;
		refresh();
	} catch (error: any) {
		toast.add({
			title: 'Error',
			description: error.message || 'Failed to update supplier',
			color: 'red',
		});
	}
};

// Create new supplier
const createSupplier = async () => {
	try {
		await useDirectus(
			createItem('supplier', formData.value)
		);
		toast.add({
			title: 'Success',
			description: 'Supplier created successfully',
			color: 'green',
		});
		isCreateModalOpen.value = false;
		refresh();
	} catch (error: any) {
		toast.add({
			title: 'Error',
			description: error.message || 'Failed to create supplier',
			color: 'red',
		});
	}
};

// Delete supplier
const deleteSupplier = async (supplier: any) => {
	const companyName = supplier.company_id?.name || 'this supplier';
	if (!confirm(`Are you sure you want to delete ${companyName}?`)) return;

	try {
		await useDirectus(deleteItem('supplier', supplier.id));
		toast.add({
			title: 'Success',
			description: 'Supplier deleted successfully',
			color: 'green',
		});
		refresh();
	} catch (error: any) {
		toast.add({
			title: 'Error',
			description: error.message || 'Failed to delete supplier',
			color: 'red',
		});
	}
};

// Export to CSV
const exportToCSV = () => {
	if (!suppliers.value.length) return;

	const exportColumns = columns.filter(c => c.key !== 'actions');
	const headers = exportColumns.map(col => col.label).join(',');
	const rows = suppliers.value.map(supplier =>
		exportColumns.map(col => {
			const value = supplier[col.key];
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
	link.download = `suppliers-${new Date().toISOString().split('T')[0]}.csv`;
	link.click();
	URL.revokeObjectURL(url);
};
</script>

<template>
	<div>
		<PortalPageHeader
			title="Suppliers"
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
					title: 'Suppliers',
				},
			]"
		>
			<template #actions>
				<UButton
					icon="i-heroicons-plus"
					color="primary"
					@click="openCreateModal"
				>
					Add Supplier
				</UButton>
				<UButton
					icon="i-heroicons-arrow-down-tray"
					color="white"
					@click="exportToCSV"
					:disabled="!suppliers.length"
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
							placeholder="Search suppliers..."
							class="w-full max-w-xs"
						/>
						<div class="text-sm text-gray-500">
							{{ totalItems }} {{ totalItems === 1 ? 'supplier' : 'suppliers' }}
					</div>
				</div>
			</template>

			<!-- Table -->
			<UTable
				:columns="columns"
				:rows="suppliers"
				@update:sort="handleSort"
			>
				<template #id-data="{ row }">
					<span class="font-mono text-sm">{{ row.id }}</span>
				</template>

				<template #company_id-data="{ row }">
					<span class="font-semibold">{{ row.company_id?.name || row.company_id }}</span>
				</template>

				<template #supplier_type-data="{ row }">
					<UBadge v-if="row.supplier_type" variant="soft">
						{{ row.supplier_type }}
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
							@click="deleteSupplier(row)"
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

		<!-- Edit Modal -->
		<UModal v-model="isEditModalOpen" :ui="{ width: 'sm:max-w-2xl' }">
			<UCard>
				<template #header>
					<h3 class="text-lg font-semibold">Edit Supplier</h3>
				</template>

				<div class="space-y-4">
					<div class="grid grid-cols-2 gap-4">
						<UFormGroup label="Company" required class="col-span-2">
							<USelect
								v-model="formData.company_id"
								:options="companyOptions"
								placeholder="Select company"
							/>
						</UFormGroup>

						<UFormGroup label="Supplier Type">
							<USelect
								v-model="formData.supplier_type"
								:options="supplierTypeOptions"
								placeholder="Select type"
							/>
						</UFormGroup>

						<UFormGroup label="Representative Name">
							<UInput v-model="formData.representative_name" />
						</UFormGroup>

						<UFormGroup label="Representative Email">
							<UInput v-model="formData.representative_email" type="email" />
						</UFormGroup>

						<UFormGroup label="Representative Phone">
							<UInput v-model="formData.representative_phone" type="tel" />
						</UFormGroup>
					</div>
				</div>

				<template #footer>
					<div class="flex justify-end gap-2">
						<UButton color="gray" variant="ghost" @click="isEditModalOpen = false">
							Cancel
						</UButton>
						<UButton color="primary" @click="saveSupplier">
							Save Changes
						</UButton>
					</div>
				</template>
			</UCard>
		</UModal>

		<!-- Create Modal -->
		<UModal v-model="isCreateModalOpen" :ui="{ width: 'sm:max-w-2xl' }">
			<UCard>
				<template #header>
					<h3 class="text-lg font-semibold">Add New Supplier</h3>
				</template>

				<div class="space-y-4">
					<div class="grid grid-cols-2 gap-4">
						<UFormGroup label="Company" required class="col-span-2">
							<USelect
								v-model="formData.company_id"
								:options="companyOptions"
								placeholder="Select company"
							/>
						</UFormGroup>

						<UFormGroup label="Supplier Type">
							<USelect
								v-model="formData.supplier_type"
								:options="supplierTypeOptions"
								placeholder="Select type"
							/>
						</UFormGroup>

						<UFormGroup label="Representative Name">
							<UInput v-model="formData.representative_name" />
						</UFormGroup>

						<UFormGroup label="Representative Email">
							<UInput v-model="formData.representative_email" type="email" />
						</UFormGroup>

						<UFormGroup label="Representative Phone">
							<UInput v-model="formData.representative_phone" type="tel" />
						</UFormGroup>
					</div>
				</div>

				<template #footer>
					<div class="flex justify-end gap-2">
						<UButton color="gray" variant="ghost" @click="isCreateModalOpen = false">
							Cancel
						</UButton>
						<UButton color="primary" @click="createSupplier">
							Create Supplier
						</UButton>
					</div>
				</template>
			</UCard>
		</UModal>
	</div>
</template>
