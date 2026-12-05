<script setup lang="ts">
withDefaults(
    defineProps<{
        /** `full` is the mark and the "apptech" wordmark, `mark` the mark alone. */
        variant?: 'full' | 'mark';
    }>(),
    { variant: 'full' },
);
</script>

<template>
    <span
        class="inline-flex shrink-0 items-center font-logo leading-none text-foreground"
        role="img"
        aria-label="Apptech Social"
        data-testid="app-logo"
    >
        <img
            v-if="variant === 'full'"
            src="/images/trypost/logo-light.png?v=apptech-2"
            alt=""
            aria-hidden="true"
            class="h-[1.15em] w-auto"
        />
        <img
            v-else
            src="/images/trypost/icon.png?v=apptech-2"
            alt=""
            aria-hidden="true"
            class="size-[1.4em] shrink-0"
        />
    </span>
</template>
