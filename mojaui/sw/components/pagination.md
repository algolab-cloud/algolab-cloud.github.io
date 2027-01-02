# Pagination

Viungo vya kurasa za orodha, vyenye kilichotangulia, kinachofuata, ukurasa wa sasa na nukta tatu.

```elixir
defmodule MyAppWeb.PaginationEllipsis do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Pagination

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.pagination>
        <.pagination_content>
          <.pagination_item><.pagination_previous href="#" /></.pagination_item>
          <.pagination_item><.pagination_link href="#">1</.pagination_link></.pagination_item>
          <.pagination_item><.pagination_ellipsis /></.pagination_item>
          <.pagination_item><.pagination_link href="#">4</.pagination_link></.pagination_item>
          <.pagination_item>
            <.pagination_link href="#" current>5</.pagination_link>
          </.pagination_item>
          <.pagination_item><.pagination_link href="#">6</.pagination_link></.pagination_item>
          <.pagination_item><.pagination_ellipsis /></.pagination_item>
          <.pagination_item><.pagination_link href="#">10</.pagination_link></.pagination_item>
          <.pagination_item><.pagination_next href="#" /></.pagination_item>
        </.pagination_content>
      </.pagination>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ paginationEllipsis() {
	<div id="example" class="p-6">
		@ui.Pagination(ui.PaginationProps{}) {
			@ui.PaginationContent(ui.PartProps{}) {
				@ui.PaginationItem(ui.PartProps{}) {
					@ui.PaginationPrevious(ui.PaginationNavProps{Href: "#"})
				}
				@ui.PaginationItem(ui.PartProps{}) {
					@ui.PaginationLink(ui.PaginationLinkProps{Href: "#"}) {
						1
					}
				}
				@ui.PaginationItem(ui.PartProps{}) {
					@ui.PaginationEllipsis(ui.PaginationEllipsisProps{})
				}
				@ui.PaginationItem(ui.PartProps{}) {
					@ui.PaginationLink(ui.PaginationLinkProps{Href: "#"}) {
						4
					}
				}
				@ui.PaginationItem(ui.PartProps{}) {
					@ui.PaginationLink(ui.PaginationLinkProps{Href: "#", Current: true}) {
						5
					}
				}
				@ui.PaginationItem(ui.PartProps{}) {
					@ui.PaginationLink(ui.PaginationLinkProps{Href: "#"}) {
						6
					}
				}
				@ui.PaginationItem(ui.PartProps{}) {
					@ui.PaginationEllipsis(ui.PaginationEllipsisProps{})
				}
				@ui.PaginationItem(ui.PartProps{}) {
					@ui.PaginationLink(ui.PaginationLinkProps{Href: "#"}) {
						10
					}
				}
				@ui.PaginationItem(ui.PartProps{}) {
					@ui.PaginationNext(ui.PaginationNavProps{Href: "#"})
				}
			}
		}
	</div>
}
```

## Usakinishaji

```bash
mix moja_ui.add pagination
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

Viungo vinapokea `patch`, `navigate` au `href`, ili ukurasa uweze kukaa kwenye anwani.

```heex
<.pagination>
  <.pagination_content>
    <.pagination_item><.pagination_previous patch="?page=1" /></.pagination_item>
    <.pagination_item><.pagination_link patch="?page=2" current>2</.pagination_link></.pagination_item>
    <.pagination_item><.pagination_next patch="?page=3" /></.pagination_item>
  </.pagination_content>
</.pagination>
```

## Muundo

```text
pagination
└── pagination_content
    └── pagination_item
        ├── pagination_previous / pagination_next
        ├── pagination_link
        └── pagination_ellipsis
