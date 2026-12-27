# Select

A button that opens a list of options to choose one from.

```elixir
defmodule MyAppWeb.SelectBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Select

  @impl true
  def render(assigns) do
    assigns =
      assign(assigns, :fruits, [
        {"Apple", "apple"},
        {"Banana", "banana"},
        {"Mango", "mango"},
        {"Orange", "orange"},
        {"Pineapple", "pineapple"}
      ])

    ~H"""
    <div id={@id} class="p-6">
      <.select
        id="basic-fruit"
        name="fruit"
        label="Fruit"
        placeholder="Select a fruit"
        options={@fruits}
        class="w-[180px]"
      />
    </div>
    """
  end
end
```

## Installation

```bash
mix moja_ui.add select
```

## Usage

```heex
<.select id="branch" name="branch" label="Branch" placeholder="Choose a branch" options={[{"City centre", "centre"}]} />
```

Or write the items yourself with `select_item/1`, `select_group/1`, `select_label/1` and `select_separator/1`.

## Composition

```text
select
├── select_group
│   ├── select_label
│   └── select_item
└── select_separator
```

## Testing

LiveViewTest's `form/3` does not see this control; send the value with `render_change/2`.

## Examples

### Groups

Choices under headings.

```elixir
defmodule MyAppWeb.SelectGroups do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Select

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.select
        id="groups-food"
        name="food"
        label="Food"
        placeholder="Select a food"
        class="w-[200px]"
      >
        <.select_group>
          <.select_label>Fruits</.select_label>
          <.select_item value="apple">Apple</.select_item>
          <.select_item value="banana">Banana</.select_item>
          <.select_item value="mango" disabled>Mango</.select_item>
        </.select_group>
        <.select_separator />
        <.select_group>
          <.select_label>Vegetables</.select_label>
          <.select_item value="carrot">Carrot</.select_item>
          <.select_item value="spinach">Spinach</.select_item>
          <.select_item value="tomato">Tomato</.select_item>
        </.select_group>
      </.select>
    </div>
    """
  end
end
```

### Many options

A long list scrolls inside its box.

```elixir
defmodule MyAppWeb.SelectManyOptions do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Select

  @impl true
  def render(assigns) do
    assigns =
      assign(
        assigns,
        :options,
        for(n <- 1..200, do: {gettext("Item %{number}", number: n), "item-#{n}"})
      )

    ~H"""
    <div id={@id} class="p-6">
      <.select
        id="many-item"
        name="item"
        label="Item"
        placeholder="Select an item"
        options={@options}
        class="w-[200px]"
      />
    </div>
    """
  end
end
```

### Disabled

The whole select or one choice can be off.

```elixir
defmodule MyAppWeb.SelectDisabled do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Select

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap gap-4">
      <.select
        id={"#{@id}-off"}
        name="off"
        label="Branch"
        placeholder="Branch"
        options={[]}
        disabled
        class="w-44"
      />
      <.select
        id={"#{@id}-one"}
        name="one"
        label="Delivery"
        placeholder="Delivery"
        class="w-44"
      >
        <.select_item value="standard">Standard</.select_item>
        <.select_item value="express" disabled>
          Express, not available
        </.select_item>
      </.select>
    </div>
    """
  end
end
```

### Invalid

A missing choice gets the danger border and a message.

```elixir
defmodule MyAppWeb.SelectInvalid do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Select

  @impl true
  def update(assigns, socket) do
    socket = assign(socket, assigns)

    {:ok,
     socket
     |> assign_new(:errors, fn -> ["Choose a branch."] end)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xs">
      <.field :let={c} id={"#{@id}-branch"} label="Branch" errors={@errors}>
        <.select
          {c}
          name="branch"
          placeholder="Choose a branch"
          options={["Kariakoo", "Mlimani", "Posta"]}
          class="w-full"
        />
      </.field>
    </div>
    """
  end
end
```

### Where the list opens

Another edge, or another end of it. It turns round when there is no room.

