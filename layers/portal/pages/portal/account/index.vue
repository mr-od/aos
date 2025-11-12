<script setup lang="ts">
import { readMe } from '@directus/sdk';

definePageMeta({
	middleware: 'auth',
});

// Fetch current user with all fields
const { data: currentUser, refresh } = await useAsyncData('accountUser', async () => {
	const me = await useDirectus(readMe({ fields: ['*', 'company', 'role.name', 'role.id'] }));
	console.log('Account - Full user data:', me);
	return me;
});

const userFields = computed(() => {
	if (!currentUser.value) return [];
	return [
		{ label: 'First Name', value: currentUser.value.first_name },
		{ label: 'Last Name', value: currentUser.value.last_name },
		{ label: 'Email', value: currentUser.value.email },
		{ label: 'Company', value: currentUser.value.company || 'Not set' },
		{ label: 'Role', value: currentUser.value.role?.name || 'Not set' },
		{ label: 'Title', value: currentUser.value.title || 'Not set' },
		{ label: 'Status', value: currentUser.value.status },
	];
});
</script>
<template>
	<div>
		<PortalPageHeader
			title="Account"
			:breadcrumbs="[
				{
					title: 'Portal',
					href: '/portal',
				},
				{
					title: 'Account',
				},
			]"
		>
			<template #actions></template>
		</PortalPageHeader>

		<div class="mt-6 space-y-6">
			<!-- Profile Section -->
			<UCard>
				<template #header>
					<h3 class="text-lg font-semibold">Profile Information</h3>
				</template>

				<div class="space-y-4">
					<div v-for="field in userFields" :key="field.label" class="flex items-start py-3 border-b dark:border-gray-700 last:border-0">
						<dt class="w-1/3 text-sm font-medium text-gray-500 dark:text-gray-400">{{ field.label }}</dt>
						<dd class="w-2/3 text-sm text-gray-900 dark:text-gray-100">{{ field.value }}</dd>
					</div>
				</div>
			</UCard>

			<!-- Debug Section -->
			<UCard v-if="currentUser">
				<template #header>
					<h3 class="text-lg font-semibold">Debug Information</h3>
				</template>

				<div class="space-y-2">
					<p class="text-sm text-gray-600 dark:text-gray-400">User ID: <code class="text-xs bg-gray-100 dark:bg-gray-800 px-2 py-1 rounded">{{ currentUser.id }}</code></p>
					<p class="text-sm text-gray-600 dark:text-gray-400">Role ID: <code class="text-xs bg-gray-100 dark:bg-gray-800 px-2 py-1 rounded">{{ currentUser.role?.id }}</code></p>
					<p class="text-sm text-gray-600 dark:text-gray-400">Company Field: <code class="text-xs bg-gray-100 dark:bg-gray-800 px-2 py-1 rounded">{{ currentUser.company || 'NULL' }}</code></p>
				</div>
			</UCard>
		</div>
	</div>
</template>
