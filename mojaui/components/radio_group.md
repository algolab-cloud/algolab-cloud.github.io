# Radio Group

A group of native radio buttons in shadcn's shape, with the form field's id, name, chosen value and error state.

```elixir
defmodule MyAppWeb.RadioGroupDescription do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.RadioGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.radio_group
        id={"#{@id}-delivery"}
        name="delivery"
        value="standard"
        aria-label="Delivery"
      >
        <:item
          value="standard"
          label="Standard"
          description="Two to three days."
        />
        <:item
          value="same_day"
          label="Same day"
          description="Order before 11:00."
        />
        <:item
          value="pickup"
          label="Collect from the shop"
          description="Ready in one hour."
        />
      </.radio_group>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ radioGroupDescription() {
	<div id="example" class="w-full max-w-sm">
		@ui.RadioGroup(ui.RadioGroupProps{
			Control: ui.Control{ID: "example-delivery", Name: "delivery", Value: "standard"},
			Attrs:   templ.Attributes{"aria-label": "Delivery"},
			Items: []ui.RadioGroupOption{
				{Value: "standard", Label: "Standard", Description: "Two to three days."},
				{Value: "same_day", Label: "Same day", Description: "Order before 11:00."},
				{Value: "pickup", Label: "Collect from the shop", Description: "Ready in one hour."},
			},
		})
	</div>
}
```

## Installation

```bash
mix moja_ui.add radio_group
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

```heex
<.radio_group name="delivery" value="standard" aria-label="Delivery">
  <:item value="standard" label="Standard" />
  <:item value="same_day" label="Same day" />
