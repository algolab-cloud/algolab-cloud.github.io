# Input Group

A text field with icons, text or buttons inside its border, built on input, textarea and button.

```elixir
defmodule MyAppWeb.InputGroupBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.InputGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <.input_group>
        <.input_group_addon>
          <.icon name="search" />
        </.input_group_addon>
        <.input_group_input
          id={"#{@id}-search"}
          aria-label="Search"
          placeholder="Search…"
        />
        <.input_group_addon align="inline-end">
          <.input_group_text>12 results</.input_group_text>
        </.input_group_addon>
      </.input_group>

      <.input_group>
        <.input_group_addon>
          <.input_group_text>{"https://"}</.input_group_text>
        </.input_group_addon>
        <.input_group_input
          id={"#{@id}-site"}
          aria-label="Website"
          placeholder="example.com"
        />
        <.input_group_addon align="inline-end">
          <.input_group_text>{".com"}</.input_group_text>
        </.input_group_addon>
      </.input_group>
    </div>
    """
  end
end
```

## Installation

```bash
mix moja_ui.add input_group
```

## Usage

Put one control and any number of addons inside `input_group/1`. `align` places an addon at the `inline-start`, `inline-end`, `block-start` or `block-end`.

```heex
<.input_group>
  <.input_group_addon><.input_group_text>TZS</.input_group_text></.input_group_addon>
  <.input_group_input name="price" aria-label="Price" />
  <.input_group_addon align="inline-end">
    <.input_group_button>Apply</.input_group_button>
  </.input_group_addon>
</.input_group>
```

## Composition

```text
input_group
├── input_group_input or input_group_textarea
└── input_group_addon
    ├── input_group_button
    └── input_group_text
```

## Accessibility

The control still needs its own name; addon text is not a label. Give an icon-only `input_group_button/1` a `label`.

## Examples

### Inline start

An addon before the text, the default place.

```elixir
defmodule MyAppWeb.InputGroupInlineStart do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.InputGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.input_group>
        <.input_group_addon align="inline-start"><.icon name="mail" /></.input_group_addon>
        <.input_group_input
          name="email"
          type="email"
          aria-label="Email"
          placeholder="name@example.com"
        />
      </.input_group>
    </div>
    """
  end
end
```

### Inline end

An addon after the text, for a unit or a status.

```elixir
defmodule MyAppWeb.InputGroupInlineEnd do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.InputGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.input_group>
        <.input_group_input
          name="weight"
          inputmode="decimal"
          aria-label="Weight in kilograms"
          placeholder="0.0"
        />
        <.input_group_addon align="inline-end">
          <.input_group_text>{"kg"}</.input_group_text>
        </.input_group_addon>
      </.input_group>
    </div>
    """
  end
end
```

### Block start

An addon on its own row above the control.

```elixir
defmodule MyAppWeb.InputGroupBlockStart do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.InputGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <.input_group>
        <.input_group_addon align="block-start">
          <.input_group_text>Full name</.input_group_text>
        </.input_group_addon>
        <.input_group_input
          name="name"
          aria-label="Full name"
          placeholder="As it is on your ID"
        />
      </.input_group>
      <.input_group>
        <.input_group_addon align="block-start">
          <.input_group_text>Note to the driver</.input_group_text>
        </.input_group_addon>
        <.input_group_textarea
          name="note"
          rows="3"
          aria-label="Note to the driver"
          placeholder="Gate, floor or landmark"
        />
      </.input_group>
    </div>
    """
  end
end
```

### Block end

A footer row under the control, for a count and the main action.

```elixir
defmodule MyAppWeb.InputGroupBlockEnd do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.InputGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.input_group>
        <.input_group_textarea
          name="reply"
          rows="3"
          aria-label="Reply"
          placeholder="Write a reply…"
        />
        <.input_group_addon align="block-end">
          <.input_group_text>Up to 160 characters</.input_group_text>
          <.input_group_button variant="default" size="sm" class="ms-auto">Send</.input_group_button>
        </.input_group_addon>
      </.input_group>
    </div>
    """
  end
end
```

### Icon

Icons say what the field is for, at either end.

