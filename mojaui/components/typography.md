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

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ typographyArticle() {
	<article id="example" class="max-w-2xl p-6">
		@ui.TypographyH1(ui.PartProps{Class: "text-start"}) {
			Keeping the books on a small shop
		}
		@ui.TypographyLead(ui.PartProps{Class: "mt-4"}) {
			A few habits that save an hour every week.
		}
		@ui.TypographyH2(ui.PartProps{Class: "mt-10"}) {
			Write it down the same day
		}
		@ui.TypographyP(ui.PartProps{}) {
			A sale you note tonight is a sale you do not have to remember on Friday.
			{ " " }
			Keep one notebook, or open the
			{ " " }
			@ui.TypographyCode(ui.PartProps{}) {
				Sales
			}
			{ " " }
			page, and use it for everything.
		}
		@ui.TypographyBlockquote(ui.PartProps{}) {
			What is not written down did not happen.
		}
		@ui.TypographyH3(ui.PartProps{Class: "mt-8"}) {
			What to note
		}
		@ui.TypographyList(ui.PartProps{}) {
			<li>Every sale, however small</li>
			<li>Money you took out for yourself</li>
			<li>Stock that came in</li>
		}
		@ui.TypographyH4(ui.PartProps{Class: "mt-8"}) {
			A note on mobile money
		}
		@ui.TypographyP(ui.PartProps{}) {
			Record the fee as its own line, so your profit stays honest.
		}
	</article>
}
```

## Installation

```bash
mix moja_ui.add typography
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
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

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ typographyTextStyles() {
	<div id="example" class="flex flex-col gap-4 p-6">
		@ui.TypographyLead(ui.PartProps{}) {
			Lead: the opening line of a page.
		}
		@ui.TypographyLarge(ui.PartProps{}) {
			Large: a line that matters.
		}
		@ui.TypographySmall(ui.PartProps{}) {
			Small: fine print.
		}
		@ui.TypographyMuted(ui.PartProps{}) {
			Muted: help text, dimmed.
		}
		<p class="text-sm">
			Inline code looks like
			{ " " }
			@ui.TypographyCode(ui.PartProps{}) {
				mix moja_ui.add button
			}
		</p>
	</div>
}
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

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ typographyTable() {
	<div id="example" class="w-full max-w-md">
		@ui.TypographyH3(ui.PartProps{}) {
			Delivery prices
		}
		@ui.TypographyP(ui.PartProps{}) {
			Prices are for one parcel.
		}
		<div class="mt-4 overflow-x-auto">
			@ui.Table(ui.TableProps{Label: "Delivery prices"}) {
				@ui.TableHeader(ui.PartProps{}) {
					@ui.TableRow(ui.TableRowProps{}) {
						@ui.TableHead(ui.PartProps{}) {
							Area
						}
						@ui.TableHead(ui.PartProps{}) {
							Time
						}
						@ui.TableHead(ui.PartProps{Class: "text-end"}) {
							Price
						}
					}
				}
				@ui.TableBody(ui.PartProps{}) {
					@ui.TableRow(ui.TableRowProps{}) {
						@ui.TableCell(ui.PartProps{}) {
							City centre
						}
						@ui.TableCell(ui.PartProps{}) {
							Same day
						}
						@ui.TableCell(ui.PartProps{Class: "text-end"}) {
							TZS 3,000
						}
					}
					@ui.TableRow(ui.TableRowProps{}) {
						@ui.TableCell(ui.PartProps{}) {
							Outer areas
						}
						@ui.TableCell(ui.PartProps{}) {
							Next day
						}
						@ui.TableCell(ui.PartProps{Class: "text-end"}) {
							TZS 6,000
						}
					}
				}
			}
		</div>
	</div>
}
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

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ typographyRTL() {
	<article id="example" dir="rtl" lang="ar" class="w-full max-w-md">
		@ui.TypographyH3(ui.PartProps{}) {
			دليل الاستخدام
		}
		@ui.TypographyP(ui.PartProps{}) {
			هذه فقرة قصيرة لتجربة الخط.
		}
		@ui.TypographyBlockquote(ui.PartProps{}) {
			الوضوح أهم من الزخرفة.
		}
		@ui.TypographyList(ui.PartProps{}) {
			<li>سهل القراءة</li>
			<li>متوازن</li>
		}
	</article>
}
```

## About

Markup only, no JavaScript. shadcn/ui's typography page is a set of class
strings, not a component, so mojaui turns each one into a function component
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

## API Reference (Go)

### `ui.TypographyH1`

`TypographyH1(p PartProps)`

TypographyH1 renders an h1 heading.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.TypographyH2`

`TypographyH2(p PartProps)`

TypographyH2 renders an h2 heading.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.TypographyH3`

`TypographyH3(p PartProps)`

TypographyH3 renders an h3 heading.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.TypographyH4`

`TypographyH4(p PartProps)`

TypographyH4 renders an h4 heading.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.TypographyP`

`TypographyP(p PartProps)`

TypographyP renders a body paragraph.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.TypographyBlockquote`

`TypographyBlockquote(p PartProps)`

TypographyBlockquote renders a quotation with a leading border.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.TypographyList`

`TypographyList(p PartProps)`

TypographyList renders a bulleted list; pass li items as children.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.TypographyCode`

`TypographyCode(p PartProps)`

TypographyCode renders inline code.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.TypographyLead`

`TypographyLead(p PartProps)`

TypographyLead renders a larger, muted opening paragraph.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.TypographyLarge`

`TypographyLarge(p PartProps)`

TypographyLarge renders a large, semibold line.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.TypographySmall`

`TypographySmall(p PartProps)`

TypographySmall renders fine print.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.TypographyMuted`

`TypographyMuted(p PartProps)`

TypographyMuted renders dimmed help text.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

## Keyboard

Pattern: none

No keys of its own. It is not focusable.
