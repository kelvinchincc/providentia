<!--
 This Source Code Form is subject to the terms of the Mozilla Public
 License, v. 2.0. If a copy of the MPL was not distributed with this
 file, You can obtain one at http://mozilla.org/MPL/2.0/.
-->
<script lang="ts">
	import { INSTANCE_NAME } from '$app/env/public';
	import { QueryClient, QueryClientProvider } from '@tanstack/svelte-query';
	import { SvelteQueryDevtools } from '@tanstack/svelte-query-devtools';
	import './layout.css';
	import favicon from '#lib/assets/favicon.ico';

	let { children } = $props();

	const queryClient = new QueryClient();

	const getFormatedTitle = () => {
		const title = 'Providentia';
		const instanceName = INSTANCE_NAME;
		return instanceName ? `${instanceName} - ${title}` : title;
	};
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
	<title>{getFormatedTitle()}</title>
</svelte:head>

<div class="m-0 min-h-dvh bg-base-300 p-0">
	<QueryClientProvider client={queryClient}>
		{@render children()}
		<SvelteQueryDevtools />
	</QueryClientProvider>
</div>
