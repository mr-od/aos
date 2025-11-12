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
const editingSite = ref<any>(null);
const formData = ref({
	site_code: '',
	site_name: '',
	site_address: '',
});

// Fetch sites with pagination and sorting
const { data: sitesData, refresh } = await useAsyncData(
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

		const result = await useDirectus(readItems('site', query));

		// Get total count
		const countQuery: any = {
			aggregate: { count: '*' },
		};

		if (search.value) {
			countQuery.search = search.value;
		}

		const count = await useDirectus(readItems('site', countQuery));

		return {
			items: result || [],
			total: Number(count?.[0]?.count || 0),
		};
	}
);

const sites = computed(() => sitesData.value?.items || []);
const totalItems = computed(() => sitesData.value?.total || 0);
const totalPages = computed(() => Math.ceil(totalItems.value / pageSize.value));

// Table columns
const columns = [
	{
		key: 'id',
		label: 'ID',
		sortable: true,
	},
	{
		key: 'site_code',
		label: 'Site Code',
		sortable: true,
	},
	{
		key: 'site_name',
		label: 'Site Name',
		sortable: true,
	},
	{
		key: 'site_address',
		label: 'Site Address',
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
const openEditModal = (site: any) => {
	editingSite.value = site;
	formData.value = {
		site_code: site.site_code,
		site_name: site.site_name,
		site_address: site.site_address,
	};
	isEditModalOpen.value = true;
};

// Open create modal
const openCreateModal = () => {
	formData.value = {
		site_code: '',
		site_name: '',
		site_address: '',
	};
	isCreateModalOpen.value = true;
};

// Save edited site
const saveSite = async () => {
	try {
		await useDirectus(
			updateItem('site', editingSite.value.id, formData.value)
		);
		toast.add({
			title: 'Success',
			description: 'Site updated successfully',
			color: 'green',
		});
		isEditModalOpen.value = false;
		refresh();
	} catch (error: any) {
		toast.add({
			title: 'Error',
			description: error.message || 'Failed to update site',
			color: 'red',
		});
	}
};

// Create new site
const createSite = async () => {
	try {
		await useDirectus(
			createItem('site', formData.value)
		);
		toast.add({
			title: 'Success',
			description: 'Site created successfully',
			color: 'green',
		});
		isCreateModalOpen.value = false;
		refresh();
	} catch (error: any) {
		toast.add({
			title: 'Error',
			description: error.message || 'Failed to create site',
			color: 'red',
		});
	}
};

// Delete site
const deleteSite = async (site: any) => {
	if (!confirm(`Are you sure you want to delete ${site.site_name}?`)) return;

	try {
		await useDirectus(deleteItem('site', site.id));
		toast.add({
			title: 'Success',
			description: 'Site deleted successfully',
			color: 'green',
		});
		refresh();
	} catch (error: any) {
		toast.add({
			title: 'Error',
			description: error.message || 'Failed to delete site',
			color: 'red',
		});
	}
};

// Export to CSV
const exportToCSV = () => {
	if (!sites.value.length) return;

	const headers = columns.filter(c => c.key !== 'actions').map(col => col.label).join(',');
	const rows = sites.value.map(site =>
		columns.filter(c => c.key !== 'actions').map(col => {
			const value = site[col.key];
			// Escape commas and quotes in CSV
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
	link.download = `sites-${new Date().toISOString().split('T')[0]}.csv`;
	link.click();
	URL.revokeObjectURL(url);
};
</script>

<template>
	<div>
		<PortalPageHeader
			title="Sites"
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
					title: 'Sites',
				},
			]"
		>
			<template #actions>
				<UButton
					icon="i-heroicons-plus"
					color="primary"
					@click="openCreateModal"
				>
					Add Site
				</UButton>
				<UButton
					icon="i-heroicons-arrow-down-tray"
					color="white"
					@click="exportToCSV"
					:disabled="!sites.length"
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
							placeholder="Search sites..."
							class="w-full max-w-xs"
						/>
						<div class="text-sm text-gray-500">
							{{ totalItems }} {{ totalItems === 1 ? 'site' : 'sites' }}
					</div>
				</div>
			</template>

			<!-- Table -->
			<UTable
				:columns="columns"
				:rows="sites"
				@update:sort="handleSort"
			>
				<template #id-data="{ row }">
					<span class="font-mono text-sm">{{ row.id }}</span>
				</template>

				<template #site_code-data="{ row }">
					<span class="font-semibold">{{ row.site_code }}</span>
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
							@click="deleteSite(row)"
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
		<UModal v-model="isEditModalOpen">
			<UCard>
				<template #header>
					<h3 class="text-lg font-semibold">Edit Site</h3>
				</template>

				<div class="space-y-4">
					<UFormGroup label="Site Code" required>
						<UInput v-model="formData.site_code" />
					</UFormGroup>

					<UFormGroup label="Site Name" required>
						<UInput v-model="formData.site_name" />
					</UFormGroup>

					<UFormGroup label="Site Address" required>
						<UInput v-model="formData.site_address" />
					</UFormGroup>
				</div>

				<template #footer>
					<div class="flex justify-end gap-2">
						<UButton color="gray" variant="ghost" @click="isEditModalOpen = false">
							Cancel
						</UButton>
						<UButton color="primary" @click="saveSite">
							Save Changes
						</UButton>
					</div>
				</template>
			</UCard>
		</UModal>

		<!-- Create Modal -->
		<UModal v-model="isCreateModalOpen">
			<UCard>
				<template #header>
					<h3 class="text-lg font-semibold">Add New Site</h3>
				</template>

				<div class="space-y-4">
					<UFormGroup label="Site Code" required>
						<UInput v-model="formData.site_code" />
					</UFormGroup>

					<UFormGroup label="Site Name" required>
						<UInput v-model="formData.site_name" />
					</UFormGroup>

					<UFormGroup label="Site Address" required>
						<UInput v-model="formData.site_address" />
					</UFormGroup>
				</div>

				<template #footer>
					<div class="flex justify-end gap-2">
						<UButton color="gray" variant="ghost" @click="isCreateModalOpen = false">
							Cancel
						</UButton>
						<UButton color="primary" @click="createSite">
							Create Site
						</UButton>
					</div>
				</template>
			</UCard>
		</UModal>
	</div>
</template>
