<template>
  <div class="app-layout">
    <header class="navbar">
      <div class="logo">
        <RobotOutlined class="logo-icon" />
        <h1>Daily Report Generator</h1>
      </div>
      <div class="user-info">
        <a-avatar size="small" style="background-color: #f56a00">U</a-avatar>
        <span class="username">Workspace</span>
      </div>
    </header>

    <main class="main-content">
      <div class="sidebar">
        <div class="panel">
          <div class="panel-title">
            <h2>配置参数</h2>
          </div>
          <div class="panel-body">
            <p class="desc">请选择要生成工作日报的日期：</p>
            
            <div class="control-group">
              <a-date-picker 
                v-model:value="selectedDate"
                size="large"
                valueFormat="YYYY-MM-DD"
                @change="onDateChange"
                placeholder="请选择日期"
                class="full-width-picker"
              />
            </div>
            
            <a-button 
              type="primary" 
              size="large" 
              @click="generateReport" 
              :loading="loading"
              class="generate-btn"
              block
            >
              <template #icon><RobotOutlined /></template>
              一键生成日报
            </a-button>
          </div>

          <a-divider />

          <div class="tips">
            <h4>💡 使用说明</h4>
            <ul>
              <li>选择目标日期即可自动调取系统数据为您总结。</li>
              <li>生成完毕后将自动复制到系统剪贴板。</li>
              <li>您可以在右侧实时预览或微调文本。</li>
            </ul>
          </div>
        </div>
      </div>

      <div class="content-area">
        <div class="panel result-panel">
          <div class="panel-header">
            <h3>
              <FileTextOutlined style="margin-right: 8px; color: #1890ff" /> 
              日报预览 
              <span v-if="selectedDate" class="date-badge">{{ selectedDate }}</span>
            </h3>
            <a-button type="primary" ghost @click="copyReport" :disabled="!reportContent">
              <template #icon><CopyOutlined /></template>
              手动复制
            </a-button>
          </div>
          
          <div class="editor-container" v-if="reportContent && !loading">
            <a-textarea
              v-model:value="reportContent"
              class="custom-textarea"
              placeholder="日报内容将在这里显示..."
            />
          </div>
          
          <div class="empty-state" v-else-if="!loading">
            <a-empty description="请在左侧选择日期并生成日报" />
          </div>

          <div class="loading-state" v-if="loading">
             <a-spin size="large" tip="系统正在深度思考，为您撰写日报..." />
          </div>
        </div>
      </div>
    </main>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue';
import { message } from 'ant-design-vue';
import { RobotOutlined, CopyOutlined, FileTextOutlined } from '@ant-design/icons-vue';
import axios from 'axios';

const selectedDate = ref<string>('');
const reportContent = ref<string>('');
const loading = ref<boolean>(false);

const onDateChange = () => {
  reportContent.value = '';
};

const generateReport = async () => {
  if (!selectedDate.value) {
    message.warning('请先选择一个日期！');
    return;
  }

  loading.value = true;
  try {
    const response = await axios.get('/api/daily_report', {
      params: { date: selectedDate.value }
    });

    if (response.data && response.data.content) {
      reportContent.value = response.data.content;
      message.success('日报生成成功！');
      copyToClipboard(reportContent.value, false);
    } else {
      reportContent.value = response.data;
      message.success('日报生成成功！');
      copyToClipboard(reportContent.value, false);
    }
  } catch (error) {
    message.error('生成日报失败，请检查后端接口。');
    console.error(error);
  } finally {
    loading.value = false;
  }
};

const copyReport = () => {
  if (!reportContent.value) {
    message.warning('没有可复制的内容！');
    return;
  }
  copyToClipboard(reportContent.value, true);
};

const copyToClipboard = (text: string, manual: boolean) => {
  if (navigator.clipboard && navigator.clipboard.writeText) {
    navigator.clipboard.writeText(text).then(() => {
      if (manual) message.success('已复制到剪贴板！');
      else message.success('日报已自动复制到剪贴板！');
    }).catch(err => {
      console.error('复制失败', err);
      fallbackCopy(text, manual);
    });
  } else {
    fallbackCopy(text, manual);
  }
};

const fallbackCopy = (text: string, manual: boolean) => {
  const textArea = document.createElement("textarea");
  textArea.value = text;
  document.body.appendChild(textArea);
  textArea.focus();
  textArea.select();
  try {
    document.execCommand('copy');
    if (manual) message.success('已复制到剪贴板！');
    else message.success('日报已自动复制到剪贴板！');
  } catch (err) {
    message.error('复制失败，请手动复制。');
  }
  document.body.removeChild(textArea);
};
</script>