```

## Mifano

### Msingi

Iliyotangulia, namba za kurasa na inayofuata.

```elixir
defmodule MyAppWeb.PaginationBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Pagination

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.pagination>
        <.pagination_content>
          <.pagination_item><.pagination_previous href="#" /></.pagination_item>
          <.pagination_item><.pagination_link href="#">1</.pagination_link></.pagination_item>
          <.pagination_item>
            <.pagination_link href="#" current>2</.pagination_link>
          </.pagination_item>
          <.pagination_item><.pagination_link href="#">3</.pagination_link></.pagination_item>
          <.pagination_item><.pagination_next href="#" /></.pagination_item>
        </.pagination_content>
      </.pagination>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ paginationBasic() {
	<div id="example" class="p-6">
		@ui.Pagination(ui.PaginationProps{}) {
			@ui.PaginationContent(ui.PartProps{}) {
				@ui.PaginationItem(ui.PartProps{}) {
					@ui.PaginationPrevious(ui.PaginationNavProps{Href: "#"})
				}
				@ui.PaginationItem(ui.PartProps{}) {
					@ui.PaginationLink(ui.PaginationLinkProps{Href: "#"}) {
						1
					}
				}
				@ui.PaginationItem(ui.PartProps{}) {
					@ui.PaginationLink(ui.PaginationLinkProps{Href: "#", Current: true}) {
						2
					}
				}
				@ui.PaginationItem(ui.PartProps{}) {
					@ui.PaginationLink(ui.PaginationLinkProps{Href: "#"}) {
						3
					}
				}
				@ui.PaginationItem(ui.PartProps{}) {
					@ui.PaginationNext(ui.PaginationNavProps{Href: "#"})
				}
			}
		}
	</div>
}
```

### Rahisi

Namba tu.

```elixir
defmodule MyAppWeb.PaginationSimple do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Pagination

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id}>
      <.pagination>
        <.pagination_content>
          <.pagination_item :for={n <- 1..5}>
            <.pagination_link href={"#page-#{n}"} current={n == 2}>{n}</.pagination_link>
          </.pagination_item>
        </.pagination_content>
      </.pagination>
    </div>
    """
  end
end
```

```templ
package main

import (
	"strconv"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ paginationSimple() {
	<div id="example">
		@ui.Pagination(ui.PaginationProps{}) {
			@ui.PaginationContent(ui.PartProps{}) {
				for n := 1; n <= 5; n++ {
					@ui.PaginationItem(ui.PartProps{}) {
						@ui.PaginationLink(ui.PaginationLinkProps{Href: "#page-" + strconv.Itoa(n), Current: n == 2}) {
							{ strconv.Itoa(n) }
						}
					}
				}
			}
		}
	</div>
}
```

### Mishale na safu kwa ukurasa

Kwa jedwali: safu ngapi za kuonyesha, na mishale tu.

```elixir
defmodule MyAppWeb.PaginationIconsOnly do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.NativeSelect
  import MyAppWeb.Components.UI.Pagination

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-md items-center justify-between gap-4">
      <label class="flex items-center gap-2 text-sm">
        Rows per page
        <.native_select
          id={"#{@id}-rows"}
          name="rows"
          size="sm"
          options={[10, 25, 50]}
          wrapper_class="w-20"
        />
      </label>
      <.pagination class="mx-0 w-auto">
        <.pagination_content>
          <.pagination_item>
            <.pagination_link
              href="#previous"
              size="icon"
              aria-label="Previous page"
            ><.icon name="chevron-left" class="rtl:rotate-180" /></.pagination_link>
          </.pagination_item>
          <.pagination_item>
            <.pagination_link href="#next" size="icon" aria-label="Next page"><.icon
              name="chevron-right"
              class="rtl:rotate-180"
            /></.pagination_link>
          </.pagination_item>
        </.pagination_content>
      </.pagination>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ paginationIconsOnly() {
	<div id="example" class="flex w-full max-w-md items-center justify-between gap-4">
		<label class="flex items-center gap-2 text-sm">
			Rows per page
			@ui.NativeSelect(ui.NativeSelectProps{
				Control: ui.Control{ID: "example-rows", Name: "rows"},
				Size:    "sm",
				Options: []ui.SelectOption{
					{Label: "10", Value: "10"},
					{Label: "25", Value: "25"},
					{Label: "50", Value: "50"},
				},
				WrapperClass: "w-20",
			})
		</label>
		@ui.Pagination(ui.PaginationProps{Class: "mx-0 w-auto"}) {
			@ui.PaginationContent(ui.PartProps{}) {
				@ui.PaginationItem(ui.PartProps{}) {
					@ui.PaginationLink(ui.PaginationLinkProps{
						Href:  "#previous",
						Size:  "icon",
						Label: "Previous page",
					}) {
						@ui.Icon(ui.IconProps{Name: "chevron-left", Class: "rtl:rotate-180"})
					}
				}
				@ui.PaginationItem(ui.PartProps{}) {
					@ui.PaginationLink(ui.PaginationLinkProps{
						Href:  "#next",
						Size:  "icon",
						Label: "Next page",
					}) {
						@ui.Icon(ui.IconProps{Name: "chevron-right", Class: "rtl:rotate-180"})
					}
				}
			}
		}
	</div>
}
```

### Ukurasa wa kwanza na wa mwisho

Kwenye ukurasa wa kwanza na wa mwisho mshale mmoja umezimwa.

```elixir
defmodule MyAppWeb.PaginationDisabled do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Pagination

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col gap-6 p-6">
      <.pagination id="first-page" label="First page">
        <.pagination_content>
          <.pagination_item><.pagination_previous disabled /></.pagination_item>
          <.pagination_item>
            <.pagination_link href="#" current>1</.pagination_link>
          </.pagination_item>
          <.pagination_item><.pagination_link href="#">2</.pagination_link></.pagination_item>
          <.pagination_item><.pagination_link href="#">3</.pagination_link></.pagination_item>
          <.pagination_item><.pagination_next href="#" /></.pagination_item>
        </.pagination_content>
      </.pagination>
      <.pagination id="last-page" label="Last page">
        <.pagination_content>
          <.pagination_item><.pagination_previous href="#" /></.pagination_item>
          <.pagination_item><.pagination_link href="#">8</.pagination_link></.pagination_item>
          <.pagination_item><.pagination_link href="#">9</.pagination_link></.pagination_item>
          <.pagination_item>
            <.pagination_link href="#" current>10</.pagination_link>
          </.pagination_item>
          <.pagination_item><.pagination_next disabled /></.pagination_item>
        </.pagination_content>
      </.pagination>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ paginationDisabled() {
	<div id="example" class="flex flex-col gap-6 p-6">
		@ui.Pagination(ui.PaginationProps{ID: "first-page", Label: "First page"}) {
			@ui.PaginationContent(ui.PartProps{}) {
				@ui.PaginationItem(ui.PartProps{}) {
					@ui.PaginationPrevious(ui.PaginationNavProps{Disabled: true})
				}
				@ui.PaginationItem(ui.PartProps{}) {
					@ui.PaginationLink(ui.PaginationLinkProps{Href: "#", Current: true}) {
						1
					}
				}
				@ui.PaginationItem(ui.PartProps{}) {
					@ui.PaginationLink(ui.PaginationLinkProps{Href: "#"}) {
						2
					}
				}
				@ui.PaginationItem(ui.PartProps{}) {
					@ui.PaginationLink(ui.PaginationLinkProps{Href: "#"}) {
						3
					}
				}
				@ui.PaginationItem(ui.PartProps{}) {
					@ui.PaginationNext(ui.PaginationNavProps{Href: "#"})
				}
			}
		}
		@ui.Pagination(ui.PaginationProps{ID: "last-page", Label: "Last page"}) {
			@ui.PaginationContent(ui.PartProps{}) {
				@ui.PaginationItem(ui.PartProps{}) {
					@ui.PaginationPrevious(ui.PaginationNavProps{Href: "#"})
				}
				@ui.PaginationItem(ui.PartProps{}) {
					@ui.PaginationLink(ui.PaginationLinkProps{Href: "#"}) {
						8
					}
				}
				@ui.PaginationItem(ui.PartProps{}) {
					@ui.PaginationLink(ui.PaginationLinkProps{Href: "#"}) {
						9
					}
				}
				@ui.PaginationItem(ui.PartProps{}) {
					@ui.PaginationLink(ui.PaginationLinkProps{Href: "#", Current: true}) {
						10
					}
				}
				@ui.PaginationItem(ui.PartProps{}) {
					@ui.PaginationNext(ui.PaginationNavProps{Disabled: true})
				}
			}
		}
	</div>
}
```

### Unaoendeshwa na URL

Namba ya ukurasa ipo kwenye anwani na viungo vinafanya patch ya LiveView.

```elixir
defmodule MyAppWeb.PaginationPatch do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Pagination

  @total 10

  # The page lives in the URL: `?page=3`. The links `patch`, the LiveView gets
  # the new query and passes it down as `query`, and no page reloads.
  @impl true
  def update(assigns, socket) do
    socket = assign(socket, assigns)
    query = socket.assigns[:query] || %{}
    {:ok, assign(socket, query: query, page: page(query["page"]))}
  end

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :total, @total)

    ~H"""
    <div id={@id} class="flex flex-col gap-4 p-6">
      <p id="patch-status" class="text-center text-sm text-muted-foreground" aria-live="polite">
        {gettext("Page %{page} of %{total}", page: @page, total: @total)}
      </p>
      <.pagination>
        <.pagination_content>
          <.pagination_item>
            <.pagination_previous patch={url(@query, @page - 1)} disabled={@page <= 1} />
          </.pagination_item>
          <.pagination_item :for={entry <- window(@page, @total)}>
            <.pagination_ellipsis :if={entry == :gap} />
            <.pagination_link
              :if={entry != :gap}
              patch={url(@query, entry)}
              current={entry == @page}
            >
              {entry}
            </.pagination_link>
          </.pagination_item>
          <.pagination_item>
            <.pagination_next patch={url(@query, @page + 1)} disabled={@page >= @total} />
          </.pagination_item>
        </.pagination_content>
      </.pagination>
    </div>
    """
  end

  defp page(value) do
    case Integer.parse(to_string(value)) do
      {n, ""} when n in 1..@total -> n
      _ -> 1
    end
  end

  # The first and last page, the current one and its neighbours, and a gap
  # wherever pages are left out.
  defp window(page, total) do
    pages =
      [1, page - 1, page, page + 1, total]
      |> Enum.filter(&(&1 in 1..total))
      |> Enum.uniq()
      |> Enum.sort()

    pages
    |> Enum.chunk_every(2, 1)
    |> Enum.flat_map(fn
      [a, b] when b - a > 2 -> [a, :gap]
      [a, b] when b - a == 2 -> [a, a + 1]
      [a, _] -> [a]
      [a] -> [a]
    end)
  end

  # A query-only link: it keeps the theme and the language of the page.
  defp url(query, page) do
    "?" <> URI.encode_query(Map.put(Map.take(query, ~w(theme locale)), "page", page))
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"fmt"
	"net/url"
	"slices"
	"strconv"

	"github.com/algolab-cloud/mojaui/go/ui"
)

func openPaginationPatch() Example { return &paginationPatch{page: 1} }

type paginationPatch struct {
	query url.Values
	page  int
}

func (p *paginationPatch) params(query url.Values) {
	p.query = query
	n, err := strconv.Atoi(query.Get("page"))
	if err != nil || n < 1 || n > 10 {
		p.page = 1
	} else {
		p.page = n
	}
}

func (p *paginationPatch) urlFor(page int) string {
	q := url.Values{}
	if theme := p.query.Get("theme"); theme != "" {
		q.Set("theme", theme)
	}
	if locale := p.query.Get("locale"); locale != "" {
		q.Set("locale", locale)
	}
	q.Set("page", strconv.Itoa(page))
	return "?" + q.Encode()
}

templ (p *paginationPatch) view() {
	<div id="example" class="flex flex-col gap-4 p-6">
		<p id="patch-status" class="text-center text-sm text-muted-foreground" aria-live="polite">
			{ fmt.Sprintf("Page %v of %v", p.page, 10) }
		</p>
		@ui.Pagination(ui.PaginationProps{}) {
			@ui.PaginationContent(ui.PartProps{}) {
				@ui.PaginationItem(ui.PartProps{}) {
					@ui.PaginationPrevious(ui.PaginationNavProps{Patch: p.urlFor(p.page - 1), Disabled: p.page <= 1})
				}
				for _, entry := range paginationWindow(p.page, 10) {
					@ui.PaginationItem(ui.PartProps{}) {
						if entry == 0 {
							@ui.PaginationEllipsis(ui.PaginationEllipsisProps{})
						} else {
							@ui.PaginationLink(ui.PaginationLinkProps{Patch: p.urlFor(entry), Current: entry == p.page}) {
								{ strconv.Itoa(entry) }
							}
						}
					}
				}
				@ui.PaginationItem(ui.PartProps{}) {
					@ui.PaginationNext(ui.PaginationNavProps{Patch: p.urlFor(p.page + 1), Disabled: p.page >= 10})
				}
			}
		}
	</div>
}

func paginationWindow(page, total int) []int {
	raw := []int{1, page - 1, page, page + 1, total}
	var pages []int
	for _, n := range raw {
		if n >= 1 && n <= total && !slices.Contains(pages, n) {
			pages = append(pages, n)
		}
	}
	slices.Sort(pages)
	var out []int
	for i, a := range pages {
		out = append(out, a)
		if i+1 < len(pages) {
			b := pages[i+1]
			if b-a > 2 {
				out = append(out, 0)
			} else if b-a == 2 {
				out = append(out, a+1)
			}
		}
	}
	return out
}
```

### Kutoka kwenye idadi ya kurasa

Kijenzi kinaamua kurasa za kuonyesha. Mishale inabaki mahali pake.

```elixir
defmodule MyAppWeb.PaginationPages do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Pagination

  @impl true
  def mount(socket), do: {:ok, assign(socket, page: 4, step: 2)}

  @impl true
  def handle_event("page", %{"page" => page}, socket),
    do: {:noreply, assign(socket, :page, String.to_integer(page))}

  def handle_event("step", %{"page" => page}, socket),
    do: {:noreply, assign(socket, :step, String.to_integer(page))}

  defp look("numbers"), do: "numbers"
  defp look("segmented"), do: "in a tray"
  defp look("compact"), do: "short"
  defp look("dots"), do: "dots"

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full justify-items-center gap-6">
      <.pagination
        :for={variant <- ["numbers", "segmented", "compact"]}
        id={"#{@id}-#{variant}"}
        label={gettext("Pages, %{look}", look: look(variant))}
      >
        <.pagination_pages
          page={@page}
          count={12}
          variant={variant}
          size="sm"
          on_page="page"
          target={@myself}
        />
      </.pagination>
      <.pagination
        id={"#{@id}-dots"}
        label={gettext("Pages, %{look}", look: look("dots"))}
      >
        <.pagination_pages
          page={@step}
          count={5}
          variant="dots"
          on_page="step"
          target={@myself}
        />
      </.pagination>
    </div>
    """
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"context"
	"fmt"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openPaginationPages() Example { return &paginationPages{page: 4, step: 2} }

