# Icon Tile

Mraba mdogo unaoipa ikoni ukubwa na uso uleule kwenye safu, kadi na hali tupu.

```elixir
defmodule MyAppWeb.IconTileVariants do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.IconTile

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center gap-4 p-6">
      <.icon_tile><.icon name="bell" /></.icon_tile>
      <.icon_tile variant="raised"><.icon name="mail" /></.icon_tile>
      <.icon_tile variant="soft"><.icon name="sparkles" /></.icon_tile>
      <.icon_tile variant="solid"><.icon name="package" /></.icon_tile>
      <.icon_tile variant="frame"><.icon name="layers" /></.icon_tile>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ iconTileVariants() {
	<div id="example" class="flex flex-wrap items-center gap-4 p-6">
		@ui.IconTile(ui.IconTileProps{}) {
			@ui.Icon(ui.IconProps{Name: "bell"})
		}
		@ui.IconTile(ui.IconTileProps{Variant: "raised"}) {
			@ui.Icon(ui.IconProps{Name: "mail"})
		}
		@ui.IconTile(ui.IconTileProps{Variant: "soft"}) {
			@ui.Icon(ui.IconProps{Name: "sparkles"})
		}
		@ui.IconTile(ui.IconTileProps{Variant: "solid"}) {
			@ui.Icon(ui.IconProps{Name: "package"})
		}
		@ui.IconTile(ui.IconTileProps{Variant: "frame"}) {
			@ui.Icon(ui.IconProps{Name: "layers"})
		}
	</div>
}
```

## Usakinishaji

