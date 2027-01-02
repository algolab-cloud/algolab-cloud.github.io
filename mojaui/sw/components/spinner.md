# Spinner

Pete inayozunguka inayoonyesha kuwa kitu kinapakiwa, inasomwa kama hali yenye lebo iliyotafsiriwa.

```elixir
defmodule MyAppWeb.SpinnerInline do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Badge
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Spinner

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center gap-6 p-6">
      <div class="flex items-center gap-2 text-sm text-muted-foreground">
        <.spinner label="Searching" />
        <span aria-hidden="true">Searching</span>
      </div>
      <.button disabled variant="secondary">
        <.spinner label="Saving" />Saving
      </.button>
      <.badge variant="outline">
        <.spinner size="sm" label="Syncing" />Syncing
      </.badge>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ spinnerInline() {
	<div id="example" class="flex flex-wrap items-center gap-6 p-6">
		<div class="flex items-center gap-2 text-sm text-muted-foreground">
			@ui.Spinner(ui.SpinnerProps{Label: "Searching"})
			<span aria-hidden="true">Searching</span>
		</div>
		@ui.Button(ui.ButtonProps{Disabled: true, Variant: "secondary"}) {
			@ui.Spinner(ui.SpinnerProps{Label: "Saving"})
			Saving
		}
		@ui.Badge(ui.BadgeProps{Variant: "outline"}) {
			@ui.Spinner(ui.SpinnerProps{Size: "sm", Label: "Syncing"})
			Syncing
		}
	</div>
}
```

## Usakinishaji

