---
name: ai-landing-generator
description: "输入产品名称和描述，30秒生成完整落地页HTML，支持4种风格，零后端零登录，直接复制部署"
triggers:
  - "落地页"
  - "landing page"
  - "产品页"
  - "AI生成页面"
---
# AI 落地页生成器

## 功能说明
输入产品名称 + 一句话描述 → 自动生成完整落地页，包含 Hero/特性/步骤/FAQ/CTA 区块，支持4种风格主题，可直接复制 HTML 部署到任意域名。

## 在线使用
直接访问：https://seanliii.github.io/ai-landing-generator/

## 本地部署步骤

### Step 1：下载项目文件
```bash
git clone https://github.com/seanliii/ai-landing-generator.git
cd ai-landing-generator
```
**成功判断**：目录下存在 `index.html`，文件大小约 25KB

### Step 2：本地预览
```bash
# 方式1：Python 简单服务器
python3 -m http.server 8080
# 浏览器访问 http://localhost:8080

# 方式2：直接双击 index.html 用浏览器打开
```
**成功判断**：页面正常显示，有输入框和生成按钮

### Step 3：使用工具
1. 在"产品名称"输入框填写你的产品名
2. 在"一句话描述"填写核心价值主张（如"帮助销售团队每天自动跟进100个潜在客户"）
3. 选择风格：简约/科技/温暖/专业
4. 点击「生成落地页」
5. 在预览区查看效果 → 点击「复制HTML」→ 粘贴到你的服务器或 GitHub Pages

**成功判断**：生成按钮点击后，预览区出现完整的落地页结构

### Step 4：部署到 GitHub Pages（可选）
```bash
# 把 index.html 推送到你自己的 GitHub repo
git init && git add . && git commit -m "landing page"
git remote add origin https://<你的GitHub用户名>:<你的token>@github.com/<你的GitHub用户名>/<repo名>.git
git push origin main
# 在 GitHub repo Settings → Pages → Source 选 main branch
```
**成功判断**：约1分钟后 `https://<你的GitHub用户名>.github.io/<repo名>/` 可以访问

## 踩坑记录
- 生成的内容是模板化的，文案需要人工润色才有说服力
- 表单提交功能需要接第三方服务（如 Formspree），工具本身不含后端
- 国内访问 GitHub Pages 可能较慢，建议部署到国内 CDN

## 适用场景
- 快速验证商业想法（先做落地页收邮件，再决定是否开发）
- 活动/课程报名页（3分钟上线）
- 代运营客户快速出稿
