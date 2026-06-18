<script setup>
import { computed, ref } from 'vue'
import {
  BriefcaseBusiness,
  CheckCircle2,
  Clock,
  Phone,
  Search,
  Star,
  ThumbsDown,
  UserRound,
  XCircle
} from 'lucide-vue-next'
import { requestStatuses } from '../constants/serviceCatalog'

const props = defineProps({
  providers: {
    type: Array,
    required: true
  },
  bids: {
    type: Array,
    required: true
  }
})

const emit = defineEmits(['complete'])

const selectedProviderId = ref('')
const searchText = ref('')

const providerOptions = computed(() => props.providers)

const filteredBids = computed(() => {
  if (!selectedProviderId.value) return []
  const keyword = searchText.value.trim()
  return props.bids(selectedProviderId.value).filter((bid) => {
    if (!keyword) return true
    return (
      [bid.request?.type, bid.request?.description, bid.request?.area, bid.amount, bid.promise]
        .some((field) => String(field || '').includes(keyword))
    )
  })
})

const pendingBids = computed(() => filteredBids.value.filter((bid) => bid.bidStatus === 'pending'))
const selectedBids = computed(() => filteredBids.value.filter((bid) => bid.bidStatus === 'selected'))
const completedBids = computed(() => filteredBids.value.filter((bid) => bid.bidStatus === 'completed'))
const lostBids = computed(() => filteredBids.value.filter((bid) => bid.bidStatus === 'lost'))

const stats = computed(() => {
  if (!selectedProviderId.value) {
    return { total: 0, pending: 0, selected: 0, completed: 0, lost: 0 }
  }
  const all = props.bids(selectedProviderId.value)
  return {
    total: all.length,
    pending: all.filter((b) => b.bidStatus === 'pending').length,
    selected: all.filter((b) => b.bidStatus === 'selected').length,
    completed: all.filter((b) => b.bidStatus === 'completed').length,
    lost: all.filter((b) => b.bidStatus === 'lost').length
  }
})

function formatDate(isoString) {
  const d = new Date(isoString)
  return d.toLocaleString('zh-CN', {
    month: '2-digit',
    day: '2-digit',
    hour: '2-digit',
    minute: '2-digit'
  })
}
</script>

