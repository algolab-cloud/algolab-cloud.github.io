# Aspect Ratio

Kisanduku kinachoshikilia uwiano wa upana na urefu, kama 16/9, kwa picha au video.

```elixir
defmodule MyAppWeb.AspectRatioImage do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.AspectRatio

  # A picture drawn in the page, so the example needs no network.
  defp picture do
    svg =
      ~s|<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 160 90" preserveAspectRatio="xMidYMid slice">| <>
        ~s|<rect width="160" height="90" fill="hsl(215 25% 62%)"/>| <>
        ~s|<circle cx="120" cy="25" r="10" fill="hsl(45 90% 85%)"/>| <>
        ~s|<path d="M0 90 50 40l30 30 25-20 55 40z" fill="hsl(215 30% 38%)"/></svg>|

    "data:image/svg+xml," <> URI.encode(svg, &URI.char_unreserved?/1)
  end

  def render(assigns) do
    assigns = assign(assigns, :picture, picture())

    ~H"""
    <div id={@id} class="w-full max-w-md p-6">
      <.aspect_ratio ratio="16/9" class="overflow-hidden rounded-lg bg-muted">
        <img
          src={@picture}
          alt="Hills under a pale sun"
          class="size-full object-cover"
        />
      </.aspect_ratio>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ aspectRatioImage() {
	<div id="example" class="w-full max-w-md p-6">
		@ui.AspectRatio(ui.AspectRatioProps{Ratio: "16/9", Class: "overflow-hidden rounded-lg bg-muted"}) {
			<img
				src={ templ.SafeURL(aspectRatioPicture) }
				alt="Hills under a pale sun"
				class="size-full object-cover"
			/>
		}
	</div>
}

const aspectRatioPicture = "data:image/svg+xml,%3Csvg%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%20viewBox%3D%220%200%20160%2090%22%20preserveAspectRatio%3D%22xMidYMid%20slice%22%3E%3Crect%20width%3D%22160%22%20height%3D%2290%22%20fill%3D%22hsl%28215%2025%25%2062%25%29%22%2F%3E%3Ccircle%20cx%3D%22120%22%20cy%3D%2225%22%20r%3D%2210%22%20fill%3D%22hsl%2845%2090%25%2085%25%29%22%2F%3E%3Cpath%20d%3D%22M0%2090%2050%2040l30%2030%2025-20%2055%2040z%22%20fill%3D%22hsl%28215%2030%25%2038%25%29%22%2F%3E%3C%2Fsvg%3E"
```

## Usakinishaji

```bash
mix moja_ui.add aspect_ratio
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

```heex
<.aspect_ratio ratio="16/9" class="overflow-hidden rounded-lg bg-muted">
  <img src="/images/cover.jpg" alt="Picha ya jalada" class="size-full object-cover" />
