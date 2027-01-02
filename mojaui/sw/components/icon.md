# Icon

Aikoni ya Lucide ndani ya ukurasa kwa majina ambayo maktaba yenyewe inatumia, au darasa la aikoni la programu yako kama hero-x-mark.

```elixir
defmodule MyAppWeb.IconBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col gap-6 p-6">
      <div class="flex items-center gap-4">
        <span class="w-24 text-sm text-muted-foreground">
          Default size
        </span>
        <.icon name="check" />
        <.icon name="chevron-down" />
        <.icon name="search" />
        <.icon name="x" />
      </div>
      <div class="flex items-center gap-4">
        <span class="w-24 text-sm text-muted-foreground">
          Larger
        </span>
        <.icon name="circle-check" class="size-6" />
        <.icon name="triangle-alert" class="size-6" />
        <.icon name="info" class="size-6" />
      </div>
      <div class="flex items-center gap-4">
        <span class="w-24 text-sm text-muted-foreground">
          Colour
        </span>
        <.icon name="circle-check" class="text-success" />
        <.icon name="triangle-alert" class="text-warning" />
        <.icon name="circle-alert" class="text-destructive" />
      </div>
      <div class="flex items-center gap-4">
        <span class="w-24 text-sm text-muted-foreground">
          Spinning
        </span>
        <.icon name="loader-circle" class="motion-safe:animate-spin" />
      </div>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ iconBasic() {
	<div id="example" class="flex flex-col gap-6 p-6">
		@iconRow("Default size") {
			@ui.Icon(ui.IconProps{Name: "check"})
			@ui.Icon(ui.IconProps{Name: "chevron-down"})
			@ui.Icon(ui.IconProps{Name: "search"})
			@ui.Icon(ui.IconProps{Name: "x"})
		}
		@iconRow("Larger") {
			@ui.Icon(ui.IconProps{Name: "circle-check", Class: "size-6"})
			@ui.Icon(ui.IconProps{Name: "triangle-alert", Class: "size-6"})
			@ui.Icon(ui.IconProps{Name: "info", Class: "size-6"})
		}
		@iconRow("Colour") {
			@ui.Icon(ui.IconProps{Name: "circle-check", Class: "text-success"})
			@ui.Icon(ui.IconProps{Name: "triangle-alert", Class: "text-warning"})
			@ui.Icon(ui.IconProps{Name: "circle-alert", Class: "text-destructive"})
		}
		@iconRow("Spinning") {
			@ui.Icon(ui.IconProps{Name: "loader-circle", Class: "motion-safe:animate-spin"})
		}
	</div>
}

templ iconRow(name string) {
	<div class="flex items-center gap-4">
		<span class="w-24 text-sm text-muted-foreground">{ name }</span>
		{ children... }
	</div>
}
```

## Usakinishaji