```elixir
defmodule MyAppWeb.SelectPosition do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Select

  def render(assigns) do
    assigns =
      assign(assigns, :zones, [
        {"Dar es Salaam", "dar"},
        {"Nairobi", "nairobi"},
        {"Kampala", "kampala"}
      ])

    ~H"""
    <div id={@id} class="flex flex-wrap items-center justify-center gap-4 p-6 py-40">
      <.select
        id="select-end"
        label="Ends together"
        placeholder="Ends together"
        options={@zones}
        align="end"
        class="w-[180px]"
        content_class="min-w-64"
      />
      <.select
        id="select-top"
        label="Opens upwards"
        placeholder="Opens upwards"
        options={@zones}
        side="top"
        class="w-[180px]"
      />
    </div>
    """
  end
end
```

### In a form

In a form, with server validation.

```elixir
defmodule MyAppWeb.SelectForm do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Input
  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.Select

  @impl true
  def mount(socket) do
    {:ok, assign(socket, tick: 0, form: to_form(%{"name" => "", "fruit" => nil}))}
  end

  @impl true
  def handle_event("validate", params, socket) do
    {:noreply, assign(socket, :form, to_form(Map.take(params, ["name", "fruit"])))}
  end

  def handle_event("save", params, socket) do
    {:noreply, assign(socket, :form, to_form(Map.take(params, ["name", "fruit"])))}
  end

  @impl true
  def render(assigns) do
    assigns =
      assign(assigns, :fruits, [
        {"Apple", "apple"},
        {"Banana", "banana"},
        {"Mango", "mango"},
        {"Orange", "orange"},
        {"Pineapple", "pineapple"}
      ])

    # The labels carry their own ids: UI SDK names the select's trigger with
    # aria-labelledby, and an id it had to generate would be removed by the
    # next patch.
    ~H"""
    <div id={@id} class="p-6">
      <.form
        for={@form}
        id="fruit-form"
        phx-change="validate"
        phx-submit="save"
        phx-target={@myself}
        class="grid w-full max-w-sm gap-6"
      >
        <div class="grid gap-2">
          <.label id="form-name-label" for="form-name">Name</.label>
          <.input
            id="form-name"
            field={@form[:name]}
            placeholder="Your name"
          />
        </div>
        <div class="grid gap-2">
          <.label id="form-fruit-label" for="form-fruit">
            Favourite fruit
          </.label>
          <.select
            id="form-fruit"
            field={@form[:fruit]}
            placeholder="Select a fruit"
            options={@fruits}
          />
        </div>
        <p class="text-sm text-muted-foreground">
          Chosen on the server:
          <span id="form-chosen" class="font-medium text-foreground">{@form[:fruit].value}</span>
        </p>
      </.form>
    </div>
    """
  end
end
```

### Value set by the server

The server sets the chosen value.

```elixir
defmodule MyAppWeb.SelectServerValue do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Select
  import MyAppWeb.Components.UI.Button

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, value: nil, changes: 0)}

  @impl true
  def handle_event("set", %{"fruit" => value}, socket) do
    {:noreply, assign(socket, :value, if(value == "", do: nil, else: value))}
  end

  # on_change: the user's choice.
  def handle_event("changed", %{"value" => value}, socket) do
    {:noreply, assign(socket, value: value, changes: socket.assigns.changes + 1)}
  end

  @impl true
  def render(assigns) do
    assigns =
      assign(assigns, :fruits, [
        {"Apple", "apple"},
        {"Banana", "banana"},
        {"Mango", "mango"},
        {"Orange", "orange"},
        {"Pineapple", "pineapple"}
      ])

    ~H"""
    <div id={@id} class="flex flex-col gap-4 p-6">
      <.select
        id="server-fruit"
        name="fruit"
        value={@value}
        label="Fruit"
        placeholder="Select a fruit"
        options={@fruits}
        on_change="changed"
        target={@myself}
        class="w-[180px]"
      />
      <div class="flex flex-wrap gap-2">
        <.button
          variant="outline"
          size="sm"
          id="server-set-mango"
          phx-click="set"
          phx-value-fruit="mango"
          phx-target={@myself}
        >
          Choose mango
        </.button>
        <.button
          variant="outline"
          size="sm"
          id="server-clear"
          phx-click="set"
          phx-value-fruit=""
          phx-target={@myself}
        >
          Clear
        </.button>
      </div>
      <p class="text-sm text-muted-foreground">
        Value on the server:
        <span id="server-value" class="font-medium text-foreground">{@value}</span>
        <span id="server-changes" class="sr-only">{@changes}</span>
        <span id="server-tick" class="sr-only">{@tick}</span>
      </p>
    </div>
    """
  end
end
```

