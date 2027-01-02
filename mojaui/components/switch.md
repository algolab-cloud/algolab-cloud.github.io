# Switch

A native switch (a checkbox with role switch) in shadcn's box, with the form field's id, name, state and error state.

```elixir
defmodule MyAppWeb.SwitchDescription do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.Switch

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-sm items-start justify-between gap-4">
      <div class="grid gap-1">
        <.label for={"#{@id}-sms"}>Text message alerts</.label>
        <p id={"#{@id}-help"} class="text-sm text-muted-foreground">
          We tell you when a call is missed.
        </p>
      </div>
      <.switch id={"#{@id}-sms"} name="sms" checked aria-describedby={"#{@id}-help"} />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ switchDescription() {
	<div id="example" class="flex w-full max-w-sm items-start justify-between gap-4">
		<div class="grid gap-1">
			@ui.Label(ui.LabelProps{For: "example-sms"}) {
				Text message alerts
			}
			<p id="example-help" class="text-sm text-muted-foreground">
				We tell you when a call is missed.
			</p>
		</div>
		@ui.Switch(ui.SwitchProps{
			Control: ui.Control{ID: "example-sms", Name: "sms", DescribedBy: "example-help"},
			Checked: true,
		})
	</div>
}
```

## Installation

```bash
mix moja_ui.add switch
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

```heex
<.label for="alerts">Alerts</.label>
<.switch id="alerts" name="alerts" checked />
```

## Switch or checkbox

A switch takes effect as soon as it is moved. In a form that is saved with a button, use `checkbox/1`.

## Examples

### Switch

On or off, in two sizes.

```elixir
defmodule MyAppWeb.SwitchBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Switch

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-sm items-center gap-6">
      <.switch id={"#{@id}-off"} name="off" aria-label="Airplane mode" />
      <.switch id={"#{@id}-on"} name="on" checked aria-label="Wi-Fi" />
      <.switch
        id={"#{@id}-small"}
        name="small"
        size="sm"
        checked
        aria-label="Bluetooth"
      />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ switchBasic() {
	<div id="example" class="flex w-full max-w-sm items-center gap-6">
		@ui.Switch(ui.SwitchProps{
			Control: ui.Control{ID: "example-off", Name: "off"},
			Attrs:   templ.Attributes{"aria-label": "Airplane mode"},
		})
		@ui.Switch(ui.SwitchProps{
			Control: ui.Control{ID: "example-on", Name: "on"},
			Checked: true,
			Attrs:   templ.Attributes{"aria-label": "Wi-Fi"},
		})
		@ui.Switch(ui.SwitchProps{
			Control: ui.Control{ID: "example-small", Name: "small"},
			Size:    "sm",
			Checked: true,
			Attrs:   templ.Attributes{"aria-label": "Bluetooth"},
		})
	</div>
}
```

### With a label

A switch and the words that name it.

```elixir
defmodule MyAppWeb.SwitchWithLabel do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.Switch

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <div class="flex items-center gap-3">
        <.switch id={"#{@id}-airplane"} name="airplane" />
        <.label for={"#{@id}-airplane"}>Airplane mode</.label>
      </div>

      <div class="flex items-center justify-between gap-4 rounded-lg border p-4">
        <div class="grid gap-1.5">
          <.label for={"#{@id}-emails"}>Marketing emails</.label>
          <p id={"#{@id}-emails-description"} class="text-sm text-muted-foreground">
            Receive news about new features.
          </p>
        </div>
        <.switch
          id={"#{@id}-emails"}
          name="emails"
          checked
          aria-describedby={"#{@id}-emails-description"}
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

