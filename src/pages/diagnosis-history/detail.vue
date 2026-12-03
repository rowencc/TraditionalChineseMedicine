<template>
  <view class="container" :class="themeClass" v-if="record">
    <!-- 症状 -->
    <view class="section">
      <text class="section-title">症状描述</text>
      <text class="content">{{ record.symptoms }}</text>
    </view>

    <!-- 六经归属 -->
    <view class="meridian-card" v-if="record.meridian">
      <text class="meridian-label">六经归属</text>
      <text class="meridian-value">{{ record.meridian }}</text>
    </view>

    <!-- 推荐方剂 -->
    <view class="section" v-if="report.formulas.length">
      <view class="sec-head">
        <text class="section-title">推荐方剂</text>
        <text class="sec-count">{{ report.formulas.length }}</text>
      </view>
      <view class="chip-list">
        <view
          v-for="f in report.formulas"
          :key="f"
          class="chip chip-formula"
          @tap="goToFormula(f)"
        >
          <text class="chip-text">{{ f }}</text>
          <text class="chip-arrow">›</text>
        </view>
      </view>
    </view>

    <!-- 调理方案：穴位 + 针刺 / 艾灸 / 按摩，穴名点进详情 -->
    <view class="section" v-if="report.plan.length">
      <view class="sec-head">
        <text class="section-title">调理方案</text>
        <text class="sec-count">{{ report.plan.length }} 穴</text>
      </view>
      <view class="plan-list">
        <view v-for="item in report.plan" :key="item.name" class="plan-item">
          <view class="plan-head" @tap="goToAcupoint(item.name)">
            <text class="plan-name">{{ item.name }}</text>
            <text class="plan-meridian" v-if="item.meridian">{{ item.meridian }}</text>
            <text class="plan-arrow">›</text>
          </view>
          <view class="plan-rows">
            <view v-if="item.needle" class="plan-row">
              <text class="plan-tag">针</text>
              <text class="plan-text">{{ item.needle }}</text>
            </view>
            <view v-if="item.moxa" class="plan-row">
              <text class="plan-tag moxa">灸</text>
              <text class="plan-text">{{ item.moxa }}</text>
            </view>
            <view v-if="item.massage" class="plan-row">
              <text class="plan-tag press">按</text>
              <text class="plan-text">{{ item.massage }}</text>
            </view>
          </view>
        </view>
      </view>
    </view>

    <!-- 相关医案 -->
    <view class="section" v-if="report.cases.length">
      <view class="sec-head">
        <text class="section-title">相关医案</text>
        <text class="sec-count">{{ report.cases.length }}</text>
      </view>
      <view class="chip-list">
        <view
          v-for="c in report.cases"
          :key="c.id"
          class="chip chip-case"
          @tap="goToCase(c.id)"
        >
          <text class="chip-text">{{ c.disease }}</text>
          <text class="chip-arrow">›</text>
        </view>
      </view>
    </view>

    <!-- 详细分析 -->
    <view class="section">
      <view class="sec-head">
        <text class="section-title">辨证分析</text>
      </view>
      <markdown-view :content="report.analysis" />
      <view class="mention-row" v-if="report.mentions.length">
        <text class="mention-label">文中涉及</text>
        <view class="mention-chips">
          <text
            v-for="m in report.mentions"
            :key="m.kind + '-' + m.name"
            class="mention-chip"
            :class="'is-' + m.kind"
            :data-kind="m.kind"
            :data-name="m.name"
            @tap="goToMention"
          >{{ m.name }}</text>
        </view>
      </view>
    </view>

    <!-- 注意事项 -->
    <view class="section advice" v-if="report.advice">
      <text class="section-title">注意事项</text>
      <markdown-view :content="report.advice" />
    </view>

    <!-- 元信息 -->
    <view class="meta">
      <text v-if="record.source">AI模型：{{ record.source }}</text>
      <text v-if="record.create_time">{{ record.create_time }}</text>
    </view>
  </view>

  <view v-else-if="loading" class="loading-wrap">
    <text>加载中...</text>
  </view>

  <!-- 未登录 / 加载失败 -->
  <view v-else class="state-wrap">
    <text class="state-text">{{ needLogin ? '登录后可查看该分析记录' : '记录加载失败' }}</text>
    <button v-if="needLogin" class="btn-login" @tap="goToLogin">去登录</button>
  </view>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue'
import { onLoad, onShow, onShareAppMessage, onShareTimeline } from '@dcloudio/uni-app'
import api from '@/utils/api'
import { useTheme } from "@/utils/theme"
import { getTabName } from '@/utils/platform'
import MarkdownView from '@/components/MarkdownView.vue'
import meridiansData from '@/data/acupoints.json'
import {
  buildAcupointPlan,
  buildAcupointMethods,
  findMentions,
  findRelatedCases,
  type AcupointPlanItem,
  type RelatedCase
} from '@/utils/entity-link'

