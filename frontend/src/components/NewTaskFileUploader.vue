<template>
  <FileUploader
    :fileTypes="['image', 'application/pdf']"
    :validateFile="(fileObject) => {}"
    :uploadArgs="{
      private: true,
    }"
    @success="
      (file) => {
        emitSuccess(file)
      }
    "
  >
    <template
      #default="{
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
      <Button @click="openFileSelector" :loading="Boolean(uploading)">
        <span v-if="Boolean(uploading)"> Uploading... {{ progress }}% </span>
        <span v-else-if="Boolean(uploaded)">
          {{ file.name }}
        </span>
        <span v-else>Upload File</span>
      </Button>
    </template>
  </FileUploader>
</template>
<script>
import { FileUploader, Button } from 'frappe-ui'

export default {
  name: 'NewTaskFileUploader',
  components: { FileUploader, Button },
  emits: ['success'],
  methods: {
    validateFile(fileObject) {
      return true
    },
    emitSuccess(file) {
      this.$emit('success', file)
    },
  },
}
</script>
