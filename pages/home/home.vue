<template>
  <view class="page">
    <view class="page-inner">
      <view class="hero">
        <view class="hero-eyebrow">READING JOURNAL</view>
        <view class="hero-title">在书页之间，留下思考。</view>
        <view class="hero-subtitle">记录每一次阅读共鸣，也收藏值得重读的文字</view>

        <view class="stats-row">
          <view class="stat-item">
            <view class="stat-value">{{ notes.length }}</view>
            <view class="stat-label">读书笔记</view>
          </view>
          <view class="stat-item">
            <view class="stat-value">{{ authorCount }}</view>
            <view class="stat-label">涉及作者</view>
          </view>
          <view class="stat-item">
            <view class="stat-value">{{ favoriteCount }}</view>
            <view class="stat-label">我的收藏</view>
          </view>
        </view>
      </view>

      <view class="search-panel">
        <view class="search-icon"></view>
        <input
          v-model.trim="keyword"
          class="search-input"
          type="text"
          placeholder="搜索书名、作者或心得"
          confirm-type="search"
        />
        <text v-if="keyword" class="clear-button" @click="clearKeyword">×</text>
      </view>

      <view class="filter-row">
        <view class="filter-tabs">
          <button
            class="filter-tab"
            :class="{ active: activeFilter === 'all' }"
            @click="activeFilter = 'all'"
          >全部笔记</button>
          <button
            class="filter-tab"
            :class="{ active: activeFilter === 'favorite' }"
            @click="activeFilter = 'favorite'"
          >只看收藏</button>
        </view>

        <picker mode="selector" :range="sortOptions" range-key="label" @change="changeSort">
          <view class="sort-picker">{{ currentSortLabel }}<text class="picker-arrow">⌄</text></view>
        </picker>
      </view>

      <scroll-view scroll-x class="status-scroll" :show-scrollbar="false">
        <view class="status-list">
          <view
            v-for="status in statusFilters"
            :key="status"
            class="status-filter"
            :class="{ active: statusFilter === status }"
            @click="statusFilter = status"
          >{{ status === '全部' ? '全部状态' : status }}</view>
        </view>
      </scroll-view>

      <view class="list-heading">
        <text>笔记列表</text>
        <text class="result-count">{{ filteredNotes.length }} 篇</text>
      </view>

      <view v-if="filteredNotes.length" class="note-list">
        <view
          v-for="note in filteredNotes"
          :key="note.id"
          class="note-card"
          @click="openDetail(note.id)"
        >
          <view class="book-heading">
            <view class="book-monogram">{{ note.title.charAt(0) }}</view>
            <view class="book-info">
              <view class="note-title">《{{ note.title }}》</view>
              <view class="note-author">{{ note.author }}</view>
            </view>
            <button
              class="favorite-button"
              :class="{ active: note.favorite }"
              @click.stop="toggleFavorite(note.id)"
            >{{ note.favorite ? '★' : '☆' }}</button>
          </view>

          <view class="card-tags">
            <text class="status-tag" :class="getStatusClass(note.status)">{{ note.status }}</text>
            <view v-if="note.rating" class="rating-stars">
              <text
                v-for="star in 5"
                :key="star"
                class="star"
                :class="{ active: star <= note.rating }"
              >★</text>
            </view>
            <text v-else class="no-rating">暂未评分</text>
          </view>

          <view class="note-content">{{ note.content }}</view>

          <view class="note-footer">
            <text class="note-date">{{ note.date }}</text>
            <text class="read-more">阅读全文 →</text>
          </view>
        </view>
      </view>

      <view v-else class="empty-state">
        <view class="empty-symbol">“</view>
        <view class="empty-title">没有找到相关笔记</view>
        <view class="empty-subtitle">换个关键词，或清除当前筛选条件试试</view>
        <button class="reset-button" @click="resetFilters">查看全部笔记</button>
      </view>
    </view>

    <button class="create-button" @click="createNote">
      <text class="create-plus">+</text>写笔记
    </button>
  </view>
</template>

