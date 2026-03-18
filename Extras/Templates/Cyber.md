<div class="cyber-card">
    <div class="cyber-tag">Vocabulary Node</div>
    <div class="cyber-word"><% tp.file.title %></div>
    <div style="color: rgba(255,255,255,0.5); font-style: italic; margin-top: -5px;">
        [ <% tp.frontmatter["romanization"] %> ]
    </div>
    <div class="cyber-grid">
        <div class="cyber-box">
            <span class="cyber-label">Definition</span>
            <span class="cyber-data"><% tp.frontmatter["translation"] %></span>
        </div>
        <div class="cyber-box">
            <span class="cyber-label">Hanja Core</span>
            <span class="cyber-data"><% tp.frontmatter["hanja"] %></span>
        </div>
        <div class="cyber-box">
            <span class="cyber-label">Etymology</span>
            <span class="cyber-data"><% tp.frontmatter["roots"] %></span>
        </div>
        <div class="cyber-box">
            <span class="cyber-label">Category</span>
            <span class="cyber-data"><% tp.frontmatter["category"] %></span>
        </div>
    </div>
</div>