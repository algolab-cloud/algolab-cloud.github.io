# Alert

A short message that stands out from the page, with a title, a description and an optional icon, in five variants.

```elixir
defmodule MyAppWeb.AlertBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Alert
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-xl items-start gap-4 p-6">
      <.alert>
        <:icon><.icon name="circle-check" /></:icon>
        <.alert_title>Payment received</.alert_title>
        <.alert_description>
          The invoice was marked as paid and a receipt was sent.
        </.alert_description>
      </.alert>
      <.alert>
        <:icon><.icon name="info" /></:icon>
        <.alert_title>Heads up</.alert_title>
        <.alert_description>
          You can change the currency of an account in its settings.
        </.alert_description>
      </.alert>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ alertBasic() {
	<div id="example" class="grid w-full max-w-xl items-start gap-4 p-6">
		@ui.Alert(ui.AlertProps{Icon: ui.Icon(ui.IconProps{Name: "circle-check"})}) {
			@ui.AlertTitle(ui.PartProps{}) {
				Payment received
			}
			@ui.AlertDescription(ui.PartProps{}) {
				The invoice was marked as paid and a receipt was sent.
			}
		}
		@ui.Alert(ui.AlertProps{Icon: ui.Icon(ui.IconProps{Name: "info"})}) {
			@ui.AlertTitle(ui.PartProps{}) {
				Heads up
			}
			@ui.AlertDescription(ui.PartProps{}) {
				You can change the currency of an account in its settings.
			}
		}
	</div>
}
```

## Installation

```bash
mix moja_ui.add alert
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

```heex
<.alert>
  <:icon><.icon name="info" /></:icon>
  <.alert_title>Heads up</.alert_title>
  <.alert_description>Your changes are saved.</.alert_description>
