# Native Select

The browser's own select in shadcn's box, with a Lucide chevron and the form field's id, name, value and error state.

```elixir
defmodule MyAppWeb.NativeSelectBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.NativeSelect

  @impl true
  def render(assigns) do
    assigns =
      assign(assigns, :fruits, [
        {"Apple", "apple"},
        {"Banana", "banana"},
        {"Mango", "mango"},
        {"Orange", "orange"}
      ])

    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <div class="grid gap-2">
        <.label for={"#{@id}-fruit"}>Fruit</.label>
        <.native_select
          id={"#{@id}-fruit"}
          name="fruit"
          options={@fruits}
          prompt="Choose a fruit"
        />
      </div>
      <div class="grid gap-2">
        <.label for={"#{@id}-small"}>Small</.label>
        <.native_select
          id={"#{@id}-small"}
          name="small"
          size="sm"
          value="banana"
          options={@fruits}
        />
      </div>
    </div>
    """
  end
end
```

```templ
package main

import (
	"context"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ nativeSelectBasic() {
	{{ fruits := nativeSelectFruits(ctx) }}
	<div id="example" class="grid w-full max-w-sm gap-6">
		<div class="grid gap-2">
			@ui.Label(ui.LabelProps{For: "example-fruit"}) {
				Fruit
			}
			@ui.NativeSelect(ui.NativeSelectProps{
				Control: ui.Control{ID: "example-fruit", Name: "fruit"},
				Options: fruits,
				Prompt:  "Choose a fruit",
			})
		</div>
		<div class="grid gap-2">
			@ui.Label(ui.LabelProps{For: "example-small"}) {
				Small
			}
			@ui.NativeSelect(ui.NativeSelectProps{
				Control: ui.Control{ID: "example-small", Name: "small", Value: "banana"},
				Size:    "sm",
				Options: fruits,
			})
		</div>
	</div>
}

func nativeSelectFruits(ctx context.Context) []ui.SelectOption {
	return []ui.SelectOption{
		{Label: "Apple", Value: "apple"},
		{Label: "Banana", Value: "banana"},
		{Label: "Mango", Value: "mango"},
		{Label: "Orange", Value: "orange"},
	}
}
```

## Installation

```bash
mix moja_ui.add native_select
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

```heex
<.native_select name="town" prompt="Choose a town" options={["Arusha", "Dodoma", "Mbeya"]} aria-label="Town" />
```

You can also write the options yourself with `native_select_option/1` and `native_select_optgroup/1`.

## Composition

```text
native_select
└── native_select_optgroup
    └── native_select_option