</.radio_group>
```

## Composition

```text
radio_group
└── item (value, label, description)
```

## Radio group, select or segmented

Use radios for up to about five choices worth seeing together. For more, use `select/1`.

## Examples

### Radio group

One choice out of a few.

```elixir
defmodule MyAppWeb.RadioGroupBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.RadioGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.radio_group
        id={"#{@id}-density"}
        name="density"
        value="comfortable"
        aria-label="Density"
      >
        <:item value="default" label="Default" />
        <:item value="comfortable" label="Comfortable" />
        <:item value="compact" label="Compact" />
      </.radio_group>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ radioGroupBasic() {
	<div id="example" class="w-full max-w-sm">
		@ui.RadioGroup(ui.RadioGroupProps{
			Control: ui.Control{ID: "example-density", Name: "density", Value: "comfortable"},
			Attrs:   templ.Attributes{"aria-label": "Density"},
			Items: []ui.RadioGroupOption{
				{Value: "default", Label: "Default"},
				{Value: "comfortable", Label: "Comfortable"},
				{Value: "compact", Label: "Compact"},
			},
		})
	</div>
}
```

### Horizontal

Items side by side.

```elixir
defmodule MyAppWeb.RadioGroupHorizontal do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.RadioGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md">
      <.radio_group
        id={"#{@id}-size"}
        name="size"
        value="m"
        orientation="horizontal"
        aria-label="Size"
      >
        <:item value="s" label="Small" />
        <:item value="m" label="Medium" />
        <:item value="l" label="Large" />
      </.radio_group>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ radioGroupHorizontal() {
	<div id="example" class="w-full max-w-md">
		@ui.RadioGroup(ui.RadioGroupProps{
			Control:     ui.Control{ID: "example-size", Name: "size", Value: "m"},
			Orientation: "horizontal",
			Attrs:       templ.Attributes{"aria-label": "Size"},
			Items: []ui.RadioGroupOption{
				{Value: "s", Label: "Small"},
				{Value: "m", Label: "Medium"},
				{Value: "l", Label: "Large"},
			},
		})
	</div>
}
```

### Choice cards

The whole card is the label, so it can be pressed anywhere.

```elixir
defmodule MyAppWeb.RadioGroupChoiceCard do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.RadioGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div
      id={@id}
      class="grid w-full max-w-sm gap-3"
      role="radiogroup"
      aria-label="Plan"
    >
      <.label
        :for={
          {value, name, note} <- [
            {"basic", "Basic",
             "One person answers calls."},
            {"team", "Team", "Up to ten people."}
          ]
        }
        for={"#{@id}-#{value}"}
        class="flex items-start gap-3 rounded-lg border p-4 has-[:checked]:border-primary has-[:checked]:bg-muted/50"
      >
        <span class="grid flex-1 gap-1">
          <span class="text-sm font-medium">{name}</span>
          <span class="text-sm font-normal text-muted-foreground">{note}</span>
        </span>
        <.radio_group_item
          id={"#{@id}-#{value}"}
          name="plan"
          value={value}
          checked={value == "basic"}
        />
      </.label>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ radioGroupChoiceCard() {
	{{
		plans := []struct{ value, name, note string }{
			{"basic", "Basic", "One person answers calls."},
			{"team", "Team", "Up to ten people."},
		}
	}}
	<div id="example" class="grid w-full max-w-sm gap-3" role="radiogroup" aria-label="Plan">
		for _, plan := range plans {
			@ui.Label(ui.LabelProps{
				For:   "example-" + plan.value,
				Class: "flex items-start gap-3 rounded-lg border p-4 has-[:checked]:border-primary has-[:checked]:bg-muted/50",
			}) {
				<span class="grid flex-1 gap-1">
					<span class="text-sm font-medium">{ plan.name }</span>
					<span class="text-sm font-normal text-muted-foreground">{ plan.note }</span>
				</span>
				@ui.RadioGroupItem(ui.RadioGroupItemProps{
					ID:      "example-" + plan.value,
					Name:    "plan",
					Value:   plan.value,
					Checked: plan.value == "basic",
				})
			}
		}
	</div>
}
```

### Fieldset

A fieldset names the group for everyone, with a legend in view.

```elixir
defmodule MyAppWeb.RadioGroupFieldset do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.RadioGroup

  @impl true
  def render(assigns) do
    ~H"""
    <fieldset id={@id} class="grid w-full max-w-sm gap-3">
      <legend class="mb-1 text-sm font-medium">
        How do you want your receipt?
      </legend>
      <.radio_group id={"#{@id}-receipt"} name="receipt" value="sms">
        <:item value="sms" label="Text message" />
        <:item value="email" label="Email" />
        <:item value="none" label="No receipt" />
      </.radio_group>
    </fieldset>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ radioGroupFieldset() {
	<fieldset id="example" class="grid w-full max-w-sm gap-3">
		<legend class="mb-1 text-sm font-medium">
			How do you want your receipt?
		</legend>
		@ui.RadioGroup(ui.RadioGroupProps{
			Control: ui.Control{ID: "example-receipt", Name: "receipt", Value: "sms"},
			Items: []ui.RadioGroupOption{
				{Value: "sms", Label: "Text message"},
				{Value: "email", Label: "Email"},
				{Value: "none", Label: "No receipt"},
			},
		})
	</fieldset>
}
```

### Disabled

The whole group or one item can be off.

```elixir
defmodule MyAppWeb.RadioGroupDisabled do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.RadioGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-8">
      <.radio_group
        id={"#{@id}-one"}
        name="one"
        value="pro"
        aria-label="Plan"
      >
        <:item value="free" label="Free" />
        <:item value="pro" label="Pro" />
        <:item value="team" label="Team, not available yet" disabled />
      </.radio_group>

      <.radio_group
        id={"#{@id}-all"}
        name="all"
        value="free"
        disabled
        aria-label="Locked plan"
      >
        <:item value="free" label="Free" />
        <:item value="pro" label="Pro" />
      </.radio_group>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ radioGroupDisabled() {
	<div id="example" class="grid w-full max-w-sm gap-8">
		@ui.RadioGroup(ui.RadioGroupProps{
			Control: ui.Control{ID: "example-one", Name: "one", Value: "pro"},
			Attrs:   templ.Attributes{"aria-label": "Plan"},
			Items: []ui.RadioGroupOption{
				{Value: "free", Label: "Free"},
				{Value: "pro", Label: "Pro"},
				{Value: "team", Label: "Team, not available yet", Disabled: true},
			},
		})
		@ui.RadioGroup(ui.RadioGroupProps{
			Control: ui.Control{ID: "example-all", Name: "all", Value: "free", Disabled: true},
			Attrs:   templ.Attributes{"aria-label": "Locked plan"},
			Items: []ui.RadioGroupOption{
				{Value: "free", Label: "Free"},
				{Value: "pro", Label: "Pro"},
			},
		})
	</div>
}
```

### Invalid

The error is linked to the group and read out.

```elixir
defmodule MyAppWeb.RadioGroupInvalid do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.RadioGroup

  @impl true
  def update(assigns, socket) do
    socket = assign(socket, assigns)

    {:ok,
     socket
     |> assign_new(:errors, fn -> ["Choose how to pay."] end)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.field :let={c} id={"#{@id}-pay"} label="Payment" errors={@errors}>
        <.radio_group {c} aria-labelledby={"#{c.id}-label"}>
          <:item value="cash" label="Cash on delivery" />
          <:item value="mobile" label="Mobile money" />
        </.radio_group>
      </.field>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ radioGroupInvalid() {
	{{
		pay := ui.FieldProps{
			ID: "example-pay", Label: "Payment",
			Errors: []string{"Choose how to pay."},
		}
	}}
	<div id="example" class="w-full max-w-sm">
		@ui.Field(pay) {
			@ui.RadioGroup(ui.RadioGroupProps{
				Control: pay.Control(),
				Attrs:   templ.Attributes{"aria-labelledby": pay.ID + "-label"},
				Items: []ui.RadioGroupOption{
					{Value: "cash", Label: "Cash on delivery"},
					{Value: "mobile", Label: "Mobile money"},
				},
			})
		}
	</div>
}
```

### In a field

In a field with a label, help text and an error.

```elixir
defmodule MyAppWeb.RadioGroupWithField do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.RadioGroup

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :errors, ["Choose a plan to continue."])

    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-8">
      <.field
        :let={c}
        id={"#{@id}-size"}
        label="Size"
        description="You can change it later."
      >
        <.radio_group {c} value="m" aria-labelledby={"#{c.id}-label"}>
          <:item value="s" label="Small" />
          <:item value="m" label="Medium" />
          <:item value="l" label="Large" />
        </.radio_group>
      </.field>

      <.field :let={c} id={"#{@id}-plan"} label="Plan" errors={@errors}>
        <.radio_group {c} aria-labelledby={"#{c.id}-label"}>
          <:item value="free" label="Free" />
          <:item value="pro" label="Pro" />
        </.radio_group>
      </.field>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ radioGroupWithField() {
	{{
		size := ui.FieldProps{
			ID: "example-size", Value: "m",
			Label: "Size", Description: "You can change it later.",
		}
	}}
	{{
		plan := ui.FieldProps{
			ID: "example-plan", Label: "Plan",
			Errors: []string{"Choose a plan to continue."},
		}
	}}
	<div id="example" class="grid w-full max-w-sm gap-8">
		@ui.Field(size) {
			@ui.RadioGroup(ui.RadioGroupProps{
				Control: size.Control(),
				Attrs:   templ.Attributes{"aria-labelledby": size.ID + "-label"},
				Items: []ui.RadioGroupOption{
					{Value: "s", Label: "Small"},
					{Value: "m", Label: "Medium"},
					{Value: "l", Label: "Large"},
				},
			})
		}
		@ui.Field(plan) {
			@ui.RadioGroup(ui.RadioGroupProps{
				Control: plan.Control(),
				Attrs:   templ.Attributes{"aria-labelledby": plan.ID + "-label"},
				Items: []ui.RadioGroupOption{
					{Value: "free", Label: "Free"},
					{Value: "pro", Label: "Pro"},
				},
			})
		}
	</div>
}
```

### Cards

Each item is a card that can be pressed anywhere, with an icon and a line of help.

```elixir
defmodule MyAppWeb.RadioGroupCards do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.RadioGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md">
      <.radio_group
        id={"#{@id}-send"}
        name="send"
        value="phone"
        variant="card"
        orientation="horizontal"
        aria-label="Send the receipt by"
      >
        <:item
          value="phone"
          icon="phone"
          label="Phone"
          description="Arrives at once."
        />
        <:item
          value="email"
          icon="mail"
          label="Email"
          description="With the receipt attached."
        />
      </.radio_group>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ radioGroupCards() {
	<div id="example" class="w-full max-w-md">
		@ui.RadioGroup(ui.RadioGroupProps{
			Control:     ui.Control{ID: "example-send", Name: "send", Value: "phone"},
			Variant:     "card",
			Orientation: "horizontal",
			Attrs:       templ.Attributes{"aria-label": "Send the receipt by"},
			Items: []ui.RadioGroupOption{
				{Value: "phone", Icon: "phone", Label: "Phone", Description: "Arrives at once."},
				{Value: "email", Icon: "mail", Label: "Email", Description: "With the receipt attached."},
			},
		})
	</div>
}
```

### Right to left

The circles move to the right and arrow keys follow.

```elixir
defmodule MyAppWeb.RadioGroupRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.RadioGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" lang="ar" class="w-full max-w-sm">
      <.radio_group id={"#{@id}-pay"} name="pay_ar" value="cash" aria-label="طريقة الدفع">
        <:item value="cash" label="نقدا عند الاستلام" />
        <:item value="card" label="بطاقة" />
      </.radio_group>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ radioGroupRtl() {
	<div id="example" dir="rtl" lang="ar" class="w-full max-w-sm">
		@ui.RadioGroup(ui.RadioGroupProps{
			Control: ui.Control{ID: "example-pay", Name: "pay_ar", Value: "cash"},
			Attrs:   templ.Attributes{"aria-label": "طريقة الدفع"},
			Items: []ui.RadioGroupOption{
				{Value: "cash", Label: "نقدا عند الاستلام"},
				{Value: "card", Label: "بطاقة"},
			},
		})
	</div>
}
```

## About

Markup only, no JavaScript. It renders native `<input type="radio">` elements
that share one `name`, inside a `role="radiogroup"` element, so the browser
does the work: Tab enters the group at the chosen radio, the arrow keys move
to the next or previous radio and choose it, and the group submits as one
value. The dot is a Lucide `circle` that CSS shows when the radio is
`:checked`.

The radio is shadcn's: `size-4 rounded-full border shadow-xs`, with
a `size-2` filled dot. `orientation` is `vertical` (`grid gap-3`) or
`horizontal` (a wrapping row).

    <.radio_group id="plan" name="plan" value="pro" aria-label="Plan">
      <:item value="free" label="Free" />
      <:item value="pro" label="Pro" description="Billed each month." />
      <:item value="team" label="Team" disabled />
    </.radio_group>

For items that need their own markup, use the group's inner block. It receives
the map a `radio_group_item/1` needs; spread it and add the item's `value` and
`id`:

    <.radio_group :let={g} id="plan" name="plan" value="pro" aria-label="Plan">
      <div class="flex items-center gap-3">
        <.radio_group_item {g} value="free" id="plan-free" />
        <.label for="plan-free">Free</.label>
      </div>
    </.radio_group>

`variant="card"` draws each item as a card that can be pressed anywhere, with an
optional `icon` on it, and marks the chosen one with its border and ground. With
`orientation="horizontal"` the cards share the width and wrap. `size` is `sm`,
`default` or `lg`.

    <.radio_group id="send" name="send" value="sms" variant="card" aria-label="Send by">
      <:item value="sms" icon="phone" label="SMS" description="Arrives at once." />
      <:item value="email" icon="mail" label="Email" description="With the receipt." />
    </.radio_group>

Pass `field={@form[:plan]}` and the id, name and chosen value come from the form
field. When the field has been used and has errors, the group and every radio get
`aria-invalid="true"`. Inside `<.field>`, spread the map on the group, and name
it with the field's label, since a `<label for>` cannot point at a group:

    <.field :let={c} field={@form[:plan]} label="Plan">
      <.radio_group {c} aria-labelledby={"#{c.id}-label"}>
        <:item value="free" label="Free" />
      </.radio_group>
    </.field>

Without `name`, the radios share the group's `id` as their name, so the arrow
keys still move between them.

## API Reference

### `<.radio_group>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `string` | `nil` | Required unless `field` is given. Item ids derive from it. |
| `name` | `string` | `—` | The name the radios share. With `field`, it comes from the field. |
| `value` | `any` | `—` | The chosen value (compared as a string). With `field`, it comes from the field. |
| `field` | `Phoenix.HTML.FormField` | `—` | A form field, such as `@form[:plan]`. Gives id, name, value and `aria-invalid`. |
| `orientation` | `"vertical" \| "horizontal"` | `"vertical"` |  |
| `variant` | `"default" \| "card"` | `"default"` | `card` draws each `:item` as a card that can be pressed anywhere. |
| `size` | `"default" \| "sm" \| "lg"` | `"default"` | The radio: 16 px, 14 px or 20 px. On a card also the space inside. |
| `disabled` | `boolean` | `false` | Disables every radio in the group. |
| `class` | `any` | `nil` | Merged after the base classes, on the group. |
| `rest` | `global` | `—` | Spread on the group: `aria-label` or `aria-labelledby` (one is required), `phx-*`. |

| Slot | Attributes | Description |
| --- | --- | --- |
| `item` | `value`, `id`, `label`, `description`, `icon`, `disabled`, `class` | One radio with its label. |
| `inner_block` |  | Items with their own markup. `:let` receives the map to spread on each `radio_group_item/1`. |

### `<.radio_group_item>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `string` | `nil` |  |
| `name` | `string` | `—` | The name the group's radios share. From the group's map. |
| `value` (Required) | `any` | `—` | What this radio submits when chosen. |
| `selected` | `any` | `nil` | The group's chosen value. This radio is checked when it equals `value`. |
| `checked` | `boolean` | `nil` | Overrides the comparison of `selected` with `value`. |
| `invalid` | `boolean` | `false` | Sets `aria-invalid="true"`. From the group's map. |
| `size` | `"default" \| "sm" \| "lg"` | `"default"` | 16 px, 14 px or 20 px. From the group's map. |
| `disabled` | `boolean` | `false` |  |
| `class` | `any` | `nil` | Merged after the base classes, on the `input`. |
| `rest` | `global` | `—` | Spread on the `input`: `aria-*` (such as `aria-describedby`), `phx-*`. |

## API Reference (Go)

### `ui.RadioGroup`

`RadioGroup(p RadioGroupProps)`

RadioGroup is a set of native radio buttons where one can be chosen.

| Field | Type | Description |
| --- | --- | --- |
| `Control.ID` | `string` | The id of the control, which its label points to. |
| `Control.Name` | `string` | The name of the field in the form. |
| `Control.Value` | `string` | The value it shows. |
| `Control.DescribedBy` | `string` | DescribedBy holds the ids of the description and of the error. |
| `Control.Invalid` | `bool` | Whether the value is wrong. |
| `Control.Disabled` | `bool` | Whether it is switched off. |
| `Orientation` | `string` | vertical or horizontal. |
| `Variant` | `string` | default or card. |
| `Size` | `string` | default (16px), sm (14px) or lg (20px). |
| `Items` | `[]RadioGroupOption` |  |
| `Class` | `string` | Merged after the base classes, on the group. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.RadioGroupItem`

`RadioGroupItem(p RadioGroupItemProps)`

RadioGroupItem is one native radio button with its indicator dot.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | The id of the element. |
| `Name` | `string` |  |
| `Value` | `string` | What this radio submits when chosen. |
| `Selected` | `string` | The group's chosen value. This radio is checked when it equals `value`. |
| `Checked` | `bool` | Overrides the comparison of `selected` with `value`. |
| `Invalid` | `bool` |  |
| `Size` | `string` | default, sm or lg. |
| `Disabled` | `bool` | Whether it is switched off. |
| `Class` | `string` | Merged after the base classes, on the `input`. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.RadioGroupOption`

RadioGroupOption is one radio button with its label in RadioGroupProps.Items.

| Field | Type | Description |
| --- | --- | --- |
| `Value` | `string` |  |
| `ID` | `string` | The id of the element. |
| `Label` | `string` |  |
| `Description` | `string` |  |
| `Icon` | `string` |  |
| `Disabled` | `bool` | Whether it is switched off. |
| `Class` | `string` | More classes. They win over its own. |

## Keyboard

Pattern: Radio Group

| Key | Action |
| --- | --- |
| `Tab`, `Shift+Tab` | Moves focus into the group, to the chosen radio (or the first), and out |
| `ArrowDown`, `ArrowRight` | Moves to the next radio and chooses it |
| `ArrowUp`, `ArrowLeft` | Moves to the previous radio and chooses it |
| `Space` | Chooses the focused radio when none is chosen |
