<template>
  <view class="page">
    <view v-if="note" class="page-inner">
      <view class="detail-hero">
        <view class="hero-eyebrow">BOOK NOTES · NO. {{ note.id }}</view>
        <view class="book-title">《{{ note.title }}》</view>
        <view class="book-author">{{ note.author }}<text class="author-label"> 著</text></view>

        <view class="hero-meta">
          <text class="hero-status">{{ note.status }}</text>
          <text class="hero-date">记录于 {{ note.date }}</text>
        </view>

        <view class="hero-bottom">
          <view v-if="note.rating" class="hero-rating">
            <text
              v-for="star in 5"
              :key="star"
              class="hero-star"
              :class="{ active: star <= note.rating }"
            >★</text>
            <text class="rating-number">{{ note.rating }}.0</text>
          </view>
          <view v-else class="no-rating">暂未评分</view>

          <button class="favorite-button" :class="{ active: note.favorite }" @click="toggleFavorite">
            <text>{{ note.favorite ? '★' : '☆' }}</text>
            {{ note.favorite ? '已收藏' : '收藏' }}
          </button>
        </view>
      </view>

      <view class="content-card">
        <view class="content-heading">
          <view class="section-title">读书心得</view>
          <view class="section-en">THOUGHTS & REFLECTIONS</view>
        </view>
        <view class="quote-mark">“</view>
        <view class="content-text">{{ note.content }}</view>
        <view class="content-footer">
          <view class="footer-line"></view>
          <text>愿每一次阅读，都有所得</text>
        </view>
      </view>
    </view>

    <view v-else class="empty-state">
      <view class="empty-symbol">“</view>
      <view class="empty-text">笔记不存在或已被删除</view>
      <button class="back-button" @click="goBack">返回首页</button>
    </view>

    <view v-if="note" class="bottom-actions">
      <view class="actions-inner">
        <button class="action-button copy-button" @click="copyNote">复制笔记</button>
        <button class="action-button edit-button" @click="editNote">编辑笔记</button>
        <button class="action-button delete-button" @click="deleteNote">删除</button>
      </view>
    </view>
  </view>
</template>