```elixir
defmodule MyAppWeb.InputGroupIcon do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.InputGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-4">
      <.input_group>
        <.input_group_addon><.icon name="search" /></.input_group_addon>
        <.input_group_input
          name="q"
          aria-label="Search"
          placeholder="Search…"
        />
      </.input_group>
      <.input_group>
        <.input_group_addon><.icon name="phone" /></.input_group_addon>
        <.input_group_input
          name="phone"
          type="tel"
          aria-label="Phone number"
          placeholder="Phone number"
        />
        <.input_group_addon align="inline-end"><.icon name="circle-check" /></.input_group_addon>
      </.input_group>
    </div>
    """
  end
end
```

### Text

Fixed text such as a currency or a domain stays in the box and is not typed.

```elixir
defmodule MyAppWeb.InputGroupText do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.InputGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-4">
      <.input_group>
        <.input_group_addon>
          <.input_group_text>{"TZS"}</.input_group_text>
        </.input_group_addon>
        <.input_group_input
          name="price"
          inputmode="numeric"
          aria-label="Price in shillings"
          placeholder="0"
        />
      </.input_group>
      <.input_group>
        <.input_group_input
          name="address"
          aria-label="Page address"
          placeholder="your-shop"
        />
        <.input_group_addon align="inline-end">
          <.input_group_text>{".example.com"}</.input_group_text>
        </.input_group_addon>
      </.input_group>
    </div>
    """
  end
end
```

### Button

A button inside the box acts on what was typed.

```elixir
defmodule MyAppWeb.InputGroupButton do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.InputGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-4">
      <.input_group>
        <.input_group_input
          name="link"
          readonly
          value="https://example.com/r/4821"
          aria-label="Link to share"
        />
        <.input_group_addon align="inline-end">
          <.input_group_button size="icon-xs" label="Copy link"><.icon name="copy" /></.input_group_button>
        </.input_group_addon>
      </.input_group>
      <.input_group>
        <.input_group_input
          name="coupon"
          aria-label="Discount code"
          placeholder="Discount code"
        />
        <.input_group_addon align="inline-end">
          <.input_group_button variant="secondary">Apply</.input_group_button>
        </.input_group_addon>
      </.input_group>
    </div>
    """
  end
end
```

### Keyboard hint

Show the shortcut that moves focus here.

```elixir
defmodule MyAppWeb.InputGroupKbd do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.InputGroup
  import MyAppWeb.Components.UI.Kbd

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.input_group>
        <.input_group_addon><.icon name="search" /></.input_group_addon>
        <.input_group_input
          name="docs"
          aria-label="Search the help pages"
          placeholder="Search the help pages"
        />
        <.input_group_addon align="inline-end">
          <.kbd>{"Ctrl K"}</.kbd>
        </.input_group_addon>
      </.input_group>
    </div>
    """
  end
end
```

### Dropdown

A menu inside the box narrows what the input searches.

```elixir
defmodule MyAppWeb.InputGroupDropdown do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.InputGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.input_group>
        <.input_group_input
          name="find"
          aria-label="Search"
          placeholder="Search…"
        />
        <.input_group_addon align="inline-end">
          <.dropdown_menu id={"#{@id}-scope"}>
            <.dropdown_menu_trigger>
              <button
                type="button"
                class="inline-flex h-6 items-center gap-1 rounded-xs px-2 text-sm text-muted-foreground hover:bg-accent hover:text-accent-foreground"
              >
                Orders<.icon name="chevron-down" class="size-3.5" />
              </button>
            </.dropdown_menu_trigger>
            <.dropdown_menu_content align="end">
              <.dropdown_menu_item>Orders</.dropdown_menu_item>
              <.dropdown_menu_item>Customers</.dropdown_menu_item>
              <.dropdown_menu_item>Products</.dropdown_menu_item>
            </.dropdown_menu_content>
          </.dropdown_menu>
        </.input_group_addon>
      </.input_group>
    </div>
    """
  end
end
```

### Spinner

Show that the server is still looking.

```elixir
defmodule MyAppWeb.InputGroupSpinner do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.InputGroup
  import MyAppWeb.Components.UI.Spinner

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-4">
      <.input_group>
        <.input_group_input
          name="check"
          value="corner-supplies"
          readonly
          aria-label="Page address"
        />
        <.input_group_addon align="inline-end">
          <.spinner label="Checking" />
        </.input_group_addon>
      </.input_group>
      <.input_group>
        <.input_group_input
          name="save"
          disabled
          aria-label="Note"
          placeholder="Saving your note…"
        />
        <.input_group_addon align="inline-end">
          <.spinner label="Saving" />
        </.input_group_addon>
      </.input_group>
    </div>
    """
  end
end
```

