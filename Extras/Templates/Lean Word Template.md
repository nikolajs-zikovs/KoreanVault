---
hangul: <% tp.file.title %>
translation: 
hanja: []
roots: []
mnemonics_ru: ""
mnemonics_enu: ""
romanization: ""
category: []
lections: [[]]
example: ""
---
<div class="korean-word-grid">
	<div><b class="hangul"><% tp.file.title %>:</b><% tp.frontmatter["romanization"] %></div>
	<div><b>Translation:</b><% tp.frontmatter["translation"] %></div>
	<div><b>Roots:</b> <% tp.frontmatter["roots"] %></div>
	<div><b>Hanja:</b> <% tp.frontmatter["hanja"] %></div>
</div>

**Example:** 
> <% tp.frontmatter["example"] %>

> [!abstract] **Mnemonics**
> **RU:** *<% tp.frontmatter["mnemonics_ru"] %>*
> **EN:** *<% tp.frontmatter["mnemonics_enu"] %>*

> [!abstract] **Categories**
> **Category:** <% tp.frontmatter["category"] %>

---
*Lections:* <% tp.frontmatter["lections"] %>

