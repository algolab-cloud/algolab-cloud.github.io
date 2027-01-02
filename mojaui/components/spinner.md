# Spinner

A spinning ring that says something is loading, read out as a status with a translated label.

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

## Installation

```bash
mix moja_ui.add spinner
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

```heex
<.spinner label="Loading orders" />
```

`size` is `sm`, `default`, `lg` or `xl`.

## Spinner or skeleton

A spinner says work is going on. A skeleton shows the shape of what is coming; use it for content.

## Examples

### Sizes

Small, default, large and extra large.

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

### Button

A loading button shows the spinner and cannot be pressed again.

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

### Badge

A small spinner inside a badge for work in progress.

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

### Input group

A spinner inside an input while the server searches.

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

### Empty state

A whole area waiting for its first result.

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

### Colour and speed

A text colour class changes the colour; an animation class changes the speed.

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

### Four signs

A ring, dots, bars or a grid, in the same sizes and the colour of the text.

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

### Right to left

The words follow the spinner from the right.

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

## About

Markup only, no JavaScript. It is the Lucide `loader-circle` icon with
`animate-spin`, and it is a live region: `role="status"` with an accessible
name, so a screen reader announces "Loading" (in Kiswahili, "Inapakia") when
it appears.

    <.spinner />
    <.spinner size="lg" />
    <.spinner label="Saving" />
    <.spinner class="text-muted-foreground" />

`label` is the spoken name and defaults to the translated word for "Loading".
Say what is loading where you can ("Saving", "Searching").

The sizes are `sm` (`size-3`), `default` (`size-4`), `lg` (`size-6`) and `xl`
(`size-8`). The ring takes the colour of the text around it. Under
`prefers-reduced-motion` the ring stops turning; it stays on screen, and the
status role still tells assistive technology what is going on.

`variant` picks another sign: `dots`, `bars` or `grid`, whose parts fade one after
the other. They are drawn in the same square as the ring, so any `size` and any
place that takes the ring takes them. They too stand still under reduced motion.

    <.spinner variant="dots" size="lg" />

## API Reference

### `<.spinner>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `variant` | `"ring" \| "dots" \| "bars" \| "grid"` | `"ring"` | The sign: a turning `ring`, or `dots`, `bars` or a `grid` that fade in turn. |
| `size` | `"sm" \| "default" \| "lg" \| "xl"` | `"default"` |  |
| `label` | `string` | `nil` | The spoken name. Defaults to the translated word for "Loading". |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

## API Reference (Go)

### `ui.Spinner`

`Spinner(p SpinnerProps)`

Spinner is a small moving sign that says something is loading.

| Field | Type | Description |
| --- | --- | --- |
| `Variant` | `string` | ring (the default), dots, bars or grid. |
| `Size` | `string` | sm, default, lg or xl. |
| `Label` | `string` | Label is the spoken name. Defaults to the translated word for "Loading". |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

## Keyboard

Pattern: none

No keys of its own. It is not focusable.
