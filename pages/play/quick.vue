<template>
	<div class="container mx-auto px-4">
		<div class="flex">
			<div
				class="flex items-center bg-secondary px-4 py-2 rounded-t-sm ml-auto md:mr-4 text-sm"
			>
				<Icon name="fa6-regular:circle-question" class="mr-2" />
				<div>
					This is a small, hand-picked list of servers for new players. For a
					full list of every server
					<NuxtLink to="/play/browser">click here</NuxtLink>.
				</div>
			</div>
		</div>
		<div class="card server-blurbs">
			<ServerBlurb
				v-for="server in servers"
				:key="server.name"
				v-bind="server"
			/>
		</div>
	</div>
</template>

<script setup>
definePageMeta({
	name: 'PageQuickPlay',
	title: 'Quick Play',
})

const serverFiles = import.meta.glob('~/content/servers/*.json', {
	eager: true,
	import: 'default',
})
const servers = Object.values(serverFiles).sort((a, b) =>
	a.created.localeCompare(b.created),
)
</script>

<style lang="scss" scoped>
.server-blurbs {
	> *:not(:last-child) {
		@apply mb-10;
	}
}
</style>
