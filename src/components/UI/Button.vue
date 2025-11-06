<template>
    <button :class="[
        'app-button',
        `app-button--${variant}`,
        `app-button--${size}`,
        { 'app-button--disabled': disabled }
    ]" :disabled="disabled" @click="handleClick">
        <slot></slot>
    </button>
</template>

<script setup lang="ts">
interface Props {
    variant?: 'primary' | 'secondary' | 'danger'
    size?: 'small' | 'medium' | 'large'
    disabled?: boolean
}

const props = withDefaults(defineProps<Props>(), {
    variant: 'primary',
    size: 'medium',
    disabled: false
})

const emit = defineEmits<{
    click: [event: MouseEvent]
}>()

const handleClick = (event: MouseEvent) => {
    if (!props.disabled) {
        emit('click', event)
    }
}
</script>

<style scoped>
.app-button {
    border: none;
    border-radius: 4px;
    cursor: pointer;
    font-weight: 500;
    transition: all 0.2s ease;
}

.app-button--primary {
    background-color: #3b82f6;
    color: white;
}

.app-button--secondary {
    background-color: #6b7280;
    color: white;
}

.app-button--danger {
    background-color: #ef4444;
    color: white;
}

.app-button--small {
    padding: 8px 12px;
    font-size: 14px;
}

.app-button--medium {
    padding: 12px 16px;
    font-size: 16px;
}

.app-button--large {
    padding: 16px 24px;
    font-size: 18px;
}

.app-button--disabled {
    opacity: 0.6;
    cursor: not-allowed;
}

.app-button:not(.app-button--disabled):hover {
    opacity: 0.9;
    transform: translateY(-1px);
}
</style>