### An All option, and an error

A select that filters a list on the page.

```elixir
defmodule MyAppWeb.SelectFilter do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Select

  @impl true
  def mount(socket) do
    {:ok, assign(socket, tick: 0, form: to_form(%{"status" => "paid", "method" => nil}))}
  end

  @impl true
  def handle_event("change", params, socket) do
    params = Map.merge(socket.assigns.form.params, Map.take(params, ["status", "method"]))
    {:noreply, assign(socket, :form, with_errors(params))}
  end

  def handle_event("reset", _params, socket) do
    params = Map.put(socket.assigns.form.params, "status", "")
    {:noreply, assign(socket, :form, with_errors(params))}
  end

  # Cash needs a paid order: an error that comes and goes with the values.
  defp with_errors(%{"method" => "cash", "status" => status} = params) when status != "paid" do
    to_form(params, errors: [method: {"Cash is only for paid orders", []}])
  end

  defp with_errors(params), do: to_form(params)

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.form
        for={@form}
        id="filter-form"
        phx-change="change"
        phx-auto-recover="ignore"
        phx-target={@myself}
        class="grid w-full max-w-sm gap-6"
      >
        <.field :let={f} field={@form[:status]} label="Status">
          <.select
            {f}
            options={[
              {"All", ""},
              {"Paid", "paid"},
              {"Not paid", "unpaid"}
            ]}
          />
        </.field>
        <.field :let={f} field={@form[:method]} label="Payment">
          <.select
            {f}
            options={[
              {"Cash", "cash"},
              {"Card", "card"}
            ]}
          />
        </.field>
        <p class="text-sm text-muted-foreground">
          Chosen on the server:
          <span id="filter-chosen" class="font-medium text-foreground">{inspect(
            @form.params["status"]
          )}</span>
        </p>
        <.button id="filter-reset" phx-click="reset" phx-target={@myself} variant="outline">
          Show all
        </.button>
      </.form>
    </div>
    """
  end
end
```

### Right to left

The list opens aligned to the right.

```elixir
defmodule MyAppWeb.SelectRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Select

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" lang="ar">
      <.select
        id={"#{@id}-city"}
        name="city_ar"
        label="المدينة"
        placeholder="اختر المدينة"
        options={[{"دار السلام", "dar"}, {"أروشا", "arusha"}, {"دودوما", "dodoma"}]}
        class="w-48"
      />
    </div>
    """
  end
end
```

## About

The behaviour (opening, keyboard, typeahead, top-layer positioning, the value
submitted with a form) comes from UI SDK's `ui-select`; the markup and the
classes are shadcn/ui's `select`.

Give the options as data or as parts:

    <.select id="fruit" name="fruit" label="Fruit"
      options={[{"Apple", "apple"}, {"Banana", "banana"}]} />

    <.select id="food" name="food" label="Food">
      <.select_group>
        <.select_label>Fruits</.select_label>
        <.select_item value="apple">Apple</.select_item>
      </.select_group>
      <.select_separator />
      <.select_item value="carrot">Carrot</.select_item>
    </.select>

`options` takes what `Phoenix.HTML.Form.options_for_select/2` takes:
`{label, value}` tuples, a keyword list, plain strings or atoms, keyword
lists or maps with `:key`, `:value` and `:disabled`, and groups written as
`{"Group", [options]}`. Values are compared as strings. An option whose value
is `""` (`{"All", ""}`) is a choice like the others: it shows its label while the
value is `nil` or `""`, and the form sends `""`. With no such option, a select
with no value shows the placeholder and the form leaves its name out.

