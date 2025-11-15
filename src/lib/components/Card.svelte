<script lang="ts">
    import * as allIcons from 'lucide-svelte/icons';
    import { AArrowDown } from 'lucide-svelte/icons';

    export let iconName: string | undefined = undefined;
	export let title: string;
    export let description: string;
    export let cost: number = 1;

    type LucideIconComponent = typeof AArrowDown;

    $: iconComponent = iconName 
    ? allIcons[iconName as keyof typeof allIcons] as LucideIconComponent
    : undefined;
</script>

<div class="relative flex gap-1 h-54 w-36 p-1.5 cursor-pointer flex-col rounded-lg bg-gray-700 shadow-lg transition-all hover:-translate-y-1 hover:shadow-xl">

    <!-- 费用 -->
    <div class="absolute -right-3 -top-3 z-10">
        <span class="flex h-8 w-8 justify-center items-center rounded-full bg-blue-500 text-white font-bold">
            {cost}
        </span>
    </div>

    <!-- icon -->
    <div class="grow flex items-center justify-center">
        {#if iconComponent}
            <svelte:component
                this={iconComponent}
                size={60} 
                class="text-white-900 opacity-85"
            />
        {/if}
    </div>

    <!-- 标题和描述 -->
    <div class="flex flex-col gap-1">
        <div class="flex justify-center rounded-sm bg-gray-600">
            <h2 class="text-base font-bold">
                {title}
            </h2>
        </div>

        <div class="flex h-14 rounded-sm bg-gray-600 p-1 justify-center items-center text-center">
            <p class="text-xs">
                {description}
            </p>
        </div>
    </div>
</div>