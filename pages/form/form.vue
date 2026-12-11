<template>
  <view class="page">
    <view class="page-inner">
      <view class="form-heading">
        <view class="heading-eyebrow">{{ isEdit ? 'EDIT YOUR NOTES' : 'A NEW READING NOTE' }}</view>
        <view class="heading-title">{{ isEdit ? '完善你的阅读记录' : '记录此刻的阅读感受' }}</view>
        <view class="heading-subtitle">不必写得宏大，真实的想法就值得留下</view>
      </view>

      <view class="form-card">
        <view class="form-item">
          <view class="form-label"><text class="required">*</text> 书名</view>
          <input
            v-model="title"
            class="form-input"
            type="text"
            maxlength="100"
            placeholder="这次读的是哪一本书？"
            placeholder-class="input-placeholder"
          />
        </view>

        <view class="form-item">
          <view class="form-label"><text class="required">*</text> 作者</view>
          <input
            v-model="author"
            class="form-input"
            type="text"
            maxlength="50"
            placeholder="请输入作者姓名"
            placeholder-class="input-placeholder"
          />
        </view>

        <view class="form-item">
          <view class="form-label">阅读状态</view>
          <view class="status-options">
            <button
              v-for="option in statusOptions"
              :key="option"
              class="status-option"
              :class="{ active: readingStatus === option }"
              @click="readingStatus = option"
            >{{ option }}</button>
          </view>
        </view>

        <view class="form-item">
          <view class="form-label">我的评分</view>
          <view class="rating-panel">
            <view class="rating-stars">
              <button
                v-for="score in 5"
                :key="score"
                class="rating-star"
                :class="{ active: score <= rating }"
                @click="rating = score"
              >★</button>
            </view>
            <view class="rating-text">{{ ratingText }}</view>
          </view>
        </view>

        <view class="form-item">
          <view class="form-label"><text class="required">*</text> 读书心得</view>
          <textarea
            v-model="content"
            class="form-textarea"
            maxlength="2000"
            placeholder="记录你的想法、感受，或一句值得反复读的话……"
            placeholder-class="input-placeholder"
          />
          <view class="word-count">{{ content.length }} / 2000</view>
        </view>

        <view class="favorite-setting">
          <view>
            <view class="favorite-title">收藏这篇笔记</view>
            <view class="favorite-description">收藏后可在首页快速筛选</view>
          </view>
          <switch :checked="favorite" color="#b78d4b" @change="changeFavorite" />
        </view>

        <view v-if="!isEdit" class="date-tip">保存后将自动记录今天的日期</view>

        <view class="form-actions">
          <button class="cancel-button" @click="goBack">取消</button>
          <button class="save-button" :disabled="saving" @click="saveNote">
            {{ saving ? '保存中...' : '保存笔记' }}
          </button>
        </view>
      </view>
    </view>
  </view>
</template>

