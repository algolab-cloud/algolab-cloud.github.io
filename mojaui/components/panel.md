# Panel

A page section with a header, body and footer, boxed or open, with a band, a facts list and a muted frame.

```elixir
defmodule MyAppWeb.PanelBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Panel

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.panel id="panel-boxed" class="max-w-xl">
        <:header
          title="December estimate"
          description="Up to 2 December"
        >
          <.button size="sm" variant="outline">Details</.button>
        </:header>
        <.facts>
          <:row label="Plan">{"TZS 350,000"}</:row>
          <:row label="Calls">{"TZS 63,142"}</:row>
          <:row label="Total">
            <b>{"TZS 413,142"}</b>
          </:row>
        </.facts>
        <:footer>Prices include VAT.</:footer>
      </.panel>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ panelBasic() {
	<div id="example" class="p-6">
		@ui.Panel(ui.PanelProps{
			ID:    "panel-boxed",
			Class: "max-w-xl",
			Header: &ui.PanelHeader{
				Title:       "December estimate",
				Description: "Up to 2 December",
				Actions:     panelDetailsButton(),
			},
			Footer: panelText("Prices include VAT."),
		}) {
			@ui.Facts(ui.FactsProps{
				Rows: []ui.FactsRow{
					{Label: "Plan", Value: "TZS 350,000"},
					{Label: "Calls", Value: "TZS 63,142"},
					{Label: "Total", Content: panelBold("TZS 413,142")},
				},
			})
		}
	</div>
}

templ panelText(s string) {
	{ s }
}

templ panelBold(s string) {
	<b>{ s }</b>
}

templ panelDetailsButton() {
	@ui.Button(ui.ButtonProps{Size: "sm", Variant: "outline"}) {
		Details
	}
}
```

## Installation

```bash
mix moja_ui.add panel
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

```heex
<.panel>
  <:header title="This month" description="Up to today" />
  <.facts>
    <:row label="Plan">Standard</:row>
  </.facts>
  <:footer>Prices include tax.</:footer>
</.panel>
```

## Composition

```text
panel (:header, :footer)
├── facts (:row)
└── band

frame
└── frame_panel
    ├── frame_header: frame_title, frame_description
    └── frame_footer
```

## Panel or card

Use `framed={false}` when the page already has enough boxes. Use a `card/1` for a thing that stands alone.

## Examples

### Open, without a box

The same content without the box.

```elixir
defmodule MyAppWeb.PanelOpen do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Panel

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex max-w-xl flex-col gap-8 p-6">
      <.band
        title="Today"
        note="Updated a minute ago"
      />
      <.panel id="panel-open" framed={false}>
        <:header
          title="December estimate"
          description="Up to 2 December"
        />
        <.facts>
          <:row label="Plan">{"TZS 350,000"}</:row>
          <:row label="Total">
            <b>{"TZS 413,142"}</b>
          </:row>
        </.facts>
        <:footer>Prices include VAT.</:footer>
      </.panel>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ panelOpen() {
	<div id="example" class="flex max-w-xl flex-col gap-8 p-6">
		@ui.Band(ui.BandProps{
			Title: "Today",
			Note:  "Updated a minute ago",
		})
		@ui.Panel(ui.PanelProps{
			ID:       "panel-open",
			Unframed: true,
			Header: &ui.PanelHeader{
				Title:       "December estimate",
				Description: "Up to 2 December",
			},
			Footer: panelText("Prices include VAT."),
		}) {
			@ui.Facts(ui.FactsProps{
				Rows: []ui.FactsRow{
					{Label: "Plan", Value: "TZS 350,000"},
					{Label: "Total", Content: panelBold("TZS 413,142")},
				},
			})
		}
	</div>
}

templ panelText(s string) {
	{ s }
}

