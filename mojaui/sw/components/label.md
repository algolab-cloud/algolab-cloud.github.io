# Label

Maandishi yanayotaja kidhibiti cha fomu, yanafifia kando ya kilichozimwa.

```elixir
defmodule MyAppWeb.LabelInField do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Input

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.field
        :let={c}
        id={"#{@id}-ref"}
        label="Order reference"
        description="Printed at the top of your receipt."
      >
        <.input {c} name="reference" />
      </.field>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ labelInField() {
	{{
		ref := ui.FieldProps{
			ID:          "example-ref",
			Name:        "reference",
			Label:       "Order reference",
			Description: "Printed at the top of your receipt.",
		}
	}}
	<div id="example" class="w-full max-w-sm">
		@ui.Field(ref) {
			@ui.Input(ui.InputProps{Control: ref.Control()})
		}
	</div>
}
```

## Usakinishaji

```bash
mix moja_ui.add label
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

```heex
<.label for="name">Jina</.label>
<.input id="name" name="name" />
```

## Label au field

Tumia `label/1` unapopanga kidhibiti mwenyewe. `field/1` inakuandikia lebo, maelezo na kosa.

## Mifano

### Lebo

Lebo iliyounganishwa na kidhibiti chake kwa for.

```elixir
defmodule MyAppWeb.LabelBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Input
  import MyAppWeb.Components.UI.Label

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <div class="grid gap-2">
        <.label for={"#{@id}-name"}>Full name</.label>
        <.input id={"#{@id}-name"} placeholder="Amina Juma" />
      </div>
      <div class="group grid gap-2" data-disabled="true">
        <.label for={"#{@id}-phone"}>
          Phone, dimmed in a disabled group
        </.label>
        <.input id={"#{@id}-phone"} type="tel" disabled />
      </div>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ labelBasic() {
	<div id="example" class="grid w-full max-w-sm gap-6">
		<div class="grid gap-2">
			@ui.Label(ui.LabelProps{For: "example-name"}) {
				Full name
			}
			@ui.Input(ui.InputProps{
				Control: ui.Control{ID: "example-name"},
				Attrs:   templ.Attributes{"placeholder": "Amina Juma"},
			})
		</div>
		<div class="group grid gap-2" data-disabled="true">
			@ui.Label(ui.LabelProps{For: "example-phone"}) {
				Phone, dimmed in a disabled group
			}
			@ui.Input(ui.InputProps{
				Control: ui.Control{ID: "example-phone", Disabled: true},
				Type:    "tel",
			})
		</div>
	</div>
}
```

### Pamoja na kisanduku cha kuteua

Kubonyeza lebo kunateua kisanduku.

```elixir
defmodule MyAppWeb.LabelCheckbox do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Checkbox
  import MyAppWeb.Components.UI.Label

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex items-center gap-2">
      <.checkbox id={"#{@id}-news"} name="news" />
      <.label for={"#{@id}-news"}>Send me price changes</.label>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ labelCheckbox() {
	<div id="example" class="flex items-center gap-2">
		@ui.Checkbox(ui.CheckboxProps{Control: ui.Control{ID: "example-news", Name: "news"}})
		@ui.Label(ui.LabelProps{For: "example-news"}) {
			Send me price changes
		}
	</div>
}
```

### Kulia kwenda kushoto

Lebo inajipanga na mwanzo wa kidhibiti chake.

```elixir
defmodule MyAppWeb.LabelRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Input
  import MyAppWeb.Components.UI.Label

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" lang="ar" class="grid w-full max-w-sm gap-2">
      <.label for={"#{@id}-name"}>{"الاسم الكامل"}</.label>
      <.input id={"#{@id}-name"} name="name_ar" />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ labelRTL() {
	<div id="example" dir="rtl" lang="ar" class="grid w-full max-w-sm gap-2">
		@ui.Label(ui.LabelProps{For: "example-name"}) {
			الاسم الكامل
		}
		@ui.Input(ui.InputProps{Control: ui.Control{ID: "example-name", Name: "name_ar"}})
	</div>
}
```

## Kuhusu

HTML tu, hakuna JavaScript. Inatoa `<label>` asilia, kwa hiyo kuibofya kunahamishia kitovu kwenye kidhibiti chake, na kisoma-skrini kinaitamka pamoja na kidhibiti. Haitaji mtindo wa APG.

Weka `id` ya kidhibiti kwenye `for`. Kidhibiti kilicho ndani ya lebo hakihitaji `for`. Ndani ya `<.field>` lebo inachorwa kwa ajili yako.

Lebo inafifia kando ya kidhibiti kilichozimwa: mpe kidhibiti darasa la `peer` na uweke lebo baada yake, au funika vyote kwa kipengele chenye darasa la `group` na `data-disabled="true"`.

## Marejeo ya API

### `<.label>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `for` | `string` | `nil` | `id` ya kidhibiti ambacho lebo hii inakitaja. |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa baada ya madarasa ya msingi, kwa hiyo yako yanashinda. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye `label`. `data-slot` ni `"label"` kwa chaguo-msingi. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maandishi ya lebo. |

## Marejeo ya API (Go)

### `ui.Label`

`Label(p LabelProps)`

Label is the text that names a form control.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | Id ya elementi. |
| `For` | `string` | `id` ya kidhibiti ambacho lebo hii inakitaja. |
| `Slot` | `string` |  |
| `Class` | `string` | madarasa ya ziada. Yanaunganishwa baada ya madarasa ya msingi, kwa hiyo yako yanashinda. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

## Kibodi

Mtindo: hakuna

Haina vitufe vyake yenyewe. Haipati kitovu cha kibodi; kuiwasha kunahamishia kitovu kwenye kidhibiti chake.
