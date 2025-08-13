<template>
  <div class="domeIndex">
    记事本
  </div>
  <van-search v-model="searchVal" placeholder="请输入搜索关键词" />
  <div class="domeIndexContent">
    <div class="domeIndexContentTitle">
      <span class="icon">标记</span>
      <span class="icon">事件</span>
      <span class="icon">时间</span>
      <span class="icon">操作</span>
    </div>
    <!-- 使用计算属性 sortedFilteredItems 替代 filteredItems -->
    <div class="domeIndexContentTitle" v-for="value, key in sortedFilteredItems" :key="key">
      <van-icon @click="changeIcon(key)" :name="value.type" class="icon" />
      <span class="icon">{{ value.title }}</span>
      <span class="icon">{{ value.time }}</span>
      <div class="icon">
        <van-icon @click="edit(key)" name="edit" />
        <van-icon @click="del(key)" name="delete" />
      </div>
    </div>
    <div style="display: flex; justify-content: space-around; align-items: center;border-top: 1px solid #bbb9b9;">
      <div @click="allSelect">
        <van-icon :name="isAll ? 'success' : 'close'" />
        <span>全选</span>
      </div>
      <div @click="isShow = true">
        添加
      </div>
    </div>
  </div>
  
  <!-- 添加/编辑表单 -->
  <div class="list" v-if="isShow">
    <div>
      时间：<input type="text" placeholder="请输入时间" v-model="time" @blur="formatTime"><br>
    </div>
    <div>
      事件：<input type="text" placeholder="请输入事件" v-model="title"><br>
    </div>
    
    <div>
      <van-button v-if="!isEdit" type="primary" @click="add">添加</van-button>
      <van-button v-else type="primary" @click="update">更新</van-button>
      <van-button @click="cancelEdit">取消</van-button>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, watch } from 'vue'

const searchVal = ref('')
const countval = ref([{
  title: '吃饭',
  type: 'close',
  time: '08:00'
}, {
  title: '睡觉',
  type: 'close',
  time: '22:00'
}, {
  title: '打豆',
  type: 'close',
  time: '14:00'
}])
const isShow = ref(false)
const isEdit = ref(false) // 标记是否为编辑模式
const editIndex = ref(-1) // 记录正在编辑的项目索引

// 添加计算属性用于过滤数据
const filteredItems = computed(() => {
  if (!searchVal.value) {
    return countval.value
  }
  const search = searchVal.value.toLowerCase()
  return countval.value.filter(item => 
    item.title.toLowerCase().includes(search) || 
    item.time.toLowerCase().includes(search)
  )
})

// 添加排序后的数据计算属性
const sortedFilteredItems = computed(() => {
  // 先对过滤后的数据进行排序
  return [...filteredItems.value].sort((a, b) => {
    // 将时间字符串转换为分钟数进行比较
    const parseTimeToMinutes = (timeStr: string): number => {
      const [hours, minutes] = timeStr.split(':').map(Number)
      return hours * 60 + minutes
    }
    
    const timeA = parseTimeToMinutes(a.time)
    const timeB = parseTimeToMinutes(b.time)
    
    // 按时间从小到大排序
    return timeA - timeB
  })
})

// 修改 changeIcon 方法以使用实际索引
const changeIcon = (key: number) => {
  // 获取实际在 countval 中的索引
  const actualIndex = countval.value.indexOf(sortedFilteredItems.value[key])
  if (actualIndex !== -1) {
    if (countval.value[actualIndex].type === 'close') {
      countval.value[actualIndex].type = 'success'
    } else {
      countval.value[actualIndex].type = 'close'
    }
  }
}

// 修改 del 方法以使用实际索引
const del = (key: number) => {
  // 获取实际在 countval 中的索引
  const actualIndex = countval.value.indexOf(sortedFilteredItems.value[key])
  if (actualIndex !== -1) {
    countval.value.splice(actualIndex, 1)
  }
}

