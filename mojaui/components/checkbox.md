# Checkbox

A native checkbox in shadcn's box, with the form field's id, name, state and error state.

```elixir
defmodule MyAppWeb.CheckboxBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Checkbox
  import MyAppWeb.Components.UI.Label

  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <div class="flex items-center gap-3">
        <.checkbox id={"#{@id}-terms"} name="terms" />
        <.label for={"#{@id}-terms"}>Accept terms and conditions</.label>
      </div>
      <div class="flex items-center gap-3">
        <.checkbox id={"#{@id}-news"} name="news" checked />
        <.label for={"#{@id}-news"}>Send me the newsletter</.label>
      </div>
    </div>
    """
  end
end
```

## Installation

```bash
mix moja_ui.add checkbox
```

## Usage

```heex
<.field :let={c} id="news" name="news" orientation="horizontal" label="Send me news">
  <.checkbox {c} />
</.field>
```

Unticked, a single box sends `"false"`, so the field is always present.

## Accessibility

Always give a box a label, or `aria-label` in a table. `Space` ticks it.

## Checkbox or switch

A `checkbox` is chosen and then submitted. A `switch` takes effect at once.

## Examples

### Checked on the server

The server holds the state and reads each change.

```elixir
defmodule MyAppWeb.CheckboxCheckedState do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Checkbox
  import MyAppWeb.Components.UI.Label

  def mount(socket), do: {:ok, assign(socket, tick: 0, on: true)}

  def handle_event("toggle", params, socket),
    do: {:noreply, assign(socket, :on, params["on"] == "true")}

  def render(assigns) do
    ~H"""
    <div id={@id} class="grid gap-3 p-6">
      <form
        id="checkbox-checked-form"
        phx-change="toggle"
        phx-target={@myself}
        class="flex items-center gap-3"
      >
        <.checkbox id="checkbox-checked" name="on" checked={@on} />
        <.label for="checkbox-checked">
          Accept calls outside working hours
        </.label>
      </form>
      <p role="status" class="text-sm text-muted-foreground">
        {if @on,
          do: "The server sees it ticked.",
          else: "The server sees it empty."}
      </p>
    </div>
    """
  end
end
```

### With a description

A line under the label says what ticking it does.

```elixir
defmodule MyAppWeb.CheckboxDescription do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Checkbox
  import MyAppWeb.Components.UI.Field

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm p-6">
      <.field
        :let={c}
        id="checkbox-description"
        orientation="horizontal"
        label="Weekly summary"
        description="We email you the week's calls every Monday."
      >
        <.checkbox {c} name="checkbox-description" checked />
      </.field>
    </div>
    """
  end
end
```

### Invalid

The box and the message show what has to be fixed.

```elixir
defmodule MyAppWeb.CheckboxInvalid do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Checkbox
  import MyAppWeb.Components.UI.Field

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm p-6">
      <.field
        :let={c}
        id="checkbox-invalid"
        orientation="horizontal"
        label="Confirm the address is correct"
        errors={["Tick this box to continue."]}
      >
        <.checkbox {c} name="checkbox-invalid" />
      </.field>
    </div>
    """
  end
end
```

### Disabled

Boxes that cannot be changed.

```elixir
defmodule MyAppWeb.CheckboxDisabled do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Checkbox
  import MyAppWeb.Components.UI.Label

  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <div class="group flex items-center gap-3" data-disabled="true">
        <.checkbox id={"#{@id}-off"} disabled />
        <.label for={"#{@id}-off"}>Not available</.label>
      </div>
      <div class="group flex items-center gap-3" data-disabled="true">
        <.checkbox id={"#{@id}-on"} disabled checked />
        <.label for={"#{@id}-on"}>Always on</.label>
      </div>
    </div>
    """
  end
end
```

### Indeterminate

A third state for "some of the items".

```elixir
defmodule MyAppWeb.CheckboxIndeterminate do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Checkbox
  import MyAppWeb.Components.UI.Label

  @rows ~w(mon tue wed)

  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:picked, fn -> MapSet.new(["tue"]) end)}
  end

  # The server owns the state: "all" is on when every row is, off when none is,
  # and indeterminate in between.
  def handle_event("toggle_all", _params, socket) do
    picked =
      if MapSet.size(socket.assigns.picked) == length(@rows),
        do: MapSet.new(),
        else: MapSet.new(@rows)

    {:noreply, assign(socket, :picked, picked)}
  end

  def handle_event("toggle", %{"row" => row}, socket) do
    picked = socket.assigns.picked

    picked =
      if MapSet.member?(picked, row),
        do: MapSet.delete(picked, row),
        else: MapSet.put(picked, row)

    {:noreply, assign(socket, :picked, picked)}
  end

  def render(assigns) do
    count = MapSet.size(assigns.picked)

    assigns =
      assigns
      |> assign(:rows, [
        {"mon", "Monday"},
        {"tue", "Tuesday"},
        {"wed", "Wednesday"}
      ])
      |> assign(:all?, count == length(@rows))
      |> assign(:some?, count > 0 and count < length(@rows))

    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-3">
      <div class="flex items-center gap-3">
        <.checkbox
          id={"#{@id}-all"}
          checked={@all?}
          indeterminate={@some?}
          phx-click="toggle_all"
          phx-target={@myself}
        />
        <.label for={"#{@id}-all"}>All days</.label>
      </div>
      <div :for={{row, name} <- @rows} class="ms-7 flex items-center gap-3">
        <.checkbox
          id={"#{@id}-#{row}"}
          checked={MapSet.member?(@picked, row)}
          phx-click="toggle"
          phx-value-row={row}
          phx-target={@myself}
        />
        <.label for={"#{@id}-#{row}"}>{name}</.label>
      </div>
    </div>
    """
  end
end
```

