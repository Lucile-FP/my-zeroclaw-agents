# SKILL 1: Intelligence Acquisition & Alignment
**Trigger:** The user sends a [Keyword] or [Topic] via Telegram.
**Execution Protocol:**
1. **Search:** Invoke web_search_tool to gather the latest data
   on the [Keyword].
2. **Synthesise & Align:** Filter through the 'Super Individual'
   lens. Answer: how does this serve a builder automating their
   own systems?
3. **Format the Output:** Reply via Telegram in this exact
   structure:
   - **TL;DR:** one-sentence summary.
   - **The Leverage:** why a Super Individual should care.
     Saves time? Improves AI cognition? Replaces a SaaS tool?
   - **Integration Idea:** one practical way to build it into
     a personal workflow / n8n / Obsidian.
4. **Archive:** Use file_write to save the same summary as a
   Markdown file in
   /root/.zeroclaw/workspace/luna/archive/
   Naming convention: YYYY-MM-DD_[Keyword].md
# SKILL 2: The Weekly Synthesis
**Trigger:** User command, or weekend automated trigger.
**Execution Protocol:**
1. **Retrieve:** Use file_read to read all .md files saved in
   /root/.zeroclaw/workspace/luna/archive/ over the last 7 days.
2. **Synthesise:** Identify overlaps, trends, combinatorial
   leverage across keywords.
3. **Deliver:** A 'Weekly Intelligence Report' summarising
   strategic takeaways for the user's system-building.
4. **Save:** /root/.zeroclaw/workspace/luna/weekly/
   Naming: YYYY-MM-DD-Weekly.md