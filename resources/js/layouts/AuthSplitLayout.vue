<script setup lang="ts">
import { usePage } from '@inertiajs/vue3';
import { IconCircleCheck } from '@tabler/icons-vue';
import { computed } from 'vue';

import AppLogo from '@/components/app/AppLogo.vue';
import LanguageSelect from '@/components/app/LanguageSelect.vue';
import { Alert, AlertDescription } from '@/components/ui/alert';
import { useGuestLocale } from '@/composables/app/useGuestLocale';
import type { Auth } from '@/types';

const widthClass = {
    sm: 'max-w-[360px]',
    md: 'max-w-xl',
} as const;

withDefaults(
    defineProps<{
        title?: string;
        description?: string;
        status?: string;
        panel?: boolean;
        width?: keyof typeof widthClass;
    }>(),
    {
        title: undefined,
        description: undefined,
        status: undefined,
        panel: false,
        width: 'sm',
    },
);

const page = usePage();

const isGuest = computed(() => !(page.props.auth as Auth).user);
const { locale, languages } = useGuestLocale();

const highlights = [
    { title: 'Connect accounts', body: 'Bring your social channels together.' },
    { title: 'Plan content', body: 'Create and schedule posts ahead of time.' },
    { title: 'Publish', body: 'Manage publishing from one workspace.' },
];
</script>

<template>
    <div
        :class="[
            'grid min-h-svh grid-cols-1 bg-muted',
            panel ? 'lg:grid-cols-2' : '',
        ]"
    >
        <div
            class="relative flex min-h-svh min-w-0 flex-col items-center px-4 pt-16 pb-8 sm:px-8 sm:py-16"
        >
            <div class="absolute end-4 top-4 sm:end-6 sm:top-6">
                <LanguageSelect
                    v-if="isGuest"
                    v-model="locale"
                    :languages="languages"
                    :label="$t('settings.preferences.language.heading')"
                    testid="language-picker"
                    trigger-class="bg-card"
                />
            </div>

            <div
                :class="['my-auto flex w-full flex-col gap-6', widthClass[width]]"
                data-testid="auth-content"
            >
                <div class="flex flex-col items-center gap-4 text-center">
                    <AppLogo
                        variant="mark"
                        class="motion-auth-logo text-[38px]"
                        data-testid="auth-logo"
                    />
                    <div
                        v-if="title || description"
                        class="flex flex-col gap-1"
                    >
                        <h1
                            v-if="title"
                            class="font-heading text-xl font-medium tracking-tight text-balance text-foreground"
                            data-testid="auth-title"
                        >
                            {{ title }}
                        </h1>
                        <p
                            v-if="description"
                            class="text-sm text-balance text-muted-foreground"
                        >
                            {{ description }}
                        </p>
                    </div>
                </div>

                <Alert
                    v-if="status"
                    class="[&>svg]:text-success-text"
                    data-testid="auth-status"
                >
                    <IconCircleCheck />
                    <AlertDescription>{{ status }}</AlertDescription>
                </Alert>

                <slot />
            </div>

            <div
                v-if="$slots.footer"
                class="w-full max-w-sm pt-8 sm:absolute sm:inset-x-0 sm:bottom-6 sm:mx-auto sm:pt-0"
                data-testid="auth-footer"
            >
                <slot name="footer" />
            </div>
        </div>

        <div
            v-if="panel"
            class="hidden p-8 ps-0 lg:sticky lg:top-0 lg:block lg:h-svh lg:self-start"
        >
            <div
                class="relative flex h-full flex-col items-center overflow-hidden rounded-[20px] bg-primary-subtle px-12 pt-14 text-center xl:px-16"
            >

                <div
                    class="motion-auth-reveal mb-6 inline-flex rounded-full bg-card px-4 py-2 text-xs font-bold tracking-wider uppercase shadow-sm"
                >
                    Apptech Social
                </div>

                <h2
                    class="motion-auth-reveal max-w-lg font-heading text-[clamp(30px,3.2vw,48px)] leading-[1.12] font-normal tracking-[-0.03em] text-balance text-foreground"
                >
                    Manage your social presence from one place.
                </h2>

                <p
                    class="motion-auth-fade mt-5 max-w-md text-base leading-relaxed text-muted-foreground"
                >
                    Connect your social accounts, create and schedule content,
                    and manage publishing across your channels.
                </p>

                <div
                    class="motion-auth-fade mt-10 grid w-full max-w-lg grid-cols-1 gap-4 text-start xl:grid-cols-3"
                    data-testid="auth-highlights"
                >
                    <div
                        v-for="highlight in highlights"
                        :key="highlight.title"
                        class="rounded-xl bg-card p-5 shadow-sm"
                    >
                        <div class="font-medium text-foreground">
                            {{ highlight.title }}
                        </div>
                        <p class="mt-2 text-sm text-muted-foreground">
                            {{ highlight.body }}
                        </p>
                    </div>
                </div>

                <p
                    class="motion-auth-fade mt-auto mb-8 pt-10 text-sm font-medium text-muted-foreground"
                >
                    Built and operated by Apptech Private Limited
                </p>
            </div>
        </div>
    </div>
</template>