### Textarea

A toolbar and a footer around several lines of text.

```elixir
defmodule MyAppWeb.InputGroupTextarea do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.InputGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md">
      <.input_group>
        <.input_group_addon align="block-start" class="border-b">
          <.input_group_text>
            <.icon name="file-text" />delivery-note.txt
          </.input_group_text>
          <.input_group_button size="icon-xs" class="ms-auto" label="Copy"><.icon name="copy" /></.input_group_button>
        </.input_group_addon>
        <.input_group_textarea
          name="doc"
          rows="5"
          aria-label="Delivery note"
          value="Two cartons, leave at the front desk."
        />
        <.input_group_addon align="block-end">
          <.input_group_text>Line 1, column 1</.input_group_text>
          <.input_group_button variant="default" size="sm" class="ms-auto">Save</.input_group_button>
        </.input_group_addon>
      </.input_group>
    </div>
    """
  end
end
```

### Auto-growing text

The textarea grows with what you type in browsers that support field-sizing.

```elixir
defmodule MyAppWeb.InputGroupCustomInput do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.InputGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.input_group>
        <.input_group_textarea
          name="message"
          class="field-sizing-content min-h-16"
          aria-label="Message"
          placeholder="Type and watch it grow…"
        />
        <.input_group_addon align="block-end">
          <.input_group_button variant="default" size="sm" class="ms-auto">Send</.input_group_button>
        </.input_group_addon>
      </.input_group>
    </div>
    """
  end
end
```

### Disabled

A disabled group dims the input and its addons together.

```elixir
defmodule MyAppWeb.InputGroupDisabled do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.InputGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <.input_group disabled>
        <.input_group_addon>
          <.icon name="search" />
        </.input_group_addon>
        <.input_group_input
          id={"#{@id}-search"}
          disabled
          aria-label="Search"
          placeholder="Search…"
        />
        <.input_group_addon align="inline-end">
          <.input_group_button disabled>Go</.input_group_button>
        </.input_group_addon>
      </.input_group>
    </div>
    """
  end
end
```

### In a field

Inside a field the group gets the label, the help text and the error.

```elixir
defmodule MyAppWeb.InputGroupWithField do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Input
  import MyAppWeb.Components.UI.InputGroup

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :errors, ["That address is taken."])

    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-8">
      <.field :let={c} id={"#{@id}-name"} label="Name">
        <.input {c} name="name" />
      </.field>

      <.field
        :let={c}
        id={"#{@id}-site"}
        label="Website"
        description="Without the https://"
      >
        <.input_group>
          <.input_group_addon>
            <.input_group_text>{"https://"}</.input_group_text>
          </.input_group_addon>
          <.input_group_input {c} name="site" />
        </.input_group>
      </.field>

      <.field :let={c} id={"#{@id}-handle"} label="Handle" errors={@errors}>
        <.input_group>
          <.input_group_addon>
            <.input_group_text>@</.input_group_text>
          </.input_group_addon>
          <.input_group_input {c} name="handle" value="amina" />
        </.input_group>
      </.field>
    </div>
    """
  end
end
```

### Icons, text and buttons

Addons on the sides and on their own rows.

```elixir
defmodule MyAppWeb.InputGroupAddons do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.InputGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <.input_group>
        <.input_group_input
          id={"#{@id}-link"}
          readonly
          value="https://example.com/join"
          aria-label="Invite link"
        />
        <.input_group_addon align="inline-end">
          <.input_group_button size="icon-xs" label="Copy the link">
            <.icon name="copy" />
          </.input_group_button>
        </.input_group_addon>
      </.input_group>

      <.input_group>
        <.input_group_addon>
          <.icon name="info" />
        </.input_group_addon>
        <.input_group_input
          id={"#{@id}-code"}
          aria-label="Code"
          placeholder="Code"
        />
        <.input_group_addon align="inline-end">
          <.input_group_button variant="secondary">
            Apply
          </.input_group_button>
        </.input_group_addon>
      </.input_group>

      <.input_group>
        <.input_group_textarea
          id={"#{@id}-message"}
          rows="3"
          aria-label="Message"
          placeholder="Ask a question"
        />
        <.input_group_addon align="block-end">
          <.input_group_text>0 of 200</.input_group_text>
          <.input_group_button variant="default" size="sm" class="ms-auto">
            Send
          </.input_group_button>
        </.input_group_addon>
      </.input_group>
    </div>
    """
  end
end
```

