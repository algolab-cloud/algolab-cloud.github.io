# Separator

A thin horizontal or vertical line that divides content, decorative unless you say it carries meaning.

```elixir
defmodule MyAppWeb.SeparatorHorizontal do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Separator

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm p-6">
      <div class="space-y-1">
        <h4 class="text-sm leading-none font-medium">Component library</h4>
        <p class="text-sm text-muted-foreground">
          An open-source set of LiveView components.
        </p>
      </div>
      <.separator class="my-4" />
      <div class="text-sm">
        Read the docs, copy a component, make it yours.
      </div>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ separatorHorizontal() {
	<div id="example" class="w-full max-w-sm p-6">
		<div class="space-y-1">
			<h4 class="text-sm leading-none font-medium">Component library</h4>
			<p class="text-sm text-muted-foreground">
				An open-source set of LiveView components.
			</p>
		</div>
		@ui.Separator(ui.SeparatorProps{Class: "my-4"})
		<div class="text-sm">
			Read the docs, copy a component, make it yours.
		</div>
	</div>
}
```

## Installation

```bash
mix moja_ui.add separator
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

```heex
<.separator />
<.separator orientation="vertical" />
```

## Accessibility

A separator is decoration by default. Set `decorative={false}` when the split matters to someone who cannot see it.

## Examples

### Vertical

A line between items in a row.

```elixir
defmodule MyAppWeb.SeparatorVertical do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Separator

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <div class="flex h-5 items-center gap-4 text-sm">
        <div>Blog</div>
        <.separator orientation="vertical" />
        <div>Docs</div>
        <.separator orientation="vertical" />
        <div>Source</div>
      </div>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ separatorVertical() {
	<div id="example" class="p-6">
		<div class="flex h-5 items-center gap-4 text-sm">
			<div>Blog</div>
			@ui.Separator(ui.SeparatorProps{Orientation: "vertical"})
			<div>Docs</div>
			@ui.Separator(ui.SeparatorProps{Orientation: "vertical"})
			<div>Source</div>
		</div>
	</div>
}
```

### In a menu of links

Vertical lines between links with a line of help each.

```elixir
defmodule MyAppWeb.SeparatorMenu do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Separator

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex items-stretch gap-4 text-sm">
      <div>
        <p class="font-medium">Orders</p><p class="text-muted-foreground">
          Today's work
        </p>
      </div>
      <.separator orientation="vertical" class="h-auto" />
      <div>
        <p class="font-medium">Stock</p><p class="text-muted-foreground">
          What is left
        </p>
      </div>
      <.separator orientation="vertical" class="hidden h-auto sm:block" />
      <div class="hidden sm:block">
        <p class="font-medium">Reports</p><p class="text-muted-foreground">
          Each week
        </p>
      </div>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ separatorMenu() {
	<div id="example" class="flex items-stretch gap-4 text-sm">
		<div>
			<p class="font-medium">Orders</p>
			<p class="text-muted-foreground">Today's work</p>
		</div>
		@ui.Separator(ui.SeparatorProps{Orientation: "vertical", Class: "h-auto"})
		<div>
			<p class="font-medium">Stock</p>
			<p class="text-muted-foreground">What is left</p>
		</div>
		@ui.Separator(ui.SeparatorProps{Orientation: "vertical", Class: "hidden h-auto sm:block"})
		<div class="hidden sm:block">
			<p class="font-medium">Reports</p>
			<p class="text-muted-foreground">Each week</p>
		</div>
	</div>
}
```

### In a list

Lines between the rows of a short summary.

```elixir
defmodule MyAppWeb.SeparatorList do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Separator

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm text-sm">
      <div>
        <div class="flex justify-between py-2">
          <span>Goods</span><span class="tabular-nums">{"TZS 24,000"}</span>
        </div>
        <.separator />
        <div class="flex justify-between py-2">
          <span>Delivery</span><span class="tabular-nums">{"TZS 3,000"}</span>
        </div>
        <.separator />
        <div class="flex justify-between py-2 font-medium">
          <span>Total</span><span class="tabular-nums">{"TZS 27,000"}</span>
        </div>
      </div>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ separatorList() {
	<div id="example" class="w-full max-w-sm text-sm">
		<div>
			<div class="flex justify-between py-2">
				<span>Goods</span>
				<span class="tabular-nums">TZS 24,000</span>
			</div>
			@ui.Separator(ui.SeparatorProps{})
			<div class="flex justify-between py-2">
				<span>Delivery</span>
				<span class="tabular-nums">TZS 3,000</span>
			</div>
			@ui.Separator(ui.SeparatorProps{})
			<div class="flex justify-between py-2 font-medium">
				<span>Total</span>
				<span class="tabular-nums">TZS 27,000</span>
			</div>
		</div>
	</div>
}
```

### Not decorative

A separator that screen readers announce.

```elixir
defmodule MyAppWeb.SeparatorSemantic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Separator

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-sm flex-col gap-4 p-6 text-sm">
      <p>Settings</p>
      <.separator decorative={false} />
      <p>Account</p>
      <div class="flex h-5 items-center gap-4">
        <span>Profile</span>
        <.separator decorative={false} orientation="vertical" />
        <span>Security</span>
      </div>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ separatorSemantic() {
	<div id="example" class="flex w-full max-w-sm flex-col gap-4 p-6 text-sm">
		<p>Settings</p>
		@ui.Separator(ui.SeparatorProps{Semantic: true})
		<p>Account</p>
		<div class="flex h-5 items-center gap-4">
			<span>Profile</span>
			@ui.Separator(ui.SeparatorProps{Semantic: true, Orientation: "vertical"})
			<span>Security</span>
		</div>
	</div>
}
```

### Lines

A plain line, dashes, dots, and a line that is clear at both ends.

```elixir
defmodule MyAppWeb.SeparatorLines do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Separator

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <.separator />
      <.separator variant="dashed" />
      <.separator variant="dotted" />
      <.separator variant="fade" />
      <div class="flex h-6 items-center justify-center gap-6 text-sm">
        <span>Home</span>
        <.separator orientation="vertical" variant="dashed" />
        <span>Reports</span>
        <.separator orientation="vertical" variant="fade" />
        <span>Sales</span>
      </div>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ separatorLines() {
	<div id="example" class="grid w-full max-w-sm gap-6">
		@ui.Separator(ui.SeparatorProps{})
		@ui.Separator(ui.SeparatorProps{Variant: "dashed"})
		@ui.Separator(ui.SeparatorProps{Variant: "dotted"})
		@ui.Separator(ui.SeparatorProps{Variant: "fade"})
		<div class="flex h-6 items-center justify-center gap-6 text-sm">
			<span>Home</span>
			@ui.Separator(ui.SeparatorProps{Orientation: "vertical", Variant: "dashed"})
			<span>Reports</span>
			@ui.Separator(ui.SeparatorProps{Orientation: "vertical", Variant: "fade"})
			<span>Sales</span>
		</div>
	</div>
}
```

### With words in the line

Words between two choices, or at the start of a new part of a list.

```elixir
defmodule MyAppWeb.SeparatorLabel do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Separator

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <.separator>or</.separator>
      <.separator align="start">Today</.separator>
      <.separator align="end" variant="dashed">Total</.separator>
      <.separator variant="fade">Next step</.separator>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ separatorLabel() {
	<div id="example" class="grid w-full max-w-sm gap-6">
		@ui.Separator(ui.SeparatorProps{Label: separatorWords("or")})
		@ui.Separator(ui.SeparatorProps{Label: separatorWords("Today"), Align: "start"})
		@ui.Separator(ui.SeparatorProps{Label: separatorWords("Total"), Align: "end", Variant: "dashed"})
		@ui.Separator(ui.SeparatorProps{Label: separatorWords("Next step"), Variant: "fade"})
	</div>
}

