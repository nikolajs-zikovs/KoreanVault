<div class="jjk-card">
    <div class="jjk-label-tag">Cursed Speech Node</div>
    <div class="jjk-sorcerer-word"><% tp.file.title %></div>
    <div style="color: #666; font-style: italic; font-size: 0.9rem; margin: -5px 0 20px 0;">
        ( <% tp.frontmatter["romanization"] %> )
    </div>
    <div class="jjk-grid-domain">
        <div class="jjk-box-shikigami">
            <span class="jjk-data-label">Definition</span>
            <span class="jjk-data-value"><% tp.frontmatter["translation"] %></span>
        </div>
        <div class="jjk-box-shikigami">
            <span class="jjk-data-label">Category / Hanja</span>
            <span class="jjk-data-value"><% tp.frontmatter["category"] %> / <% tp.frontmatter["hanja"] %></span>
        </div>
        <div class="jjk-box-shikigami">
            <span class="jjk-data-label">Etymology (Roots)</span>
            <span class="jjk-data-value"><% tp.frontmatter["roots"] %></span>
        </div>
        <div class="jjk-box-mnemonic">
            <span class="jjk-data-value" style="color: #dfe4ea;">
                <% tp.frontmatter["mnemonics_ru"] || tp.frontmatter["mnemonics_enu"] || "NO TRIGGER DEFINED." %>
            </span>
        </div>
    </div>
</div>