</.aspect_ratio>
```

`ratio` ni upana kwa urefu, kama `"16/9"`, `"4/3"` au `"1/1"`. Weka upana kwenye kisanduku; urefu unaufuata.

## Ufikikaji

Kisanduku hakiongezi maana yoyote, kwa hiyo ipe picha iliyo ndani yake `alt` yake.

## Mifano

### Mraba na 4/3

Kisanduku kilekile kama mraba na kama 4 kwa 3.

```elixir
defmodule MyAppWeb.AspectRatioSquare do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.AspectRatio

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-start gap-6 p-6">
      <div class="w-40">
        <.aspect_ratio
          ratio="1/1"
          id={"#{@id}-square"}
          class="rounded-lg bg-muted text-sm text-foreground"
        >
          <span class="absolute inset-0 flex items-center justify-center">1/1</span>
        </.aspect_ratio>
      </div>
      <div class="w-56">
        <.aspect_ratio
          ratio="4/3"
          id={"#{@id}-four-three"}
          class="rounded-lg bg-muted text-sm text-foreground"
        >
          <span class="absolute inset-0 flex items-center justify-center">4/3</span>
        </.aspect_ratio>
      </div>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ aspectRatioSquare() {
	<div id="example" class="flex flex-wrap items-start gap-6 p-6">
		<div class="w-40">
			@ui.AspectRatio(ui.AspectRatioProps{
				Ratio: "1/1",
				Class: "rounded-lg bg-muted text-sm text-foreground",
				Attrs: templ.Attributes{"id": "example-square"},
			}) {
				<span class="absolute inset-0 flex items-center justify-center">1/1</span>
			}
		</div>
		<div class="w-56">
			@ui.AspectRatio(ui.AspectRatioProps{
				Ratio: "4/3",
				Class: "rounded-lg bg-muted text-sm text-foreground",
				Attrs: templ.Attributes{"id": "example-four-three"},
			}) {
				<span class="absolute inset-0 flex items-center justify-center">4/3</span>
			}
		</div>
	</div>
}
```

### Wima

Uwiano mrefu kama 9 kwa 16, kwa picha ya simu au hadithi.

```elixir
defmodule MyAppWeb.AspectRatioPortrait do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.AspectRatio
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-48 p-6">
      <.aspect_ratio ratio="9/16" class="overflow-hidden rounded-lg bg-muted">
        <div class="flex size-full items-center justify-center text-muted-foreground">
          <.icon name="image" class="size-8" />
          <span class="sr-only">Portrait placeholder</span>
        </div>
      </.aspect_ratio>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ aspectRatioPortrait() {
	<div id="example" class="w-full max-w-48 p-6">
		@ui.AspectRatio(ui.AspectRatioProps{Ratio: "9/16", Class: "overflow-hidden rounded-lg bg-muted"}) {
			<div class="flex size-full items-center justify-center text-muted-foreground">
				@ui.Icon(ui.IconProps{Name: "image", Class: "size-8"})
				<span class="sr-only">Portrait placeholder</span>
			</div>
		}
	</div>
}
```

### Kulia kwenda kushoto

Kisanduku kinahifadhi uwiano wake kwa mwelekeo wowote.

```elixir
defmodule MyAppWeb.AspectRatioRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.AspectRatio
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="w-full max-w-sm p-6">
      <.aspect_ratio ratio="16/9" class="overflow-hidden rounded-lg bg-muted">
        <div class="flex size-full items-center justify-center gap-2 text-sm text-muted-foreground">
          <.icon name="image" />
          Cover picture
        </div>
      </.aspect_ratio>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ aspectRatioRTL() {
	<div id="example" dir="rtl" class="w-full max-w-sm p-6">
		@ui.AspectRatio(ui.AspectRatioProps{Ratio: "16/9", Class: "overflow-hidden rounded-lg bg-muted"}) {
			<div class="flex size-full items-center justify-center gap-2 text-sm text-muted-foreground">
				@ui.Icon(ui.IconProps{Name: "image"})
				Cover picture
			</div>
		}
	</div>
}
```

## Kuhusu

Maandishi ya HTML tu, hakuna JavaScript. Kinaweka sifa ya CSS `aspect-ratio` kwenye kizuizi chenye upana wa mzazi wake, kwa hiyo urefu unafuata upana. Hakuna kinachopimwa kwenye kivinjari.

```heex
<.aspect_ratio ratio="16/9" class="overflow-hidden rounded-lg bg-muted">
  <img src={@cover} alt={@title} class="size-full object-cover" />
</.aspect_ratio>
```

`ratio` ni upana na urefu ulioandikwa `"16/9"`, `"4/3"` au `"1/1"`, au nambari moja (`"1.5"`, `1.5`). Kitu kingine chochote kinatoa `ArgumentError`, kwa sababu thamani inaingia kwenye sifa ya `style`. Maudhui hayapimwi kwa ajili yako: mpe picha `size-full` na `object-cover`, au `object-contain` ili ionekane yote.

## Marejeo ya API

### `<.aspect_ratio>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `ratio` | `any` | `"16/9"` | upana na urefu kama `"16/9"`, au nambari moja kama `"1.5"` au `1.5`. |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye kipengele cha nje. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maudhui ya kisanduku. |

## Marejeo ya API (Go)

### `ui.AspectRatio`

`AspectRatio(p AspectRatioProps)`

AspectRatio renders a box that keeps a width-to-height ratio.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Ratio` | `string` | upana na urefu kama `"16/9"`, au nambari moja kama `"1.5"` au `1.5`. |
| `Class` | `string` | madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

## Kibodi

Mtindo: hakuna

Haina vitufe vyake yenyewe. Haipati kitovu cha kibodi.
