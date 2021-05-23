# Local Navigation

This is the navigation for crags which are near to each other.

One way that seems to work is using a frontmatter variable:

```yaml
locale: stoney
```
and then adding the following to the sidebar lists

```go-html-template
{{ if .Params.locale }}

<ul>
    {{ $loc := .Params.locale }}
    {{ range where site.Pages "Params.locale" "stoney" }}
    <li><a href="{{ .Permalink }}">{{ .Title }}</a></li>
    {{ end }}
</ul>
{{ end }}
```

This works but the disadvantage is that you have to add the locale to every page.

Another way would be to list the pages by area:

1. All the Stoney crags
2. All the Cheedale ones ? This would be far to many as would WCJ, Buxton and many more.

So maybe this is the way. Maybe some places would appear in two or more places suggesting an array instead
