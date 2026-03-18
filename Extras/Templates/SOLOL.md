---
cssclasses: pop-system-card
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
<div class="system-card">
    <div class="system-header"> 
	    <span class="system-rank"><% tp.frontmatter["category"][0] || "NORMAL" %> RANK</span>
	    <span style="color: #00d2ff; font-size: 0.8rem;">[ <% tp.frontmatter["translation"] %> ]</span>    
	</div>
    <div class="system-title"><% tp.file.title %></div>
    <div style="color: #00d2ff; font-size: 0.9rem; margin: -10px 0 15px 0; font-family: monospace;">
        :: <% tp.frontmatter["romanization"] %> ::
    </div>
    <div class="system-stats">
        <div class="stat-item">
            <span class="stat-label">Core Roots</span>
            <span class="stat-value"><% tp.frontmatter["roots"] %></span>
        </div>
        <div class="stat-item">
            <span class="stat-label">Hanja Entity</span>
            <span class="stat-value"><% tp.frontmatter["hanja"] %></span>
        </div>
    </div>
    <div class="system-description">
        <span class="stat-label">System Tip / Mnemonic</span>
        <% tp.frontmatter["mnemonics_ru"] || tp.frontmatter["mnemonics_enu"] %>
    </div>
</div>