<style scoped>
.app-layout {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  background-color: #f0f2f5;
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
}

.navbar {
  height: 64px;
  background-color: #fff;
  box-shadow: 0 1px 4px rgba(0,21,41,.08);
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0 24px;
  z-index: 10;
}

.logo {
  display: flex;
  align-items: center;
  gap: 12px;
}

.logo-icon {
  font-size: 28px;
  color: #1890ff;
}

.logo h1 {
  margin: 0;
  font-size: 20px;
  font-weight: 600;
  color: #000000d9;
}

.user-info {
  display: flex;
  align-items: center;
  gap: 8px;
  color: #000000a6;
  font-weight: 500;
}

.main-content {
  flex: 1;
  display: flex;
  padding: 24px;
  gap: 24px;
  max-width: 1400px;
  margin: 0 auto;
  width: 100%;
  box-sizing: border-box;
}

/* Sidebar styling */
.sidebar {
  width: 320px;
  flex-shrink: 0;
  display: flex;
  flex-direction: column;
}

.panel {
  background: #fff;
  border-radius: 8px;
  box-shadow: 0 1px 2px -2px rgba(0, 0, 0, 0.16), 0 3px 6px 0 rgba(0, 0, 0, 0.12), 0 5px 12px 4px rgba(0, 0, 0, 0.09);
  display: flex;
  flex-direction: column;
  overflow: hidden;
}

.panel-title {
  padding: 16px 24px;
  border-bottom: 1px solid #f0f0f0;
}

.panel-title h2 {
  margin: 0;
  font-size: 16px;
  font-weight: 600;
}

.panel-body {
  padding: 24px;
}

.desc {
  color: #000000a6;
  margin-bottom: 16px;
  font-size: 14px;
}

.control-group {
  margin-bottom: 24px;
}

.full-width-picker {
  width: 100%;
}

.generate-btn {
  height: 48px;
  font-size: 16px;
  border-radius: 6px;
  background: linear-gradient(135deg, #1890ff 0%, #096dd9 100%);
  border: none;
  box-shadow: 0 4px 10px rgba(24, 144, 255, 0.3);
}

.generate-btn:hover {
  background: linear-gradient(135deg, #40a9ff 0%, #1890ff 100%);
  transform: translateY(-1px);
}

.tips {
  padding: 0 24px 24px;
  color: #000000a6;
}

.tips h4 {
  font-size: 14px;
  font-weight: 600;
  margin-bottom: 12px;
  color: #000000d9;
}

.tips ul {
  padding-left: 20px;
  margin: 0;
}

.tips li {
  font-size: 13px;
  margin-bottom: 8px;
  line-height: 1.5;
}

/* Content Area styling */
.content-area {
  flex: 1;
  display: flex;
  flex-direction: column;
  min-width: 0;
}

.result-panel {
  flex: 1;
  display: flex;
}

.panel-header {
  padding: 16px 24px;
  border-bottom: 1px solid #f0f0f0;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.panel-header h3 {
  margin: 0;
  font-size: 18px;
  font-weight: 600;
  display: flex;
  align-items: center;
}

.date-badge {
  margin-left: 12px;
  padding: 2px 8px;
  background-color: #e6f7ff;
  border: 1px solid #91d5ff;
  color: #1890ff;
  border-radius: 4px;
  font-size: 13px;
  font-weight: normal;
}

.editor-container {
  flex: 1;
  padding: 24px;
  display: flex;
  flex-direction: column;
}

.custom-textarea {
  flex: 1;
  min-height: 400px;
  border-radius: 6px;
  padding: 16px;
  font-size: 15px;
  line-height: 1.8;
  color: #2c3e50;
  resize: none;
  border: 1px solid #d9d9d9;
  box-shadow: inset 0 1px 2px rgba(0,0,0,0.02);
}

.custom-textarea:focus {
  border-color: #40a9ff;
  box-shadow: 0 0 0 2px rgba(24, 144, 255, 0.2);
}

.empty-state, .loading-state {
  flex: 1;
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100%;
}

/* Responsive adjustments */
@media (max-width: 768px) {
  .main-content {
    flex-direction: column;
    padding: 16px;
  }
  
  .sidebar {
    width: 100%;
  }
  
  .custom-textarea {
    min-height: 300px;
  }
}
</style>
