# Switch

Swichi asilia (kisanduku cha kuteua chenye role switch) katika umbo la shadcn, yenye id, jina, hali na hali ya kosa kutoka kwa uga wa fomu.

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

## Usakinishaji

```bash
mix moja_ui.add switch
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

```heex
<.label for="alerts">Arifa</.label>
<.switch id="alerts" name="alerts" checked />
```

## Switch au checkbox

Swichi inafanya kazi mara tu inaposogezwa. Kwenye fomu inayohifadhiwa kwa kitufe, tumia `checkbox/1`.

## Mifano

### Swichi

Imewashwa au imezimwa, kwa ukubwa mbili.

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

### Pamoja na lebo

Swichi na maneno yanayoitaja.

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

### Kadi za kuchagua

Kadi nzima inawasha au kuzima swichi.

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

### Ukubwa

Ukubwa mdogo kwa safu zilizobana.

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

### Imezimwa

Swichi isiyobadilishwa.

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

### Si sahihi

Mpangilio wa lazima ambao bado umezimwa.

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

### Ndani ya uga

Ndani ya uga wenye maelezo na kosa.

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

### Aikoni na ukubwa mkubwa

Aikoni kwenye kitufe inaonyesha kuwashwa na kuzimwa bila kutegemea rangi.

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

### Kulia kwenda kushoto

Kitufe kinasogea kushoto kikiwashwa.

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

## Kuhusu

HTML tu, hakuna JavaScript. Inatoa `<input type="checkbox" role="switch">` asilia, kwa hiyo `Space` inaibadilisha, fomu inaituma, na kisoma-skrini kinatangaza "swichi, imewashwa" au "swichi, imezimwa". Njia ni input yenyewe (`appearance-none`, `rounded-full`) na kitovu ni ndugu yake ambacho CSS inakisogeza input ikiwa `:checked`.

Umbo ni la shadcn: `h-[1.15rem] w-8` (`size="sm"`: `h-3.5 w-6`), `bg-primary` ikiwa imewashwa na `bg-input` ikiwa imezimwa. Kitovu kinasogea upande mwingine katika `dir="rtl"`.

Ukiweka `field={@form[:notifications]}`, id, jina na hali vinatoka kwenye uga wa fomu. Swichi ni uga wa kweli/siyo kweli, kwa hiyo inatuma `"false"` kutoka kwa input iliyofichwa kwanza, kama `<.input type="checkbox">` ya Phoenix. Ndani ya `<.field>` lebo, maelezo na maandishi ya kosa vinaunganishwa kwa ajili yako:

```heex
<.field :let={c} field={@form[:notifications]} label="Arifa" orientation="horizontal">
  <.switch {c} />
</.field>
```

`checked` ndiyo hali. Isipowekwa, `value` inasomwa kama thamani ya fomu: `true` na `"true"` vinaiwasha swichi.

Swichi isiyo na maandishi yanayoonekana karibu nayo inahitaji jina: `<.label for={id}>`, `<.field>`, au `aria-label` kwenye sifa.

## Marejeo ya API

### `<.switch>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` | `string` | `nil` | id ya swichi. Ukiweka `field`, inachukuliwa kutoka kwenye uga. |
| `name` | `string` | `—` | jina ambalo kivinjari kinatuma. Ukiweka `field`, linatoka kwenye uga. |
| `value` | `any` | `—` | thamani ya fomu: `true` au `"true"` inaiwasha swichi. Ukiweka `field`, inatoka kwenye uga. |
| `field` | `Phoenix.HTML.FormField` | `—` | uga wa fomu, kama `@form[:notifications]`. Unatoa id, jina, hali na `aria-invalid`. |
| `checked` | `any` | `nil` | hali. Ikiwa `nil`, inasomwa kutoka `value`. |
| `size` | `"default" \| "sm" \| "lg"` | `"default"` | `sm`, `default` au `lg`. |
| `on_icon` | `string` | `nil` | An icon on the thumb when on, such as `check`. For `default` and `lg`. |
| `off_icon` | `string` | `nil` | An icon on the thumb when off, such as `x`. |
| `hidden_input` | `boolean` | `true` | tuma `"false"` kutoka kwa input iliyofichwa swichi ikiwa imezimwa, kama Phoenix inavyofanya. |
| `disabled` | `boolean` | `false` | inazima swichi. |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa baada ya madarasa ya msingi, kwenye `input`. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye `input`: `aria-*` (kama `aria-label`), `phx-*`. |

## Marejeo ya API (Go)

### `ui.Switch`

`Switch(p SwitchProps)`

Switch is a native toggle switch.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Control.ID` | `string` | Id ya kidhibiti, ambayo lebo yake inaielekezea. |
| `Control.Name` | `string` | Jina la sehemu kwenye fomu. |
| `Control.Value` | `string` | Thamani inayoonyesha. |
| `Control.DescribedBy` | `string` | DescribedBy holds the ids of the description and of the error. |
| `Control.Invalid` | `bool` | Kama thamani ina kosa. |
| `Control.Disabled` | `bool` | Kama kimezimwa. |
| `Checked` | `bool` | Checked sets the on/off state. When false, Value "true" or "on" also turns it on. |
| `Size` | `string` | `sm`, `default` au `lg`. |
| `OnIcon` | `string` | OnIcon and OffIcon draw Lucide icons on the thumb when on or off. |
| `OffIcon` | `string` |  |
| `NoHiddenInput` | `bool` | NoHiddenInput omits the hidden "false" input emitted by default when Name is set. |
| `Class` | `string` | madarasa ya ziada. Yanaunganishwa baada ya madarasa ya msingi, kwenye `input`. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

## Kibodi

Mtindo: Switch

| Kitufe | Kitendo |
| --- | --- |
| `Space` | Huiwasha au kuizima swichi |
