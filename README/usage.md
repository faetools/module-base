Import the module in the site's configuration:

```yaml
module:
  imports:
    - path: github.com/faetools/module-base
```

A layout then only fills the `main` block, as the [example site](exampleSite/layouts/_default/single.html) does:

```go-html-template
{{ define "main" }}
<article>
	<h1>{{ .Title }}</h1>
	{{ partialCached "content" . . }}
</article>
{{ end }}
```

To change the rest, put a partial of the same name into the site: `html/class` and `body/class` for the classes of the two tags, and `hooks/body-end` for what comes after the scripts. A layout `404.html` replaces the 404 page.

Two shortcodes are its own: `u` underlines text, and `safeHTML` keeps HTML that Markdown would leave out.
