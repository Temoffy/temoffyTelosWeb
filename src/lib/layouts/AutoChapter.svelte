<script lang="ts">
	import PageSpread from '$lib/PageSpread.svelte';
	import { onMount } from 'svelte';
	import { replaceState } from '$app/navigation';
	import { MediaQuery } from 'svelte/reactivity';
	import './AutoChapter.sass';

	import { page } from '$app/state';

	let { children, bookTitle, chapterTitle, prevURL, nextURL, chapterNum } = $props();

	let spreadNum = $state(0);
	let pages: HTMLElement;
	let gap = $state(0);
	let pageWidth = $state(0);

	let isMobile = new MediaQuery('(max-width: 650px)');

	function getPageCount() {
		return Math.ceil((pages?.scrollWidth + gap) / (pageWidth + gap)) || 0;
	}
	function getOffset() {
		return -(pageWidth + gap) * spreadNum;
	}

	function next() {
		if (spreadNum < getPageCount() - 1) spreadNum++;
		syncUrl();
	}
	function prev() {
		if (spreadNum > 0) spreadNum--;
		syncUrl();
	}

	function syncUrl() {
		const url = new URL(page.url);
		if (spreadNum === 0) url.searchParams.delete('pos');
		else {
			let pos = String(Math.round((spreadNum / getPageCount()) * 100));
			if (pos === '100') pos = 'end';
			url.searchParams.set('pos', pos);
		}
		replaceState(url, page.state);
	}

	function posFromUrl() {
		const pos = page.url.searchParams.get('pos');
		if (pos && pos === 'end') return getPageCount() - 1;
		if (pos && /^\d+$/.test(pos)) return Math.round((Number(pos) / 100) * getPageCount());
		return 0;
	}

	function printPageNumber(side: 'left' | 'right') {
		const pagesPerSpread = isMobile.current ? 1 : 2;
		const startPage = spreadNum * pagesPerSpread + 1;
		const endPage = startPage + pagesPerSpread - 1;
		if (!isMobile.current)
			return side === 'left' ? `${chapterNum}-${startPage}` : `${chapterNum}-${endPage}`;
		if (side === 'right' && startPage % 2 == 0) return `${chapterNum}-${startPage}`;
		if (side === 'left' && startPage % 2 == 1) return `${chapterNum}-${startPage}`;
		return '';
	}

	onMount(() => {
		gap = (parseFloat(getComputedStyle(pages)?.columnGap) * pages.offsetWidth) / 100;
		pageWidth = pages.offsetWidth;

		spreadNum = posFromUrl();

		const observer = new ResizeObserver(() => {
			// ONLY WORKS IF GAP DEFINED AS PERCENT!!
			gap = (parseFloat(getComputedStyle(pages)?.columnGap) * pages.offsetWidth) / 100;
			pageWidth = pages.offsetWidth;
			spreadNum = posFromUrl();
		});
		observer.observe(pages);

		return () => observer.disconnect();
	});
</script>

<style lang="scss">
	.pages {
		height: 100%;
		width: 100%;
		column-count: 2;
		column-fill: auto;
		column-gap: var(--gap);
		box-sizing: border-box;
		white-space: nowrap;
		@media (max-width: 650px) {
			column-count: 1;
		}
	}
	.cutoff {
		overflow: hidden;
		height: 100%;
		width: 100%;
	}
</style>

<svelte:head><title>{chapterTitle} - TemoffyTelos</title></svelte:head>

<PageSpread
	bookTitle={!isMobile.current || spreadNum % 2 == 0 ? bookTitle : ''}
	chapterTitle={!isMobile.current || spreadNum % 2 == 1 ? chapterTitle : ''}
	pageNumL={printPageNumber('left')}
	pageNumR={printPageNumber('right')}
	{prevURL}
	{nextURL}
	prevClickHijack={spreadNum != 0}
	prevOnclick={prev}
	nextClickHijack={spreadNum < getPageCount() - 1}
	nextOnclick={next}
>
	<div class="cutoff">
		<div class="pages" bind:this={pages} style="transform: translateX({getOffset()}px)">
			{@render children()}
		</div>
	</div>
</PageSpread>