```bash
mix moja_ui.add icon_tile
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

```heex
<.icon_tile variant="soft" tone="info"><.icon name="bell" /></.icon_tile>
```

## Wakati wa kukitumia

- Mwanzoni mwa safu za orodha, ili maandishi yake yapangike.
- Juu ya kadi, takwimu au hali tupu.

## Wakati wa kutumia kingine

- Kwa mtu au kampuni, tumia `avatar`.
- Kwa kitu cha kubonyeza, tumia `button` yenye `size="icon"`.
- Kwa neno la hali, tumia `badge`.

## Ufikikaji

Kigae ni pambo. Sema kwenye maandishi yaliyo kando yake kinasimamia nini.

## Mifano

### Rangi za mandhari

Rangi inatoka kwenye mandhari, kwa hiyo inaifuata pamoja na hali ya giza.

```elixir
defmodule MyAppWeb.IconTileTones do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.IconTile

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center gap-4 p-6">
      <.icon_tile variant="soft" tone="primary"><.icon name="star" /></.icon_tile>
      <.icon_tile variant="soft" tone="success"><.icon name="circle-check" /></.icon_tile>
      <.icon_tile variant="soft" tone="warning"><.icon name="triangle-alert" /></.icon_tile>
      <.icon_tile variant="soft" tone="info"><.icon name="info" /></.icon_tile>
      <.icon_tile variant="soft" tone="destructive"><.icon name="circle-x" /></.icon_tile>
      <.icon_tile variant="solid" tone="success"><.icon name="check" /></.icon_tile>
      <.icon_tile variant="solid" tone="destructive"><.icon name="x" /></.icon_tile>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ iconTileTones() {
	<div id="example" class="flex flex-wrap items-center gap-4 p-6">
		@ui.IconTile(ui.IconTileProps{Variant: "soft", Tone: "primary"}) {
			@ui.Icon(ui.IconProps{Name: "star"})
		}
		@ui.IconTile(ui.IconTileProps{Variant: "soft", Tone: "success"}) {
			@ui.Icon(ui.IconProps{Name: "circle-check"})
		}
		@ui.IconTile(ui.IconTileProps{Variant: "soft", Tone: "warning"}) {
			@ui.Icon(ui.IconProps{Name: "triangle-alert"})
		}
		@ui.IconTile(ui.IconTileProps{Variant: "soft", Tone: "info"}) {
			@ui.Icon(ui.IconProps{Name: "info"})
		}
		@ui.IconTile(ui.IconTileProps{Variant: "soft", Tone: "destructive"}) {
			@ui.Icon(ui.IconProps{Name: "circle-x"})
		}
		@ui.IconTile(ui.IconTileProps{Variant: "solid", Tone: "success"}) {
			@ui.Icon(ui.IconProps{Name: "check"})
		}
		@ui.IconTile(ui.IconTileProps{Variant: "solid", Tone: "destructive"}) {
			@ui.Icon(ui.IconProps{Name: "x"})
		}
	</div>
}
```

### Ukubwa

Ikoni na pembe hukua pamoja na kigae.

```elixir
defmodule MyAppWeb.IconTileSizes do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.IconTile

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center gap-4 p-6">
      <.icon_tile :for={size <- ~w(xs sm default lg xl)} size={size} variant="frame">
        <.icon name="credit-card" />
      </.icon_tile>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ iconTileSizes() {
	<div id="example" class="flex flex-wrap items-center gap-4 p-6">
		for _, size := range []string{"xs", "sm", "default", "lg", "xl"} {
			@ui.IconTile(ui.IconTileProps{Size: size, Variant: "frame"}) {
				@ui.Icon(ui.IconProps{Name: "credit-card"})
			}
		}
	</div>
}
```

### Ndani ya orodha

Ukubwa mmoja wa kigae hupanga maandishi ya kila safu.

```elixir
defmodule MyAppWeb.IconTileRows do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.IconTile

  def render(assigns) do
    ~H"""
    <ul id={@id} class="grid w-full max-w-sm gap-4 p-6 text-sm">
      <li class="flex items-center gap-3">
        <.icon_tile variant="soft" tone="success"><.icon name="download" /></.icon_tile>
        <div>
          <p class="font-medium">Payment received</p>
          <p class="text-muted-foreground">Added to the main account</p>
        </div>
      </li>
      <li class="flex items-center gap-3">
        <.icon_tile variant="soft" tone="warning"><.icon name="calendar" /></.icon_tile>
        <div>
          <p class="font-medium">Invoice due soon</p>
          <p class="text-muted-foreground">Three days left</p>
        </div>
      </li>
    </ul>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ iconTileRows() {
	<ul id="example" class="grid w-full max-w-sm gap-4 p-6 text-sm">
		<li class="flex items-center gap-3">
			@ui.IconTile(ui.IconTileProps{Variant: "soft", Tone: "success"}) {
				@ui.Icon(ui.IconProps{Name: "download"})
			}
			<div>
				<p class="font-medium">Payment received</p>
				<p class="text-muted-foreground">Added to the main account</p>
			</div>
		</li>
		<li class="flex items-center gap-3">
			@ui.IconTile(ui.IconTileProps{Variant: "soft", Tone: "warning"}) {
				@ui.Icon(ui.IconProps{Name: "calendar"})
			}
			<div>
				<p class="font-medium">Invoice due soon</p>
				<p class="text-muted-foreground">Three days left</p>
			</div>
		</li>
	</ul>
}
```

### Mwendo chini ya kielekezi

Kigae kinachokua, kimoja ambacho ikoni yake inageuka, na kimoja kinachofuata kadi yake.

```elixir
defmodule MyAppWeb.IconTileHover do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.IconTile
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Card

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center justify-center gap-6 p-6">
      <.icon_tile hover="grow" variant="soft" size="lg"><.icon name="package" /></.icon_tile>
      <.icon_tile hover="tilt" variant="soft" size="lg"><.icon name="bell" /></.icon_tile>
      <.card size="sm" variant="outline">
        <.card_content class="flex items-center gap-3 text-sm">
          <.icon_tile hover="tilt"><.icon name="calendar" /></.icon_tile>
          Invoice due soon
        </.card_content>
      </.card>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ iconTileHover() {
	<div id="example" class="flex flex-wrap items-center justify-center gap-6 p-6">
		@ui.IconTile(ui.IconTileProps{Hover: "grow", Variant: "soft", Size: "lg"}) {
			@ui.Icon(ui.IconProps{Name: "package"})
		}
		@ui.IconTile(ui.IconTileProps{Hover: "tilt", Variant: "soft", Size: "lg"}) {
			@ui.Icon(ui.IconProps{Name: "bell"})
		}
		@ui.Card(ui.CardProps{Size: "sm", Variant: "outline"}) {
			@ui.CardContent(ui.PartProps{Class: "flex items-center gap-3 text-sm"}) {
				@ui.IconTile(ui.IconTileProps{Hover: "tilt"}) {
					@ui.Icon(ui.IconProps{Name: "calendar"})
				}
				Invoice due soon
			}
		}
	</div>
}
```

### Kulia kwenda kushoto

Kigae kiko mwanzoni mwa safu, upande wa kulia.

```elixir
defmodule MyAppWeb.IconTileRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.IconTile

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="flex items-center gap-3 p-6 text-sm">
      <.icon_tile variant="frame"><.icon name="users" /></.icon_tile>
      <span class="font-medium">Team</span>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ iconTileRTL() {
	<div id="example" dir="rtl" class="flex items-center gap-3 p-6 text-sm">
		@ui.IconTile(ui.IconTileProps{Variant: "frame"}) {
			@ui.Icon(ui.IconProps{Name: "users"})
		}
		<span class="font-medium">Team</span>
	</div>
}
```

## Kuhusu

HTML tu, hakuna JavaScript. Kwa mwanzo wa safu ya orodha, juu ya kadi, takwimu au hali tupu:

```heex
<.icon_tile><.icon name="bell" /></.icon_tile>
<.icon_tile variant="soft" tone="success"><.icon name="check" /></.icon_tile>
<.icon_tile variant="solid" size="lg"><.icon name="package" /></.icon_tile>
```

Kigae ndicho kinachoipa ikoni ukubwa, kwa hiyo ikoni haihitaji class yake. `tone` inaipa rangi ya mandhari yako. Kigae cha `solid` kimejazwa rangi, na `warning` na `info` ni rangi za maandishi na nukta tu, kwa hiyo hizo mbili zinatoa `ArgumentError` hapo.

Kigae hakisemi chochote kwa kisoma skrini: weka maana kwenye maandishi yaliyo kando yake.

`hover="grow"` au `hover="tilt"` husogeza kigae au ikoni yake chini ya kielekezi. Kigae kilicho ndani ya kadi, `item`, kiungo au kitufe hufuata hicho, pia kwa kibodi.

## Marejeo ya API

### `<.icon_tile>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `variant` | `"outline" \| "raised" \| "soft" \| "solid" \| "frame"` | `"outline"` | uso: `outline`, `raised`, `soft`, `solid` au `frame`. |
| `size` | `"xs" \| "sm" \| "default" \| "lg" \| "xl"` | `"default"` | ukubwa: `xs`, `sm`, `default`, `lg` au `xl`. |
| `tone` | `nil \| "primary" \| "success" \| "warning" \| "info" \| "destructive"` | `nil` | rangi ya mandhari. `solid` inakubali `primary`, `success` na `destructive`. |
| `hover` | `"none" \| "grow" \| "tilt"` | `"none"` | `none`, `grow` (kigae kinakua kidogo) au `tilt` (ikoni inageuka kidogo). |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye `span`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | ikoni moja, au herufi moja au mbili. |

## Marejeo ya API (Go)

### `ui.IconTile`

`IconTile(p IconTileProps)`

IconTile renders a small square that gives an icon a consistent size and surface.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Variant` | `string` | uso: `outline`, `raised`, `soft`, `solid` au `frame`. |
| `Size` | `string` | ukubwa: `xs`, `sm`, `default`, `lg` au `xl`. |
| `Tone` | `string` | rangi ya mandhari. `solid` inakubali `primary`, `success` na `destructive`. |
| `Hover` | `string` | `none`, `grow` (kigae kinakua kidogo) au `tilt` (ikoni inageuka kidogo). |
| `Class` | `string` | madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

## Kibodi

Mtindo: hakuna

Haina vitufe vyake yenyewe. Haipati kitovu cha kibodi.
