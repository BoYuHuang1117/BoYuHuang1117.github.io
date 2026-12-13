<template>
    <div class="list-item-container">
      <div class="list-item-head p-8">
        <li>{{ interest.key }}
          <span
            class="expand"
            @click="handleClick"
            v-text="toggletText[isExpanded ? 1 : 0]"
          ></span>
        </li>
      </div>
      <div class="list-item-body p-8" v-show="isExpanded">
        <slot />
      </div>
    </div>
</template>

<script>
import { defineComponent } from 'vue';

export default defineComponent({
  name: 'InterestRow',
  props: {
    interest: Object,
    isExpanded: Boolean
  },
  setup(props, { emit }) {
    const toggletText = ["More", "Hide"];

    const handleClick = () => {
      emit('toggle');
    };

    return { toggletText, handleClick };
  }
});
</script>

<style scoped>
  li {
    margin-bottom: 10px;
    background-color: var(--color-surface);
    color: var(--color-text);
    padding: 6px;
    border-radius: 5px;
    border: 1px solid var(--color-border);
  }
  .expand {
    font-weight: 100;
    text-align: right;
    float: right;
  }
</style>
