<template>
  <div class="bg-slate-800 rounded-lg p-4 border border-slate-700">
    <div class="flex items-center justify-between mb-3">
      <h3 class="text-sm font-bold text-slate-400">调试历史</h3>
      <button
        v-if="store.history.length > 0"
        @click="store.clearHistory()"
        class="text-xs text-red-400 hover:text-red-300"
      >
        清空全部
      </button>
    </div>

    <div v-if="store.history.length === 0" class="text-slate-500 text-sm py-4 text-center">
      暂无调试记录
    </div>

    <div v-else class="space-y-2 max-h-96 overflow-y-auto">
      <div
        v-for="item in store.history"
        :key="item.id"
        class="bg-slate-900 rounded-lg p-3 cursor-pointer transition-colors"
        :class="store.currentHistoryId === item.id ? 'ring-2 ring-cyan-500' : 'hover:bg-slate-700'"
        @click="store.loadHistory(item.id)"
      >
        <div class="flex items-start justify-between gap-2">
          <div class="flex-1 min-w-0">
            <div class="flex items-center gap-2 mb-1">
              <span
                class="text-xs px-2 py-0.5 rounded"
                :class="item.matchResult?.matched ? 'bg-green-900 text-green-300' : 'bg-red-900 text-red-300'"
              >
                {{ item.matchResult?.matched ? '✓ 匹配' : '✗ 不匹配' }}
              </span>
              <span class="text-xs text-slate-500">{{ formatTime(item.createdAt) }}</span>
            </div>
            <div class="text-xs font-mono text-cyan-400 truncate" :title="item.pattern">
              /{{ item.pattern }}/
            </div>
            <div class="text-xs text-slate-400 truncate mt-1" :title="item.testString">
              {{ item.testString }}
            </div>
            <div v-if="item.matchResult" class="flex items-center gap-3 mt-2 text-xs text-slate-500">
              <span>步数: {{ item.currentStep }}/{{ item.matchResult.steps.length }}</span>
              <span>回溯: {{ item.matchResult.backtracks }}</span>
            </div>
          </div>
          <button
            @click.stop="store.deleteHistory(item.id)"
            class="text-slate-500 hover:text-red-400 text-sm px-1"
            title="删除记录"
          >
            ✕
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { useRegexStore } from '../store/regex'

const store = useRegexStore()

function formatTime(timestamp: number): string {
  const date = new Date(timestamp)
  const hours = String(date.getHours()).padStart(2, '0')
  const minutes = String(date.getMinutes()).padStart(2, '0')
  const seconds = String(date.getSeconds()).padStart(2, '0')
  return `${hours}:${minutes}:${seconds}`
}
</script>
