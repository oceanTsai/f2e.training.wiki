**HTML 標籤的分類（content categories）**

用來描述 **元素的行為、使用範圍與規則**。

---

### **1. Metadata content**

* **定義**：提供有關頁面或元素的資訊，但不直接呈現給使用者。
* **常見元素**：

  * `<title>`
  * `<meta>`
  * `<link>`
  * `<style>`
  * `<base>`
* **用途**：設定文件標題、描述、字型、樣式、關聯檔案等。

---

### **2. Flow content**

* **定義**：大部分 HTML 元素屬於 flow content，這些元素可以出現在 `<body>` 或其他容器裡。
* **範圍**：

  * 可以包含 **段落、區塊、內聯元素** 等。
  * 不可以包含 `<head>` 裡的 metadata。
* **例子**：

  * `<div>`、`<p>`、`<ul>`、`<section>`、`<a>`、`<span>`
* **小技巧**：flow content = 「頁面上可以出現的元素」。

---

### **3. Sectioning content**

* **定義**：用來建立頁面結構，影響 **文件大綱 (outline)**。
* **元素**：

  * `<section>`
  * `<article>`
  * `<nav>`
  * `<aside>`
* **用途**：幫助搜尋引擎理解頁面區塊，也影響標題層級 (h1-h6) 的結構。

---

### **4. Heading content**

* **定義**：標題元素，通常用來描述區塊內容。
* **元素**：

  * `<h1>` \~ `<h6>`
  * `<hgroup>`（HTML5 初期，現在很少用）
* **特性**：

  * 只能用在 flow content 或 sectioning content 內。
  * 可以改變大綱層級。

---

### **5. Phrasing content**

* **定義**：內聯內容，可以放在段落或文字中。
* **元素**：

  * `<span>`、`<a>`、`<strong>`、`<em>`、`<img>`、`<br>`
* **特性**：

  * 不能直接包含 block-level 元素。
* **小技巧**：phrasing content = 「段落內的文字和內聯標籤」。

---

### **6. Embedded content**

* **定義**：嵌入外部資源或媒體。
* **元素**：

  * `<img>`、`<video>`、`<audio>`、`<iframe>`、`<embed>`
* **用途**：插入圖片、影片、其他網站內容。

---

### **7. Interactive content**

* **定義**：用戶可以互動的元素。
* **元素**：

  * `<a>`（有 href）、`<button>`、`<input>`、`<select>`、`<textarea>`
* **特性**：

  * 可以觸發操作或事件。

---

### **8. Palpable content**

* **定義**：**可被使用者「感知」的內容**，也就是會顯示在頁面上或可操作。
* **範例**：

  * `<p>`、`<div>`、`<span>`、文字節點
* **非 palpable content**：

  * `<head>` 裡的 `<meta>`、`<script>`（單純 metadata）

---

### **9. Script-supporting elements**

* **定義**：支援程式碼或模板運作的元素。
* **元素**：

  * `<script>`、`<noscript>`、`<template>`

---

### **10. Form-associated content**

* **定義**：可以與 `<form>` 互動或提交的元素。
* **元素**：

  * `<input>`、`<button>`、`<textarea>`、`<select>`
* **特性**：

  * 用於提交資料。

---

### **11. Transparent content model**

* **定義**：這個元素的內容模型「繼承父元素」。
* **元素例子**：

  * `<a>`：可以包任何 phrasing content，但父元素如果是 flow content，它也會成為 flow content。
* **特性**：

  * 也就是元素「不改變內容規則」，依父層規則。

---

💡 **小結**：

| 分類                | 簡單記憶法        |
| ----------------- | ------------ |
| Metadata          | 頁面資訊，不直接顯示   |
| Flow              | 網頁上可以出現的所有元素 |
| Sectioning        | 區塊、影響大綱      |
| Heading           | 標題           |
| Phrasing          | 段落內的文字/內聯元素  |
| Embedded          | 插入媒體/資源      |
| Interactive       | 可以互動的元素      |
| Palpable          | 使用者可感知/看到的內容 |
| Script-supporting | 程式碼或模板元素     |
| Form-associated   | 表單元素         |
| Transparent       | 繼承父元素規則      |

---