const { themeClass } = useTheme()
const diagnosisName = computed(() => getTabName('diagnosis'))
const record = ref<any>(null)
const loading = ref(true)
const needLogin = ref(false)
const recordId = ref<number | null>(null)

// 任意输入转可渲染文本
function toText(v: any): string {
  if (v === null || v === undefined) return ''
  if (typeof v === 'string') return v
  if (typeof v === 'number' || typeof v === 'boolean') return String(v)
  if (Array.isArray(v)) return v.map(toText).filter(Boolean).join('\n')
  if (typeof v === 'object') return ''
  return String(v)
}

// 方剂 / 穴位名称列表：兼容数组、JSON 字符串、顿号分隔文本，并过滤"主穴""操作手法"等噪声
function parseNameList(v: any, kind: 'formula' | 'acupoint'): string[] {
  let raws: string[] = []
  if (Array.isArray(v)) {
    raws = v.map(toText)
  } else if (typeof v === 'string') {
    const str = v.trim()
    if (!str) return []
    let parsed: any = null
    if (str.startsWith('[')) {
      try { parsed = JSON.parse(str) } catch { parsed = null }
    }
    if (Array.isArray(parsed)) {
      raws = parsed.map(toText)
    } else {
      const parts = str.split(/[、,，;；\n]/).map(x => x.trim()).filter(Boolean)
      raws = parts.length > 1 ? parts : [str]
    }
  } else if (v && typeof v === 'object') {
    raws = Object.keys(v).map(k => toText((v as any)[k]))
  }
  const stop = /^(主穴|配穴|佐穴|备用穴|操作手法|针刺手法|手法|留针|疗程|穴位|取穴|治法|捻转|提插|补法|泻法)$/
  const out: string[] = []
  for (const raw of raws) {
    let name = String(raw || '')
      .replace(/[（(].*$/, '')
      .replace(/^[\s*`#>\-]+/, '')
      .replace(/[、，,。.;；:：]+$/, '')
      .trim()
    if (!name) continue
    if (kind === 'acupoint') {
      if (stop.test(name)) continue
      if (/^(捻转|提插|平补|泻法|补法|留针|出针)/.test(name)) continue
      if (name.length < 2 || name.length > 5) continue
    } else if (!/(汤|丸|散|膏|丹|饮)$/.test(name)) {
      continue
    }
    if (out.indexOf(name) === -1) out.push(name)
  }
  return out
}

// 从 AI 原文中抽出某一节，避免"结构化字段 + 全文"重复展示
function extractSection(text: string, names: string[]): string {
  if (!text) return ''
  for (const name of names) {
    const re = new RegExp('【\\s*' + name + '\\s*】([\\s\\S]*?)(?=【|$)')
    const m = text.match(re)
    if (m && m[1] && m[1].trim()) return m[1].trim()
  }
  return ''
}

// 旧记录 suggested_acupoints 可能为空，从原文穴位章节里兜底识别
function acupointsFromText(text: string, meridiansData: any): string[] {
  const section = extractSection(text, ['穴位操作', '推荐穴位', '针灸配穴', '针灸处方', '配穴', '穴位', '针灸方案'])
  if (!section) return []
  const out: string[] = []
  for (const m of meridiansData.meridians || []) {
    for (const point of m.points || []) {
      const name = String(point?.name || '')
      if (name.length >= 2 && section.indexOf(name) >= 0 && out.indexOf(name) === -1) out.push(name)
    }
  }
  return out.slice(0, 16)
}

// 完整报告：与「问一问」生成时的结构保持一致
const report = computed(() => {
  const r: any = record.value || {}
  const raw = toText(r.raw_response) || toText(r.analysis)
  const formulas = parseNameList(r.suggested_formulas, 'formula')
  let acupoints = parseNameList(r.suggested_acupoints, 'acupoint')
  if (!acupoints.length && raw) acupoints = acupointsFromText(raw, meridiansData)
  const methods = toText(r.acupoint_methods).trim() || extractSection(raw, ['穴位操作', '操作手法'])
  const plan: AcupointPlanItem[] = buildAcupointPlan(acupoints, methods || buildAcupointMethods(acupoints))
  const advice = toText(r.advice).trim() || extractSection(raw, ['注意事项', '调护建议'])
  return {
    raw,
    formulas,
    acupoints,
    plan,
    advice,
    cases: findRelatedCases(formulas, acupoints) as RelatedCase[],
    mentions: findMentions([raw, methods, advice].filter(Boolean).join('\n')),
    analysis: (() => {
      const parts = ['六经辨证', '辨证分析', '分析']
        .map(name => extractSection(raw, [name]))
        .filter(Boolean)
      return parts.length ? parts.join('\n\n') : (raw || toText(r.analysis))
    })()
  }
})

onLoad((options) => {
  if (options?.id) {
    recordId.value = Number(options.id)
    loadDetail(recordId.value)
  }
})

// 从登录页返回后自动继续加载
onShow(() => {
  if (needLogin.value && recordId.value && api.isLoggedIn()) {
    needLogin.value = false
    loadDetail(recordId.value)
  }
})

async function loadDetail(id: number) {
  if (!id) return

  // 未登录直接引导登录，避免白屏（接口会返回 401）
  if (!api.isLoggedIn()) {
    needLogin.value = true
    loading.value = false
    return
  }

  loading.value = true
  needLogin.value = false

  try {
    const res = await api.getDiagnosisDetail(id)
    if (res.code === 401) {
      needLogin.value = true
      return
    }
    if (res.code === 1 && res.data) {
      record.value = res.data
      uni.setNavigationBarTitle({ title: record.value.meridian ? record.value.meridian + '辨证' : `${diagnosisName.value}详情` })

      // 如果是分享链接打开，且用户已登录，尝试将记录导入到当前用户账户
      if (api.isLoggedIn() && res.data.user_id && res.data.user_id !== api.getUser()?.id) {
        let importRes: any
        try {
          importRes = await api.request('ai', 'import_shared', { source_id: id }, 'POST')
          if (importRes.code === 1 && importRes.data?.new_id) {
            // 导入成功，更新 recordId 为新的记录
            recordId.value = importRes.data.new_id
            uni.showToast({ title: '已加入我的分析记录', icon: 'success' })
          }
        } catch {
          // 导入失败，不影响查看，静默处理
          console.warn('导入分享记录失败', importRes?.msg)
        }
      }
    }
  } catch (e) {
    console.error('加载分析详情失败', e)
  } finally {
    loading.value = false
  }
}

function goToLogin() {
  uni.navigateTo({ url: `/pages/login/index?redirect=${encodeURIComponent('back')}` })
}

onShareAppMessage(() => {
  const id = recordId.value
  const meridian = record.value?.meridian || ''
  const title = meridian ? `【岐黄小识】${meridian}辨证分析` : '【岐黄小识】中医六经辨证分析'
  return {
    title,
    path: id ? `/pages/diagnosis-history/detail?id=${id}` : '/pages/diagnosis-history/detail',
    imageUrl: ''
  }
})

// 分享朋友圈
onShareTimeline(() => {
  const id = recordId.value
  const meridian = record.value?.meridian || ''
  const title = meridian ? `【岐黄小识】${meridian}辨证分析` : '【岐黄小识】中医六经辨证分析'
  return {
    title,
    query: id ? `id=${id}` : '',
    imageUrl: ''
  }
})

function goToFormula(name: string) {
  uni.navigateTo({ url: `/pages/formulas/detail?name=${encodeURIComponent(name)}` })
}

function goToAcupoint(name: string) {
  uni.navigateTo({ url: `/pages/acupuncture/detail?name=${encodeURIComponent(name)}` })
}

function goToCase(id: number | string) {
  if (!id) return
  uni.navigateTo({ url: `/pages/cases/detail?id=${id}` })
}

function goToMention(e: any) {
  const ds = (e && e.currentTarget && e.currentTarget.dataset) || {}
  const name = ds.name ? String(ds.name) : ''
  if (!name) return
  if (ds.kind === 'formula') goToFormula(name)
  else goToAcupoint(name)
}
</script>

<style lang="scss" scoped>
.container {
  min-height: 100vh;
  background: var(--bg-base);
  padding: 24rpx;
  padding-bottom: 60rpx;
}

.section {
  background: var(--bg-card);
  border-radius: 12rpx;
  padding: 24rpx;
  margin-bottom: 16rpx;
}

.section-title {
  display: block;
  font-size: 28rpx;
  font-weight: 600;
  color: var(--text-primary);
  margin-bottom: 12rpx;
}

.content {
  font-size: 26rpx;
  color: var(--text-secondary);
  line-height: 1.8;
  white-space: pre-wrap;
}

.analysis {
  color: var(--text-secondary);
}

.meridian-card {
  background: linear-gradient(135deg, var(--brand), var(--brand-light));
  border-radius: 12rpx;
  padding: 24rpx;
  margin-bottom: 16rpx;
  text-align: center;
}

.meridian-label {
  display: block;
  font-size: 24rpx;
  color: rgba(255, 255, 255, 0.8);
  margin-bottom: 8rpx;
}

.meridian-value {
  font-size: 40rpx;
  font-weight: 700;
  color: #fff;
}

.formula-list {
  display: flex;
  flex-wrap: wrap;
  gap: 12rpx;
}

.formula-item {
  padding: 10rpx 24rpx;
  background: var(--brand-soft);
  border-radius: 20rpx;
}

.formula-name {
  font-size: 26rpx;
  color: var(--brand-ink);
  font-weight: 500;
}

.advice {
  border-left: 4rpx solid #B8860B;
}

.meta {
  display: flex;
  justify-content: space-between;
  padding: 16rpx 8rpx;
  font-size: 22rpx;
  color: #bbb;
}

.loading-wrap {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 60vh;
  color: var(--text-muted);
}

.state-wrap {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  min-height: 60vh;
}

.state-text {
  font-size: 30rpx;
  color: var(--text-secondary);
  margin-bottom: 24rpx;
}

.btn-login {
  padding: 16rpx 48rpx;
  background: var(--brand);
  color: #fff;
  border-radius: 8rpx;
  font-size: 28rpx;
}

/* ---------- 报告结构：方剂 / 调理方案 / 医案 / 文中涉及 ---------- */
.sec-head {
  display: flex;
  align-items: center;
  gap: 12rpx;
}

.sec-head .section-title {
  margin-bottom: 0;
}

.sec-count {
  margin-left: auto;
  font-size: 22rpx;
  color: var(--text-muted);
}

.chip-list {
  display: flex;
  flex-wrap: wrap;
  gap: 14rpx;
  margin-top: 18rpx;
}

.chip {
  flex: 1;
  min-width: 44%;
  height: 72rpx;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8rpx;
  padding: 0 22rpx;
  border-radius: 12rpx;
  box-sizing: border-box;
}

.chip:active {
  opacity: 0.85;
}

.chip-text {
  font-size: 27rpx;
  font-weight: 600;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.chip-arrow {
  font-size: 28rpx;
  color: var(--text-muted);
  line-height: 1;
}

.chip-formula {
  background: var(--brand-soft);
  border: 1rpx solid rgba(139, 37, 0, 0.12);
}

.chip-formula .chip-text {
  color: var(--brand-ink);
}

.chip-case {
  background: rgba(184, 134, 11, 0.08);
  border: 1rpx solid rgba(184, 134, 11, 0.18);
}

.chip-case .chip-text {
  color: #8A6A2A;
}

.plan-list {
  margin-top: 18rpx;
  display: flex;
  flex-direction: column;
  gap: 16rpx;
}

.plan-item {
  box-sizing: border-box;
  padding: 18rpx 20rpx 16rpx;
  background: var(--bg-base);
  border: 1rpx solid var(--border-color, rgba(0, 0, 0, 0.06));
  border-radius: 12rpx;
}

.plan-head {
  display: flex;
  align-items: center;
}

.plan-name {
  font-size: 29rpx;
  font-weight: 600;
  color: var(--jade-ink, #2D5F4A);
}

.plan-meridian {
  margin-left: 12rpx;
  font-size: 21rpx;
  color: var(--text-muted);
}

.plan-arrow {
  margin-left: auto;
  font-size: 28rpx;
  color: var(--text-muted);
}

.plan-rows {
  margin-top: 10rpx;
}

.plan-row {
  display: flex;
  align-items: flex-start;
  margin-top: 8rpx;
}

.plan-tag {
  flex: none;
  width: 34rpx;
  height: 34rpx;
  margin-right: 12rpx;
  border-radius: 8rpx;
  background: rgba(45, 95, 74, 0.1);
  color: var(--jade-ink, #2D5F4A);
  font-size: 20rpx;
  line-height: 34rpx;
  text-align: center;
}

.plan-tag.moxa {
  background: rgba(184, 134, 11, 0.12);
  color: #8A6A2A;
}

.plan-tag.press {
  background: rgba(139, 37, 0, 0.08);
  color: var(--brand);
}

.plan-text {
  flex: 1;
  font-size: 25rpx;
  line-height: 1.65;
  color: var(--text-secondary);
}

.mention-row {
  margin-top: 20rpx;
  display: flex;
  flex-wrap: wrap;
  align-items: baseline;
}

.mention-label {
  font-size: 22rpx;
  color: var(--text-muted);
  letter-spacing: 2rpx;
  margin-right: 16rpx;
}

.mention-chips {
  display: flex;
  flex-wrap: wrap;
  flex: 1;
}

.mention-chip {
  font-size: 24rpx;
  line-height: 1.7;
  padding: 0 14rpx;
  margin: 0 12rpx 10rpx 0;
  border-radius: 6rpx;
  background: rgba(139, 37, 0, 0.07);
  color: var(--brand-ink);
}

.mention-chip.is-acupoint {
  background: rgba(45, 95, 74, 0.09);
  color: var(--jade-ink, #2D5F4A);
}
</style>