</.alert>
```

## Composition

```text
alert
├─ :icon
├─ alert_title
└─ alert_description
```

There is no action part: place a button with `class="absolute end-3 top-3"` and give the alert `relative pe-28`.

## Accessibility

The default alert has `role="status"` and a destructive one `role="alert"`, which a screen reader reads at once. Keep colour from carrying the meaning alone: say it in the title.

## Alert or toast

An `alert` stays on the page next to what it is about. A toast (`sonner`) reports something that just happened and goes away.

## Examples

### Destructive

For something that failed and needs the person to act.

```elixir
defmodule MyAppWeb.AlertDestructive do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Alert
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-xl items-start gap-4 p-6">
      <.alert variant="destructive">
        <:icon><.icon name="circle-alert" /></:icon>
        <.alert_title>Payment failed</.alert_title>
        <.alert_description>
          <p>Check the card details and try again.</p>
          <ul class="list-inside list-disc text-sm">
            <li>The card number is correct</li>
            <li>The card has not expired</li>
          </ul>
        </.alert_description>
      </.alert>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ alertDestructive() {
	<div id="example" class="grid w-full max-w-xl items-start gap-4 p-6">
		@ui.Alert(ui.AlertProps{Variant: "destructive", Icon: ui.Icon(ui.IconProps{Name: "circle-alert"})}) {
			@ui.AlertTitle(ui.PartProps{}) {
				Payment failed
			}
			@ui.AlertDescription(ui.PartProps{}) {
				<p>Check the card details and try again.</p>
				<ul class="list-inside list-disc text-sm">
					<li>The card number is correct</li>
					<li>The card has not expired</li>
				</ul>
			}
		}
	</div>
}
```

### With an action

A button at the end of the alert, placed with utility classes.

```elixir
defmodule MyAppWeb.AlertAction do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Alert
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-xl gap-4 p-6">
      <.alert class="relative pe-28">
        <:icon><.icon name="info" /></:icon>
        <.alert_title class="line-clamp-none">
          A new version is ready
        </.alert_title>
        <.alert_description>
          Reload to get the latest changes.
        </.alert_description>
        <div class="absolute end-3 top-3">
          <.button size="sm" variant="outline">Reload</.button>
        </div>
      </.alert>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ alertAction() {
	<div id="example" class="grid w-full max-w-xl gap-4 p-6">
		@ui.Alert(ui.AlertProps{Class: "relative pe-28", Icon: ui.Icon(ui.IconProps{Name: "info"})}) {
			@ui.AlertTitle(ui.PartProps{Class: "line-clamp-none"}) {
				A new version is ready
			}
			@ui.AlertDescription(ui.PartProps{}) {
				Reload to get the latest changes.
			}
			<div class="absolute end-3 top-3">
				@ui.Button(ui.ButtonProps{Size: "sm", Variant: "outline"}) {
					Reload
				}
			</div>
		}
	</div>
}
```

### Success and warning colours

A light tint with a coloured icon; the text keeps the colour of the page.

```elixir
defmodule MyAppWeb.AlertCustomColors do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Alert
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-xl gap-4 p-6">
      <.alert variant="success">
        <:icon><.icon name="circle-check" /></:icon>
        <.alert_title class="line-clamp-none">
          Payment received
        </.alert_title>
        <.alert_description>
          TZS 45,000 is now on your account.
        </.alert_description>
      </.alert>
      <.alert variant="warning">
        <:icon><.icon name="triangle-alert" /></:icon>
        <.alert_title class="line-clamp-none">
          Your trial ends in three days
        </.alert_title>
        <.alert_description>
          Add a way to pay to keep your numbers.
        </.alert_description>
      </.alert>
      <.alert variant="info">
        <:icon><.icon name="info" /></:icon>
        <.alert_title class="line-clamp-none">
          Scheduled maintenance on Sunday
        </.alert_title>
      </.alert>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ alertCustomColors() {
	<div id="example" class="grid w-full max-w-xl gap-4 p-6">
		@ui.Alert(ui.AlertProps{Variant: "success", Icon: ui.Icon(ui.IconProps{Name: "circle-check"})}) {
			@ui.AlertTitle(ui.PartProps{Class: "line-clamp-none"}) {
				Payment received
			}
			@ui.AlertDescription(ui.PartProps{}) {
				TZS 45,000 is now on your account.
			}
		}
		@ui.Alert(ui.AlertProps{Variant: "warning", Icon: ui.Icon(ui.IconProps{Name: "triangle-alert"})}) {
			@ui.AlertTitle(ui.PartProps{Class: "line-clamp-none"}) {
				Your trial ends in three days
			}
			@ui.AlertDescription(ui.PartProps{}) {
				Add a way to pay to keep your numbers.
			}
		}
		@ui.Alert(ui.AlertProps{Variant: "info", Icon: ui.Icon(ui.IconProps{Name: "info"})}) {
			@ui.AlertTitle(ui.PartProps{Class: "line-clamp-none"}) {
				Scheduled maintenance on Sunday
			}
		}
	</div>
}
```

### Notice

A title alone, a description alone, and a destructive title.

```elixir
defmodule MyAppWeb.AlertNotice do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Alert
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-xl items-start gap-4 p-6">
      <.alert>
        <.alert_title>Profile saved.</.alert_title>
      </.alert>
      <.alert>
        <:icon><.icon name="triangle-alert" /></:icon>
        <.alert_description>
          Your changes are kept on this device until you are online.
        </.alert_description>
      </.alert>
      <.alert variant="destructive">
        <.alert_title>The file could not be uploaded.</.alert_title>
      </.alert>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ alertNotice() {
	<div id="example" class="grid w-full max-w-xl items-start gap-4 p-6">
		@ui.Alert(ui.AlertProps{}) {
			@ui.AlertTitle(ui.PartProps{}) {
				Profile saved.
			}
		}
		@ui.Alert(ui.AlertProps{Icon: ui.Icon(ui.IconProps{Name: "triangle-alert"})}) {
			@ui.AlertDescription(ui.PartProps{}) {
				Your changes are kept on this device until you are online.
			}
		}
		@ui.Alert(ui.AlertProps{Variant: "destructive"}) {
			@ui.AlertTitle(ui.PartProps{}) {
				The file could not be uploaded.
			}
		}
	</div>
}
```

### Can be closed

The cross fades the alert away.

```elixir
defmodule MyAppWeb.AlertDismissible do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Alert
  import MyAppWeb.Components.UI.Icon

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-lg">
      <.alert id={"#{@id}-alert"} variant="info" dismissible animate>
        <:icon><.icon name="info" /></:icon>
        <.alert_title>Prices change on Monday</.alert_title>
        <.alert_description>
          Orders you place today keep the old price.
        </.alert_description>
      </.alert>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ alertDismissible() {
	<div id="example" class="w-full max-w-lg">
		@ui.Alert(ui.AlertProps{
			ID:          "example-alert",
			Variant:     "info",
			Dismissible: true,
			Animate:     true,
			Icon:        ui.Icon(ui.IconProps{Name: "info"}),
		}) {
			@ui.AlertTitle(ui.PartProps{}) {
				Prices change on Monday
			}
			@ui.AlertDescription(ui.PartProps{}) {
				Orders you place today keep the old price.
			}
		}
	</div>
}
```

### Right to left

The icon moves to the right and the text follows.

```elixir
defmodule MyAppWeb.AlertRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Alert
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="w-full max-w-xl p-6">
      <.alert>
        <:icon><.icon name="circle-check" /></:icon>
        <.alert_title>Changes saved</.alert_title>
        <.alert_description>Your profile is up to date.</.alert_description>
      </.alert>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ alertRTL() {
	<div id="example" dir="rtl" class="w-full max-w-xl p-6">
		@ui.Alert(ui.AlertProps{Icon: ui.Icon(ui.IconProps{Name: "circle-check"})}) {
			@ui.AlertTitle(ui.PartProps{}) {
				Changes saved
			}
			@ui.AlertDescription(ui.PartProps{}) {
				Your profile is up to date.
			}
		}
	</div>
}
```

## About

Markup only, no JavaScript. Three parts, as in shadcn/ui new-york v4:
`alert/1`, `alert_title/1` and `alert_description/1`, with an optional icon.

    <.alert>
      <:icon><.icon name="info" /></:icon>
      <.alert_title>Heads up</.alert_title>
      <.alert_description>You can add components to your app.</.alert_description>
    </.alert>

    <.alert variant="destructive">
      <:icon><.icon name="circle-alert" /></:icon>
      <.alert_title>Payment failed</.alert_title>
      <.alert_description>Check the card details and try again.</.alert_description>
    </.alert>

`success`, `warning` and `info` are a light tint with a coloured icon; the text
keeps the colour of the page.

The `icon` slot is optional. When it is there the icon takes its own column
(`size-4`, in the colour of the text); without it the text uses the full width.

The role says how loud the message is. Every alert but `destructive` is
`role="status"`: a polite live region, read when it appears but not interrupting. A
`destructive` alert is `role="alert"`: assertive, read at once. Pass `role` to
choose another. An alert that is already on the page when it loads is not
announced either way; a live region announces what is *added* to it, so show
a result with `:if={@saved}`.

This one component is also the inline notice for feedback under a page header
(saved, failed, heads-up): a title or a description alone is enough.

## API Reference

### `<.alert>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `variant` | `"default" \| "destructive" \| "success" \| "warning" \| "info"` | `"default"` | `success`, `warning` and `info` are light tints with a coloured icon. |
| `role` | `string` | `nil` | `alert` for `destructive`, `status` for the others, unless you pass one. |
| `id` | `string` | `nil` | Required with `dismissible`. |
| `dismissible` | `boolean` | `false` | A close button that fades the alert away in the browser. |
| `on_dismiss` | `any` | `nil` | Event name or `%JS{}`, sent when it is dismissed. Remove the alert on the server then. |
| `target` | `any` | `nil` | `phx-target` for `on_dismiss`. |
| `animate` | `boolean` | `false` | Fades and rises into place when it first shows, for an alert that arrives later. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `icon` |  | An optional icon, usually `<.icon name="info" />`. Decorative. |
| `inner_block` (Required) |  |  |

### `<.alert_title>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.alert_description>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

## API Reference (Go)

### `ui.Alert`

`Alert(p AlertProps)`

Alert is a short message that stands out from the page.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | Required with `dismissible`. |
| `Variant` | `string` | default, destructive, success, warning or info. |
| `Role` | `string` | "alert" for destructive, "status" for the others, unless given. |
| `Dismissible` | `bool` | Dismissible adds a close button that fades the alert away. Needs an ID. |
| `OnDismiss` | `moja.JS` | OnDismiss runs when the alert is dismissed. |
| `Animate` | `bool` | Animate fades and rises the alert into place when it first shows. |
| `Icon` | `templ.Component` | Icon is an optional decorative icon placed in its own leading column. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.AlertTitle`

`AlertTitle(p PartProps)`

AlertTitle is the heading line of an Alert.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.AlertDescription`

`AlertDescription(p PartProps)`

AlertDescription is the body of an Alert.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.AlertClasses`

`AlertClasses(variant string) (string, error)`

AlertClasses gives an alert's classes for a variant.

## Keyboard

Pattern: Alert

No keys of its own. It is not focusable and takes no action.
