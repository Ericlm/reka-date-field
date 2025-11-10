<script setup>
import { CalendarDate, getLocalTimeZone, today } from '@internationalized/date';
import {
  DateFieldInput,
  DateFieldRoot,
} from 'reka-ui'
import { ref } from 'vue';

const date = ref<CalendarDate>(today(getLocalTimeZone()))
</script>

<template>
  <form class="flex justify-center w-full mt-16">
    REKA 
    <DateFieldRoot
      v-model="date"
      :max-value="today(getLocalTimeZone())"
      v-slot="{ segments }"
      class="w-36 ml-10 flex select-none bg-white items-center rounded-lg shadow-sm text-center border p-1 data-invalid:border-red-500"
    >
      <template
          v-for="item in segments"
          :key="item.part"
      >
          <DateFieldInput
            v-if="item.part === 'literal'"
            :part="item.part"
          >
            {{ item.value }}
          </DateFieldInput>

          <DateFieldInput
            v-else
            :part="item.part"
          >
            {{ item.value }}
          </DateFieldInput>
      </template>
    </DateFieldRoot>

    <button type="submit" class="bg-pink-200 ml-10">
      submit
    </button>
  </form>

  <form
   class="flex justify-center w-full mt-16"
   >
    NATIVE

    <input
      class="ml-10"
      type="date"
      :max="today(getLocalTimeZone()).toString()"
    />

    <button type="submit" class="bg-pink-200 ml-10">
      submit
    </button>
  </form>
</template>