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

## Installation

```bash
mix moja_ui.add separator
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

## API Reference

### `<.separator>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `orientation` | `"horizontal" \| "vertical"` | `"horizontal"` |  |
| `decorative` | `boolean` | `true` | Purely visual: `role="none"`. With `false` it is `role="separator"` and carries `aria-orientation`. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

## Keyboard

Pattern: none

No keys of its own. It is not focusable.
