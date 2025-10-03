<template>
  <div class="">
    <Badge
      v-for="prompt in prompts"
      variant="solid"
      size="md"
      theme="gray"
      class="hover:cursor-pointer focus:scale-85"
      @click="
        () => {
          this.$emit('prompt_click', prompt)
        }
      "
      >"{{ prompt }}"
    </Badge>
  </div>
</template>
<script>
import { Badge } from 'frappe-ui'
export default {
  name: 'DefaultPrompts',
  components: { Badge },
  data() {
    return {
      prompts: ['Read the Document'],
    }
  },
}
</script>