<script>
export default {
  data() {
    return {
      noteId: null,
      title: '',
      author: '',
      content: '',
      readingStatus: '在读',
      rating: 0,
      favorite: false,
      statusOptions: ['想读', '在读', '已读'],
      saving: false
    }
  },
  computed: {
    isEdit() {
      return this.noteId !== null
    },
    ratingText() {
      const descriptions = [
        '点击星星，为这本书评分',
        '还需斟酌',
        '有可取之处',
        '值得一读',
        '非常喜欢',
        '强烈推荐'
      ]
      return descriptions[this.rating]
    }
  },
  onLoad(options) {
    if (options.id === undefined) {
      uni.setNavigationBarTitle({
        title: '新建笔记'
      })
      return
    }

    this.noteId = Number(options.id)
    uni.setNavigationBarTitle({
      title: '编辑笔记'
    })

    const savedNotes = uni.getStorageSync('readingNotes')
    const notes = Array.isArray(savedNotes) ? savedNotes : []
    const currentNote = notes.find(item => Number(item.id) === this.noteId)

    if (!currentNote) {
      uni.showToast({
        title: '没有找到这条笔记',
        icon: 'none'
      })
      setTimeout(() => {
        this.goBack()
      }, 500)
      return
    }

    this.title = currentNote.title
    this.author = currentNote.author
    this.content = currentNote.content
    this.readingStatus = currentNote.status || '已读'
    this.rating = Number(currentNote.rating) || 0
    this.favorite = Boolean(currentNote.favorite)
  },
  methods: {
    changeFavorite(event) {
      this.favorite = event.detail.value
    },
    saveNote() {
      if (this.saving) return

      const title = this.title.trim()
      const author = this.author.trim()
      const content = this.content.trim()

      if (!title || !author || !content) {
        uni.showToast({
          title: '请完整填写书名、作者和心得',
          icon: 'none'
        })
        return
      }

      this.saving = true
      const savedNotes = uni.getStorageSync('readingNotes')
      const notes = Array.isArray(savedNotes) ? savedNotes : []

      if (this.noteId !== null) {
        const noteIndex = notes.findIndex(item => Number(item.id) === this.noteId)
        if (noteIndex === -1) {
          this.saving = false
          uni.showToast({
            title: '笔记不存在，无法保存',
            icon: 'none'
          })
          return
        }

        notes.splice(noteIndex, 1, {
          ...notes[noteIndex],
          title,
          author,
          content,
          status: this.readingStatus,
          rating: this.rating,
          favorite: this.favorite
        })
      } else {
        const newId = notes.reduce((maxId, item) => {
          return Math.max(maxId, Number(item.id) || 0)
        }, 0) + 1

        notes.unshift({
          id: newId,
          title,
          author,
          content,
          date: this.getCurrentDate(),
          status: this.readingStatus,
          rating: this.rating,
          favorite: this.favorite
        })
      }

      try {
        uni.setStorageSync('readingNotes', notes)
      } catch (error) {
        this.saving = false
        uni.showToast({
          title: '保存失败，请重试',
          icon: 'none'
        })
        return
      }

      uni.showToast({
        title: '保存成功',
        icon: 'success'
      })
      setTimeout(() => {
        this.goBack()
      }, 500)
    },
    getCurrentDate() {
      const now = new Date()
      const year = now.getFullYear()
      const month = String(now.getMonth() + 1).padStart(2, '0')
      const day = String(now.getDate()).padStart(2, '0')
      return `${year}-${month}-${day}`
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
  padding: 40rpx 32rpx 64rpx;
  box-sizing: border-box;
  background: #f4f1ea;
}

.page-inner {
  max-width: 760px;
  margin: 0 auto;
}

.form-heading {
  position: relative;
  padding: 8rpx 8rpx 32rpx;
}

.heading-eyebrow {
  margin-bottom: 14rpx;
  color: #a17d42;
  font-size: 19rpx;
  letter-spacing: 4rpx;
}

.heading-title {
  margin-bottom: 12rpx;
  color: #18243d;
  font-size: 40rpx;
  font-weight: 600;
}

.heading-subtitle {
  color: #91888e;
  font-size: 24rpx;
}

.form-card {
  padding: 12rpx 36rpx 36rpx;
  background: #fffefb;
  border: 1rpx solid rgba(29, 43, 73, 0.07);
  border-radius: 24rpx;
  box-shadow: 0 12rpx 36rpx rgba(16, 26, 49, 0.07);
  box-sizing: border-box;
}

.form-item {
  padding-top: 32rpx;
}

.form-label {
  margin-bottom: 16rpx;
  color: #29344c;
  font-size: 26rpx;
  font-weight: 600;
}

.required {
  padding-right: 5rpx;
  color: #b45555;
}

.form-input {
  height: 88rpx;
  padding: 0 22rpx;
  color: #29344c;
  font-size: 27rpx;
  background: #f8f5ef;
  border: 1rpx solid #e6dfd4;
  border-radius: 12rpx;
  box-sizing: border-box;
}

.input-placeholder {
  color: #b2aaac;
}

.form-textarea {
  width: 100%;
  height: 300rpx;
  padding: 22rpx;
  color: #29344c;
  font-size: 27rpx;
  line-height: 1.8;
  background: #f8f5ef;
  border: 1rpx solid #e6dfd4;
  border-radius: 12rpx;
  box-sizing: border-box;
}

.word-count {
  margin-top: 10rpx;
  color: #aaa1a4;
  font-size: 21rpx;
  text-align: right;
}

.status-options {
  display: flex;
  gap: 16rpx;
}

.status-option {
  flex: 1;
  padding: 0;
  margin: 0;
  color: #7f767c;
  font-size: 25rpx;
  line-height: 76rpx;
  background: #f8f5ef;
  border: 1rpx solid #e6dfd4;
  border-radius: 12rpx;
}

.status-option::after,
.rating-star::after,
.cancel-button::after,
.save-button::after {
  border: none;
}

.status-option.active {
  color: #ffffff;
  background: #1d2b49;
  border-color: #1d2b49;
  box-shadow: 0 6rpx 16rpx rgba(16, 26, 49, 0.16);
}

.rating-panel {
  display: flex;
  align-items: center;
  justify-content: space-between;
  min-height: 80rpx;
  padding: 0 20rpx;
  background: #f8f5ef;
  border: 1rpx solid #e6dfd4;
  border-radius: 12rpx;
}

.rating-stars {
  display: flex;
}

.rating-star {
  width: 54rpx;
  height: 64rpx;
  padding: 0;
  margin: 0;
  color: #dcd5ca;
  font-size: 38rpx;
  line-height: 62rpx;
  background: transparent;
}

.rating-star.active {
  color: #c39a52;
}

.rating-text {
  color: #9b8b75;
  font-size: 22rpx;
}

.favorite-setting {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 28rpx 0;
  margin-top: 28rpx;
  border-top: 1rpx solid #eee8df;
  border-bottom: 1rpx solid #eee8df;
}

.favorite-title {
  margin-bottom: 6rpx;
  color: #29344c;
  font-size: 26rpx;
  font-weight: 600;
}

.favorite-description {
  color: #a0989c;
  font-size: 22rpx;
}

.date-tip {
  margin-top: 20rpx;
  color: #aaa1a4;
  font-size: 21rpx;
  text-align: center;
}

.form-actions {
  display: flex;
  gap: 18rpx;
  margin-top: 34rpx;
}

.cancel-button,
.save-button {
  padding: 0;
  margin: 0;
  font-size: 27rpx;
  line-height: 86rpx;
  border-radius: 14rpx;
}

.cancel-button {
  flex: 1;
  color: #756d73;
  background: #eee9e0;
}

.save-button {
  flex: 2;
  color: #17223a;
  font-weight: 600;
  background: linear-gradient(135deg, #dfc38b, #c39a52);
  box-shadow: 0 10rpx 24rpx rgba(128, 94, 42, 0.18);
}

.save-button[disabled] {
  opacity: 0.7;
}

@media screen and (max-width: 520px) {
  .page {
    padding: 32rpx 24rpx 48rpx;
  }

  .heading-title {
    font-size: 36rpx;
  }

  .form-card {
    padding-right: 26rpx;
    padding-left: 26rpx;
  }

  .rating-panel {
    padding: 0 12rpx;
  }

  .rating-star {
    width: 48rpx;
  }

  .rating-text {
    font-size: 20rpx;
  }
}
</style>
