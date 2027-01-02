# Color Picker

A field for a colour: an area and sliders to drag, a text field in four formats, swatches and the browser's eyedropper.

```elixir
defmodule MyAppWeb.ColorPickerBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ColorPicker

  @swatches ["#dc4c3e", "#e08a2e", "#3f9a5c", "#2f7fb8", "#6a5acd", "#1f2933"]

  @impl true
  def mount(socket), do: {:ok, assign(socket, value: "#2f7fb8", swatches: @swatches)}

  @impl true
  def handle_event("colour", %{"value" => value}, socket),
    do: {:noreply, assign(socket, value: value)}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center gap-4">
      <.color_picker
        id="accent"
        value={@value}
        swatches={@swatches}
        label="Accent colour"
        on_change="colour"
        target={@myself}
      />
      <.color_picker
        id="small"
        value={@value}
        trigger="swatch"
        size="sm"
        label="The same, as a square"
        on_change="colour"
        target={@myself}
      />
      <p class="text-sm text-muted-foreground">
        On the server:
        <code id={"#{@id}-kept"} class="text-foreground">{@value}</code>
      </p>
    </div>
    """
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openColorPickerBasic() Example { return &colorPickerBasic{value: "#2f7fb8"} }

type colorPickerBasic struct{ value string }

func (c *colorPickerBasic) handle(e *Event) {
	if e.Name == "colour" {
		c.value = e.get("value")
	}
}

templ (c *colorPickerBasic) view() {
	<div id="example" class="flex flex-wrap items-center gap-4">
		@ui.ColorPicker(ui.ColorPickerProps{
			Control:  ui.Control{ID: "accent", Value: c.value},
			Swatches: colorPickerBasicSwatches,
			Label:    "Accent colour",
			OnChange: moja.Post("colour"),
		})
		@ui.ColorPicker(ui.ColorPickerProps{
			Control:  ui.Control{ID: "small", Value: c.value},
			Trigger:  "swatch",
			Size:     "sm",
			Label:    "The same, as a square",
			OnChange: moja.Post("colour"),
		})
		<p class="text-sm text-muted-foreground">
			On the server:
			<code id="example-kept" class="text-foreground">{ c.value }</code>
		</p>
	</div>
}

var colorPickerBasicSwatches = []ui.ColorSwatch{
	{Color: "#dc4c3e"},
	{Color: "#e08a2e"},
	{Color: "#3f9a5c"},
	{Color: "#2f7fb8"},
	{Color: "#6a5acd"},
	{Color: "#1f2933"},
}
```

## Installation

```bash
mix moja_ui.add color_picker
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

```heex
<.field :let={c} field={@form[:accent]} label="Accent colour">
  <.color_picker {c} swatches={[{"Coral", "oklch(0.7 0.17 30)"}, {"Leaf", "oklch(0.65 0.15 150)"}]} />
</.field>
```

## In the page

```heex
<.color_picker id="ink" name="ink" variant="inline" format="rgb" alpha label="Colour of the text" />
```

## Only given colours

With `parts={[]}` the swatches are all there is.

```heex
<.color_picker id="label" name="label" parts={[]} swatches={[{"Coral", "oklch(0.7 0.17 30)"}, {"Leaf", "oklch(0.65 0.15 150)"}]} label="Colour of the label" />
```

## Check it before you use it

The value is a text from the browser. Pass it through `valid?/1` before you keep it or write it into a style. `to_hex/1` turns any of the four formats into hex.

## Give it a name

Outside a `field`, set `label`; the button then says the label and the chosen colour.

## Examples

### In the page, with opacity

Every part at once. The last line says how text in this colour reads on white.

```elixir
defmodule MyAppWeb.ColorPickerInline do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ColorPicker

  @impl true
  def mount(socket), do: {:ok, assign(socket, :tick, 0)}

  @impl true
  def render(assigns) do
    assigns =
      assign(assigns, value: "rgb(47 127 184 / 90%)", white: "#ffffff", tick: assigns[:tick] || 0)

    ~H"""
    <div id={@id} data-tick={@tick}>
      <.color_picker
        id="inline"
        value={@value}
        variant="inline"
        format="rgb"
        alpha
        contrast={@white}
        label="Colour of the text"
      />
    </div>
    """
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"strconv"

	"github.com/algolab-cloud/mojaui/go/ui"
)

