<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🎨 Theme Customization</h1>
<p>The appearance of your indexMD documentation can be fully customized using CSS and HTML overrides.<br>
This guide walks you through modifying the theme, layout, and visual identity of your docs.</p>
<hr>
<h2>📁 Files You Can Customize</h2>

File Path | Purpose
-- | --
docs/stylesheets/extra.css | Add or override styles
docs/overrides/partials/footer.html | Customize the footer content
docs/overrides/partials/header.html | (Optional) Customize header
mkdocs.yml | Main configuration file for theme, colors, and plugins


<hr>
<h2>🖌️ Styling with <code inline="">extra.css</code></h2>
<p>You can add your own styles or override default Material theme styles in:</p>
<pre><code class="language-text">docs/stylesheets/extra.css
</code></pre>
<p>Example: change heading color</p>
<pre><code class="language-css">h1 {
  color: teal;
  font-weight: bold;
}
</code></pre>
<p>To enable the custom CSS, make sure it's listed in <code inline="">mkdocs.yml</code>:</p>
<pre><code class="language-yaml">extra_css:
  - stylesheets/extra.css
</code></pre>
<hr>
<h2>📜 Custom Footer</h2>
<p>Override the default footer by editing:</p>
<pre><code class="language-text">docs/overrides/partials/footer.html
</code></pre>
<p>Example content:</p>
<pre><code class="language-html">&lt;footer&gt;
  &lt;p&gt;&amp;copy; 2025 Tamer Online&lt;/p&gt;
&lt;/footer&gt;
</code></pre>
<p>Make sure <code inline="">custom_dir</code> is enabled in <code inline="">mkdocs.yml</code>:</p>
<pre><code class="language-yaml">theme:
  name: material
  custom_dir: docs/overrides
</code></pre>
<hr>
<h2>🖼️ Add Logo and Favicon</h2>
<p>In <code inline="">mkdocs.yml</code>, customize:</p>
<pre><code class="language-yaml">logo: screenshots/logo.png
favicon: screenshots/favicon.ico
</code></pre>
<p>You can place your assets in the <code inline="">docs/screenshots/</code> folder or any preferred path.</p>
<hr>
<h2>🎨 Change Theme Colors</h2>
<p>Within <code inline="">mkdocs.yml</code> under <code inline="">palette</code>, you can adjust colors:</p>
<pre><code class="language-yaml">palette:
  - scheme: default
    primary: teal
    accent: deep purple
</code></pre>
<p>Full customization docs: <a href="https://squidfunk.github.io/mkdocs-material/setup/changing-the-colors/">Material for MkDocs Palette Config</a></p>
<hr>
<h2>💡 Tips</h2>
<ul>
<li>
<p>Use Google Fonts by extending <code inline="">extra_javascript</code> and <code inline="">extra_css</code></p>
</li>
<li>
<p>Test changes using <code inline="">mkdocs serve</code></p>
</li>
<li>
<p>Keep custom styles minimal and modular</p>
</li>
</ul>
<hr>
<p>You're now ready to brand your documentation beautifully! ✨</p></body></html><!--EndFragment-->
</body>
</html># 🎨 Theme Customization

The appearance of your indexMD documentation can be fully customized using CSS and HTML overrides.
This guide walks you through modifying the theme, layout, and visual identity of your docs.

---

## 📁 Files You Can Customize

| File Path                             | Purpose                                                |
| ------------------------------------- | ------------------------------------------------------ |
| `docs/stylesheets/extra.css`          | Add or override styles                                 |
| `docs/overrides/partials/footer.html` | Customize the footer content                           |
| `docs/overrides/partials/header.html` | (Optional) Customize header                            |
| `mkdocs.yml`                          | Main configuration file for theme, colors, and plugins |

---

## 🖌️ Styling with `extra.css`

You can add your own styles or override default Material theme styles in:

```text
docs/stylesheets/extra.css
```

Example: change heading color

```css
h1 {
  color: teal;
  font-weight: bold;
}
```

To enable the custom CSS, make sure it's listed in `mkdocs.yml`:

```yaml
extra_css:
  - stylesheets/extra.css
```

---

## 📜 Custom Footer

Override the default footer by editing:

```text
docs/overrides/partials/footer.html
```

Example content:

```html
<footer>
  <p>&copy; 2025 Tamer Online</p>
</footer>
```

Make sure `custom_dir` is enabled in `mkdocs.yml`:

```yaml
theme:
  name: material
  custom_dir: docs/overrides
```

---

## 🖼️ Add Logo and Favicon

In `mkdocs.yml`, customize:

```yaml
logo: screenshots/logo.png
favicon: screenshots/favicon.ico
```

You can place your assets in the `docs/screenshots/` folder or any preferred path.

---

## 🎨 Change Theme Colors

Within `mkdocs.yml` under `palette`, you can adjust colors:

```yaml
palette:
  - scheme: default
    primary: teal
    accent: deep purple
```

Full customization docs: [[Material for MkDocs Palette Config](https://squidfunk.github.io/mkdocs-material/setup/changing-the-colors/)](https://squidfunk.github.io/mkdocs-material/setup/changing-the-colors/)

---

## 💡 Tips

* Use Google Fonts by extending `extra_javascript` and `extra_css`
* Test changes using `mkdocs serve`
* Keep custom styles minimal and modular

---

You're now ready to brand your documentation beautifully! ✨