In a form, pass `field={@form[:fruit]}`: the name, the value and the errors
come from it. The select is a form-associated element, so `phx-change` and
submit receive its value with no hook. With `on_change`, the server is also
sent `%{"id" => id, "value" => value}` (`value` is `nil` when cleared).

After a lost connection the select sends its value again. LiveView's own form
recovery comes first and cannot read it, so a form with no other kind of field
gives its `phx-change` event params without the form's name: put
`phx-auto-recover="ignore"` on such a form.

The server owns the value. A new `value` reaches the open page through
`data-moja-value` and is not sent back. The inside is rendered once and then
left to UI SDK (`phx-update="ignore"`): when `options`, the placeholder or the
label change, the wrapper's id changes with them and the select mounts again.
Errors and the description reach the button through `data-moja-invalid` and
`data-moja-describedby`, so a validation never takes the focus away.
Items written as parts in the inner block do not mount again; change the select's `id` to show new ones.

`Phoenix.LiveViewTest`'s `form/3` does not see the select, because it is a
custom element. Send its value with `MojaUI.Test.change_value/4`:

    change_value(view, "#order-form", "order[fruit]", "apple")

## API Reference

### `<.select>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` | The id of the select element. A `<label for>` with this id names it. The wrapper's id is derived from it. |
| `field` | `Phoenix.HTML.FormField` | `nil` | A form field (`@form[:fruit]`): gives the name, the value and the errors. |
| `name` | `string` | `nil` | The name the value submits under. |
| `value` | `any` | `nil` | The selected value. A string or an atom; `nil` for none. |
| `options` | `list` | `[]` | The options, as `Phoenix.HTML.Form.options_for_select/2` takes them. |
| `placeholder` | `string` | `nil` | Shown while nothing is selected. Defaults to the translated "Select an option". |
| `label` | `string` | `nil` | The accessible name, read by screen readers and not shown. Leave it out when a visible `<label for>` names the select. |
| `size` | `"default" \| "sm"` | `"default"` |  |
| `side` | `"top" \| "right" \| "bottom" \| "left"` | `"bottom"` | The edge the list opens on. It flips to the other side when there is no room. |
| `align` | `"start" \| "center" \| "end"` | `"start"` | How the list lines up along that edge. `start` and `end` follow the page's direction. |
| `disabled` | `boolean` | `false` |  |
| `required` | `boolean` | `false` |  |
| `aria-describedby` | `string` | `nil` | Ids of the text that describes the select (`<.field>` passes it). |
| `aria-invalid` | `any` | `nil` | `"true"` while an error shows (`<.field>` passes it). |
| `on_change` | `any` | `nil` | An event name or a `%JS{}`; receives `%{"id" => id, "value" => value}`. |
| `target` | `any` | `nil` | `phx-target` for `on_change`. |
| `class` | `any` | `nil` | Merged into the trigger button's classes. |
| `content_class` | `any` | `nil` | Merged into the list's classes. |
| `rest` | `global` | `—` | Spread on the wrapper. |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` |  | Parts (`select_item`, `select_group`, `select_label`, `select_separator`), after `options`. |

### `<.select_item>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `value` (Required) | `any` | `—` | What the select's value becomes. Compared as a string. |
| `label` | `string` | `nil` | The text for the trigger and typeahead, when the content is not plain text. |
| `disabled` | `boolean` | `false` |  |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.select_group>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.select_label>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.select_separator>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

## Keyboard

Pattern: Select-Only Combobox

| Key | Action |
| --- | --- |
| `Space`, `Enter` | On the button: opens the list and focuses the selected option, or the first one. In the list: chooses the focused option, closes the list and returns focus to the button |
| `ArrowDown`, `ArrowUp` | On the button: opens the list. In the list: moves to the next or the previous option, skipping disabled ones |
| `Home`, `End` | In the list: moves to the first or the last option |
| Printable characters | Typeahead: moves to the next option whose label starts with the typed text. On the closed button, chooses it |
| `Escape` | Closes the list without choosing and returns focus to the button |
| `Tab` | Closes the list without choosing and moves focus on |