type paginationPages struct{ page, step int }

func (p *paginationPages) handle(e *Event) {
	switch e.Name {
	case "page":
		if n := e.int("page"); n > 0 {
			p.page = n
		}
	case "step":
		if n := e.int("page"); n > 0 {
			p.step = n
		}
	}
}

templ (p *paginationPages) view() {
	<div id="example" class="grid w-full justify-items-center gap-6">
		for _, variant := range []string{"numbers", "segmented", "compact"} {
			@ui.Pagination(ui.PaginationProps{
				ID:    "example-" + variant,
				Label: fmt.Sprintf("Pages, %v", paginationLook(ctx, variant)),
			}) {
				@ui.PaginationPages(ui.PaginationPagesProps{
					Page:    p.page,
					Count:   12,
					Variant: variant,
					Size:    "sm",
					OnPage:  moja.Post("page"),
				})
			}
		}
		@ui.Pagination(ui.PaginationProps{
			ID:    "example-dots",
			Label: fmt.Sprintf("Pages, %v", paginationLook(ctx, "dots")),
		}) {
			@ui.PaginationPages(ui.PaginationPagesProps{
				Page:    p.step,
				Count:   5,
				Variant: "dots",
				OnPage:  moja.Post("step"),
			})
		}
	</div>
}

func paginationLook(ctx context.Context, variant string) string {
	switch variant {
	case "numbers":
		return "numbers"
	case "segmented":
		return "in a tray"
	case "compact":
		return "short"
	default:
		return "dots"
	}
}
```

### Kulia kwenda kushoto

Iliyotangulia inakaa kulia na mishale inageuka.

```elixir
defmodule MyAppWeb.PaginationRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Pagination

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" lang="ar">
      <.pagination label="الصفحات">
        <.pagination_content>
          <.pagination_item>
            <.pagination_previous href="#previous" label="السابق" />
          </.pagination_item>
          <.pagination_item :for={n <- 1..3}>
            <.pagination_link href={"#page-#{n}"} current={n == 1}>{n}</.pagination_link>
          </.pagination_item>
          <.pagination_item><.pagination_next href="#next" label="التالي" /></.pagination_item>
        </.pagination_content>
      </.pagination>
    </div>
    """
  end
end
```

```templ
package main

import (
	"strconv"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ paginationRtl() {
	<div id="example" dir="rtl" lang="ar">
		@ui.Pagination(ui.PaginationProps{Label: "الصفحات"}) {
			@ui.PaginationContent(ui.PartProps{}) {
				@ui.PaginationItem(ui.PartProps{}) {
					@ui.PaginationPrevious(ui.PaginationNavProps{Href: "#previous", Label: "السابق"})
				}
				for n := 1; n <= 3; n++ {
					@ui.PaginationItem(ui.PartProps{}) {
						@ui.PaginationLink(ui.PaginationLinkProps{Href: "#page-" + strconv.Itoa(n), Current: n == 1}) {
							{ strconv.Itoa(n) }
						}
					}
				}
				@ui.PaginationItem(ui.PartProps{}) {
					@ui.PaginationNext(ui.PaginationNavProps{Href: "#next", Label: "التالي"})
				}
			}
		}
	</div>
}
```

## Kuhusu

Maandishi ya HTML tu, hakuna JavaScript. Sehemu ni za shadcn/ui new-york v4, na kiungo cha ukurasa kinatumia madarasa ya `button/1` (`outline` kikiwa ukurasa wa sasa, `ghost` vinginevyo):

```heex
<.pagination>
  <.pagination_content>
    <.pagination_item><.pagination_previous patch="?page=1" /></.pagination_item>
    <.pagination_item><.pagination_link patch="?page=1">1</.pagination_link></.pagination_item>
    <.pagination_item>
      <.pagination_link patch="?page=2" current>2</.pagination_link>
    </.pagination_item>
    <.pagination_item><.pagination_ellipsis /></.pagination_item>
    <.pagination_item><.pagination_next patch="?page=3" /></.pagination_item>
  </.pagination_content>
</.pagination>
```

`<nav>` inaitwa "Kurasa" (`label` inabadilisha jina). Ukurasa wa sasa una `aria-current="page"`. Kila kiungo kinakubali `navigate`, `patch` au `href`, kama `Phoenix.Component.link/1`: ukitumia `patch`, namba ya ukurasa inaweza kukaa kwenye URL na LiveView inaibadilisha katika `handle_params/3`, bila kupakia ukurasa upya.

Kiungo cha kilichotangulia au kinachofuata kisicho na pa kwenda kinakuwa `disabled`: kinabaki mahali pake, kinapoteza `href`, na kina `role="link"` na `aria-disabled="true"`, kwa hiyo hakipati kitovu wala hakifuatwi. Maneno "Iliyotangulia" na "Inayofuata" yanafichwa kwenye skrini nyembamba; kiungo kinabaki na jina lake kwa teknolojia saidizi.

Nukta tatu zina maandishi yaliyofichwa "Kurasa zaidi". Kuamua ni kurasa zipi zionyeshwe ni kazi ya mwito: kijenzi hiki kinachora tu kile unachokipa.

### Kutoka kwenye idadi ya kurasa

`pagination_pages` huamua kurasa za kuonyesha, na huchora yote:

```heex
<.pagination>
  <.pagination_pages page={@page} count={@count} path={&("?page=" <> to_string(&1))} />
</.pagination>
```

Safu huweka idadi yake ya nafasi, kwa hiyo iliyotangulia na inayofuata hubaki mahali pake. Ukiwa na `on_page` badala ya `path` hutuma tukio hilo lenye `page`, kama `data_table`.

`variant` huchagua mwonekano: `numbers`; `segmented`, sinia ambamo alama ya ukurasa wa sasa huteleza hadi unaofuata; `compact`, "Ukurasa wa 2 kati ya 9" kati ya mishale miwili; au `dots`, kwa kurasa chache.

## Marejeo ya API

### `<.pagination>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `label` | `string` | `nil` | jina la `<nav>` kwa teknolojia saidizi. Kawaida ni neno lililotafsiriwa la "Kurasa". |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye `<nav>`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | yaliyomo: `pagination_content`. |

### `<.pagination_content>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye `<ul>`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | vipengee vya orodha. |

### `<.pagination_item>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye `<li>`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | kiungo cha ukurasa, kilichotangulia, kinachofuata au nukta tatu. |

### `<.pagination_link>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `current` | `boolean` | `false` | ukurasa wa sasa: `aria-current="page"` na mwonekano wa `outline`. |
| `size` | `"default" \| "xs" \| "sm" \| "lg" \| "icon" \| "icon-xs" \| "icon-sm" \| "icon-lg"` | `"icon"` | ukubwa wa kitufe. `icon` ni mraba wa 36 px. |
| `disabled` | `boolean` | `false` | hakuna `href`, kuna `aria-disabled="true"` na hakipati kitovu. |
| `navigate` | `string` | `nil` | unatoa kiungo kinachohamia LiveView mpya. |
| `patch` | `string` | `nil` | unatoa kiungo kinachosasisha LiveView ya sasa. |
| `href` | `string` | `nil` | unatoa kiungo cha kawaida. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye kiungo: `aria-label`, `phx-click`, `target`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | namba ya ukurasa. |

### `<.pagination_previous>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `label` | `string` | `nil` | jina la kiungo kwa teknolojia saidizi. Kawaida ni "Nenda kwenye ukurasa uliotangulia" (neno linalonekana hufichwa kwenye skrini nyembamba). |
| `disabled` | `boolean` | `false` | hakuna `href`, kuna `aria-disabled="true"` na hakipati kitovu. |
| `navigate` | `string` | `nil` | unatoa kiungo kinachohamia LiveView mpya. |
| `patch` | `string` | `nil` | unatoa kiungo kinachosasisha LiveView ya sasa. |
| `href` | `string` | `nil` | unatoa kiungo cha kawaida. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye kiungo. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` |  | hubadilisha neno linaloonekana. Kawaida ni "Iliyotangulia". |

### `<.pagination_next>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `label` | `string` | `nil` | jina la kiungo kwa teknolojia saidizi. Kawaida ni "Nenda kwenye ukurasa unaofuata" (neno linalonekana hufichwa kwenye skrini nyembamba). |
| `disabled` | `boolean` | `false` | hakuna `href`, kuna `aria-disabled="true"` na hakipati kitovu. |
| `navigate` | `string` | `nil` | unatoa kiungo kinachohamia LiveView mpya. |
| `patch` | `string` | `nil` | unatoa kiungo kinachosasisha LiveView ya sasa. |
| `href` | `string` | `nil` | unatoa kiungo cha kawaida. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye kiungo. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` |  | hubadilisha neno linaloonekana. Kawaida ni "Inayofuata". |

### `<.pagination_ellipsis>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `label` | `string` | `nil` | maandishi yaliyofichwa. Kawaida ni neno lililotafsiriwa la "Kurasa zaidi". |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye `<span>`. |

### `<.pagination_pages>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `page` (Inahitajika) | `integer` | `—` | ukurasa wa sasa, kuanzia 1. |
| `count` (Inahitajika) | `integer` | `—` | idadi ya kurasa. |
| `path` | `any` | `nil` | kazi kutoka ukurasa hadi njia, ambayo viungo husasisha LiveView kwenda huko. |
| `on_page` | `any` | `nil` | jina la tukio au `%JS{}`, badala ya `path`. Hutuma `page`. |
| `target` | `any` | `nil` | `phx-target` ya `on_page`. |
| `variant` | `"numbers" \| "segmented" \| "compact" \| "dots"` | `"numbers"` | mwonekano: `numbers`, `segmented`, `compact` au `dots`. |
| `siblings` | `integer` | `1` | kurasa ngapi zionekane kila upande wa ukurasa wa sasa. |
| `size` | `"default" \| "sm"` | `"default"` | `default` (36 px) au `sm` (32 px). |
| `class` | `any` | `nil` | madarasa ya ziada kwenye orodha. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye orodha. |

## Marejeo ya API (Go)

### `ui.Pagination`

`Pagination(p PaginationProps)`

Pagination is the <nav> that wraps page links.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | Id ya elementi. |
| `Label` | `string` | jina la `<nav>` kwa teknolojia saidizi. Kawaida ni neno lililotafsiriwa la "Kurasa". |
| `Class` | `string` | madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.PaginationContent`

`PaginationContent(p PartProps)`

PaginationContent is the <ul> of page items.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.PaginationItem`

`PaginationItem(p PartProps)`

PaginationItem is one <li> in a PaginationContent list.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.PaginationLink`

`PaginationLink(p PaginationLinkProps)`

PaginationLink renders a page link styled as an outline (current) or ghost button.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Current` | `bool` | ukurasa wa sasa: `aria-current="page"` na mwonekano wa `outline`. |
| `Size` | `string` | ukubwa wa kitufe. `icon` ni mraba wa 36 px. |
| `Disabled` | `bool` | hakuna `href`, kuna `aria-disabled="true"` na hakipati kitovu. |
| `Href` | `string` | unatoa kiungo cha kawaida. |
| `Patch` | `string` |  |
| `Label` | `string` |  |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.PaginationPrevious`

`PaginationPrevious(p PaginationNavProps)`

PaginationPrevious renders the previous-page link with a chevron and "Previous" label.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Content` | `templ.Component` | Content takes the place of the word "Previous" or "Next". |
| `Label` | `string` | jina la kiungo kwa teknolojia saidizi. Kawaida ni "Nenda kwenye ukurasa uliotangulia" (neno linalonekana hufichwa kwenye skrini nyembamba). |
| `Disabled` | `bool` | hakuna `href`, kuna `aria-disabled="true"` na hakipati kitovu. |
| `Href` | `string` | unatoa kiungo cha kawaida. |
| `Patch` | `string` |  |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.PaginationNext`

`PaginationNext(p PaginationNavProps)`

PaginationNext renders the next-page link with a "Next" label and chevron.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Content` | `templ.Component` | Content takes the place of the word "Previous" or "Next". |
| `Label` | `string` | jina la kiungo kwa teknolojia saidizi. Kawaida ni "Nenda kwenye ukurasa unaofuata" (neno linalonekana hufichwa kwenye skrini nyembamba). |
| `Disabled` | `bool` | hakuna `href`, kuna `aria-disabled="true"` na hakipati kitovu. |
| `Href` | `string` | unatoa kiungo cha kawaida. |
| `Patch` | `string` |  |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.PaginationEllipsis`

`PaginationEllipsis(p PaginationEllipsisProps)`

PaginationEllipsis renders an ellipsis icon with hidden "More pages" text.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Label` | `string` | maandishi yaliyofichwa. Kawaida ni neno lililotafsiriwa la "Kurasa zaidi". |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.PaginationPages`

`PaginationPages(p PaginationPagesProps)`

PaginationPages computes the visible page window and renders the full list.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Page` | `int` | ukurasa wa sasa, kuanzia 1. |
| `Count` | `int` | idadi ya kurasa. |
| `Path` | `func(int) string` | Path builds a patch URL for each page number. Provide either Path or OnPage. |
| `OnPage` | `moja.JS` | Kinachofanyika hapo, kama `moja.Post("/save")`. |
| `Variant` | `string` | mwonekano: `numbers`, `segmented`, `compact` au `dots`. |
| `Siblings` | `*int` | kurasa ngapi zionekane kila upande wa ukurasa wa sasa. |
| `Size` | `string` | `default` (36 px) au `sm` (32 px). |
| `Class` | `string` | madarasa ya ziada kwenye orodha. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

## Kibodi

Mtindo: hakuna

Hakuna vitufe vyake. `Tab` huhama kati ya viungo na `Enter` hufuata kiungo. Kiungo kilichozimwa kinarukwa.
