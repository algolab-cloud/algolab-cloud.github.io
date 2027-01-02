# Color Picker

Sehemu ya rangi: eneo na vitelezi vya kuburuta, sehemu ya maandishi katika miundo minne, rangi zilizopo na kidondoshi cha kivinjari.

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

## Usakinishaji

```bash
mix moja_ui.add color_picker
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

```heex
<.field :let={c} field={@form[:accent]} label="Rangi kuu">
  <.color_picker {c} swatches={[{"Matumbawe", "oklch(0.7 0.17 30)"}, {"Jani", "oklch(0.65 0.15 150)"}]} />
</.field>
```

## Ndani ya ukurasa

```heex
<.color_picker id="ink" name="ink" variant="inline" format="rgb" alpha label="Rangi ya maandishi" />
```

## Rangi zilizotolewa tu

Kwa `parts={[]}` zinabaki rangi za kuchagua pekee.

```heex
<.color_picker id="label" name="label" parts={[]} swatches={[{"Matumbawe", "oklch(0.7 0.17 30)"}, {"Jani", "oklch(0.65 0.15 150)"}]} label="Rangi ya lebo" />
```

## Ikague kabla ya kuitumia

Thamani ni maandishi kutoka kwenye kivinjari. Ipitishe kwenye `valid?/1` kabla ya kuihifadhi au kuiandika kwenye style. `to_hex/1` inageuza yoyote kati ya miundo minne kuwa hex.

## Ipe jina

Nje ya `field`, weka `label`; kitufe kinasema lebo na rangi iliyochaguliwa.

## Mifano

### Kwenye ukurasa, pamoja na uzito

Sehemu zote pamoja. Mstari wa mwisho unasema maandishi ya rangi hii yanasomekaje kwenye nyeupe.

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

### Ndani ya fomu

Seva inataka rangi ambayo maandishi meupe yanasomeka juu yake.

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

### Rangi zilizotolewa tu

Bila sehemu nyingine zinabaki rangi zilizopo, kila moja na jina lake.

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

### Miundo na ukubwa

Muundo mmoja unaondoa uchaguzi. Bandika rangi katika muundo wowote kati ya minne.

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

### Thamani iliyowekwa na seva

Seva hii inakataa rangi ambayo maandishi meupe hayasomeki juu yake: kichaguzi kinarudi.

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

### Kulia kwenda kushoto

Sehemu zinabadilishana pande. Eneo na vitelezi vinabaki na mwelekeo wao.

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

## Kuhusu

Ni markup na hook ndogo ya ndani, ndani ya `popover` au kwenye ukurasa (`import "moja_ui/popover"`).

```heex
<.field :let={c} field={@form[:accent]} label="Rangi ya msisitizo">
  <.color_picker {c} swatches={[{"Matumbawe", "oklch(0.7 0.17 30)"}, {"Jani", "oklch(0.65 0.15 150)"}]} />
</.field>
```

`variant="popover"`, ambayo ndiyo ya kawaida, ni kitufe chenye rangi na maandishi yake; `trigger="swatch"` inabakiza mraba wa rangi tu. `variant="inline"` inaweka kichaguzi kwenye ukurasa.

### Thamani

Ni maandishi mamoja, katika muundo uliochaguliwa: `hex`, `rgb`, `hsl` au `oklch`. Kukiwa na zaidi ya mmoja kwenye `formats`, mtu anachagua. Sehemu ya maandishi inasoma yote minne, wowote uliochaguliwa, kwa hiyo rangi inaweza kubandikwa ilivyo. Kwa `alpha` kuna kitelezi cha uzito, na rangi isiyo nzito kabisa inaandikwa nao: `#1a2b3c80`, `rgb(26 43 60 / 50%)`.

Thamani inatoka kwenye kivinjari, kwa hiyo ikague kwa `valid?/1` kabla ya kuihifadhi au kuiandika kwenye style. `to_hex/1` inatoa yoyote kati ya minne kama hex.

### Nini kionekane

`parts` inaorodhesha sehemu za paneli: `area`, `sliders`, `text`, `eyedropper`. Kwa `parts={[]}` zinabaki `swatches` tu, kwa kuchagua kati ya rangi zilizotolewa. Kidondoshi kinachukua rangi kutoka popote kwenye skrini. Si kila kivinjari kina kimoja; kitufe kinaonekana pale tu kilipo.

`contrast` inapokea rangi ya pili na kuonyesha maandishi ya rangi iliyochaguliwa yanasomekaje juu yake, kwa namba za WCAG. `contrast/2` inatoa namba ileile kwenye seva.

### Seva ndiyo inamiliki thamani

Thamani mpya kutoka kwenye seva inasogeza vishikio, na uburutaji unaendelea wakati wa mabadiliko ya ukurasa. Kishikio kinapoburutwa fomu inaambiwa karibu mara kumi kwa sekunde, na mara moja mwishoni. Kama seva inaweza kukataa rangi, ongeza `data-moja-controlled`: kichaguzi kinarudi kwenye thamani ya seva ikiwa haikubadilika.

Eneo na vitelezi vinabaki na mwelekeo wao kwenye maandishi ya kulia kwenda kushoto, kama kwenye programu nyingine za rangi.

## Marejeo ya API

