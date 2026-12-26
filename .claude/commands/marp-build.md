Regenerate Marp slides (HTML + PDF + og-image) from the markdown source.

The source file is passed as an argument (e.g. `public/fundamental-computer-science-ai-era.md`). If omitted, ask which deck under `public/*.md` to build.

## Steps

1. Run the Marp CLI to generate HTML:
   ```
   npx @marp-team/marp-cli <source>.md -o <source>.html
   ```

2. Run the Marp CLI to generate PDF (with local file access for images):
   ```
   npx @marp-team/marp-cli <source>.md -o <source>.pdf --allow-local-files
   ```

3. Render every slide once, at the default 1280x720:
   ```
   rm -f /tmp/slides/<basename>.*.png
   npx @marp-team/marp-cli <source>.md --images png -o /tmp/slides/<basename>.png --allow-local-files
   ```

   If the front matter declares an `image:` (og:image) URL, copy the first slide to it so it always matches the current title slide. The output filename must match the basename in the `image:` URL:
   ```
   cp /tmp/slides/<basename>.001.png public/assets/<basename>.png
   ```
   Never hand-edit og/meta tags in the generated HTML — they get overwritten on every build. Set them in the markdown front matter instead (`title`, `description`, `url`, `image`).

   To review the whole deck at once, make a contact sheet:
   ```
   magick montage '/tmp/slides/<basename>.*.png[640x360]' -tile 4x -geometry +6+6 -background '#ccc' -quality 85 /tmp/slides/sheet.jpg
   ```
   Keep the quotes and `[640x360]`. They shrink each slide as it loads. Without them, `montage` holds every full-size slide in memory, and a 30-slide deck at `--image-scale 2` runs a 2 GB orb out of memory (exit 137).

4. If Chrome DevTools MCP is available, reload the page and check for overflowing slides:
   - Navigate/reload the HTML file in Chrome
   - Run overflow detection script on all `section[id]` elements
   - Report any slides where `scrollHeight > clientHeight`

5. Report results: which files were generated and whether any slides overflow.
