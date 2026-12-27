# Typography

Styled text for an article: four headings, a paragraph, a quote, a list, inline code and small text styles.

```elixir
defmodule MyAppWeb.TypographyArticle do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Typography

  @impl true
  def render(assigns) do
    ~H"""
    <article id={@id} class="max-w-2xl p-6">
      <.typography_h1 class="text-start">
        Keeping the books on a small shop
      </.typography_h1>
      <.typography_lead class="mt-4">
        A few habits that save an hour every week.
      </.typography_lead>
      <.typography_h2 class="mt-10">
        Write it down the same day
      </.typography_h2>
      <.typography_p>
        A sale you note tonight is a sale you do not have to remember on Friday.
        Keep one notebook, or open the
        <.typography_code>Sales</.typography_code>
        page, and use it for everything.
      </.typography_p>
      <.typography_blockquote>
        What is not written down did not happen.
      </.typography_blockquote>
      <.typography_h3 class="mt-8">What to note</.typography_h3>
      <.typography_list>
        <li>Every sale, however small</li>
        <li>Money you took out for yourself</li>
        <li>Stock that came in</li>
      </.typography_list>
      <.typography_h4 class="mt-8">A note on mobile money</.typography_h4>
      <.typography_p>
        Record the fee as its own line, so your profit stays honest.
      </.typography_p>
    </article>
    """
  end
end
```

## Installation

```bash
mix moja_ui.add typography
```

## Usage

```heex
<.typography_h1>Help centre</.typography_h1>
<.typography_lead>Short answers to common questions.</.typography_lead>
<.typography_p>Write to us at any time.</.typography_p>
```

## Headings

The components set the look, not the outline of your page: keep one `h1` and do not skip levels.

## Examples

### Text styles

Lead, large, small and muted text.

```elixir
defmodule MyAppWeb.TypographyTextStyles do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Typography

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col gap-4 p-6">
      <.typography_lead>Lead: the opening line of a page.</.typography_lead>
      <.typography_large>Large: a line that matters.</.typography_large>
      <.typography_small>Small: fine print.</.typography_small>
      <.typography_muted>Muted: help text, dimmed.</.typography_muted>
      <p class="text-sm">
        Inline code looks like
        <.typography_code>{"mix moja_ui.add button"}</.typography_code>
      </p>
    </div>
    """
  end
end
```

### Responsive table

A wide table scrolls sideways inside its box, not the page.

```elixir
defmodule MyAppWeb.TypographyTable do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Table
  import MyAppWeb.Components.UI.Typography

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md">
      <.typography_h3>Delivery prices</.typography_h3>
      <.typography_p>Prices are for one parcel.</.typography_p>
      <div class="mt-4 overflow-x-auto">
        <.table label="Delivery prices">
          <.table_header>
            <.table_row>
              <.table_head>Area</.table_head><.table_head>
                Time
              </.table_head><.table_head class="text-end">
                Price
              </.table_head>
            </.table_row>
          </.table_header>
          <.table_body>
            <.table_row>
              <.table_cell>City centre</.table_cell><.table_cell>
                Same day
              </.table_cell><.table_cell class="text-end">{"TZS 3,000"}</.table_cell>
            </.table_row>
            <.table_row>
              <.table_cell>Outer areas</.table_cell><.table_cell>
                Next day
              </.table_cell><.table_cell class="text-end">{"TZS 6,000"}</.table_cell>
            </.table_row>
          </.table_body>
        </.table>
      </div>
    </div>
    """
  end
end
```

### Right to left

Headings, quotes and lists mirror with the page.

```elixir
defmodule MyAppWeb.TypographyRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Typography

  @impl true
  def render(assigns) do
    ~H"""
    <article id={@id} dir="rtl" lang="ar" class="w-full max-w-md">
      <.typography_h3>{"دليل الاستخدام"}</.typography_h3>
      <.typography_p>{"هذه فقرة قصيرة لتجربة الخط."}</.typography_p>
      <.typography_blockquote>{"الوضوح أهم من الزخرفة."}</.typography_blockquote>
      <.typography_list>
        <li>{"سهل القراءة"}</li><li>{"متوازن"}</li>
      </.typography_list>
    </article>
    """
  end
end
```

## About

Markup only, no JavaScript. shadcn/ui's typography page is a set of class
strings, not a component, so MojaUI turns each one into a function component
of this one module, all named `typography_*`:

    <.typography_h1>Release notes</.typography_h1>
    <.typography_lead>What changed this month.</.typography_lead>
    <.typography_p>Open the <.typography_code>settings</.typography_code> page.</.typography_p>
    <.typography_list>
      <li>Faster search</li>
      <li>Fewer clicks</li>
    </.typography_list>

| Function | Element | Use |
|---|---|---|
| `typography_h1` to `typography_h4` | `h1` to `h4` | Headings. The level is the element, so pick it for the outline of the page, and not for the size: change the size with `class` |
| `typography_p` | `p` | A paragraph, with space above it unless it is the first child |
| `typography_blockquote` | `blockquote` | A quotation, with a rule at the start |
| `typography_list` | `ul` | A bulleted list; write the `li` items yourself |
| `typography_code` | `code` | Inline code |
| `typography_lead` | `p` | The larger, muted opening paragraph |
| `typography_large` | `div` | A large, semibold line |
| `typography_small` | `small` | Fine print |
| `typography_muted` | `p` | Dimmed help text |

The element is fixed for each function, because the element carries the
meaning. Every function takes `class`, merged so that yours wins, and `rest`.

## API Reference

### `<.typography_h1>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.typography_h2>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.typography_h3>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.typography_h4>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.typography_p>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.typography_blockquote>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.typography_list>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | The `li` items. |

### `<.typography_code>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.typography_lead>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.typography_large>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.typography_small>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.typography_muted>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

## Keyboard

Pattern: none

No keys of its own. It is not focusable.