func openColorPickerInline() Example { return &colorPickerInline{} }

type colorPickerInline struct{ count int }

func (c *colorPickerInline) tick(n int) { c.count = n }

templ (c *colorPickerInline) view() {
	<div id="example" data-tick={ strconv.Itoa(c.count) }>
		@ui.ColorPicker(ui.ColorPickerProps{
			Control:  ui.Control{ID: "inline", Value: "rgb(47 127 184 / 90%)"},
			Variant:  "inline",
			Format:   "rgb",
			Alpha:    true,
			Contrast: "#ffffff",
			Label:    "Colour of the text",
		})
	</div>
}
```

### In a form

The server asks for a colour that white text can be read on.

```elixir
defmodule MyAppWeb.ColorPickerForm do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.ColorPicker
  import MyAppWeb.Components.UI.Field

  @white "#ffffff"

  @impl true
  def mount(socket) do
    {:ok, assign(socket, form: to_form(%{"colour" => ""}, as: "shop"), saved: nil, white: @white)}
  end

  @impl true
  def handle_event("change", %{"shop" => params}, socket) do
    form = to_form(params, as: "shop", errors: errors(params))
    {:noreply, assign(socket, form: form, saved: nil)}
  end

  def handle_event("save", %{"shop" => params}, socket) do
    # A submit counts the field as used, so its error shows.
    params = Map.reject(params, fn {key, _value} -> String.starts_with?(key, "_unused_") end)
    errors = errors(params)

    {:noreply,
     assign(socket,
       form: to_form(params, as: "shop", errors: errors),
       saved: if(errors == [], do: to_hex(params["colour"]))
     )}
  end

  defp errors(%{"colour" => colour}) do
    cond do
      not valid?(colour) -> [colour: {"can't be blank", []}]
      contrast(colour, @white) < 4.5 -> [colour: {"is invalid", []}]
      true -> []
    end
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.form
        for={@form}
        id={"#{@id}-form"}
        phx-change="change"
        phx-submit="save"
        phx-target={@myself}
        class="grid gap-6"
      >
        <.field
          :let={c}
          field={@form[:colour]}
          label="Colour of the shop"
          description="Your name stands on it in white."
        >
          <.color_picker {c} contrast={@white} />
        </.field>
        <.button type="submit" class="w-fit">Save</.button>
        <p :if={@saved} id={"#{@id}-saved"} role="status" class="text-sm font-medium">
          {gettext("Saved: %{colour}", colour: @saved)}
        </p>
      </.form>
    </div>
    """
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"fmt"
	"net/url"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openColorPickerForm() Example { return &colorPickerForm{} }

type colorPickerForm struct {
	colour, saved string
	submitted     bool
	used          url.Values
}

func (c *colorPickerForm) handle(e *Event) {
	c.used = e.Form
	switch e.Name {
	case "change":
		c.colour = e.get("shop[colour]")
		c.saved = ""
	case "save":
		c.colour = e.get("shop[colour]")
		c.submitted = true
		if ui.ColorValid(c.colour) && ui.ColorContrast(c.colour, "#ffffff") >= 4.5 {
			c.saved = ui.ColorToHex(c.colour)
		} else {
			c.saved = ""
		}
	}
}

templ (c *colorPickerForm) view() {
	{{
		field := ui.FieldProps{
			ID:          "shop_colour",
			Name:        "shop[colour]",
			Value:       c.colour,
			Label:       "Colour of the shop",
			Description: "Your name stands on it in white.",
		}
		if c.submitted || moja.Used(c.used, "shop[colour]") {
			if !ui.ColorValid(c.colour) {
				field.Errors = []string{"can't be blank"}
			} else if ui.ColorContrast(c.colour, "#ffffff") < 4.5 {
				field.Errors = []string{"is invalid"}
			}
		}
	}}
	<div id="example" class="w-full max-w-sm">
		<form
			id="example-form"
			{ moja.On("change", moja.Post("change"))... }
			{ moja.On("submit", moja.Post("save"))... }
			class="grid gap-6"
		>
			@ui.Field(field) {
				@ui.ColorPicker(ui.ColorPickerProps{
					Control:  field.Control(),
					Contrast: "#ffffff",
				})
			}
			@ui.Button(ui.ButtonProps{Type: "submit", Class: "w-fit"}) {
				Save
			}
			if c.saved != "" {
				<p id="example-saved" role="status" class="text-sm font-medium">
					{ fmt.Sprintf("Saved: %v", c.saved) }
				</p>
			}
		</form>
	</div>
}
```

### Only given colours

With no parts the swatches stay, each with a name of its own.

```elixir
defmodule MyAppWeb.ColorPickerSwatches do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ColorPicker

  @impl true
  def mount(socket), do: {:ok, assign(socket, value: "oklch(0.62 0.13 150)")}

  @impl true
  def handle_event("label", %{"value" => value}, socket),
    do: {:noreply, assign(socket, value: value)}

  @impl true
  def render(assigns) do
    assigns =
      assign(assigns,
        swatches: [
          {"Coral", "oklch(0.68 0.17 25)"},
          {"Sand", "oklch(0.8 0.1 85)"},
          {"Leaf", "oklch(0.62 0.13 150)"},
          {"Lake", "oklch(0.6 0.12 235)"},
          {"Plum", "oklch(0.5 0.14 320)"}
        ]
      )

    ~H"""
    <div id={@id} class="grid gap-4">
      <.color_picker
        id="label-colour"
        value={@value}
        variant="inline"
        parts={[]}
        swatches={@swatches}
        class="w-auto"
        label="Colour of the label"
        on_change="label"
        target={@myself}
      />
      <p class="flex items-center gap-2 text-sm">
        <span class="size-3 rounded-full" style={"background: #{@value}"}></span>
        Deliveries
      </p>
    </div>
    """
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openColorPickerSwatches() Example { return &colorPickerSwatches{value: "oklch(0.62 0.13 150)"} }

type colorPickerSwatches struct{ value string }

func (c *colorPickerSwatches) handle(e *Event) {
	if e.Name == "label" {
		if v := e.get("value"); ui.ColorValid(v) {
			c.value = v
		}
	}
}

templ (c *colorPickerSwatches) view() {
	{{
		swatches := []ui.ColorSwatch{
			{Name: "Coral", Color: "oklch(0.68 0.17 25)"},
			{Name: "Sand", Color: "oklch(0.8 0.1 85)"},
			{Name: "Leaf", Color: "oklch(0.62 0.13 150)"},
			{Name: "Lake", Color: "oklch(0.6 0.12 235)"},
			{Name: "Plum", Color: "oklch(0.5 0.14 320)"},
		}
	}}
	<div id="example" class="grid gap-4">
		@ui.ColorPicker(ui.ColorPickerProps{
			Control:  ui.Control{ID: "label-colour", Value: c.value},
			Variant:  "inline",
			Parts:    []string{},
			Swatches: swatches,
			Class:    "w-auto",
			Label:    "Colour of the label",
			OnChange: moja.Post("label"),
		})
		<p class="flex items-center gap-2 text-sm">
			<span class="size-3 rounded-full" style={ templ.SafeCSS("background: " + c.value) }></span>
			Deliveries
		</p>
	</div>
}
```

### Formats and sizes

One format takes the choice away. Paste a colour in any of the four.

```elixir
defmodule MyAppWeb.ColorPickerFormats do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ColorPicker

  @value "oklch(0.6 0.12 235)"

  @impl true
  def render(assigns) do
    assigns = assign(assigns, value: @value)

    ~H"""
    <div id={@id} class="flex flex-wrap items-start gap-8">
      <.color_picker
        id="only-oklch"
        value={@value}
        variant="inline"
        size="sm"
        format="oklch"
        formats={[]}
        label="Small, only OKLCH"
      />
      <.color_picker
        id="large"
        value={@value}
        variant="inline"
        size="lg"
        format="hsl"
        formats={~w(hex hsl)}
        parts={~w(area sliders text)}
        label="Large, hex or HSL"
      />
      <.color_picker
        id="off"
        value={@value}
        disabled
        label="Disabled"
      />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ colorPickerFormats() {
	{{ value := "oklch(0.6 0.12 235)" }}
	<div id="example" class="flex flex-wrap items-start gap-8">
		@ui.ColorPicker(ui.ColorPickerProps{
			Control: ui.Control{ID: "only-oklch", Value: value},
			Variant: "inline",
			Size:    "sm",
			Format:  "oklch",
			Formats: []string{},
			Label:   "Small, only OKLCH",
		})
		@ui.ColorPicker(ui.ColorPickerProps{
			Control: ui.Control{ID: "large", Value: value},
			Variant: "inline",
			Size:    "lg",
			Format:  "hsl",
			Formats: []string{"hex", "hsl"},
			Parts:   []string{"area", "sliders", "text"},
			Label:   "Large, hex or HSL",
		})
		@ui.ColorPicker(ui.ColorPickerProps{
			Control: ui.Control{ID: "off", Value: value, Disabled: true},
			Label:   "Disabled",
		})
	</div>
}
```

### Value set by the server

This server refuses a colour that white text cannot be read on: the picker goes back.

```elixir
defmodule MyAppWeb.ColorPickerServerValue do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.ColorPicker

  @white "#ffffff"

  @impl true
  def mount(socket), do: {:ok, assign(socket, value: "#1d5c8a", answers: 0)}

  @impl true
  def handle_event("change", %{"brand" => value}, socket) do
    socket = update(socket, :answers, &(&1 + 1))

    if valid?(value) and contrast(value, @white) >= 4.5,
      do: {:noreply, assign(socket, value: value)},
      else: {:noreply, socket}
  end

  def handle_event("set", %{"to" => value}, socket),
    do: {:noreply, assign(socket, value: value)}

  @impl true
  def render(assigns) do
    assigns = assign(assigns, green: "#1e6b3a")

    ~H"""
    <div id={@id} class="grid gap-4">
      <form id={"#{@id}-form"} phx-change="change" phx-target={@myself}>
        <.color_picker
          id="brand-colour"
          name="brand"
          value={@value}
          variant="inline"
          formats={[]}
          data-moja-controlled
          label="Colour of the brand"
        />
      </form>
      <div class="flex items-center gap-3">
        <.button
          variant="outline"
          size="sm"
          phx-click="set"
          phx-value-to={@green}
          phx-target={@myself}
        >
          Set green
        </.button>
        <p class="text-sm text-muted-foreground">
          On the server:
          <code id={"#{@id}-kept"} class="text-foreground">{@value}</code>
          <span id={"#{@id}-answers"} class="sr-only">{@answers}</span>
        </p>
      </div>
    </div>
    """
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"strconv"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openColorPickerServerValue() Example { return &colorPickerServerValue{value: "#1d5c8a"} }

