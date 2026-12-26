---
name: at-a-glance
description: Create or reshape plans, reviews, summaries, and other requested documents so readers can scan the structure, understand key points quickly, and use diagrams or pictures where they clarify the content. Use for at-a-glance document creation and visual explanation work; do not apply to ordinary prose or routine writing without that goal.
---

# At a Glance

Make the requested document easy to scan and understand while preserving the user's intent, level of detail, and language.

- Put the main point and any needed decision or action where readers can find them quickly. Use concise headings, short paragraphs, lists, and tables when they make relationships or comparisons easier to see.
- Add a diagram or picture only when it explains real relationships, sequence, structure, or evidence better than text alone. Label meaningful parts and include a concise text alternative that communicates the same point. Do not use decoration in place of explanation.
- In Markdown, use Mermaid for diagrams when it fits. Keep node labels readable and add nearby prose that states the diagram's takeaway; provide an accessible text alternative if the diagram alone does not communicate it.
- In HTML, use semantic accessible markup. Give diagrams clear labels and text alternatives, and ensure their meaning is available without relying on color or visual positioning alone.
- For requested HTML output, define and use these CSS font variables:

  ```css
  :root {
    --body: "IBM Plex Sans KR", "Apple SD Gothic Neo", "Malgun Gothic", sans-serif;
    --mono: "IBM Plex Mono", ui-monospace, SFMono-Regular, Menlo, monospace;
  }
  ```

  Use `--body` for prose, headings, and ordinary diagram labels at weights 400, 600, or 700. Use `--mono` for code, paths, and identifiers at weights 400 or 600. Do not download fonts.
- Use ASD-STE100 only when the user asks for that mode; otherwise write natural plain language suited to the audience.