<script>
export default {
  data() {
    return {
      keyword: '',
      activeFilter: 'all',
      statusFilter: '全部',
      sortBy: 'newest',
      statusFilters: ['全部', '想读', '在读', '已读'],
      sortOptions: [
        { value: 'newest', label: '最新优先' },
        { value: 'oldest', label: '最早优先' },
        { value: 'rating', label: '评分最高' },
        { value: 'title', label: '按书名排序' }
      ],
      notes: [
        {
          id: 1,
          title: '遮天',
          author: '辰东',
          content: '九龙拉棺的开局把悬念拉满，叶凡从地球被带到北斗星域，一路从荒古禁地走到成仙路。最打动我的是“登天路，踏歌行，弹指遮天”这句，把一个人逆天而行的气魄写尽了。',
          date: '2026-12-08',
          status: '已读',
          rating: 5,
          favorite: true
        },
        {
          id: 2,
          title: '完美世界',
          author: '辰东',
          content: '石昊从大荒走出，在最残酷的环境里一次次打破极限。独断万古的结局很有冲击力，热血背后始终带着守护亲人和故土的执念。',
          date: '2026-12-07',
          status: '已读',
          rating: 5,
          favorite: false
        },
        {
          id: 3,
          title: '吞噬星空',
          author: '我吃西红柿',
          content: '罗峰从地球武者一步步走向宇宙，升级体系清晰，星际世界的尺度也不断展开。最让我印象深刻的是他始终牵挂家人，力量增长并没有让人物失去最初的温度。',
          date: '2026-12-06',
          status: '在读',
          rating: 4,
          favorite: true
        },
        {
          id: 4,
          title: '莽荒纪',
          author: '我吃西红柿',
          content: '纪宁从燕山少年成长为执掌剑道的强者，三界战争把个人修行和家园存亡连在一起。女娲阵营与无间门的对抗格局很大，但余薇与纪宁的感情线让故事保留了细腻的一面。',
          date: '2026-12-05',
          status: '已读',
          rating: 4,
          favorite: false
        },
        {
          id: 5,
          title: '诡秘之主',
          author: '爱潜水的乌贼',
          content: '蒸汽与神秘交织的世界很新鲜，二十二条神之途径和扮演法让力量体系充满探索感。克莱恩一次次以不同身份前行，最难得的是无论走得多远，他始终没有丢掉对他人的善意。',
          date: '2026-12-04',
          status: '已读',
          rating: 5,
          favorite: true
        }
      ]
    }
  },
  onLoad() {
    const savedNotes = uni.getStorageSync('readingNotes')
    if (Array.isArray(savedNotes)) {
      this.notes = this.normalizeNotes(savedNotes)
    } else {
      uni.setStorageSync('readingNotes', this.notes)
    }
  },
  onShow() {
    this.loadNotes()
  },
  computed: {
    authorCount() {
      return new Set(this.notes.map(note => note.author)).size
    },
    favoriteCount() {
      return this.notes.filter(note => note.favorite).length
    },
    currentSortLabel() {
      const current = this.sortOptions.find(item => item.value === this.sortBy)
      return current ? current.label : '最新优先'
    },
    filteredNotes() {
      const keyword = this.keyword.trim().toLowerCase()
      let result = this.notes.filter(note => {
        const matchesKeyword = !keyword || [note.title, note.author, note.content].some(text => {
          return String(text).toLowerCase().includes(keyword)
        })
        const matchesFavorite = this.activeFilter !== 'favorite' || note.favorite
        const matchesStatus = this.statusFilter === '全部' || note.status === this.statusFilter
        return matchesKeyword && matchesFavorite && matchesStatus
      })

      result = result.slice().sort((a, b) => {
        if (this.sortBy === 'oldest') return a.date.localeCompare(b.date)
        if (this.sortBy === 'rating') return b.rating - a.rating || b.date.localeCompare(a.date)
        if (this.sortBy === 'title') return a.title.localeCompare(b.title, 'zh-CN')
        return b.date.localeCompare(a.date) || Number(b.id) - Number(a.id)
      })

      return result
    }
  },
  methods: {
    normalizeNotes(notes) {
      return notes.map(note => ({
        ...note,
        status: note.status || '已读',
        rating: Number(note.rating) || 0,
        favorite: Boolean(note.favorite)
      }))
    },
    loadNotes() {
      const savedNotes = uni.getStorageSync('readingNotes')
      if (Array.isArray(savedNotes)) {
        this.notes = this.normalizeNotes(savedNotes)
      }
    },
    clearKeyword() {
      this.keyword = ''
    },
    resetFilters() {
      this.keyword = ''
      this.activeFilter = 'all'
      this.statusFilter = '全部'
    },
    changeSort(event) {
      this.sortBy = this.sortOptions[Number(event.detail.value)].value
    },
    getStatusClass(status) {
      if (status === '在读') return 'status-reading'
      if (status === '想读') return 'status-wishlist'
      return 'status-finished'
    },
    toggleFavorite(id) {
      const index = this.notes.findIndex(note => Number(note.id) === Number(id))
      if (index === -1) return

      const updatedNote = {
        ...this.notes[index],
        favorite: !this.notes[index].favorite
      }
      this.notes.splice(index, 1, updatedNote)
      uni.setStorageSync('readingNotes', this.notes)
    },
    openDetail(id) {
      uni.navigateTo({
        url: `/pages/detail/detail?id=${id}`
      })
    },
    createNote() {
      uni.navigateTo({
        url: '/pages/form/form'
      })
    }
  }
}
</script>