### `<.color_picker>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` | `string` | `nil` | inahitajika isipokuwa `field` ipo. Id za sehemu zinatokana nayo. |
| `name` | `string` | `—` | jina ambalo rangi inatumwa kwalo. Kwa `field`, linatoka kwake. |
| `value` | `any` | `—` | rangi, kama hex, `rgb()`, `hsl()` au `oklch()`. Kingine chochote si rangi. Kwa `field`, inatoka kwake. |
| `field` | `Phoenix.HTML.FormField` | `—` | sehemu ya fomu, kama `@form[:accent]`. Inatoa id, jina, thamani na `aria-invalid`. |
| `variant` | `"popover" \| "inline"` | `"popover"` | nyuma ya kitufe, au kwenye ukurasa. |
| `trigger` | `"button" \| "swatch"` | `"button"` | kitufe cha popover: rangi na maandishi yake, au mraba wa rangi tu. |
| `size` | `"sm" \| "default" \| "lg"` | `"default"` | paneli: upana wa pikseli 208, 256 au 320. |
| `format` | `"hex" \| "rgb" \| "hsl" \| "oklch"` | `"hex"` | jinsi rangi inavyoandikwa mwanzoni. |
| `formats` | `list` | `nil` | miundo ya kuchagua. Kawaida ni yote minne; `[]` au mmoja unaondoa uchaguzi. |
| `alpha` | `boolean` | `false` | inaongeza kitelezi cha uzito wa rangi. |
| `parts` | `list` | `["area", "sliders", "text", "eyedropper"]` | sehemu za paneli: `area`, `sliders`, `text`, `eyedropper`. |
| `swatches` | `list` | `[]` | rangi za kubonyeza: maandishi, au `{jina, rangi}`, ambayo kisoma skrini kinasoma kwa jina. |
| `contrast` | `string` | `nil` | rangi nyingine: paneli inaonyesha rangi iliyochaguliwa inasomekaje juu yake kama maandishi. |
| `placeholder` | `string` | `nil` | kwenye kitufe kukiwa hakuna rangi. Kawaida ni "Chagua rangi". |
| `label` | `string` | `nil` | jina la kisoma skrini. Ndani ya `<.field>`, lebo yake inataja kichaguzi. |
| `side` | `"top" \| "right" \| "bottom" \| "left"` | `"bottom"` |  |
| `align` | `"start" \| "center" \| "end"` | `"start"` |  |
| `disabled` | `boolean` | `false` | imezimwa. |
| `on_change` | `any` | `nil` | jina la tukio au `%JS{}` kwa kichaguzi kilicho nje ya fomu: `%{"id" => id, "value" => rangi}`. |
| `target` | `any` | `nil` | `phx-target` ya `on_change`. |
| `class` | `any` | `nil` | huunganishwa kwenye kitufe, au kwenye paneli iliyo kwenye ukurasa. |
| `rest` | `global` | `—` | huwekwa kwenye mzizi: `aria-*`, `data-*`. |

## Marejeo ya API (Go)

### `ui.ColorPicker`

`ColorPicker(p ColorPickerProps)`

ColorPicker is a field for a colour: an area and sliders to drag, a text field, and swatches.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Control.ID` | `string` | Control.ID is the hidden input's id: a Label's For names it. |
| `Control.Name` | `string` | Jina la sehemu kwenye fomu. |
| `Control.Value` | `string` | Thamani inayoonyesha. |
| `Control.DescribedBy` | `string` | DescribedBy holds the ids of the description and of the error. |
| `Control.Invalid` | `bool` | Kama thamani ina kosa. |
| `Control.Disabled` | `bool` | Kama kimezimwa. |
| `Variant` | `string` | nyuma ya kitufe, au kwenye ukurasa. |
| `Trigger` | `string` | kitufe cha popover: rangi na maandishi yake, au mraba wa rangi tu. |
| `Size` | `string` | paneli: upana wa pikseli 208, 256 au 320. |
| `Format` | `string` | jinsi rangi inavyoandikwa mwanzoni. |
| `Formats` | `[]string` | miundo ya kuchagua. Kawaida ni yote minne; `[]` au mmoja unaondoa uchaguzi. |
| `Alpha` | `bool` | inaongeza kitelezi cha uzito wa rangi. |
| `Parts` | `[]string` | sehemu za paneli: `area`, `sliders`, `text`, `eyedropper`. |
| `Swatches` | `[]ColorSwatch` | Swatches are preset colours. |
| `Contrast` | `string` | rangi nyingine: paneli inaonyesha rangi iliyochaguliwa inasomekaje juu yake kama maandishi. |
| `Placeholder` | `string` | kwenye kitufe kukiwa hakuna rangi. Kawaida ni "Chagua rangi". |
| `Label` | `string` | jina la kisoma skrini. Ndani ya `<.field>`, lebo yake inataja kichaguzi. |
| `Side` | `string` | bottom (default), top, right or left. |
| `Align` | `string` | start (default), center or end. |
| `OnChange` | `moja.JS` | OnChange runs when the colour changes, with id and value. |
| `Class` | `string` | huunganishwa kwenye kitufe, au kwenye paneli iliyo kwenye ukurasa. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.ColorSwatch`

ColorSwatch is one preset colour button in a ColorPicker.

| Sehemu | Aina | Maelezo |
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

## Kibodi

Mtindo: Slider

| Kitufe | Kitendo |
| --- | --- |
| `ArrowLeft`, `ArrowRight` | Kwenye eneo: ukolezaji mdogo au mkubwa zaidi. Kwenye kitelezi: hatua moja |
| `ArrowUp`, `ArrowDown` | Kwenye eneo: mwangaza zaidi au kidogo. Kwenye kitelezi: hatua moja |
| `Shift` + kitufe cha mshale | Kwenye eneo: hatua kumi |
| `Home`, `End` | Ukolezaji wa chini na wa juu kabisa, au miisho ya kitelezi |
| `PageUp`, `PageDown` | Kwenye eneo: hatua kumi za mwangaza |
| `Enter` | Kwenye sehemu ya maandishi: huchukua rangi |
| `Escape` | Hufunga popover |