// 新增编辑方法
const edit = (key: number) => {
  // 获取实际在 countval 中的索引
  const actualIndex = countval.value.indexOf(sortedFilteredItems.value[key])
  if (actualIndex !== -1) {
    // 设置编辑状态
    isEdit.value = true
    editIndex.value = actualIndex
    
    // 填充表单数据
    title.value = countval.value[actualIndex].title
    time.value = countval.value[actualIndex].time
    
    // 显示表单
    isShow.value = true
  }
}

// 更新方法
const update = () => {
  if (title.value === '' || time.value === '') {
    return
  }
  
  // 更新数据
  countval.value[editIndex.value] = {
    title: title.value,
    type: countval.value[editIndex.value].type, // 保持原有状态
    time: time.value
  }
  
  // 重置状态
  resetForm()
}

// 取消编辑
const cancelEdit = () => {
  resetForm()
}

// 重置表单状态
const resetForm = () => {
  title.value = ''
  time.value = ''
  isShow.value = false
  isEdit.value = false
  editIndex.value = -1
}

// 时间格式化函数
const formatTime = () => {
  if (!time.value) return
  
  // 如果只输入了一个数字，格式化为 00:00 格式
  if (/^\d+$/.test(time.value)) {
    const hour = parseInt(time.value, 10)
    if (hour >= 0 && hour <= 23) {
      time.value = `${hour.toString().padStart(2, '0')}:00`
    }
  } 
  // 如果输入了类似 7:30 的格式，补全为 07:30
  else if (/^\d+:\d+$/.test(time.value)) {
    const [hour, minute] = time.value.split(':').map(Number)
    if (hour >= 0 && hour <= 23 && minute >= 0 && minute <= 59) {
      time.value = `${hour.toString().padStart(2, '0')}:${minute.toString().padStart(2, '0')}`
    }
  }
  // 如果输入了类似 730 的格式，转换为 07:30
  else if (/^\d{3,4}$/.test(time.value)) {
    const timeStr = time.value.padStart(4, '0')
    const hour = parseInt(timeStr.substring(0, 2), 10)
    const minute = parseInt(timeStr.substring(2), 10)
    if (hour >= 0 && hour <= 23 && minute >= 0 && minute <= 59) {
      time.value = `${hour.toString().padStart(2, '0')}:${minute.toString().padStart(2, '0')}`
    }
  }
}

const isAll = ref(false)

// 修复全选逻辑
const allSelect = () => {
  // 如果当前过滤后的项目数为0，则直接返回
  if (sortedFilteredItems.value.length === 0) {
    return
  }
  
  // 检查当前显示的项目是否全部选中
  const allSelected = sortedFilteredItems.value.every(item => item.type === 'success')
  
  // 如果全部选中，则取消全选；否则，全选
  if (allSelected) {
    // 取消当前显示项的选中状态
    sortedFilteredItems.value.forEach(item => {
      item.type = 'close'
    })
    isAll.value = false
  } else {
    // 选中当前显示的所有项
    sortedFilteredItems.value.forEach(item => {
      item.type = 'success'
    })
    isAll.value = true
  }
}

// 监听 sortedFilteredItems 的变化来更新 isAll 状态
watch(sortedFilteredItems, () => {
  if (sortedFilteredItems.value.length === 0) {
    isAll.value = false
    return
  }
  
  // 检查当前显示的项目是否全部选中
  const allSelected = sortedFilteredItems.value.every(item => item.type === 'success')
  isAll.value = allSelected
}, { deep: true })

const title = ref('')
const time = ref('')

const add = () => {
  // 格式化时间
  formatTime()
  
  if (title.value === '' || time.value === '') {
    return
  }
  countval.value.push({
    title: title.value,
    type: 'close',
    time: time.value
  })
  resetForm()
}
</script>

<style scoped>
.domeIndex{
  padding-top: 24px;
  width: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
}
.domeIndexContent {
  width: 250px;
  border: 1px solid #bbb9b9;
  margin: 0 auto;
}
.icon{
  width: 25%;
  text-align: center;
}
.domeIndexContentTitle {
  display: flex;
  align-items: center;
  justify-content: space-around;
}

.list {
  padding-top: 48px;
  width: 60%;
  margin: 0 auto;
}
.list div {
  margin-top: 10px;
  display: flex;
  justify-content: space-around;
}
</style>