<script setup lang="ts">
definePageMeta({
	middleware: 'auth',
});
</script>

<template>
	<div>
		<PortalPageHeader
			title="SE Tool"
			:breadcrumbs="[
				{
					title: 'Portal',
					href: '/portal',
				},
				{
					title: 'SE Tool',
				},
			]"
		/>

		<div class="mt-6 grid gap-6 sm:grid-cols-2 lg:grid-cols-3">
			<UCard>
				<template #header>
					<div class="flex items-center gap-3">
						<UIcon name="i-heroicons-map-pin" class="h-6 w-6 text-primary" />
						<h3 class="text-lg font-semibold">Sites</h3>
					</div>
				</template>
				<p class="text-sm text-gray-600 dark:text-gray-400 mb-4">
					Manage site locations and configurations
				</p>
				<UButton to="/portal/setool/sites" block color="primary" variant="outline">
					View Sites
					<template #trailing>
						<UIcon name="i-heroicons-arrow-right" />
					</template>
				</UButton>
			</UCard>

			<UCard>
				<template #header>
					<div class="flex items-center gap-3">
						<UIcon name="i-heroicons-chart-bar" class="h-6 w-6 text-primary" />
						<h3 class="text-lg font-semibold">Scenarios</h3>
					</div>
				</template>
				<p class="text-sm text-gray-600 dark:text-gray-400 mb-4">
					View and manage energy scenarios
				</p>
				<UButton to="/portal/setool/scenarios" block color="primary" variant="outline">
					View Scenarios
					<template #trailing>
						<UIcon name="i-heroicons-arrow-right" />
					</template>
				</UButton>
			</UCard>

			<UCard>
				<template #header>
					<div class="flex items-center gap-3">
						<UIcon name="i-heroicons-presentation-chart-line" class="h-6 w-6 text-primary" />
						<h3 class="text-lg font-semibold">Analyse Scenarios</h3>
					</div>
				</template>
				<p class="text-sm text-gray-600 dark:text-gray-400 mb-4">
					Run detailed energy analysis on scenarios
				</p>
				<UButton to="/portal/setool/analyse" block color="primary" variant="outline">
					Analyse Scenarios
					<template #trailing>
						<UIcon name="i-heroicons-arrow-right" />
					</template>
				</UButton>
			</UCard>

			<UCard>
				<template #header>
					<div class="flex items-center gap-3">
						<UIcon name="i-heroicons-building-office" class="h-6 w-6 text-primary" />
						<h3 class="text-lg font-semibold">Suppliers</h3>
					</div>
				</template>
				<p class="text-sm text-gray-600 dark:text-gray-400 mb-4">
					Manage supplier information and contacts
				</p>
				<UButton to="/portal/setool/suppliers" block color="primary" variant="outline">
					View Suppliers
					<template #trailing>
						<UIcon name="i-heroicons-arrow-right" />
					</template>
				</UButton>
			</UCard>

			<UCard>
				<template #header>
					<div class="flex items-center gap-3">
						<UIcon name="i-heroicons-battery-100" class="h-6 w-6 text-primary" />
						<h3 class="text-lg font-semibold">Battery Quotes</h3>
					</div>
				</template>
				<p class="text-sm text-gray-600 dark:text-gray-400 mb-4">
					Manage battery system quotes and pricing
				</p>
				<UButton to="/portal/setool/battery-quotes" block color="primary" variant="outline">
					View Battery Quotes
					<template #trailing>
						<UIcon name="i-heroicons-arrow-right" />
					</template>
				</UButton>
			</UCard>

			<UCard>
				<template #header>
					<div class="flex items-center gap-3">
						<UIcon name="i-heroicons-sun" class="h-6 w-6 text-primary" />
						<h3 class="text-lg font-semibold">Solar Quotes</h3>
					</div>
				</template>
				<p class="text-sm text-gray-600 dark:text-gray-400 mb-4">
					Manage solar installation quotes and pricing
				</p>
				<UButton to="/portal/setool/solar-quotes" block color="primary" variant="outline">
					View Solar Quotes
					<template #trailing>
						<UIcon name="i-heroicons-arrow-right" />
					</template>
				</UButton>
			</UCard>
		</div>
	</div>
</template>