templ switchWithLabel() {
	<div id="example" class="grid w-full max-w-sm gap-6">
		<div class="flex items-center gap-3">
			@ui.Switch(ui.SwitchProps{Control: ui.Control{ID: "example-airplane", Name: "airplane"}})
			@ui.Label(ui.LabelProps{For: "example-airplane"}) {
				Airplane mode
			}
		</div>
		<div class="flex items-center justify-between gap-4 rounded-lg border p-4">
			<div class="grid gap-1.5">
				@ui.Label(ui.LabelProps{For: "example-emails"}) {
					Marketing emails
				}
				<p id="example-emails-description" class="text-sm text-muted-foreground">
					Receive news about new features.
				</p>
			</div>
			@ui.Switch(ui.SwitchProps{
				Control: ui.Control{ID: "example-emails", Name: "emails", DescribedBy: "example-emails-description"},
				Checked: true,
			})
		</div>
	</div>
}
```

### Choice card

The whole card turns the switch.

```elixir
defmodule MyAppWeb.SwitchChoiceCard do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.Switch

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-3">
      <.label
        :for={
          {key, name, note, on} <- [
            {"calls", "Record calls",
             "Callers are told first.", false},
            {"hours", "Office hours only",
             "Ring outside hours is off.", true}
          ]
        }
        for={"#{@id}-#{key}"}
        class="flex items-start gap-4 rounded-lg border p-4 has-[:checked]:border-primary"
      >
        <span class="grid flex-1 gap-1">
          <span class="text-sm font-medium">{name}</span>
          <span class="text-sm font-normal text-muted-foreground">{note}</span>
        </span>
        <.switch id={"#{@id}-#{key}"} name={key} checked={on} />
      </.label>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ switchChoiceCard() {
	{{
		items := []struct {
			key, name, note string
			on              bool
		}{
			{"calls", "Record calls", "Callers are told first.", false},
			{"hours", "Office hours only", "Ring outside hours is off.", true},
		}
	}}
	<div id="example" class="grid w-full max-w-sm gap-3">
		for _, item := range items {
			@ui.Label(ui.LabelProps{
				For:   "example-" + item.key,
				Class: "flex items-start gap-4 rounded-lg border p-4 has-[:checked]:border-primary",
			}) {
				<span class="grid flex-1 gap-1">
					<span class="text-sm font-medium">{ item.name }</span>
					<span class="text-sm font-normal text-muted-foreground">{ item.note }</span>
				</span>
				@ui.Switch(ui.SwitchProps{
					Control: ui.Control{ID: "example-" + item.key, Name: item.key},
					Checked: item.on,
				})
			}
		}
	</div>
}
```

### Size

The small size for dense rows.

```elixir
defmodule MyAppWeb.SwitchSize do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.Switch

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid gap-3">
      <div class="flex items-center gap-2">
        <.switch id={"#{@id}-sm"} name="sm" size="sm" checked /><.label for={"#{@id}-sm"}>
          Small
        </.label>
      </div>
      <div class="flex items-center gap-2">
        <.switch id={"#{@id}-md"} name="md" checked /><.label for={"#{@id}-md"}>
          Default
        </.label>
      </div>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ switchSize() {
	<div id="example" class="grid gap-3">
		<div class="flex items-center gap-2">
			@ui.Switch(ui.SwitchProps{Control: ui.Control{ID: "example-sm", Name: "sm"}, Size: "sm", Checked: true})
			@ui.Label(ui.LabelProps{For: "example-sm"}) {
				Small
			}
		</div>
		<div class="flex items-center gap-2">
			@ui.Switch(ui.SwitchProps{Control: ui.Control{ID: "example-md", Name: "md"}, Checked: true})
			@ui.Label(ui.LabelProps{For: "example-md"}) {
				Default
			}
		</div>
	</div>
}
```

### Disabled

A switch that cannot be changed.

```elixir
defmodule MyAppWeb.SwitchDisabled do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.Switch

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <div class="group flex items-center gap-3" data-disabled="true">
        <.switch id={"#{@id}-off"} disabled />
        <.label for={"#{@id}-off"}>Not available</.label>
      </div>
      <div class="group flex items-center gap-3" data-disabled="true">
        <.switch id={"#{@id}-on"} disabled checked />
        <.label for={"#{@id}-on"}>Always on</.label>
      </div>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ switchDisabled() {
	<div id="example" class="grid w-full max-w-sm gap-6">
		<div class="group flex items-center gap-3" data-disabled="true">
			@ui.Switch(ui.SwitchProps{Control: ui.Control{ID: "example-off", Disabled: true}})
			@ui.Label(ui.LabelProps{For: "example-off"}) {
				Not available
			}
		</div>
		<div class="group flex items-center gap-3" data-disabled="true">
			@ui.Switch(ui.SwitchProps{Control: ui.Control{ID: "example-on", Disabled: true}, Checked: true})
			@ui.Label(ui.LabelProps{For: "example-on"}) {
				Always on
			}
		</div>
	</div>
}
```

### Invalid

A required setting that is still off.

```elixir
defmodule MyAppWeb.SwitchInvalid do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Switch

  @impl true
  def update(assigns, socket) do
    socket = assign(socket, assigns)

    {:ok,
     socket
     |> assign_new(:errors, fn -> ["Turn this on to continue."] end)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.field
        :let={c}
        id={"#{@id}-terms"}
        label="I accept the terms"
        errors={@errors}
        orientation="horizontal"
      >
        <.switch {c} name="terms" />
      </.field>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ switchInvalid() {
	{{
		terms := ui.FieldProps{
			ID: "example-terms", Name: "terms", Orientation: "horizontal",
			Label:  "I accept the terms",
			Errors: []string{"Turn this on to continue."},
		}
	}}
	<div id="example" class="w-full max-w-sm">
		@ui.Field(terms) {
			@ui.Switch(ui.SwitchProps{Control: terms.Control()})
		}
	</div>
}
```

### In a field

In a field with help text and an error.

```elixir
defmodule MyAppWeb.SwitchWithField do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Switch

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :errors, ["Turn this on to continue."])

    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-8">
      <.field
        :let={c}
        id={"#{@id}-alerts"}
        orientation="horizontal"
        label="Security alerts"
        description="Get an email when someone signs in."
      >
        <.switch {c} name="alerts" checked />
      </.field>

      <.field
        :let={c}
        id={"#{@id}-consent"}
        orientation="horizontal"
        label="Share usage data"
        description="It helps us fix problems sooner."
        errors={@errors}
      >
        <.switch {c} name="consent" />
      </.field>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ switchWithField() {
	{{
		alerts := ui.FieldProps{
			ID: "example-alerts", Name: "alerts", Orientation: "horizontal",
			Label:       "Security alerts",
			Description: "Get an email when someone signs in.",
		}
	}}
	{{
		consent := ui.FieldProps{
			ID: "example-consent", Name: "consent", Orientation: "horizontal",
			Label:       "Share usage data",
			Description: "It helps us fix problems sooner.",
			Errors:      []string{"Turn this on to continue."},
		}
	}}
	<div id="example" class="grid w-full max-w-sm gap-8">
		@ui.Field(alerts) {
			@ui.Switch(ui.SwitchProps{Control: alerts.Control(), Checked: true})
		}
		@ui.Field(consent) {
			@ui.Switch(ui.SwitchProps{Control: consent.Control()})
		}
	</div>
}
```

### Icons and the large size

An icon on the thumb says on and off without colour.

```elixir
defmodule MyAppWeb.SwitchIcons do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.Switch

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid gap-4">
      <div class="flex items-center gap-3">
        <.switch id={"#{@id}-a"} name="a" size="lg" on_icon="check" off_icon="x" checked />
        <.label for={"#{@id}-a"}>Send receipts</.label>
      </div>
      <div class="flex items-center gap-3">
        <.switch id={"#{@id}-b"} name="b" size="lg" on_icon="check" off_icon="x" />
        <.label for={"#{@id}-b"}>Weekly summary</.label>
      </div>
      <div class="flex items-center gap-3">
        <.switch id={"#{@id}-c"} name="c" on_icon="check" off_icon="x" checked />
        <.label for={"#{@id}-c"}>Low stock alerts</.label>
      </div>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ switchIcons() {
	<div id="example" class="grid gap-4">
		<div class="flex items-center gap-3">
			@ui.Switch(ui.SwitchProps{
				Control: ui.Control{ID: "example-a", Name: "a"},
				Size:    "lg", OnIcon: "check", OffIcon: "x", Checked: true,
			})
			@ui.Label(ui.LabelProps{For: "example-a"}) {
				Send receipts
			}
		</div>
		<div class="flex items-center gap-3">
			@ui.Switch(ui.SwitchProps{
				Control: ui.Control{ID: "example-b", Name: "b"},
				Size:    "lg", OnIcon: "check", OffIcon: "x",
			})
			@ui.Label(ui.LabelProps{For: "example-b"}) {
				Weekly summary
			}
		</div>
		<div class="flex items-center gap-3">
			@ui.Switch(ui.SwitchProps{
				Control: ui.Control{ID: "example-c", Name: "c"},
				OnIcon:  "check", OffIcon: "x", Checked: true,
			})
			@ui.Label(ui.LabelProps{For: "example-c"}) {
				Low stock alerts
			}
		</div>
	</div>
}
```

### Right to left

The knob moves towards the left when on.

```elixir
defmodule MyAppWeb.SwitchRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.Switch

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" lang="ar" class="flex items-center gap-2">
      <.switch id={"#{@id}-on"} name="on_ar" checked />
      <.label for={"#{@id}-on"}>{"تنبيهات الرسائل"}</.label>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ switchRtl() {
	<div id="example" dir="rtl" lang="ar" class="flex items-center gap-2">
		@ui.Switch(ui.SwitchProps{
			Control: ui.Control{ID: "example-on", Name: "on_ar"},
			Checked: true,
		})
		@ui.Label(ui.LabelProps{For: "example-on"}) {
			تنبيهات الرسائل
		}
	</div>
}
```

## About

Markup only, no JavaScript. It renders a native
`<input type="checkbox" role="switch">`, so Space toggles it, a form submits
it, and a screen reader announces "switch, on" or "switch, off". The track is
the input itself (`appearance-none`, `rounded-full`) and the thumb is a
sibling that CSS moves when the input is `:checked`.

The box is shadcn's: `h-[1.15rem] w-8` (`size="sm"`: `h-3.5 w-6`), `bg-primary`
when on and grey when off. The thumb moves the other way in `dir="rtl"`.

Pass `field={@form[:notifications]}` and the id, name and state come from the
form field. A switch is a boolean field, so it sends `"false"` from a hidden
input first, as Phoenix's `<.input type="checkbox">` does. Inside `<.field>` the
label, description and error text are wired for you:

    <.field :let={c} field={@form[:notifications]} label="Notifications" orientation="horizontal">
      <.switch {c} />
    </.field>

`checked` is the state. When it is not given, `value` is read as the form's
value: `true` and `"true"` turn the switch on.

A switch with no visible text next to it needs a name: a `<.label for={id}>`,
`<.field>`, or `aria-label` in the attributes.

## API Reference

### `<.switch>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `string` | `nil` |  |
| `name` | `string` | `—` | The name the browser sends. With `field`, it comes from the field. |
| `value` | `any` | `—` | The form's value: `true` or `"true"` turns the switch on. With `field`, it comes from the field. |
| `field` | `Phoenix.HTML.FormField` | `—` | A form field, such as `@form[:notifications]`. Gives id, name, state and `aria-invalid`. |
| `checked` | `any` | `nil` | The state. When `nil`, it is read from `value`. |
| `size` | `"default" \| "sm" \| "lg"` | `"default"` |  |
| `on_icon` | `string` | `nil` | An icon on the thumb when on, such as `check`. For `default` and `lg`. |
| `off_icon` | `string` | `nil` | An icon on the thumb when off, such as `x`. |
| `hidden_input` | `boolean` | `true` | Send `"false"` from a hidden input when the switch is off, as Phoenix does. |
| `disabled` | `boolean` | `false` |  |
| `class` | `any` | `nil` | Merged after the base classes, on the `input`. |
| `rest` | `global` | `—` | Spread on the `input`: `aria-*` (such as `aria-label`), `phx-*`. |

## API Reference (Go)

### `ui.Switch`

`Switch(p SwitchProps)`

Switch is a native toggle switch.

| Field | Type | Description |
| --- | --- | --- |
| `Control.ID` | `string` | The id of the control, which its label points to. |
| `Control.Name` | `string` | The name of the field in the form. |
| `Control.Value` | `string` | The value it shows. |
| `Control.DescribedBy` | `string` | DescribedBy holds the ids of the description and of the error. |
| `Control.Invalid` | `bool` | Whether the value is wrong. |
| `Control.Disabled` | `bool` | Whether it is switched off. |
| `Checked` | `bool` | Checked sets the on/off state. When false, Value "true" or "on" also turns it on. |
| `Size` | `string` | default, sm or lg. |
| `OnIcon` | `string` | OnIcon and OffIcon draw Lucide icons on the thumb when on or off. |
| `OffIcon` | `string` |  |
| `NoHiddenInput` | `bool` | NoHiddenInput omits the hidden "false" input emitted by default when Name is set. |
| `Class` | `string` | Merged after the base classes, on the `input`. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

## Keyboard

Pattern: Switch

| Key | Action |
| --- | --- |
| `Space` | Turns the switch on or off |