<style>
.page {
  min-height: 100vh;
  padding: 32rpx 32rpx calc(160rpx + env(safe-area-inset-bottom));
  box-sizing: border-box;
  background: #f4f1ea;
}

.page-inner {
  max-width: 960px;
  margin: 0 auto;
}

.hero {
  position: relative;
  overflow: hidden;
  padding: 48rpx 48rpx 96rpx;
  color: #ffffff;
  background: linear-gradient(135deg, #101a31 0%, #1d2b49 62%, #303553 100%);
  border: 1rpx solid rgba(201, 169, 106, 0.35);
  border-radius: 28rpx;
  box-shadow: 0 20rpx 48rpx rgba(16, 26, 49, 0.16);
  box-sizing: border-box;
}

.hero::after {
  position: absolute;
  top: -120rpx;
  right: -80rpx;
  width: 340rpx;
  height: 340rpx;
  content: '';
  border: 1rpx solid rgba(201, 169, 106, 0.25);
  border-radius: 50%;
  box-shadow: 0 0 0 36rpx rgba(201, 169, 106, 0.04), 0 0 0 72rpx rgba(201, 169, 106, 0.03);
}

.hero-eyebrow {
  position: relative;
  z-index: 1;
  margin-bottom: 20rpx;
  color: #c9a96a;
  font-size: 20rpx;
  letter-spacing: 6rpx;
}

.hero-title {
  position: relative;
  z-index: 1;
  margin-bottom: 16rpx;
  font-size: 46rpx;
  font-weight: 600;
  letter-spacing: 2rpx;
}

.hero-subtitle {
  position: relative;
  z-index: 1;
  color: rgba(255, 255, 255, 0.65);
  font-size: 24rpx;
  line-height: 1.7;
}

.stats-row {
  position: relative;
  z-index: 1;
  display: flex;
  margin-top: 44rpx;
}

.stat-item {
  min-width: 160rpx;
  padding-right: 40rpx;
  margin-right: 40rpx;
  border-right: 1rpx solid rgba(255, 255, 255, 0.15);
}

.stat-item:last-child {
  padding-right: 0;
  margin-right: 0;
  border-right: none;
}

.stat-value {
  margin-bottom: 6rpx;
  color: #e4c88e;
  font-size: 38rpx;
  font-weight: 600;
}

.stat-label {
  color: rgba(255, 255, 255, 0.55);
  font-size: 22rpx;
}

.search-panel {
  position: relative;
  z-index: 2;
  display: flex;
  align-items: center;
  height: 96rpx;
  padding: 0 28rpx;
  margin: -48rpx 24rpx 32rpx;
  background: #fffefb;
  border: 1rpx solid rgba(29, 43, 73, 0.06);
  border-radius: 20rpx;
  box-shadow: 0 12rpx 36rpx rgba(16, 26, 49, 0.12);
  box-sizing: border-box;
}

.search-icon {
  position: relative;
  flex-shrink: 0;
  width: 26rpx;
  height: 26rpx;
  margin-right: 22rpx;
  border: 3rpx solid #8c8490;
  border-radius: 50%;
}

.search-icon::after {
  position: absolute;
  right: -10rpx;
  bottom: -7rpx;
  width: 12rpx;
  height: 3rpx;
  content: '';
  background: #8c8490;
  transform: rotate(45deg);
}

.search-input {
  flex: 1;
  height: 96rpx;
  color: #1d2b49;
  font-size: 27rpx;
}

.clear-button {
  padding: 0 8rpx 0 24rpx;
  color: #9a9297;
  font-size: 42rpx;
}

.filter-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 20rpx;
}