```bash
mix moja_ui.add icon
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

`icon/1` inachora aikoni za Lucide ambazo maktaba yenyewe inazitumia. Jina lingine lolote linawekwa kama darasa la CSS, kwa hiyo seti yako ya aikoni inafanya kazi pia.

```heex
<.icon name="bell" />
<.icon name="check" class="size-6" />
```

## Ufikivu

Aikoni zimefichwa kwa visoma skrini. Sema maana kwa maandishi, au kwenye `label` ya kitufe kinachozizunguka.

## Mifano

### Ndani ya vitufe

Kitufe kinapanga ukubwa na nafasi ya aikoni. Kitufe chenye aikoni tu kinahitaji lebo.

```elixir
defmodule MyAppWeb.IconButtons do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap gap-2">
      <.button><.icon name="upload" />Upload</.button>
      <.button variant="outline"><.icon name="download" />Download</.button>
      <.button variant="outline" size="icon" label="Settings"><.icon name="settings" /></.button>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ iconButtons() {
	<div id="example" class="flex flex-wrap gap-2">
		@ui.Button(ui.ButtonProps{}) {
			@ui.Icon(ui.IconProps{Name: "upload"})
			Upload
		}
		@ui.Button(ui.ButtonProps{Variant: "outline"}) {
			@ui.Icon(ui.IconProps{Name: "download"})
			Download
		}
		@ui.Button(ui.ButtonProps{Variant: "outline", Size: "icon", Label: "Settings"}) {
			@ui.Icon(ui.IconProps{Name: "settings"})
		}
	</div>
}
```

### Ukubwa

Kawaida ni pikseli 16. Darasa la ukubwa linaibadilisha.

```elixir
defmodule MyAppWeb.IconSizes do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex items-center gap-6">
      <.icon name="bell" class="size-3" />
      <.icon name="bell" />
      <.icon name="bell" class="size-6" />
      <.icon name="bell" class="size-8" />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ iconSizes() {
	<div id="example" class="flex items-center gap-6">
		@ui.Icon(ui.IconProps{Name: "bell", Class: "size-3"})
		@ui.Icon(ui.IconProps{Name: "bell"})
		@ui.Icon(ui.IconProps{Name: "bell", Class: "size-6"})
		@ui.Icon(ui.IconProps{Name: "bell", Class: "size-8"})
	</div>
}
```

### Rangi

Aikoni zinachukua rangi ya maandishi yaliyo karibu.

```elixir
defmodule MyAppWeb.IconColours do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid gap-2 text-sm">
      <p class="flex items-center gap-2 text-success">
        <.icon name="circle-check" />Delivered
      </p>
      <p class="flex items-center gap-2 text-destructive">
        <.icon name="circle-x" />Failed
      </p>
      <p class="flex items-center gap-2 text-muted-foreground">
        <.icon name="info" />Waiting
      </p>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ iconColours() {
	<div id="example" class="grid gap-2 text-sm">
		<p class="flex items-center gap-2 text-success">
			@ui.Icon(ui.IconProps{Name: "circle-check"})
			Delivered
		</p>
		<p class="flex items-center gap-2 text-destructive">
			@ui.Icon(ui.IconProps{Name: "circle-x"})
			Failed
		</p>
		<p class="flex items-center gap-2 text-muted-foreground">
			@ui.Icon(ui.IconProps{Name: "info"})
			Waiting
		</p>
	</div>
}
```

## Kuhusu

Ni HTML tu, bila JavaScript. Kila kijenzi kingine kinaitegemea, kwa hiyo programu mpya haihitaji kuweka aikoni zozote kwanza.

Jina lililo katika seti iliyojengwa ndani huchora SVG ya [Lucide](https://lucide.dev) ndani ya ukurasa (`lucide-static` 1.94.0, leseni ya ISC): `<.icon name="chevron-down" />`. Jina la ndani linakubaliwa pia likiwa na kiambishi `lucide-`, kwa hiyo `lucide-check` na `check` huchora aikoni ile ile. Jina lingine lolote huwekwa kwenye `span` tupu kama darasa la CSS, hivyo madarasa ya aikoni ya programu yako yanafanya kazi: `<.icon name="hero-x-mark" />`.

Ukubwa wa kawaida ni `size-4 shrink-0`. `class` ya mtumiaji huunganishwa mwisho, kwa hiyo `class="size-6"` hubadilisha ukubwa. Aikoni ni za mapambo tu: zina `aria-hidden="true"`. Aikoni ikiwa ndiyo maudhui pekee ya kidhibiti, `label` inahitajika kwenye kidhibiti hicho.

Ongeza aikoni kwenye seti iliyojengwa ndani pamoja na kijenzi kinachoihitaji tu.

## Marejeo ya API

### `<.icon>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `name` (Inahitajika) | `string` | `—` | Jina la Lucide lililojengwa ndani (`check`, `lucide-check`), au darasa lolote la CSS (`hero-x-mark`) kwa seti ya aikoni ya programu yako. |
| `class` | `any` | `nil` | Huunganishwa baada ya `size-4 shrink-0`, kwa hiyo mtumiaji ndiye anayeshinda. |
| `rest` | `global` | `—` | Huwekwa kwenye `svg` au `span`. `aria-hidden` ni `"true"` kwa chaguo-msingi. |

## Marejeo ya API (Go)

### `ui.Icon`

`Icon(p IconProps)`

Icon draws a Lucide icon. It is hidden from assistive technology.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Name` | `string` | Jina la Lucide lililojengwa ndani (`check`, `lucide-check`), au darasa lolote la CSS (`hero-x-mark`) kwa seti ya aikoni ya programu yako. |
| `Class` | `string` | Huunganishwa baada ya `size-4 shrink-0`, kwa hiyo mtumiaji ndiye anayeshinda. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

## Kibodi

Mtindo: hakuna

Haina kitufe chake chenyewe. Haipati kitovu cha kibodi.
