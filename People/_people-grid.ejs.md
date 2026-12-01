::: {.list .grid .quarto-listing-cols-3}

<% for (const item of items) { %>

::: {.g-col-1 <%= metadataAttrs(item) %>}

```{=html}
<a href="<%- item.path %>" class="quarto-grid-link no-external-icon">
<div class="quarto-grid-item card h-100 card-left">
<% if (item.image) { %>
<p class="card-img-top"><img loading="lazy" src="<%= item.image %>" class="thumbnail-image card-img"<% if (templateParams && templateParams['image-height']) { %> style="height: <%= templateParams['image-height'] %>;"<% } %> alt="<%= item['image-alt'] || '' %>"></p>
<% } %>
```

::: {.card-body .post-contents}

<h2 class="no-anchor card-title listing-title h5"><%= item.title %></h2>

<% if (templateParams && templateParams['show-description'] && item.description) { %>
::: {.card-text .listing-description .delink}
<%= item.description %>
:::
<% } %>

<% if (item.author) { %>
<div class="card-attribution card-text-small start"><div class="listing-author"><%= item.author %></div></div>
<% } %>

:::

```{=html}
</div></a>
```

:::

<% } %>

:::