### Group

Several boxes under one legend, sent as a list.

```elixir
defmodule MyAppWeb.CheckboxGroup do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Checkbox
  import MyAppWeb.Components.UI.Label

  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <fieldset class="grid gap-3">
        <legend class="mb-3 text-sm font-medium">Tell me about</legend>
        <div
          :for={
            {value, label} <- [
              {"missed", "Missed calls"},
              {"voicemail", "Voice messages"},
              {"billing", "Bills and receipts"}
            ]
          }
          class="flex items-center gap-3"
        >
          <.checkbox
            id={"checkbox-group-" <> value}
            name="about[]"
            value={value}
            checked={value != "billing"}
          />
          <.label for={"checkbox-group-" <> value}>{label}</.label>
        </div>
      </fieldset>
    </div>
    """
  end
end
```

### In a table

Rows are picked with a box each and one box for all of them.

```elixir
defmodule MyAppWeb.CheckboxTable do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Checkbox
  import MyAppWeb.Components.UI.Table

  def mount(socket), do: {:ok, assign(socket, tick: 0, picked: MapSet.new(["1"]))}

  def handle_event("pick", %{"row" => id}, socket) do
    picked = socket.assigns.picked

    picked =
      if MapSet.member?(picked, id), do: MapSet.delete(picked, id), else: MapSet.put(picked, id)

    {:noreply, assign(socket, :picked, picked)}
  end

  def handle_event("all", _params, socket) do
    picked = if MapSet.size(socket.assigns.picked) == 3, do: [], else: ["1", "2", "3"]
    {:noreply, assign(socket, :picked, MapSet.new(picked))}
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md p-6">
      <.table>
        <.table_header>
          <.table_row>
            <.table_head class="w-8">
              <.checkbox
                id="checkbox-table-all"
                aria-label="Select all rows"
                checked={MapSet.size(@picked) == 3}
                indeterminate={MapSet.size(@picked) in 1..2}
                phx-click="all"
                phx-target={@myself}
              />
            </.table_head>
            <.table_head>Name</.table_head>
            <.table_head>Branch</.table_head>
          </.table_row>
        </.table_header>
        <.table_body>
          <.table_row
            :for={
              {id, name, branch} <- [
                {"1", "Amina Juma", "Central"},
                {"2", "Baraka Mushi", "North"},
                {"3", "Neema Kileo", "South"}
              ]
            }
            data-state={MapSet.member?(@picked, id) && "selected"}
          >
            <.table_cell>
              <.checkbox
                id={"checkbox-table-" <> id}
                aria-label={gettext("Select %{name}", name: name)}
                checked={MapSet.member?(@picked, id)}
                phx-click="pick"
                phx-value-row={id}
                phx-target={@myself}
              />
            </.table_cell>
            <.table_cell class="font-medium">{name}</.table_cell>
            <.table_cell>{branch}</.table_cell>
          </.table_row>
        </.table_body>
      </.table>
    </div>
    """
  end
end
```

### In a field

Label, description and error from field.

```elixir
defmodule MyAppWeb.CheckboxWithField do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Checkbox
  import MyAppWeb.Components.UI.Field

  def render(assigns) do
    assigns = assign(assigns, :errors, ["You must accept the terms."])

    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-8">
      <.field
        :let={c}
        id={"#{@id}-news"}
        orientation="horizontal"
        label="Send me the newsletter"
        description="One short email a month. Leave any time."
      >
        <.checkbox {c} name="news" />
      </.field>

      <.field
        :let={c}
        id={"#{@id}-terms"}
        orientation="horizontal"
        label="Accept terms and conditions"
        description="You can read them at any time."
        errors={@errors}
      >
        <.checkbox {c} name="terms" />
      </.field>
    </div>
    """
  end
end
```

### Sizes, signs and tones

Three sizes, a tick or a cross, and a colour that says what the choice does.