.filter-tabs {
  display: flex;
  padding: 6rpx;
  background: #e9e4db;
  border-radius: 14rpx;
}

.filter-tab {
  padding: 0 26rpx;
  margin: 0;
  color: #766f72;
  font-size: 24rpx;
  line-height: 60rpx;
  background: transparent;
  border-radius: 10rpx;
}

.filter-tab::after,
.favorite-button::after,
.reset-button::after,
.create-button::after {
  border: none;
}

.filter-tab.active {
  color: #ffffff;
  background: #1d2b49;
  box-shadow: 0 6rpx 16rpx rgba(16, 26, 49, 0.16);
}

.sort-picker {
  padding: 16rpx 0 16rpx 20rpx;
  color: #5f5962;
  font-size: 24rpx;
}

.picker-arrow {
  padding-left: 10rpx;
  color: #a5844e;
  font-size: 28rpx;
}

.status-scroll {
  width: 100%;
  margin-bottom: 32rpx;
  white-space: nowrap;
}

.status-list {
  display: inline-flex;
  gap: 14rpx;
  padding-bottom: 4rpx;
}

.status-filter {
  padding: 12rpx 26rpx;
  color: #766f72;
  font-size: 24rpx;
  background: rgba(255, 255, 255, 0.65);
  border: 1rpx solid #e1dcd2;
  border-radius: 30rpx;
}

.status-filter.active {
  color: #8a672e;
  background: #f2e6ce;
  border-color: #c9a96a;
}

.list-heading {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 20rpx;
  color: #1d2b49;
  font-size: 30rpx;
  font-weight: 600;
}

.result-count {
  color: #9a9297;
  font-size: 22rpx;
  font-weight: 400;
}

.note-list {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 24rpx;
}

.note-card {
  display: flex;
  flex-direction: column;
  min-width: 0;
  padding: 30rpx;
  background: #fffefb;
  border: 1rpx solid rgba(29, 43, 73, 0.07);
  border-radius: 22rpx;
  box-shadow: 0 10rpx 28rpx rgba(16, 26, 49, 0.06);
  box-sizing: border-box;
  transition: transform 0.2s, box-shadow 0.2s;
}

.note-card:hover {
  transform: translateY(-4rpx);
  box-shadow: 0 16rpx 36rpx rgba(16, 26, 49, 0.11);
}

.book-heading {
  display: flex;
  align-items: center;
}