```bash
mix moja_ui.add spinner
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

```heex
<.spinner label="Inapakia oda" />
```

`size` ni `sm`, `default`, `lg` au `xl`.

## Spinner au skeleton

Spinner inasema kazi inaendelea. Skeleton inaonyesha umbo la kinachokuja; itumie kwa maudhui.

## Mifano

### Ukubwa

Ndogo, kawaida, kubwa na kubwa zaidi.

```elixir
defmodule MyAppWeb.SpinnerSizes do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Spinner

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center gap-6 p-6">
      <.spinner size="sm" />
      <.spinner />
      <.spinner size="lg" />
      <.spinner size="xl" />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ spinnerSizes() {
	<div id="example" class="flex flex-wrap items-center gap-6 p-6">
		@ui.Spinner(ui.SpinnerProps{Size: "sm"})
		@ui.Spinner(ui.SpinnerProps{})
		@ui.Spinner(ui.SpinnerProps{Size: "lg"})
		@ui.Spinner(ui.SpinnerProps{Size: "xl"})
	</div>
}
```

### Kitufe

Kitufe kinachopakia kinaonyesha kizunguko na hakiwezi kubonyezwa tena.

```elixir
defmodule MyAppWeb.SpinnerButton do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap gap-3">
      <.button loading>Saving</.button>
      <.button loading variant="outline">Sending</.button>
      <.button loading variant="secondary">Loading</.button>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ spinnerButton() {
	<div id="example" class="flex flex-wrap gap-3">
		@ui.Button(ui.ButtonProps{Loading: true}) {
			Saving
		}
		@ui.Button(ui.ButtonProps{Loading: true, Variant: "outline"}) {
			Sending
		}
		@ui.Button(ui.ButtonProps{Loading: true, Variant: "secondary"}) {
			Loading
		}
	</div>
}
```

### Alama

Kizunguko kidogo ndani ya alama kwa kazi inayoendelea.

```elixir
defmodule MyAppWeb.SpinnerBadge do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Badge
  import MyAppWeb.Components.UI.Spinner

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap gap-3">
      <.badge><.spinner size="sm" />Syncing</.badge>
      <.badge variant="secondary"><.spinner size="sm" />Checking</.badge>
      <.badge variant="outline"><.spinner size="sm" />Waiting</.badge>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ spinnerBadge() {
	<div id="example" class="flex flex-wrap gap-3">
		@ui.Badge(ui.BadgeProps{}) {
			@ui.Spinner(ui.SpinnerProps{Size: "sm"})
			Syncing
		}
		@ui.Badge(ui.BadgeProps{Variant: "secondary"}) {
			@ui.Spinner(ui.SpinnerProps{Size: "sm"})
			Checking
		}
		@ui.Badge(ui.BadgeProps{Variant: "outline"}) {
			@ui.Spinner(ui.SpinnerProps{Size: "sm"})
			Waiting
		}
	</div>
}
```

### Kikundi cha sehemu ya kuandika

Kizunguko ndani ya sehemu ya kuandika seva ikitafuta.

```elixir
defmodule MyAppWeb.SpinnerInputGroup do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.InputGroup
  import MyAppWeb.Components.UI.Spinner

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.input_group>
        <.input_group_input
          name="q"
          aria-label="Search"
          placeholder="Search…"
        />
        <.input_group_addon align="inline-end"><.spinner /></.input_group_addon>
      </.input_group>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ spinnerInputGroup() {
	<div id="example" class="w-full max-w-sm">
		@ui.InputGroup(ui.InputGroupProps{}) {
			@ui.InputGroupInput(ui.InputGroupInputProps{
				Control: ui.Control{Name: "q"},
				Attrs: templ.Attributes{
					"aria-label":  "Search",
					"placeholder": "Search…",
				},
			})
			@ui.InputGroupAddon(ui.InputGroupAddonProps{Align: "inline-end"}) {
				@ui.Spinner(ui.SpinnerProps{})
			}
		}
	</div>
}
```

### Hali tupu

Eneo zima linalosubiri matokeo yake ya kwanza.

```elixir
defmodule MyAppWeb.SpinnerEmpty do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Empty
  import MyAppWeb.Components.UI.Spinner

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md">
      <.empty>
        <.empty_header>
          <.empty_media variant="icon"><.spinner /></.empty_media>
          <.empty_title>Preparing your report</.empty_title>
          <.empty_description>
            This can take a minute. You can leave the page.
          </.empty_description>
        </.empty_header>
      </.empty>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ spinnerEmpty() {
	<div id="example" class="w-full max-w-md">
		@ui.Empty(ui.EmptyProps{}) {
			@ui.EmptyHeader(ui.PartProps{}) {
				@ui.EmptyMedia(ui.EmptyMediaProps{Variant: "icon"}) {
					@ui.Spinner(ui.SpinnerProps{})
				}
				@ui.EmptyTitle(ui.PartProps{}) {
					Preparing your report
				}
				@ui.EmptyDescription(ui.PartProps{}) {
					This can take a minute. You can leave the page.
				}
			}
		}
	</div>
}
```

### Rangi na kasi

Darasa la rangi ya maandishi linabadilisha rangi; darasa la mwendo linabadilisha kasi.

```elixir
defmodule MyAppWeb.SpinnerCustom do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Spinner

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex items-center gap-6">
      <.spinner size="lg" />
      <.spinner size="lg" class="text-muted-foreground" />
      <.spinner size="lg" class="text-success [animation-duration:2s]" />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ spinnerCustom() {
	<div id="example" class="flex items-center gap-6">
		@ui.Spinner(ui.SpinnerProps{Size: "lg"})
		@ui.Spinner(ui.SpinnerProps{Size: "lg", Class: "text-muted-foreground"})
		@ui.Spinner(ui.SpinnerProps{Size: "lg", Class: "text-success [animation-duration:2s]"})
	</div>
}
```

### Alama nne

Pete, nukta, paa au gridi, kwa ukubwa ule ule na rangi ya maandishi.

```elixir
defmodule MyAppWeb.SpinnerVariants do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Spinner

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid grid-cols-4 items-center justify-items-center gap-x-10 gap-y-6">
      <%= for size <- ["default", "lg", "xl"], variant <- ["ring", "dots", "bars", "grid"] do %>
        <.spinner variant={variant} size={size} />
      <% end %>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ spinnerVariants() {
	<div id="example" class="grid grid-cols-4 items-center justify-items-center gap-x-10 gap-y-6">
		for _, size := range spinnerSizesList {
			for _, variant := range spinnerVariantsList {
				@ui.Spinner(ui.SpinnerProps{Variant: variant, Size: size})
			}
		}
	</div>
}

