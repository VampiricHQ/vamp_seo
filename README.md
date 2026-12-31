# vamp_seo

Render [canonical links](https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls), [Open Graph](https://ogp.me/) previews, summary cards, [XML sitemaps](https://www.sitemaps.org/protocol.html) and [robots.txt](https://developers.google.com/crawling/docs/robots-txt/robots-txt-spec) in Blood 0.0.24. The library uses Blood's `html` package and needs no host capabilities or native bindings. A static publisher and a full-stack Vampiric app can share the same functions.

## Install

The CLI skips the [local setup](https://github.com/VampiricHQ/web/blob/main/CONTRIBUTING.md#extension-setup) prompt because [setup.blood](setup.blood) declares no tasks. Set the public HTTPS origin in the app and decide where to publish your sitemap and robots file.

From a generated app with the SEO starter in `vamp docs extensions`, run

```sh
vamp add seo --dry-run --json
vamp add seo
vamp check
vamp test
```

Replace the example HTTPS origin in `app/views/vamp_seo.blood`. The starter defines `extension_seo_head`, `extension_sitemap` and `extension_robots`. Your application chooses the public records, routes and publication schedule.

For a standalone Blood project or an older CLI, run `blood pkg add github:VampiricHQ/vamp_seo@v0.0.1`. Declare the Blood `html` dependency too if your own code uses HTML templates. Commit the manifest and lockfile with your changes.

## Try a published article

Save this test in a Blood package, adjusting the namespace to your app. Run it with `vamp test` or `blood test`.

```blood
namespace garden

test "publish an article and discovery files" {
    let site = vamp_seo.Site { origin: "https://journal.example" }
    let page = vamp_seo.Page {
        path: "/stories/blue-hour/", kind: .Article,
        title: "Blue & Gold", description: "A walk at dusk.",
        image: "/images/blue-hour.jpg", image_alt: "City lights at dusk",
    }
    let tags = vamp_seo.head(site, page)?
    assert tags.as_str().contains("<title>Blue &amp; Gold</title>")
    let entries: Vec<vamp_seo.Entry> = [
        .{ path: "/" },
        .{ path: page.path.clone(), modified: .Some(std.time.parse_date("2026-10-08")?) },
    ]
    let xml = vamp_seo.sitemap(site, entries)?
    assert xml.contains("<loc>https://journal.example/stories/blue-hour/</loc>")
    let rules = vamp_seo.robots(site, disallow: ["/editor/"])?
    assert rules.contains("Sitemap: https://journal.example/sitemap.xml")
    assert (try vamp_seo.canonical(site, "//other.example")) is .Err(.Path)
}
```

For a server-rendered layout, insert the typed `html.Html` fragment into your existing head once. Replace any earlier title or canonical link. This example uses a Blood HTML template.

```blood
priv fn article(page: vamp_seo.Page, content: html.Html) -> html.Html fails { vamp_seo.SeoError } {
    let tags = extension_seo_head(page)?
    html"""
        <html lang="en"><head><meta charset="utf-8">$tags</head><body>$content</body></html>
        """
}
```

For static output, write the completed document's `.as_str()` to your HTML file. Write the XML and plain text to `/sitemap.xml` and `/robots.txt` at the output root. For a live app, serve the same strings as UTF-8 with `application/xml` and `text/plain`, respectively. A failed render returns `SeoError`. Keep the last successful files until all new documents render successfully.

## Input contract

- Configure one public HTTPS origin per site, for example `https://journal.example`. Use a lower-case DNS name with at least two labels and no credentials, port, path or trailing slash. Use the configured origin even when rendering a request through a proxy.
- Supply URL-encoded local paths beginning with a single slash. Include only query parameters that identify the canonical resource. Escape non-ASCII path bytes with percent encoding. Fragments, dot segments, invalid percent escapes and absolute URLs fail. The complete URL must be under 2,048 bytes.
- Use plain title, description and image alt text, each nonblank and at most 4,096 bytes without ASCII control bytes. The renderer handles HTML escaping. The preview image must live on the same site.
- Use `noindex: true` for public pages that should stay out of search. Exclude them and all private records from the list passed to `sitemap`. Supply the date of the last meaningful change when known. An empty sitemap or a repeated path fails. Each file is limited to 50,000 entries and 50 MiB. Split larger collections in the publisher.
- `robots` emits a single group for all crawlers and defaults to allowing the site. Pass `allow`, `disallow` and `sitemap_path` to customize it. The file is limited to 500 KiB. Crawler rules are public hints. Enforce access control before serving private resources.

## Check or remove

Run `blood check --frozen`, `blood lint`, `blood test` and `blood test --engine native` at the package root. Tests use offline examples. To remove the extension, remove its callers and editable starter, run `blood pkg remove vamp_seo` and review any public discovery files still served by the site.
