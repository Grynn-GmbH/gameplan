<template>
  <div class="space-y-3">
    <FileUploader
      :fileTypes="['image', 'application/pdf']"
      :validateFile="validateFile"
      :uploadArgs="{ private: true }"
      @success="emitSuccess"
      v-slot="{
        file,
        uploading,
        progress,
        uploaded,
        message,
        error,
        total,
        success,
        openFileSelector,
      }"
    >
      <div class="flex items-center gap-0">
        <Button @click="openFileSelector" :loading="Boolean(uploading)">
          <span v-if="Boolean(uploading)"> Uploading... {{ progress }}% </span>
          <span v-else-if="Boolean(uploaded)"> {{ file.name }} </span>
          <span v-else-if="displayFile?.name">
            {{ displayFile.file_name }}
          </span>
          <span v-else>Upload File</span>
        </Button>
      </div>
    </FileUploader>
  </div>
</template>

<script>
import { FileUploader, Button } from 'frappe-ui'

export default {
  name: 'NewTaskFileUploader',
  components: { FileUploader, Button },
  emits: ['success'],
  props: {
    defaultFile: {
      type: Object,
      default: null,
    },
  },
  data() {
    return {
      displayFile: this.defaultFile,
    }
  },
  watch: {
    defaultFile(newVal) {
      this.displayFile = newVal
    },
  },
  methods: {
    validateFile(fileObject) {},
    emitSuccess(file) {
      this.displayFile = file
      this.$emit('success', file)
    },
  },
}
</script>