<script>
export default {
  data() {
    return {
      noteId: null,
      note: null
    }
  },
  onLoad(options) {
    this.noteId = Number(options.id)
    this.loadNote()
  },
  onShow() {
    if (this.noteId !== null) {
      this.loadNote()
    }
  },
  methods: {
    loadNote() {
      const savedNotes = uni.getStorageSync('readingNotes')
      const notes = Array.isArray(savedNotes) ? savedNotes : []
      const currentNote = notes.find(item => Number(item.id) === this.noteId)

      this.note = currentNote ? {
        ...currentNote,
        status: currentNote.status || '已读',
        rating: Number(currentNote.rating) || 0,
        favorite: Boolean(currentNote.favorite)
      } : null

      if (currentNote) {
        uni.setNavigationBarTitle({
          title: currentNote.title
        })
      }
    },
    toggleFavorite() {
      const savedNotes = uni.getStorageSync('readingNotes')
      const notes = Array.isArray(savedNotes) ? savedNotes : []
      const index = notes.findIndex(item => Number(item.id) === this.noteId)
      if (index === -1) return

      const favorite = !this.note.favorite
      notes.splice(index, 1, {
        ...notes[index],
        favorite
      })
      this.note = {
        ...this.note,
        favorite
      }
      uni.setStorageSync('readingNotes', notes)
    },
    copyNote() {
      if (!this.note) return

      const rating = this.note.rating ? `${this.note.rating} 星` : '暂未评分'
      const text = `《${this.note.title}》\n作者：${this.note.author}\n日期：${this.note.date}\n状态：${this.note.status}\n评分：${rating}\n\n读书心得：\n${this.note.content}`
      uni.setClipboardData({
        data: text,
        success: () => {
          uni.showToast({
            title: '笔记已复制',
            icon: 'success'
          })
        },
        fail: () => {
          uni.showToast({
            title: '复制失败，请重试',
            icon: 'none'
          })
        }
      })
    },
    editNote() {
      if (!this.note) return

      uni.navigateTo({
        url: `/pages/form/form?id=${this.noteId}`
      })
    },
    deleteNote() {
      if (!this.note) return

      uni.showModal({
        title: '删除笔记',
        content: `确定删除《${this.note.title}》吗？此操作无法撤销。`,
        confirmText: '删除',
        confirmColor: '#b45555',
        success: result => {
          if (!result.confirm) return

          const savedNotes = uni.getStorageSync('readingNotes')
          const notes = Array.isArray(savedNotes) ? savedNotes : []
          const remainingNotes = notes.filter(item => Number(item.id) !== this.noteId)

          uni.setStorageSync('readingNotes', remainingNotes)
          uni.showToast({
            title: '已删除',
            icon: 'success'
          })
          setTimeout(() => {
            this.goBack()
          }, 500)
        }
      })
    },
    goBack() {
      uni.navigateBack({
        delta: 1,
        fail: () => {
          uni.reLaunch({
            url: '/pages/home/home'
          })
        }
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
  max-width: 860px;
  margin: 0 auto;
}

.detail-hero {
  position: relative;
  overflow: hidden;
  padding: 48rpx;
  color: #ffffff;
  background: linear-gradient(135deg, #101a31 0%, #1d2b49 62%, #303553 100%);
  border: 1rpx solid rgba(201, 169, 106, 0.35);
  border-radius: 28rpx;
  box-shadow: 0 20rpx 48rpx rgba(16, 26, 49, 0.16);
  box-sizing: border-box;
}

.detail-hero::after {
  position: absolute;
  top: -120rpx;
  right: -60rpx;
  width: 320rpx;
  height: 320rpx;
  content: '';
  border: 1rpx solid rgba(201, 169, 106, 0.22);
  border-radius: 50%;
  box-shadow: 0 0 0 36rpx rgba(201, 169, 106, 0.04), 0 0 0 72rpx rgba(201, 169, 106, 0.03);
}

.hero-eyebrow {
  position: relative;
  z-index: 1;
  margin-bottom: 24rpx;
  color: #c9a96a;
  font-size: 20rpx;
  letter-spacing: 4rpx;
}

.book-title {
  position: relative;
  z-index: 1;
  margin-bottom: 18rpx;
  font-size: 48rpx;
  font-weight: 600;
  line-height: 1.4;
  letter-spacing: 2rpx;
}

.book-author {
  position: relative;
  z-index: 1;
  color: rgba(255, 255, 255, 0.82);
  font-size: 27rpx;
}

.author-label {
  color: rgba(255, 255, 255, 0.45);
  font-size: 23rpx;
}

.hero-meta {
  position: relative;
  z-index: 1;
  display: flex;
  align-items: center;
  margin-top: 34rpx;
}

.hero-status {
  padding: 7rpx 18rpx;
  margin-right: 20rpx;
  color: #e4c88e;
  font-size: 22rpx;
  border: 1rpx solid rgba(228, 200, 142, 0.4);
  border-radius: 8rpx;
}

.hero-date {
  color: rgba(255, 255, 255, 0.48);
  font-size: 23rpx;
}

.hero-bottom {
  position: relative;
  z-index: 1;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding-top: 28rpx;
  margin-top: 30rpx;
  border-top: 1rpx solid rgba(255, 255, 255, 0.12);
}

.hero-rating {
  display: flex;
  align-items: center;
}

.hero-star {
  color: rgba(255, 255, 255, 0.18);
  font-size: 29rpx;
}

.hero-star.active {
  color: #e4c88e;
}

.rating-number {
  padding-left: 14rpx;
  color: #e4c88e;
  font-size: 24rpx;
}

.no-rating {
  color: rgba(255, 255, 255, 0.45);
  font-size: 23rpx;
}

.favorite-button {
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 0 22rpx;
  margin: 0;
  color: rgba(255, 255, 255, 0.68);
  font-size: 23rpx;
  line-height: 58rpx;
  background: rgba(255, 255, 255, 0.08);
  border: 1rpx solid rgba(255, 255, 255, 0.14);
  border-radius: 30rpx;
}

.favorite-button text {
  padding-right: 8rpx;
  font-size: 28rpx;
}

.favorite-button.active {
  color: #e4c88e;
  background: rgba(201, 169, 106, 0.12);
  border-color: rgba(201, 169, 106, 0.35);
}

.favorite-button::after,
.action-button::after,
.back-button::after {
  border: none;
}

.content-card {
  position: relative;
  overflow: hidden;
  padding: 40rpx 44rpx;
  margin-top: 28rpx;
  background: #fffefb;
  border: 1rpx solid rgba(29, 43, 73, 0.07);
  border-radius: 24rpx;
  box-shadow: 0 10rpx 28rpx rgba(16, 26, 49, 0.06);
  box-sizing: border-box;
}

.content-heading {
  position: relative;
  z-index: 1;
}

.section-title {
  margin-bottom: 8rpx;
  color: #1d2b49;
  font-size: 32rpx;
  font-weight: 600;
}

.section-en {
  color: #b59b70;
  font-size: 17rpx;
  letter-spacing: 3rpx;
}

.quote-mark {
  position: absolute;
  top: 60rpx;
  right: 34rpx;
  color: #f0e8da;
  font-family: Georgia, serif;
  font-size: 180rpx;
  line-height: 1;
}

.content-text {
  position: relative;
  z-index: 1;
  padding-top: 36rpx;
  color: #45414a;
  font-size: 29rpx;
  line-height: 2;
  white-space: pre-wrap;
  word-break: break-word;
}

.content-footer {
  display: flex;
  align-items: center;
  margin-top: 44rpx;
  color: #aaa0a0;
  font-size: 21rpx;
}

.footer-line {
  width: 48rpx;
  height: 1rpx;
  margin-right: 16rpx;
  background: #c9a96a;
}

.bottom-actions {
  position: fixed;
  right: 0;
  bottom: 0;
  left: 0;
  z-index: 10;
  padding: 18rpx 32rpx calc(18rpx + env(safe-area-inset-bottom));
  background: rgba(255, 254, 251, 0.96);
  border-top: 1rpx solid rgba(29, 43, 73, 0.08);
  box-shadow: 0 -8rpx 28rpx rgba(16, 26, 49, 0.07);
  box-sizing: border-box;
}

.actions-inner {
  display: flex;
  max-width: 860px;
  margin: 0 auto;
  gap: 16rpx;
}

.action-button {
  flex: 1;
  padding: 0 12rpx;
  margin: 0;
  font-size: 25rpx;
  line-height: 80rpx;
  border-radius: 14rpx;
}

.copy-button {
  color: #5f5962;
  background: #eee9e0;
}

.edit-button {
  color: #ffffff;
  background: #1d2b49;
}

.delete-button {
  color: #a94f4f;
  background: #f6e9e6;
}

.empty-state {
  padding-top: 180rpx;
  text-align: center;
}

.empty-symbol {
  height: 90rpx;
  color: #c9a96a;
  font-family: Georgia, serif;
  font-size: 120rpx;
}

.empty-text {
  margin-top: 24rpx;
  color: #8e858b;
  font-size: 27rpx;
}

.back-button {
  width: 240rpx;
  padding: 0;
  margin-top: 40rpx;
  color: #ffffff;
  font-size: 25rpx;
  line-height: 80rpx;
  background: #1d2b49;
  border-radius: 40rpx;
}

@media screen and (max-width: 520px) {
  .page {
    padding-right: 24rpx;
    padding-left: 24rpx;
  }

  .detail-hero {
    padding: 40rpx 32rpx;
  }

  .book-title {
    font-size: 40rpx;
  }

  .content-card {
    padding: 34rpx 28rpx;
  }

  .bottom-actions {
    padding-right: 20rpx;
    padding-left: 20rpx;
  }

  .actions-inner {
    gap: 12rpx;
  }

  .action-button {
    font-size: 24rpx;
  }
}
</style>