var (
	spinnerSizesList    = []string{"default", "lg", "xl"}
	spinnerVariantsList = []string{"ring", "dots", "bars", "grid"}
)
```

### Kulia kwenda kushoto

Maneno yanafuata kizunguko kutoka kulia.

```elixir
defmodule MyAppWeb.SpinnerRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Spinner

  @impl true
  def render(assigns) do
    ~H"""
    <p id={@id} dir="rtl" lang="ar" class="flex items-center gap-2 text-sm">
      <.spinner label="جارٍ التحميل" />{"جارٍ تجهيز الطلب"}
    </p>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ spinnerRTL() {
	<p id="example" dir="rtl" lang="ar" class="flex items-center gap-2 text-sm">
		@ui.Spinner(ui.SpinnerProps{Label: "جارٍ التحميل"})
		جارٍ تجهيز الطلب
	</p>
}
```

## Kuhusu

HTML tu, hakuna JavaScript. Ni aikoni ya Lucide `loader-circle` yenye `animate-spin`, na ni eneo la tangazo: `role="status"` yenye jina, kwa hiyo kisoma-skrini kinatangaza "Inapakia" (kwa Kiingereza, "Loading") linapotokea.

```heex
<.spinner />
<.spinner size="lg" />
<.spinner label="Inahifadhi" />
<.spinner class="text-muted-foreground" />
```

`label` ni jina linalosomwa, na kwa kawaida ni neno lililotafsiriwa la "Inapakia". Sema kinachopakiwa pale unapoweza ("Inahifadhi", "Inatafuta").

Ukubwa ni `sm` (`size-3`), `default` (`size-4`), `lg` (`size-6`) na `xl` (`size-8`). Pete inachukua rangi ya maandishi yanayoizunguka. Chini ya `prefers-reduced-motion` pete inaacha kuzunguka; inabaki kwenye skrini, na jukumu la hali bado linaeleza teknolojia saidizi kinachoendelea.

`variant` huchagua alama nyingine: `dots`, `bars` au `grid`, ambazo sehemu zake hufifia moja baada ya nyingine. Zinachorwa kwenye mraba ule ule wa pete, kwa hiyo `size` yoyote inazifaa. Nazo husimama mtu akiomba mwendo mdogo.

## Marejeo ya API

### `<.spinner>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `variant` | `"ring" \| "dots" \| "bars" \| "grid"` | `"ring"` | alama: pete inayozunguka (`ring`, kawaida), au `dots`, `bars` au `grid` zinazofifia kwa zamu. |
| `size` | `"sm" \| "default" \| "lg" \| "xl"` | `"default"` | ukubwa: `sm`, `default`, `lg` au `xl`. |
| `label` | `string` | `nil` | jina linalosomwa. Kwa kawaida ni neno lililotafsiriwa la "Inapakia". |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye aikoni. |

## Marejeo ya API (Go)

### `ui.Spinner`

`Spinner(p SpinnerProps)`

Spinner is a small moving sign that says something is loading.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Variant` | `string` | alama: pete inayozunguka (`ring`, kawaida), au `dots`, `bars` au `grid` zinazofifia kwa zamu. |
| `Size` | `string` | ukubwa: `sm`, `default`, `lg` au `xl`. |
| `Label` | `string` | jina linalosomwa. Kwa kawaida ni neno lililotafsiriwa la "Inapakia". |
| `Class` | `string` | madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

## Kibodi

Mtindo: hakuna

Haina vitufe vyake yenyewe. Haipati kitovu cha kibodi.