```

## Native select or select

The native select uses the phone's own picker and works with no script. Use `select/1` when options need icons, two lines or a styled list.

## Examples

### With groups

Options under headings.

```elixir
defmodule MyAppWeb.NativeSelectGroups do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.NativeSelect

  @impl true
  def render(assigns) do
    assigns =
      assign(assigns, :food, [
        {"Fruit",
         [
           {"Apple", "apple"},
           {"Banana", "banana"},
           {"Mango", "mango"}
         ]},
        {"Vegetables",
         [
           {"Carrot", "carrot"},
           {"Spinach", "spinach"}
         ]}
      ])

    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <div class="grid gap-2">
        <.label for={"#{@id}-options"}>Food, from options</.label>
        <.native_select
          id={"#{@id}-options"}
          name="food"
          options={@food}
          prompt="Choose a food"
        />
      </div>

      <div class="grid gap-2">
        <.label for={"#{@id}-parts"}>Food, from parts</.label>
        <.native_select id={"#{@id}-parts"} name="food_parts">
          <.native_select_optgroup label="Fruit">
            <.native_select_option value="apple">
              Apple
            </.native_select_option>
            <.native_select_option value="banana" disabled>
              Banana, sold out
            </.native_select_option>
          </.native_select_optgroup>
          <.native_select_optgroup label="Vegetables">
            <.native_select_option value="carrot">
              Carrot
            </.native_select_option>
          </.native_select_optgroup>
        </.native_select>
      </div>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ nativeSelectGroups() {
	{{
		food := []ui.SelectOption{
			{Label: "Fruit", Options: []ui.SelectOption{
				{Label: "Apple", Value: "apple"},
				{Label: "Banana", Value: "banana"},
				{Label: "Mango", Value: "mango"},
			}},
			{Label: "Vegetables", Options: []ui.SelectOption{
				{Label: "Carrot", Value: "carrot"},
				{Label: "Spinach", Value: "spinach"},
			}},
		}
	}}
	<div id="example" class="grid w-full max-w-sm gap-6">
		<div class="grid gap-2">
			@ui.Label(ui.LabelProps{For: "example-options"}) {
				Food, from options
			}
			@ui.NativeSelect(ui.NativeSelectProps{
				Control: ui.Control{ID: "example-options", Name: "food"},
				Options: food,
				Prompt:  "Choose a food",
			})
		</div>
		<div class="grid gap-2">
			@ui.Label(ui.LabelProps{For: "example-parts"}) {
				Food, from parts
			}
			@ui.NativeSelect(ui.NativeSelectProps{
				Control: ui.Control{ID: "example-parts", Name: "food_parts"},
			}) {
				@ui.NativeSelectOptgroup(ui.NativeSelectOptgroupProps{Label: "Fruit"}) {
					@ui.NativeSelectOption(ui.NativeSelectOptionProps{Value: "apple"}) {
						Apple
					}
					@ui.NativeSelectOption(ui.NativeSelectOptionProps{Value: "banana", Disabled: true}) {
						Banana, sold out
					}
				}
				@ui.NativeSelectOptgroup(ui.NativeSelectOptgroupProps{Label: "Vegetables"}) {
					@ui.NativeSelectOption(ui.NativeSelectOptionProps{Value: "carrot"}) {
						Carrot
					}
				}
			}
		</div>
	</div>
}
```

### Disabled

A disabled select.

```elixir
defmodule MyAppWeb.NativeSelectDisabled do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.NativeSelect

  @impl true
  def render(assigns) do
    assigns =
      assign(assigns, :fruits, [
        {"Apple", "apple"},
        {"Banana", "banana"}
      ])

    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <.native_select
        id={"#{@id}-bare"}
        disabled
        options={@fruits}
        aria-label="Fruit"
      />
      <div class="group grid gap-2" data-disabled="true">
        <.label for={"#{@id}-labelled"}>
          Fruit, dimmed with its select
        </.label>
        <.native_select id={"#{@id}-labelled"} disabled value="banana" options={@fruits} />
      </div>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ nativeSelectDisabled() {
	{{
		fruits := []ui.SelectOption{
			{Label: "Apple", Value: "apple"},
			{Label: "Banana", Value: "banana"},
		}
	}}
	<div id="example" class="grid w-full max-w-sm gap-6">
		@ui.NativeSelect(ui.NativeSelectProps{
			Control: ui.Control{ID: "example-bare", Disabled: true},
			Options: fruits,
			Attrs:   templ.Attributes{"aria-label": "Fruit"},
		})
		<div class="group grid gap-2" data-disabled="true">
			@ui.Label(ui.LabelProps{For: "example-labelled"}) {
				Fruit, dimmed with its select
			}
			@ui.NativeSelect(ui.NativeSelectProps{
				Control: ui.Control{ID: "example-labelled", Value: "banana", Disabled: true},
				Options: fruits,
			})
		</div>
	</div>
}
```

### Invalid

A missing choice shows the danger border and says what to pick.

```elixir
defmodule MyAppWeb.NativeSelectInvalid do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.NativeSelect

  @impl true
  def update(assigns, socket) do
    socket = assign(socket, assigns)

    {:ok,
     socket
     |> assign_new(:errors, fn -> ["Choose a town."] end)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xs">
      <.field :let={c} id={"#{@id}-town"} label="Town" errors={@errors}>
        <.native_select
          {c}
          name="town"
          prompt="Choose a town"
          options={["Arusha", "Dodoma", "Mbeya", "Mwanza"]}
        />
      </.field>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ nativeSelectInvalid() {
	{{
		town := ui.FieldProps{
			ID: "example-town", Name: "town", Label: "Town",
			Errors: []string{"Choose a town."},
		}
	}}
	<div id="example" class="w-full max-w-xs">
		@ui.Field(town) {
			@ui.NativeSelect(ui.NativeSelectProps{
				Control: town.Control(),
				Prompt:  "Choose a town",
				Options: []ui.SelectOption{
					{Label: "Arusha", Value: "Arusha"},
					{Label: "Dodoma", Value: "Dodoma"},
					{Label: "Mbeya", Value: "Mbeya"},
					{Label: "Mwanza", Value: "Mwanza"},
				},
			})
		}
	</div>
}
```

### In a field

In a field, with its error.

```elixir
defmodule MyAppWeb.NativeSelectWithField do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Input
  import MyAppWeb.Components.UI.NativeSelect

  @impl true
  def render(assigns) do
    assigns =
      assigns
      |> assign(:errors, ["Choose a country."])
      |> assign(:countries, [
        {"Kenya", "ke"},
        {"Tanzania", "tz"},
        {"Uganda", "ug"}
      ])

    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-8">
      <.field :let={c} id={"#{@id}-name"} label="Name">
        <.input {c} name="name" />
      </.field>

      <.field
        :let={c}
        id={"#{@id}-home"}
        label="Home country"
        description="Where you live now."
      >
        <.native_select {c} name="home" value="tz" options={@countries} />
      </.field>

      <.field
        :let={c}
        id={"#{@id}-work"}
        label="Work country"
        errors={@errors}
      >
        <.native_select
          {c}
          name="work"
          options={@countries}
          prompt="Choose a country"
        />
      </.field>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ nativeSelectWithField() {
	{{
		countries := []ui.SelectOption{
			{Label: "Kenya", Value: "ke"},
			{Label: "Tanzania", Value: "tz"},
			{Label: "Uganda", Value: "ug"},
		}
	}}
	{{ name := ui.FieldProps{ID: "example-name", Name: "name", Label: "Name"} }}
	{{
		home := ui.FieldProps{
			ID: "example-home", Name: "home", Value: "tz",
			Label: "Home country", Description: "Where you live now.",
		}
	}}
	{{
		work := ui.FieldProps{
			ID: "example-work", Name: "work",
			Label: "Work country", Errors: []string{"Choose a country."},
		}
	}}
	<div id="example" class="grid w-full max-w-sm gap-8">
		@ui.Field(name) {
			@ui.Input(ui.InputProps{Control: name.Control()})
		}
		@ui.Field(home) {
			@ui.NativeSelect(ui.NativeSelectProps{Control: home.Control(), Options: countries})
		}
		@ui.Field(work) {
			@ui.NativeSelect(ui.NativeSelectProps{
				Control: work.Control(),
				Options: countries,
				Prompt:  "Choose a country",
			})
		}
	</div>
}
```

### Looks

The looks of an input.

```elixir
defmodule MyAppWeb.NativeSelectLooks do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.NativeSelect

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <div class="grid gap-2">
        <.label for={"#{@id}-outline"}>Outline</.label>
        <.native_select
          id={"#{@id}-outline"}
          name="outline"
          variant="outline"
          options={[
            {"Cash", "cash"},
            {"Card", "card"}
          ]}
        />
      </div>
      <div class="grid gap-2">
        <.label for={"#{@id}-filled"}>Filled</.label>
        <.native_select
          id={"#{@id}-filled"}
          name="filled"
          variant="filled"
          options={[
            {"Cash", "cash"},
            {"Card", "card"}
          ]}
        />
      </div>
      <div class="grid gap-2">
        <.label for={"#{@id}-underline"}>Underline</.label>
        <.native_select
          id={"#{@id}-underline"}
          name="underline"
          variant="underline"
          options={[
            {"Cash", "cash"},
            {"Card", "card"}
          ]}
        />
      </div>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ nativeSelectLooks() {
	{{
		methods := []ui.SelectOption{
			{Label: "Cash", Value: "cash"},
			{Label: "Card", Value: "card"},
		}
	}}
	<div id="example" class="grid w-full max-w-sm gap-6">
		<div class="grid gap-2">
			@ui.Label(ui.LabelProps{For: "example-outline"}) {
				Outline
			}
			@ui.NativeSelect(ui.NativeSelectProps{
				Control: ui.Control{ID: "example-outline", Name: "outline"},
				Variant: "outline",
				Options: methods,
			})
		</div>
		<div class="grid gap-2">
			@ui.Label(ui.LabelProps{For: "example-filled"}) {
				Filled
			}
			@ui.NativeSelect(ui.NativeSelectProps{
				Control: ui.Control{ID: "example-filled", Name: "filled"},
				Variant: "filled",
				Options: methods,
			})
		</div>
		<div class="grid gap-2">
			@ui.Label(ui.LabelProps{For: "example-underline"}) {
				Underline
			}
			@ui.NativeSelect(ui.NativeSelectProps{
				Control: ui.Control{ID: "example-underline", Name: "underline"},
				Variant: "underline",
				Options: methods,
			})
		</div>
	</div>
}
```

### Right to left

The arrow moves to the left edge.

```elixir
defmodule MyAppWeb.NativeSelectRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.NativeSelect

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" lang="ar" class="w-full max-w-xs">
      <.native_select
        id={"#{@id}-city"}
        name="city_ar"
        aria-label="المدينة"
        options={[{"دار السلام", "dar"}, {"أروشا", "arusha"}]}
      />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ nativeSelectRtl() {
	<div id="example" dir="rtl" lang="ar" class="w-full max-w-xs">
		@ui.NativeSelect(ui.NativeSelectProps{
			Control: ui.Control{ID: "example-city", Name: "city_ar"},
			Attrs:   templ.Attributes{"aria-label": "المدينة"},
			Options: []ui.SelectOption{
				{Label: "دار السلام", Value: "dar"},
				{Label: "أروشا", Value: "arusha"},
			},
		})
	</div>
}
```

## About

Markup only, no JavaScript, and the lightest way to choose one option from a
list. It renders a native `<select>` with `appearance-none` and a Lucide
`chevron-down` over its end edge, never the browser's arrow. The browser's own
list opens on a click, and on a phone it is the system picker. Use `select`
when the list needs search, icons or custom items; use this one when a native
list is enough, a form must work without scripts, or the page must stay small.

The box is the same as `input`'s and `select`'s trigger: `h-9 w-full
rounded-md border border-input bg-transparent px-3 py-2 text-sm shadow-xs`, so
the three line up in one column. `size="sm"` gives `h-8`.

Give the options as `options`, in the forms `Phoenix.HTML.Form.options_for_select/2`
takes: `["Apple", "Banana"]`, `[{"Apple", "apple"}]`, `[Apple: "apple"]`, or
groups `[{"Fruit", [{"Apple", "apple"}]}]`. `prompt` adds an empty first option.
Or write `<.native_select_option>` and `<.native_select_optgroup>` in the inner
block.

    <.native_select id="fruit" name="fruit" value="banana" options={["Apple", "Banana"]} />

`variant` is the look of the box: `outline` (a border, the default), `filled` (a
grey ground) or `underline` (one line below). `size` is `sm`, `default` or `lg`.
The names are the same on `input`, `textarea`, `native_select`, `number_input`,
`password_input` and `phone_input`, so the fields of one form can match.

Pass `field={@form[:fruit]}` and the id, name and chosen value come from the form
field. When the field has been used and has errors, the select gets
`aria-invalid="true"` and the destructive border. Inside `<.field>` the label,
the description and the error text are wired for you:

    <.field :let={c} field={@form[:fruit]} label="Fruit">
      <.native_select {c} options={["Apple", "Banana"]} />
    </.field>

`LiveViewTest`'s `form/3` can drive a native select as it drives any form
control.

## API Reference

### `<.native_select>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `string` | `nil` |  |
| `name` | `string` | `—` | The name the browser sends. With `field`, it comes from the field. |
| `value` | `any` | `—` | The chosen value, or a list of them with `multiple`. With `field`, it comes from the field. |
| `field` | `Phoenix.HTML.FormField` | `—` | A form field, such as `@form[:fruit]`. Gives id, name, value and `aria-invalid`. |
| `options` | `list` | `[]` | As `Phoenix.HTML.Form.options_for_select/2`: strings, `{label, value}`, a keyword list, or `{group, options}`. |
| `prompt` | `string` | `nil` | Adds an empty first option with this text, such as "Choose a fruit". |
| `variant` | `"outline" \| "filled" \| "underline"` | `"outline"` | The look of the box: `outline` has a border, `filled` a grey ground and `underline` one line below. The same names on every text field. |
| `size` | `"default" \| "sm" \| "lg"` | `"default"` | `default` is `h-9` (36 px), `sm` is `h-8` and `lg` is `h-10`. |
| `multiple` | `boolean` | `false` |  |
| `disabled` | `boolean` | `false` |  |
| `class` | `any` | `nil` | Merged after the base classes, on the `select`. |
| `wrapper_class` | `any` | `nil` | Merged after the wrapper's classes. |
| `rest` | `global` | `—` | Spread on the `select`: `aria-*` (such as `aria-label`), `phx-*`. |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` |  | `native_select_option/1` and `native_select_optgroup/1`, after any `options`. |

### `<.native_select_option>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.native_select_optgroup>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

## API Reference (Go)

### `ui.NativeSelect`

`NativeSelect(p NativeSelectProps)`

NativeSelect is a native <select> with a Lucide chevron.

| Field | Type | Description |
| --- | --- | --- |
| `Control.ID` | `string` | The id of the control, which its label points to. |
| `Control.Name` | `string` | The name of the field in the form. |
| `Control.Value` | `string` | The value it shows. |
| `Control.DescribedBy` | `string` | DescribedBy holds the ids of the description and of the error. |
| `Control.Invalid` | `bool` | Whether the value is wrong. |
| `Control.Disabled` | `bool` | Whether it is switched off. |
| `Values` | `[]string` | Values holds the chosen values when Multiple is true. |
| `Options` | `[]SelectOption` | Options are rendered before children. Use SelectOption.Options for optgroups. |
| `Prompt` | `string` | Prompt adds an empty first option with this text. |
| `Variant` | `string` | outline, filled or underline. |
| `Size` | `string` | default, sm or lg. |
| `Multiple` | `bool` |  |
| `Class` | `string` | Class goes to the <select>, WrapperClass to the outer div, Attrs to <select>. |
| `WrapperClass` | `string` | Merged after the wrapper's classes. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.NativeSelectOption`

`NativeSelectOption(p NativeSelectOptionProps)`

NativeSelectOption is an option part for NativeSelect.

| Field | Type | Description |
| --- | --- | --- |
| `Value` | `string` |  |
| `Label` | `string` |  |
| `Disabled` | `bool` | Whether it is switched off. |
| `Selected` | `bool` |  |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.NativeSelectOptgroup`

`NativeSelectOptgroup(p NativeSelectOptgroupProps)`

NativeSelectOptgroup is a group of options for NativeSelect.

| Field | Type | Description |
| --- | --- | --- |
| `Label` | `string` |  |
| `Disabled` | `bool` | Whether it is switched off. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.SelectOption`

SelectOption is one choice, or with Options a group of them named by Label. An option with an empty Value ("All") is a choice like the others.

| Field | Type | Description |
| --- | --- | --- |
| `Label` | `string` |  |
| `Value` | `string` |  |
| `Disabled` | `bool` | Whether it is switched off. |
| `Options` | `[]SelectOption` |  |

## Keyboard

Pattern: none