type colorPickerServerValue struct {
	value   string
	answers int
}

func (c *colorPickerServerValue) handle(e *Event) {
	switch e.Name {
	case "change":
		c.answers++
		val := e.get("brand")
		if ui.ColorValid(val) && ui.ColorContrast(val, "#ffffff") >= 4.5 {
			c.value = val
		}
	case "set":
		c.value = e.get("to")
	}
}

templ (c *colorPickerServerValue) view() {
	<div id="example" class="grid gap-4">
		<form id="example-form" { moja.On("change", moja.Post("change"))... }>
			@ui.ColorPicker(ui.ColorPickerProps{
				Control: ui.Control{ID: "brand-colour", Name: "brand", Value: c.value},
				Variant: "inline",
				Formats: []string{},
				Label:   "Colour of the brand",
				Attrs:   templ.Attributes{"data-moja-controlled": true},
			})
		</form>
		<div class="flex items-center gap-3">
			@ui.Button(ui.ButtonProps{
				Variant: "outline", Size: "sm",
				Attrs: moja.Attrs(moja.OnClick(moja.Post("set")), templ.Attributes{"phx-value-to": "#1e6b3a"}),
			}) {
				Set green
			}
			<p class="text-sm text-muted-foreground">
				On the server:
				<code id="example-kept" class="text-foreground">{ c.value }</code>
				<span id="example-answers" class="sr-only">{ strconv.Itoa(c.answers) }</span>
			</p>
		</div>
	</div>
}
```

### Right to left

The parts change sides. The area and the sliders keep their direction.

```elixir
defmodule MyAppWeb.ColorPickerRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ColorPicker

  @value "#8a4fbf"

  @impl true
  def render(assigns) do
    assigns = assign(assigns, value: @value)

    ~H"""
    <div id={@id} dir="rtl" lang="ar" class="grid justify-items-start gap-6">
      <.color_picker id="rtl-colour" value={@value} label="لون الخلفية" />
      <.color_picker id="rtl-inline" value={@value} variant="inline" alpha label="لون الخط" />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ colorPickerRTL() {
	{{ value := "#8a4fbf" }}
	<div id="example" dir="rtl" lang="ar" class="grid justify-items-start gap-6">
		@ui.ColorPicker(ui.ColorPickerProps{
			Control: ui.Control{ID: "rtl-colour", Value: value},
			Label:   "لون الخلفية",
		})
		@ui.ColorPicker(ui.ColorPickerProps{
			Control: ui.Control{ID: "rtl-inline", Value: value},
			Variant: "inline",
			Alpha:   true,
			Label:   "لون الخط",
		})
	</div>
}
```

## About

Markup and a small colocated hook, in a `popover` or in the page
(`import "moja_ui/popover"`).

    <.field :let={c} field={@form[:accent]} label="Accent colour">
      <.color_picker {c} swatches={[{"Coral", "oklch(0.7 0.17 30)"}, {"Leaf", "oklch(0.65 0.15 150)"}]} />
    </.field>

`variant="popover"`, the default, is a button with the colour and its text; `trigger="swatch"`
leaves only the coloured square. `variant="inline"` puts the picker in the page.

### The value

One text, in the format that is chosen: `hex`, `rgb`, `hsl` or `oklch`. With more than one of
`formats` the person chooses among them. The text field reads all four, whichever is
chosen, so a colour can be pasted as it is. With `alpha` there is a slider for the opacity,
and a colour that is not opaque is written with it: `#1a2b3c80`, `rgb(26 43 60 / 50%)`.

A value comes from the browser, so check it with `valid?/1` before you keep it or write it
into a style. `to_hex/1` gives any of the four as hex.

### What to show

`parts` lists the parts in the panel: `area`, `sliders`, `text`, `eyedropper`. With `parts={[]}` only the
`swatches` stay, for a choice among given colours. The eyedropper takes a colour from
anywhere on the screen. Not every browser has one; the button shows only where it is.

`contrast` takes a second colour and shows how well text in the chosen one reads on it,
by the numbers of the WCAG. `contrast/2` gives the same number on the server.

### The server owns the value

A new value from the server moves the handles, and a drag goes on through a patch. While
a handle is dragged the form is told about ten times a second, and once at the end. When the
server may refuse a colour, add `data-moja-controlled`: the picker then goes back to the
server's value if that did not change.

The area and the sliders keep their direction in right-to-left text, as in other
programs for colours.

## API Reference

### `<.color_picker>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `string` | `nil` | Required unless `field` is given. The ids of the parts come from it. |
| `name` | `string` | `—` | The name the colour is sent under. With `field`, it comes from it. |
| `value` | `any` | `—` | The colour, as hex, `rgb()`, `hsl()` or `oklch()`. Anything else is no colour. With `field`, it comes from it. |
| `field` | `Phoenix.HTML.FormField` | `—` | A form field, such as `@form[:accent]`. Gives id, name, value and `aria-invalid`. |
| `variant` | `"popover" \| "inline"` | `"popover"` | Behind a button, or in the page. |
| `trigger` | `"button" \| "swatch"` | `"button"` | The button of the popover: the colour with its text, or only the coloured square. |
| `size` | `"sm" \| "default" \| "lg"` | `"default"` | The panel: 208, 256 or 320 px wide. |
| `format` | `"hex" \| "rgb" \| "hsl" \| "oklch"` | `"hex"` | How the colour is written at first. |
| `formats` | `list` | `nil` | The formats to choose from. Defaults to all four; `[]` or one takes the choice away. |
| `alpha` | `boolean` | `false` | Adds a slider for the opacity. |
| `parts` | `list` | `["area", "sliders", "text", "eyedropper"]` | The parts of the panel: `area`, `sliders`, `text`, `eyedropper`. |
| `swatches` | `list` | `[]` | Colours to press: a text, or `{name, colour}`, which a screen reader reads by name. |
| `contrast` | `string` | `nil` | Another colour: the panel shows how well the chosen one reads on it as text. |
| `placeholder` | `string` | `nil` | On the button while there is no colour. Defaults to the translated "Choose a colour". |
| `label` | `string` | `nil` | The accessible name. Inside `<.field>`, its label names the picker. |
| `side` | `"top" \| "right" \| "bottom" \| "left"` | `"bottom"` |  |
| `align` | `"start" \| "center" \| "end"` | `"start"` |  |
| `disabled` | `boolean` | `false` |  |
| `on_change` | `any` | `nil` | Event name or `%JS{}` for a picker outside a form: `%{"id" => id, "value" => colour}`. |
| `target` | `any` | `nil` | `phx-target` for `on_change`. |
| `class` | `any` | `nil` | Merged onto the button, or onto the panel in the page. |
| `rest` | `global` | `—` | Spread on the root: `aria-*`, `data-*`. |

## API Reference (Go)

### `ui.ColorPicker`

`ColorPicker(p ColorPickerProps)`

ColorPicker is a field for a colour: an area and sliders to drag, a text field, and swatches.

| Field | Type | Description |
| --- | --- | --- |
| `Control.ID` | `string` | Control.ID is the hidden input's id: a Label's For names it. |
| `Control.Name` | `string` | The name of the field in the form. |
| `Control.Value` | `string` | The value it shows. |
| `Control.DescribedBy` | `string` | DescribedBy holds the ids of the description and of the error. |
| `Control.Invalid` | `bool` | Whether the value is wrong. |
| `Control.Disabled` | `bool` | Whether it is switched off. |
| `Variant` | `string` | popover (default) or inline. |
| `Trigger` | `string` | button (default) or swatch. |
| `Size` | `string` | sm, default or lg. |
| `Format` | `string` | hex (default), rgb, hsl or oklch. |
| `Formats` | `[]string` | Formats lists selectable formats. Nil defaults to all four; an empty slice hides the selector. |
| `Alpha` | `bool` | Alpha adds an opacity slider. |
| `Parts` | `[]string` | Parts lists visible panel parts: area, sliders, text, eyedropper. Nil defaults to all four; an empty slice leaves only Swatches. |
| `Swatches` | `[]ColorSwatch` | Swatches are preset colours. |
| `Contrast` | `string` | Contrast is a background colour to check WCAG text contrast against. |
| `Placeholder` | `string` | Placeholder shows on the button when no colour is chosen. |
| `Label` | `string` | Label is the accessible name when outside a Field. |
| `Side` | `string` | bottom (default), top, right or left. |
| `Align` | `string` | start (default), center or end. |
| `OnChange` | `moja.JS` | OnChange runs when the colour changes, with id and value. |
| `Class` | `string` | Class goes to the trigger button (popover) or panel (inline), Attrs to root. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.ColorSwatch`

ColorSwatch is one preset colour button in a ColorPicker.

| Field | Type | Description |
| --- | --- | --- |
| `Name` | `string` | Name is the accessible label and title; defaults to Color when empty. |
| `Color` | `string` |  |

### `ui.ColorValid`

`ColorValid(text string) bool`

ColorValid reports whether text is a colour in hex, rgb(), hsl() or oklch().

### `ui.ColorToHex`

`ColorToHex(text string) string`

ColorToHex converts any supported colour string to #rrggbb (or #rrggbbaa when not opaque), or returns "" when text is not a valid colour.

### `ui.ColorContrast`

`ColorContrast(color, on string) float64`

ColorContrast returns the WCAG contrast ratio (1 to 21) between color and on, or 0 if either is not a valid colour.

## Keyboard

Pattern: Slider

| Key | Action |
| --- | --- |
| `ArrowLeft`, `ArrowRight` | In the area: less or more saturation. On a slider: one step |
| `ArrowUp`, `ArrowDown` | In the area: more or less brightness. On a slider: one step |
| `Shift` + an arrow key | In the area: ten steps |
| `Home`, `End` | The least and the most saturation, or the ends of a slider |
| `PageUp`, `PageDown` | In the area: ten steps of brightness |
| `Enter` | In the text field: takes the colour |
| `Escape` | Closes the popover |