.book-monogram {
  display: flex;
  flex-shrink: 0;
  align-items: center;
  justify-content: center;
  width: 76rpx;
  height: 88rpx;
  margin-right: 20rpx;
  color: #e4c88e;
  font-size: 34rpx;
  font-weight: 600;
  background: linear-gradient(145deg, #16223c, #2c3858);
  border-radius: 8rpx 16rpx 16rpx 8rpx;
  box-shadow: inset 4rpx 0 #c9a96a;
}

.book-info {
  flex: 1;
  min-width: 0;
}

.note-title {
  overflow: hidden;
  margin-bottom: 8rpx;
  color: #18243d;
  font-size: 31rpx;
  font-weight: 600;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.note-author {
  color: #8a8288;
  font-size: 23rpx;
}

.favorite-button {
  flex-shrink: 0;
  width: 64rpx;
  height: 64rpx;
  padding: 0;
  margin: 0 0 0 12rpx;
  color: #b9b2b4;
  font-size: 42rpx;
  line-height: 60rpx;
  background: transparent;
}

.favorite-button.active {
  color: #c39a52;
}

.card-tags {
  display: flex;
  align-items: center;
  min-height: 44rpx;
  margin: 26rpx 0 18rpx;
}

.status-tag {
  padding: 6rpx 16rpx;
  margin-right: 18rpx;
  font-size: 21rpx;
  border-radius: 8rpx;
}

.status-finished {
  color: #48675a;
  background: #e7efe9;
}

.status-reading {
  color: #8a672e;
  background: #f4ead6;
}

.status-wishlist {
  color: #625d82;
  background: #ebe8f2;
}

.rating-stars {
  display: flex;
  gap: 2rpx;
}

.star {
  color: #ded8cf;
  font-size: 24rpx;
}

.star.active {
  color: #c39a52;
}

.no-rating {
  color: #aaa2a5;
  font-size: 22rpx;
}

.note-content {
  flex: 1;
  color: #55505a;
  font-size: 26rpx;
  line-height: 1.85;
  display: -webkit-box;
  overflow: hidden;
  -webkit-box-orient: vertical;
  -webkit-line-clamp: 3;
}

.note-footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding-top: 22rpx;
  margin-top: 24rpx;
  border-top: 1rpx solid #eee9e0;
}

.note-date {
  color: #aaa2a5;
  font-size: 22rpx;
}

.read-more {
  color: #9a763c;
  font-size: 23rpx;
}

.empty-state {
  padding: 100rpx 24rpx;
  text-align: center;
}

.empty-symbol {
  height: 72rpx;
  color: #c9a96a;
  font-family: Georgia, serif;
  font-size: 100rpx;
  line-height: 1;
}

.empty-title {
  margin: 20rpx 0 12rpx;
  color: #1d2b49;
  font-size: 30rpx;
  font-weight: 600;
}

.empty-subtitle {
  color: #999095;
  font-size: 24rpx;
}

.reset-button {
  width: 240rpx;
  padding: 0;
  margin-top: 32rpx;
  color: #ffffff;
  font-size: 24rpx;
  line-height: 72rpx;
  background: #1d2b49;
  border-radius: 36rpx;
}

.create-button {
  position: fixed;
  right: 40rpx;
  bottom: calc(40rpx + env(safe-area-inset-bottom));
  z-index: 10;
  width: auto;
  padding: 0 34rpx;
  margin: 0;
  color: #17223a;
  font-size: 27rpx;
  font-weight: 600;
  line-height: 92rpx;
  background: linear-gradient(135deg, #dfc38b, #c39a52);
  border-radius: 46rpx;
  box-shadow: 0 14rpx 36rpx rgba(128, 94, 42, 0.3);
}

.create-plus {
  padding-right: 12rpx;
  font-size: 40rpx;
  font-weight: 400;
  vertical-align: -2rpx;
}

@media screen and (max-width: 520px) {
  .page {
    padding-right: 24rpx;
    padding-left: 24rpx;
  }

  .hero {
    padding: 40rpx 32rpx 88rpx;
  }

  .hero-title {
    font-size: 38rpx;
  }

  .stat-item {
    min-width: 0;
    padding-right: 28rpx;
    margin-right: 28rpx;
  }

  .search-panel {
    margin-right: 12rpx;
    margin-left: 12rpx;
  }

  .filter-tab {
    padding: 0 20rpx;
  }

  .note-list {
    grid-template-columns: 1fr;
  }

  .create-button {
    right: 28rpx;
  }
}
</style>