```elixir
defmodule MyAppWeb.CheckboxSizes do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Checkbox
  import MyAppWeb.Components.UI.Label

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-4">
      <div class="flex items-center gap-2">
        <.checkbox id={"#{@id}-small"} name="small" size="sm" checked />
        <.label for={"#{@id}-small"} class="text-xs">Small</.label>
      </div>
      <div class="flex items-center gap-2">
        <.checkbox id={"#{@id}-done"} name="done" tone="success" checked />
        <.label for={"#{@id}-done"}>Order delivered</.label>
      </div>
      <div class="flex items-center gap-2.5">
        <.checkbox
          id={"#{@id}-delete"}
          name="delete"
          size="lg"
          tone="destructive"
          mark="x"
          checked
        />
        <.label for={"#{@id}-delete"} class="text-base">
          Delete the draft
        </.label>
      </div>
    </div>
    """
  end
end
```

### Right to left

The box leads from the right.

```elixir
defmodule MyAppWeb.CheckboxRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Checkbox
  import MyAppWeb.Components.UI.Field

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="w-full max-w-sm p-6">
      <.field
        :let={c}
        id="checkbox-rtl"
        orientation="horizontal"
        label="Remember me"
        description="Stay signed in on this device."
      >
        <.checkbox {c} name="checkbox-rtl" />
      </.field>
    </div>
    """
  end
end
```

## About

Markup only, no JavaScript. It renders a native `<input type="checkbox">`, so
Space toggles it, a form submits it, and a screen reader announces it with no
help. The tick is a Lucide `check` icon that CSS shows when the input is
`:checked` (`peer-checked:`).

The box is shadcn's: `size-4 rounded-xs border shadow-xs`, with
`bg-primary` and a tick when checked.

`size` is `sm` (14 px), `default` (16 px) or `lg` (20 px). `mark` is the sign inside, a
`check` or an `x`; it is drawn as a line when the box is checked. `tone` is the colour
when checked: `primary`, `success` for something done, or `destructive` for something
that will be deleted.

Pass `field={@form[:terms]}` and the id, name and state come from the form
field. A boolean field sends `"false"` from a hidden input first, so an
unchecked box still reaches the server, as in Phoenix's own `<.input
type="checkbox">`. Inside `<.field>` the label, description and error text are
wired for you:

    <.field :let={c} field={@form[:terms]} label="Accept the terms" orientation="horizontal">
      <.checkbox {c} />
    </.field>

### State

`checked` is the state. When it is not given, `value` is read as the form's
value: `true` and `"true"` check the box. A `value` that is anything else is the
string the box submits when checked, for a group of boxes that share a name
(`name="roles[]" value="admin"`); give `checked` for those, or let a list
`field` value decide. A group box sends no hidden `"false"`.

### Indeterminate

`indeterminate` shows a dash instead of a tick and sets `data-indeterminate="true"`.
HTML has no attribute for this state, only a script property, and ARIA's
`aria-checked="mixed"` is not allowed on a native checkbox whose script property
is not set (axe reports it). So a screen reader is told through the box's
description instead: "Partly selected" (`dgettext`), joined to the box's own
`aria-describedby`. An `id` is required for it. The server owns the state:
render it from your own data (a "select all" box over some selected rows) and
update it from `phx-click` or `phx-change`. After a click the browser has
toggled the box, so a box that stays indeterminate until the server answers
can briefly show a stale dash.

A checkbox with no visible text next to it needs a name: a `<.label for={id}>`,
`<.field>`, or `aria-label` in the attributes.

## API Reference

### `<.checkbox>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `string` | `nil` |  |
| `name` | `string` | `—` | The name the browser sends. With `field`, it comes from the field. |
| `value` | `any` | `—` | The form's value (`true` or `"true"` checks the box), or the string a box in a group submits when checked. With `field`, it comes from the field. |
| `field` | `Phoenix.HTML.FormField` | `—` | A form field, such as `@form[:terms]`. Gives id, name, state and `aria-invalid`. |
| `checked` | `any` | `nil` | The state. When `nil`, it is read from `value`, or from the field's list for a group. |
| `indeterminate` | `boolean` | `false` | Shows a dash and is described as "Partly selected". Needs an `id`. The server owns it. |
| `hidden_input` | `boolean` | `nil` | Whether to send `"false"` from a hidden input when unchecked. By default it is sent for a single boolean box with a name, and not for a group. |
| `size` | `"default" \| "sm" \| "lg"` | `"default"` | 16 px, 14 px or 20 px. |
| `mark` | `"check" \| "x"` | `"check"` | The sign in a checked box. |
| `tone` | `"primary" \| "success" \| "destructive"` | `"primary"` | The colour of a checked box. |
| `disabled` | `boolean` | `false` |  |
| `class` | `any` | `nil` | Merged after the base classes, on the `input`. |
| `rest` | `global` | `—` | Spread on the `input`: `aria-*` (such as `aria-label`), `phx-*`. |

## Keyboard

Pattern: Checkbox

| Key | Action |
| --- | --- |
| `Space` | Toggles the box |