templ panelBold(s string) {
	<b>{ s }</b>
}
```

### A frame around panels

A soft frame around one or more inner panels.

```elixir
defmodule MyAppWeb.PanelFrame do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Panel

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.frame id="frame" class="max-w-xl">
        <.frame_header>
          <.frame_title>Create your account</.frame_title>
          <.frame_description>
            We will send you a code.
          </.frame_description>
        </.frame_header>
        <.frame_panel>
          <.panel framed={false}>
            <.facts>
              <:row label="Plan">{"TZS 350,000"}</:row>
            </.facts>
          </.panel>
        </.frame_panel>
        <.frame_footer class="text-sm text-muted-foreground">
          You can change this later.
        </.frame_footer>
      </.frame>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ panelFrame() {
	<div id="example" class="p-6">
		@ui.Frame(ui.FrameProps{ID: "frame", Class: "max-w-xl"}) {
			@ui.FrameHeader(ui.PartProps{}) {
				@ui.FrameTitle(ui.PartProps{}) {
					Create your account
				}
				@ui.FrameDescription(ui.PartProps{}) {
					We will send you a code.
				}
			}
			@ui.FramePanel(ui.PartProps{}) {
				@ui.Panel(ui.PanelProps{Unframed: true}) {
					@ui.Facts(ui.FactsProps{
						Rows: []ui.FactsRow{
							{Label: "Plan", Value: "TZS 350,000"},
						},
					})
				}
			}
			@ui.FrameFooter(ui.PartProps{Class: "text-sm text-muted-foreground"}) {
				You can change this later.
			}
		}
	</div>
}
```

### Facts in columns

Each label stands above its value, in as many columns as fit.

```elixir
defmodule MyAppWeb.PanelColumns do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Panel

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.panel id="panel-columns">
        <:header title="December estimate" />
        <.facts layout="columns">
          <:row label="Plan">{"TZS 350,000"}</:row>
          <:row label="Total">{"TZS 413,142"}</:row>
          <:row label="Today">{"TZS 12,400"}</:row>
          <:row label="Calls">{"128"}</:row>
        </.facts>
      </.panel>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ panelColumns() {
	<div id="example" class="w-full max-w-xl p-6">
		@ui.Panel(ui.PanelProps{
			ID:     "panel-columns",
			Header: &ui.PanelHeader{Title: "December estimate"},
		}) {
			@ui.Facts(ui.FactsProps{
				Layout: "columns",
				Rows: []ui.FactsRow{
					{Label: "Plan", Value: "TZS 350,000"},
					{Label: "Total", Value: "TZS 413,142"},
					{Label: "Today", Value: "TZS 12,400"},
					{Label: "Calls", Value: "128"},
				},
			})
		}
	</div>
}
```

## About

Markup only, no JavaScript. `panel/1` is the section; `band/1` is a label with
a rule; `facts/1` is a list of labels and values. `frame/1` and its parts are
a muted shell that holds panels as inset boxes.

    <.panel>
      <:header title="December estimate" description="Up to 2 Dec">
        <.button size="sm">Details</.button>
      </:header>
      <.facts>
        <:row label="Plan">TZS 350,000</:row>
        <:row label="Total">TZS 413,142</:row>
      </.facts>
      <:footer>Prices include VAT.</:footer>
    </.panel>

`<.facts layout="columns">` sets each label above its value, in as many columns as fit:
for a record with many short values.

`framed` (default `true`) draws the box: a border, the card colour and a
`rounded-xl` corner. With `framed={false}` the panel is open: no box, only a rule
under the header and over the footer, so a page can keep few boxed cards. It works
the same inside a `frame_panel`, or on the bare page.

The title is an `h2`; `heading` sets another level so the page keeps its outline.

## API Reference

### `<.panel>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `framed` | `boolean` | `true` | Draws the box: border, card colour and `rounded-xl`. `false` is the open layout. |
| `flush` | `boolean` | `false` | No padding around the body, for a table or a list that fills the panel. |
| `heading` | `"h2" \| "h3" \| "h4" \| "h5" \| "h6"` | `"h2"` | The element of the header title. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `header` | `title`, `description` | The title and description are attributes; the slot content is the actions at the end. |
| `inner_block` (Required) |  |  |
| `footer` |  |  |

### `<.band>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `title` (Required) | `string` | `—` |  |
| `note` | `string` | `nil` |  |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

### `<.facts>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `layout` | `"rows" \| "columns"` | `"rows"` | `columns` sets each label above its value, in as many columns as fit. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `row` (Required) | `label` | One label and value. The slot content is the value. |

### `<.frame>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.frame_panel>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.frame_header>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.frame_title>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.frame_description>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.frame_footer>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

## API Reference (Go)

### `ui.Panel`

`Panel(p PanelProps)`

Panel renders a page section with an optional header, body and footer.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | The id of the element. |
| `Unframed` | `bool` | Unframed removes the outer border and card surface, leaving rules under the header and over the footer. |
| `Flush` | `bool` | Flush removes the padding around the body. |
| `Heading` | `string` | Heading is the heading tag for the header title: h2 (default) through h6. |
| `Header` | `*PanelHeader` |  |
| `Footer` | `templ.Component` |  |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.Band`

`Band(p BandProps)`

Band renders an uppercase label followed by a rule and an optional trailing note.

| Field | Type | Description |
| --- | --- | --- |
| `Title` | `string` |  |
| `Note` | `string` |  |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.Facts`

`Facts(p FactsProps)`

Facts renders a definition list of labels and values.

| Field | Type | Description |
| --- | --- | --- |
| `Layout` | `string` | rows (default) or columns. |
| `Rows` | `[]FactsRow` |  |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.Frame`

`Frame(p FrameProps)`

Frame renders a muted shell that holds FramePanel boxes between a header and a footer.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | The id of the element. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.FramePanel`

`FramePanel(p PartProps)`

FramePanel renders an inset box inside a Frame.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.FrameHeader`

`FrameHeader(p PartProps)`

FrameHeader renders the header band of a Frame.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.FrameTitle`

`FrameTitle(p PartProps)`

FrameTitle renders the title inside a FrameHeader.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.FrameDescription`

`FrameDescription(p PartProps)`

FrameDescription renders the subtitle inside a FrameHeader.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.FrameFooter`

`FrameFooter(p PartProps)`

FrameFooter renders the footer band of a Frame.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.PanelHeader`

PanelHeader holds the title, optional description and optional trailing actions of a Panel.

| Field | Type | Description |
| --- | --- | --- |
| `Title` | `string` |  |
| `Description` | `string` |  |
| `Actions` | `templ.Component` |  |

### `ui.FactsRow`

FactsRow is one label and value pair in Facts.

| Field | Type | Description |
| --- | --- | --- |
| `Label` | `string` |  |
| `Value` | `string` |  |
| `Content` | `templ.Component` |  |

## Keyboard

Pattern: none

No keys of its own. It is not focusable.
