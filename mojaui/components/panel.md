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

## Installation

```bash
mix moja_ui.add panel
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

## Keyboard

Pattern: none

No keys of its own. It is not focusable.
