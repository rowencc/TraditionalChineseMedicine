<template>
  <view class="container" :class="themeClass">
    <view class="content-card">
      <text class="title">服务协议</text>
      <text class="update-time">更新时间：2026年12月3日</text>
      
      <view class="section">
        <text class="section-title">一、服务条款的接受</text>
        <text class="paragraph">
          欢迎使用岐闻小识（以下简称"本应用"）。本应用由开发者提供，基于倪海厦中医知识体系开发的传统文化学习工具。在使用本应用之前，请您仔细阅读本服务协议。
        </text>
      </view>

      <view class="section">
        <text class="section-title">二、服务内容</text>
        <text class="paragraph">
          本应用提供方剂、中药、穴位、医案与六经条文的学习、检索与查阅，并提供「AI 辅助分析」功能。所有内容仅用于中医知识学习与研究，本应用不提供医疗服务。
        </text>
      </view>

      <view class="section">
        <text class="section-title">三、AI 辅助分析说明</text>
        <text class="paragraph">
          「AI 辅助分析」由语言模型根据用户输入的案例描述，结合本应用收录的古籍条文与知识库生成，用于帮助理解六经辨证思路，属于学习示例。输出内容不是诊断结论，不构成处方、治疗方案或医疗建议，可能存在错误、遗漏或偏差；请以《伤寒论》《金匮要略》等原著、教材与专业文献为准，并自行核对。
        </text>
      </view>

      <view class="section">
        <text class="section-title">四、用户责任</text>
        <text class="paragraph">
          用户应遵守相关法律法规，合理使用本应用。禁止利用本应用从事违法违规活动。用户应对自己的账号安全负责。
        </text>
      </view>

      <view class="section">
        <text class="section-title">五、免责声明</text>
        <text class="paragraph">
          本应用内容仅供中医学习参考，不构成医疗建议。请勿依据本应用内容自行用药、针灸或替代正规诊疗；如有身体不适，请及时前往正规医疗机构就诊。本应用不对因使用本应用内容而产生的任何后果承担责任。
        </text>
      </view>

      <view class="section">
        <text class="section-title">六、知识产权</text>
        <text class="paragraph">
          本应用的软件、界面设计、文字内容等受著作权法保护。中医知识来源于公开典籍，仅供学习参考。
        </text>
      </view>
    </view>
  </view>
</template>

<style lang="scss" scoped>
.container {
  min-height: 100vh;
  background: var(--bg-base);
  padding: 24rpx;
}

.content-card {
  background: var(--bg-card);
  border-radius: 16rpx;
  padding: 32rpx;
}

.title {
  display: block;
  font-size: 36rpx;
  font-weight: 700;
  color: var(--text-primary);
  text-align: center;
  margin-bottom: 8rpx;
}

.update-time {
  display: block;
  font-size: 22rpx;
  color: var(--text-muted);
  text-align: center;
  margin-bottom: 32rpx;
}

.section {
  margin-bottom: 24rpx;
}

.section-title {
  display: block;
  font-size: 28rpx;
  font-weight: 600;
  color: var(--text-primary);
  margin-bottom: 12rpx;
}

.paragraph {
  font-size: 26rpx;
  color: var(--text-secondary);
  line-height: 1.8;
}
</style>
