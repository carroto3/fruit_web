English:
# 🍎 "Fresh Orchard" - Frontend Web Development Practice Project

## 📝 Project Overview
This project is a static frontend e-commerce website built with HTML5 and CSS3. Following the course syllabus, the project was developed in progressive stages to master three core concepts of frontend development: **CSS Box Model**, **Modern Layout Techniques (Flexbox & Grid)**, and **Responsive Web Design (RWD)**.

## 📂 Project Structure & Navigation
The project consists of three main pages. **The top navigation bar is fully integrated across all pages, allowing seamless transition between different task phases with a single click:**

* 📄 **`index.html` (Home Page - Task 1)**: Focuses on the **CSS Box Model**. It utilizes `margin: 0 auto` for container centering and uses `display: inline-block` to align the navigation list and product cards horizontally.
* 📄 **`products.html` (Products Page - Task 2)**: Focuses on **Modern CSS Layouts**. It moves away from traditional `float` layouts, extensively using **Flexbox** to handle spacing and sidebars. The product list section implements `display: grid` to achieve a perfectly aligned 4-column grid layout.
* 📄 **`contact.html` (Responsive Detail Page - Task 3/4)**: Focuses on **Responsive Web Design (RWD)**. It applies the `meta viewport` tag and fluid percentage-based layouts. By integrating `@media screen and (max-width: 768px)` media queries, the desktop's "side-by-side" layout automatically transforms into a mobile-friendly "stacked" layout when viewed on smaller screens.

## 🚀 How to Run
1. Ensure all HTML files and images are saved within the same directory/folder.
2. Double-click `index.html` to open it in any modern web browser (Chrome, Edge, Firefox, etc.).
3. Use the top navigation links to freely switch and test between the three pages.
4. When viewing `contact.html`, press `F12` to open Developer Tools and switch to mobile view (or simply resize your browser window) to observe the responsive layout in action.
------------------------------------------------------------------------------------------------------------
Chinese:
# 🍎 “果然新鲜”鲜果园 - 网页前端开发实训项目

## 📝 项目简介
本项目是基于 HTML5 和 CSS3 编写的纯前端静态电商网站。项目遵循渐进式开发原则，分为三个阶段完成，分别对应网页设计课程中的三大核心考点：**基础盒子模型**、**现代布局技术（Flexbox & Grid）** 以及 **响应式网页设计 (RWD)**。

---

## 📂 项目文件结构

请确保所有文件和图片存放在同一目录下，以便正确引用互相跳转的超链接和图片资源。

```text
📁 鲜果园项目/
 ├── 📄 index.html        # 【任务1】首页 (主打盒子模型与元素转换)
 ├── 📄 products.html     # 【任务2】产品页 (主打 Flexbox 与 Grid 布局)
 ├── 📄 contact.html      # 【任务3】图文详情与表单页 (主打响应式设计与媒体查询)
 ├── 📄 README.md         # 项目说明文档
 └── 🖼️ (各类 .jpg/.png 图片资源)