templ separatorWords(text string) {
	{ text }
}
```

### Right to left

The line needs no change.

```elixir
defmodule MyAppWeb.SeparatorRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Separator

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" lang="ar" class="w-full max-w-sm text-sm">
      <p class="font-medium">{"مركز المساعدة"}</p>
      <p class="text-muted-foreground">{"إجابات قصيرة."}</p>
      <.separator class="my-4" />
      <p>{"اتصل بنا في أي وقت."}</p>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ separatorRTL() {
	<div id="example" dir="rtl" lang="ar" class="w-full max-w-sm text-sm">
		<p class="font-medium">مركز المساعدة</p>
		<p class="text-muted-foreground">إجابات قصيرة.</p>
		@ui.Separator(ui.SeparatorProps{Class: "my-4"})
		<p>اتصل بنا في أي وقت.</p>
	</div>
}
```

## About

Markup only, no JavaScript. A separator is decorative by default
(`role="none"`): it is a visual rule, and a screen reader skips it. Set
`decorative={false}` for a break that means something, such as the edge
between two groups of a toolbar: it is then `role="separator"` with
`aria-orientation`.

    <.separator />
    <.separator class="my-4" />
    <div class="flex h-5 items-center gap-4 text-sm">
      <div>Blog</div>
      <.separator orientation="vertical" />
      <div>Docs</div>
    </div>
    <.separator decorative={false} orientation="vertical" />

A horizontal separator is `h-px w-full`; a vertical one is `w-px` and
`h-full`, so it needs a parent with a height (a flex row with `h-5`, say).

`variant` changes the line: `dashed`, `dotted`, or `fade`, which is clear at both
ends. With content it is a line with words in it, at the `align` you choose:

    <.separator>or</.separator>
    <.separator align="start" variant="dashed">Earlier</.separator>

The words are ordinary text and are read out; only the lines beside them are
decoration. A labelled separator is horizontal, and needs no `decorative`.

## API Reference

### `<.separator>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `orientation` | `"horizontal" \| "vertical"` | `"horizontal"` |  |
| `variant` | `"solid" \| "dashed" \| "dotted" \| "fade"` | `"solid"` | The line. `fade` is clear at both ends. |
| `align` | `"start" \| "center" \| "end"` | `"center"` | Where the words of a labelled separator stand. |
| `decorative` | `boolean` | `true` | Purely visual: `role="none"`. With `false` it is `role="separator"` and carries `aria-orientation`. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` |  | Words in the line, such as "or". Horizontal only. |

## API Reference (Go)

### `ui.Separator`

`Separator(p SeparatorProps)`

Separator is a thin line that divides content, horizontal or vertical.

| Field | Type | Description |
| --- | --- | --- |
| `Label` | `templ.Component` | Label are the words in the line, which is horizontal then. |
| `Orientation` | `string` | horizontal (default) or vertical. |
| `Variant` | `string` | solid (default), dashed, dotted or fade. |
| `Align` | `string` | where the words of a labelled separator stand: start, center (default) or end. |
| `Semantic` | `bool` | Semantic sets role="separator" and aria-orientation; by default the line is decorative (role="none"). |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

## Keyboard

Pattern: none

No keys of its own. It is not focusable.