<template>
  <div class="workbench">
    <section class="panel workbench-header">
      <div class="section-heading">
        <div>
          <p class="eyebrow">服务者专属</p>
          <h2>服务者工作台</h2>
        </div>
        <BriefcaseBusiness :size="24" />
      </div>

      <div class="workbench-controls">
        <select v-model="selectedProviderId">
          <option value="" disabled>选择服务者身份</option>
          <option v-for="provider in providerOptions" :key="provider.id" :value="provider.id">
            {{ provider.name }}
          </option>
        </select>
        <label v-if="selectedProviderId" class="search-box">
          <Search :size="18" />
          <input v-model.trim="searchText" placeholder="搜索需求类型、地址、报价等" />
        </label>
      </div>

      <div v-if="selectedProviderId" class="stats-grid mini five">
        <article class="stat-card">
          <Clock :size="18" />
          <span>报价总数</span>
          <strong>{{ stats.total }}</strong>
        </article>
        <article class="stat-card">
          <XCircle :size="18" />
          <span>待选</span>
          <strong>{{ stats.pending }}</strong>
        </article>
        <article class="stat-card">
          <CheckCircle2 :size="18" />
          <span>已被选中</span>
          <strong>{{ stats.selected }}</strong>
        </article>
        <article class="stat-card">
          <Star :size="18" />
          <span>已完成</span>
          <strong>{{ stats.completed }}</strong>
        </article>
        <article class="stat-card">
          <ThumbsDown :size="18" />
          <span>未中标</span>
          <strong>{{ stats.lost }}</strong>
        </article>
      </div>
    </section>

    <div v-if="!selectedProviderId" class="empty-state large">
      请先在上方选择您的服务者身份，即可查看您的全部报价记录。
    </div>

    <template v-else>
      <section class="panel bid-section">
        <div class="section-heading">
          <div>
            <span class="section-tag pending">
              <Clock :size="16" />
              报价中待选
            </span>
            <p class="section-desc">您已提交报价，等待需求方选择</p>
          </div>
          <strong class="count-badge">{{ pendingBids.length }} 条</strong>
        </div>

        <div v-if="!pendingBids.length" class="empty-state">暂无待选报价。</div>

        <article v-for="bid in pendingBids" :key="bid.id" class="bid-record-card">
          <header>
            <div>
              <span class="type-badge">{{ bid.request?.type }}</span>
              <h3>{{ bid.request?.area }}</h3>
            </div>
            <span :class="['status-pill', bid.request?.status]">
              {{ requestStatuses[bid.request?.status] }}
            </span>
          </header>

          <p class="description">{{ bid.request?.description }}</p>

          <dl class="meta-grid">
            <div>
              <dt>期望时间</dt>
              <dd>{{ bid.request?.expectedTime }}</dd>
            </div>
            <div>
              <dt>预算</dt>
              <dd>{{ bid.request?.budget }}</dd>
            </div>
            <div>
              <dt>我的报价</dt>
              <dd class="my-amount">{{ bid.amount }}</dd>
            </div>
            <div>
              <dt>报价时间</dt>
              <dd>{{ formatDate(bid.createdAt) }}</dd>
            </div>
          </dl>

          <div class="promise-row">
            <span class="promise-label">我的承诺：</span>
            <p>{{ bid.promise }}</p>
          </div>
        </article>
      </section>

      <section class="panel bid-section selected-section">
        <div class="section-heading">
          <div>
            <span class="section-tag selected">
              <CheckCircle2 :size="16" />
              已被选中
            </span>
            <p class="section-desc">需求方已选中您的报价，可联系需求方</p>
          </div>
          <strong class="count-badge">{{ selectedBids.length }} 条</strong>
        </div>

        <div v-if="!selectedBids.length" class="empty-state">暂无已选中的报价。</div>

        <article v-for="bid in selectedBids" :key="bid.id" class="bid-record-card highlight">
          <header>
            <div>
              <span class="type-badge">{{ bid.request?.type }}</span>
              <h3>{{ bid.request?.area }}</h3>
            </div>
            <span :class="['status-pill', bid.request?.status]">
              {{ requestStatuses[bid.request?.status] }}
            </span>
          </header>

          <p class="description">{{ bid.request?.description }}</p>

          <dl class="meta-grid">
            <div>
              <dt>期望时间</dt>
              <dd>{{ bid.request?.expectedTime }}</dd>
            </div>
            <div>
              <dt>预算</dt>
              <dd>{{ bid.request?.budget }}</dd>
            </div>
            <div>
              <dt>成交报价</dt>
              <dd class="my-amount">{{ bid.amount }}</dd>
            </div>
            <div>
              <dt>报价时间</dt>
              <dd>{{ formatDate(bid.createdAt) }}</dd>
            </div>
          </dl>

          <div class="contact-panel">
            <div class="contact-header">
              <Phone :size="18" />
              <strong>需求方联系方式</strong>
            </div>
            <div class="contact-info">
              <div class="contact-item">
                <UserRound :size="16" />
                <span>{{ bid.request?.ownerName }}</span>
              </div>
              <div class="contact-item">
                <Phone :size="16" />
                <span class="contact-value">{{ bid.request?.contact }}</span>
              </div>
            </div>
          </div>

          <div class="promise-row">
            <span class="promise-label">我的承诺：</span>
            <p>{{ bid.promise }}</p>
          </div>

          <div class="action-row">
            <button
              class="primary-button compact"
              type="button"
              @click="emit('complete', bid.requestId)"
            >
              <CheckCircle2 :size="16" />
              标记已完成
            </button>
          </div>
        </article>
      </section>

      <section class="panel bid-section lost-section">
        <div class="section-heading">
          <div>
            <span class="section-tag lost">
              <ThumbsDown :size="16" />
              未中标
            </span>
            <p class="section-desc">需求已成交给其他服务者</p>
          </div>
          <strong class="count-badge">{{ lostBids.length }} 条</strong>
        </div>

        <div v-if="!lostBids.length" class="empty-state">暂无未中标的报价。</div>

        <article v-for="bid in lostBids" :key="bid.id" class="bid-record-card lost">
          <header>
            <div>
              <span class="type-badge">{{ bid.request?.type }}</span>
              <h3>{{ bid.request?.area }}</h3>
            </div>
            <span :class="['status-pill', bid.request?.status]">
              {{ requestStatuses[bid.request?.status] }}
            </span>
          </header>

          <p class="description">{{ bid.request?.description }}</p>

          <dl class="meta-grid">
            <div>
              <dt>期望时间</dt>
              <dd>{{ bid.request?.expectedTime }}</dd>
            </div>
            <div>
              <dt>预算</dt>
              <dd>{{ bid.request?.budget }}</dd>
            </div>
            <div>
              <dt>我的报价</dt>
              <dd>{{ bid.amount }}</dd>
            </div>
            <div>
              <dt>报价时间</dt>
              <dd>{{ formatDate(bid.createdAt) }}</dd>
            </div>
          </dl>

          <div class="promise-row">
            <span class="promise-label">我的承诺：</span>
            <p>{{ bid.promise }}</p>
          </div>
        </article>
      </section>

      <section class="panel bid-section completed-section">
        <div class="section-heading">
          <div>
            <span class="section-tag completed">
              <Star :size="16" />
              已成交完成
            </span>
            <p class="section-desc">已完成的成交订单</p>
          </div>
          <strong class="count-badge">{{ completedBids.length }} 条</strong>
        </div>

        <div v-if="!completedBids.length" class="empty-state">暂无已完成的订单。</div>

        <article v-for="bid in completedBids" :key="bid.id" class="bid-record-card completed">
          <header>
            <div>
              <span class="type-badge">{{ bid.request?.type }}</span>
              <h3>{{ bid.request?.area }}</h3>
            </div>
            <span :class="['status-pill', bid.request?.status]">
              {{ requestStatuses[bid.request?.status] }}
            </span>
          </header>

          <p class="description">{{ bid.request?.description }}</p>

          <dl class="meta-grid">
            <div>
              <dt>期望时间</dt>
              <dd>{{ bid.request?.expectedTime }}</dd>
            </div>
            <div>
              <dt>成交报价</dt>
              <dd class="my-amount">{{ bid.amount }}</dd>
            </div>
            <div>
              <dt>需求方</dt>
              <dd>{{ bid.request?.ownerName }}</dd>
            </div>
            <div>
              <dt>完成时间</dt>
              <dd>{{ formatDate(bid.request?.completedAt) }}</dd>
            </div>
          </dl>

          <div class="contact-panel">
            <div class="contact-header">
              <Phone :size="18" />
              <strong>需求方联系方式</strong>
            </div>
            <div class="contact-info">
              <div class="contact-item">
                <UserRound :size="16" />
                <span>{{ bid.request?.ownerName }}</span>
              </div>
              <div class="contact-item">
                <Phone :size="16" />
                <span class="contact-value">{{ bid.request?.contact }}</span>
              </div>
            </div>
          </div>

          <div class="promise-row">
            <span class="promise-label">我的承诺：</span>
            <p>{{ bid.promise }}</p>
          </div>
        </article>
      </section>
    </template>
  </div>
</template>
