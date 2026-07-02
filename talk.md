# 博客搭建记录

## 项目位置
D:\persion\blog\index.html

## 已上线地址
https://tyrannosaurus666.github.io/blog---Public/

## 网站内容
- 名称：源风 & 菲菲 · 旅行手账
- 风格：复古手账风，暖色纸张底色 + 手写字体 + 拼贴元素
- 包含板块：Hero → 我们的故事（时间线）→ 旅行相册（瀑布流）→ 情话随笔
- 所有照片在 `旅游素材/` 文件夹下

## 重要日期
- 相识：2025.08.20（半夜手机上认识的）
- 在一起：2026.04.13
- 奔现：2026.05.01（小区楼下见面）

## 修改指引
### 改文章内容（情话）
编辑 index.html，搜索 `const notes = [`，按格式增删条目

### 增减旅行照片
1. 把新照片放入 `旅游素材/` 文件夹
2. 编辑 index.html，搜索 `const travelPhotos = [`，按格式增删条目
3. 照片路径写为 `旅游素材/文件名.jpg`

### 换 Hero 照片
修改 index.html 中 `<img src="1.jpg"` 的文件名

### 更新后重新部署
```
cd D:\persion\blog
git init
git add .
git commit -m "update"
git branch -M main
git remote add origin https://github.com/Tyrannosaurus666/blog---Public.git
git push -u origin main
```
