<template>
  <Transition name="modal-outer">
    <div
      v-show="modelActive"
      class="fixed inset-0 bg-black bg-opacity-40 flex justify-center items-start px-4 pt-32 z-50"
    >
      <Transition name="modal-inner">
        <div
          v-if="modelActive"
          class="bg-white text-gray-800 rounded-2xl shadow-xl p-4 sm:p-6 w-full max-w-lg transition-all"
        >
          <slot />

          <div class="flex justify-end mt-6">
            <button
              class="w-full sm:w-auto bg-blue-600 hover:bg-blue-700 text-white font-semibold py-2 px-6 rounded-md shadow transition"
              @click="$emit('close-model')"
            >
              Close
            </button>
          </div>
        </div>
      </Transition>
    </div>
  </Transition>
</template>

<script setup>
defineEmits(['close-model']);
defineProps({
  modelActive: {
    type: Boolean,
    default: false,
  },
});
</script>

<style scoped>
.modal-outer-enter-active,
.modal-outer-leave-active {
  transition: opacity 0.3s cubic-bezier(0.52, 0.02, 0.19, 1.02);
}
.modal-outer-enter-from,
.modal-outer-leave-to {
  opacity: 0;
}

.modal-inner-enter-active {
  transition: all 0.3s cubic-bezier(0.52, 0.02, 0.19, 1.02) 0.15s;
}
.modal-inner-leave-active {
  transition: all 0.3s cubic-bezier(0.52, 0.02, 0.19, 1.02);
}
.modal-inner-enter-from {
  opacity: 0;
  transform: scale(0.9);
}
.modal-inner-leave-to {
  opacity: 0;
  transform: scale(0.9);
}
</style>