### Right to left

Start and end addons swap sides with the reading direction.

```elixir
defmodule MyAppWeb.InputGroupRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.InputGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" lang="ar" class="w-full max-w-sm">
      <.input_group>
        <.input_group_addon><.icon name="search" /></.input_group_addon>
        <.input_group_input
          name="q_ar"
          aria-label="بحث"
          placeholder="ابحث في الطلبات"
        />
        <.input_group_addon align="inline-end">
          <.input_group_button variant="secondary">{"بحث"}</.input_group_button>
        </.input_group_addon>
      </.input_group>
    </div>
    """
  end
end
```

## About

Markup only, no JavaScript. The group is a `role="group"` box that draws the
border, the radius and the focus ring, around a bare `input` or `textarea` and
any number of addons. The field inside is the same `input` or `textarea`
component as everywhere else, so `field`, `type` and the error wiring work as
they do there.

    <.input_group>
      <.input_group_addon>
        <.icon name="search" />
      </.input_group_addon>
      <.input_group_input id="search" placeholder="Search" aria-label="Search" />
      <.input_group_addon align="inline-end">
        <.input_group_button size="sm">Go</.input_group_button>
      </.input_group_addon>
    </.input_group>

The parts are shadcn's: `input_group/1`, `input_group_addon/1`,
`input_group_button/1`, `input_group_text/1`, `input_group_input/1` and
`input_group_textarea/1`. An addon's `align` is `inline-start` (the default),
`inline-end`, `block-start` or `block-end`; the two block ones put the addon on
its own row above or below a textarea.

The group is the same box as `input` (`h-9 w-full rounded-md border border-input
shadow-xs`), so it lines up with one in a column. It grows with a textarea or a
block addon.

Inside `<.field>`, spread the field's map on the input inside the group, and
leave the group around it:

    <.field :let={c} field={@form[:website]} label="Website">
      <.input_group>
        <.input_group_addon><.input_group_text>https://</.input_group_text></.input_group_addon>
        <.input_group_input {c} />
      </.input_group>
    </.field>

The group draws an error border while its field is `aria-invalid="true"`.

Clicking an icon or text addon does not move focus to the field, because that
takes a script. Put the field's label in front of it (`<.label for>`) or give
the addon a `<label>` of its own when that matters.

Focus: the group draws the text-field ring (an inset 1.5 px ring in the
full-strength `--ring` colour) when the field inside has keyboard focus, and the
field draws none of its own.

## API Reference

### `<.input_group>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `disabled` | `boolean` | `false` | Dims the addons (`data-disabled="true"`). Disable the field itself as well. |
| `class` | `any` | `nil` | Merged after the base classes, so the caller wins. |
| `rest` | `global` | `—` | Spread on the group. `role="group"` is set; add `aria-label`. |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.input_group_addon>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `align` | `"inline-start" \| "inline-end" \| "block-start" \| "block-end"` | `"inline-start"` | Where the addon sits: before or after the field, or above or below it. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.input_group_button>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | `"button" \| "submit" \| "reset"` | `"button"` |  |
| `variant` | `"default" \| "destructive" \| "outline" \| "secondary" \| "ghost" \| "link"` | `"ghost"` |  |
| `size` | `"xs" \| "sm" \| "icon-xs" \| "icon-sm"` | `"xs"` |  |
| `disabled` | `boolean` | `false` |  |
| `label` | `string` | `nil` | The accessible name. Required for the icon sizes, which have no text. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` | Spread on the button: `phx-click`, `aria-*`. |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.input_group_text>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.input_group_input>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `string` | `nil` |  |
| `name` | `string` | `—` |  |
| `value` | `any` | `—` |  |
| `field` | `Phoenix.HTML.FormField` | `—` | A form field, as on `input`. |
| `type` | `string` | `"text"` | As on `input`. |
| `disabled` | `boolean` | `false` |  |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

### `<.input_group_textarea>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `string` | `nil` |  |
| `name` | `string` | `—` |  |
| `value` | `any` | `—` |  |
| `field` | `Phoenix.HTML.FormField` | `—` | A form field, as on `textarea`. |
| `disabled` | `boolean` | `false` |  |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

## Keyboard

Pattern: none

No keys of its own. The field's text editing keys apply, and a button inside is
