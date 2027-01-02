# Date Input

Tarehe inayoandikwa sehemu kwa sehemu, siku kwanza, yenye kalenda pembeni ukitaka.

```elixir
defmodule MyAppWeb.DateInputBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DateInput
  import MyAppWeb.Components.UI.Label

  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-xs gap-6">
      <div class="grid gap-2">
        <.label id={"#{@id}-birth-label"} for={"#{@id}-birth"}>
          Date of birth
        </.label>
        <.date_input id={"#{@id}-birth"} name="birth" value="1994-03-08" />
      </div>
      <div class="grid gap-2">
        <.label id={"#{@id}-issued-label"} for={"#{@id}-issued"}>
          Date of issue
        </.label>
        <.date_input id={"#{@id}-issued"} name="issued" />
      </div>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ dateInputBasic() {
	<div id="example" class="grid w-full max-w-xs gap-6">
		<div class="grid gap-2">
			@ui.Label(ui.LabelProps{ID: "example-birth-label", For: "example-birth"}) {
				Date of birth
			}
			@ui.DateInput(ui.DateInputProps{
				Control: ui.Control{ID: "example-birth", Name: "birth", Value: "1994-03-08"},
			})
		</div>
		<div class="grid gap-2">
			@ui.Label(ui.LabelProps{ID: "example-issued-label", For: "example-issued"}) {
				Date of issue
			}
			@ui.DateInput(ui.DateInputProps{
				Control: ui.Control{ID: "example-issued", Name: "issued"},
			})
		</div>
	</div>
}
```

## Usakinishaji

```bash
mix moja_ui.add date_input
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

```heex
<.date_input id="born" name="born" label="Tarehe ya kuzaliwa" />
```

Thamani inayotumwa ni tarehe ya ISO.

## Ufikikaji

Kila sehemu ya tarehe inaandikwa peke yake na kutangazwa kwa jina.

## Date input au date picker

Andika kwa `date_input` tarehe ikijulikana. Chagua kwa `date_picker` siku ya wiki ikiwa muhimu.

## Mifano

### Pamoja na kalenda

Sehemu ya kuandika yenye kalenda kando yake.

```elixir
defmodule MyAppWeb.DateInputCalendar do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DateInput
  import MyAppWeb.Components.UI.Label

  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-xs gap-2">
      <.label id={"#{@id}-travel-label"} for={"#{@id}-travel"}>
        Travel date
      </.label>
      <.date_input id={"#{@id}-travel"} name="travel" value="2026-12-22" calendar />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ dateInputCalendar() {
	<div id="example" class="grid w-full max-w-xs gap-2">
		@ui.Label(ui.LabelProps{ID: "example-travel-label", For: "example-travel"}) {
			Travel date
		}
		@ui.DateInput(ui.DateInputProps{
			Control:  ui.Control{ID: "example-travel", Name: "travel", Value: "2026-12-22"},
			Calendar: true,
		})
	</div>
}
```

### Ndani ya kipindi

Tarehe za ndani ya kipindi tu zinakubaliwa.

```elixir
defmodule MyAppWeb.DateInputBounds do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DateInput
  import MyAppWeb.Components.UI.Label

  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-xs gap-2">
      <.label id={"#{@id}-delivery-label"} for={"#{@id}-delivery"}>
        Delivery date
      </.label>
      <.date_input
        id={"#{@id}-delivery"}
        name="delivery"
        min="2027-01-04"
        max="2027-03-31"
        calendar
      />
      <p class="text-sm text-muted-foreground">
        From 4 January to 31 March 2027.
      </p>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ dateInputBounds() {
	<div id="example" class="grid w-full max-w-xs gap-2">
		@ui.Label(ui.LabelProps{ID: "example-delivery-label", For: "example-delivery"}) {
			Delivery date
		}
		@ui.DateInput(ui.DateInputProps{
			Control:  ui.Control{ID: "example-delivery", Name: "delivery"},
			Min:      "2027-01-04",
			Max:      "2027-03-31",
			Calendar: true,
		})
		<p class="text-sm text-muted-foreground">
			From 4 January to 31 March 2027.
		</p>
	</div>
}
```

### Ndani ya fomu

Inatumwa na fomu na kukaguliwa.

```elixir
defmodule MyAppWeb.DateInputForm do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.DateInput
  import MyAppWeb.Components.UI.Field

  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:form, fn -> to_form(%{"on" => ""}, as: "booking") end)
     |> assign_new(:saved, fn -> nil end)}
  end

  def handle_event("validate", %{"booking" => params}, socket) do
    {:noreply, assign(socket, form: to_form(params, as: "booking", errors: errors(params)))}
  end

  def handle_event("save", %{"booking" => params}, socket) do
    # A submit counts the field as used, so its error shows.
    params = Map.reject(params, fn {key, _} -> String.starts_with?(key, "_unused_") end)

    case errors(params) do
      [] ->
        {:noreply, assign(socket, saved: params["on"], form: to_form(params, as: "booking"))}

      errors ->
        {:noreply,
         assign(socket, saved: nil, form: to_form(params, as: "booking", errors: errors))}
    end
  end

  defp errors(%{"on" => ""}), do: [on: {"can't be blank", []}]
  defp errors(_params), do: []

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xs">
      <.form
        for={@form}
        id={"#{@id}-form"}
        phx-change="validate"
        phx-submit="save"
        phx-target={@myself}
        class="grid gap-6"
      >
        <.field
          :let={c}
          field={@form[:on]}
          label="Appointment date"
          description="The day you would like to come."
        >
          <.date_input {c} calendar />
        </.field>
        <.button type="submit" class="w-fit">Save</.button>
        <p :if={@saved} id={"#{@id}-saved"} role="status" class="text-sm font-medium">
          Saved: <span dir="ltr">{@saved}</span>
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
	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openDateInputForm() Example { return &dateInputForm{} }

type dateInputForm struct {
	on    string
	saved string
	used  bool
}

func (d *dateInputForm) handle(e *Event) {
	d.on = e.get("booking[on]")
	switch e.Name {
	case "validate":
		d.used = moja.Used(e.Form, "booking[on]")
	case "save":
		d.used = true
		if d.on != "" {
			d.saved = d.on
		} else {
			d.saved = ""
		}
	}
}

templ (d *dateInputForm) view() {
	{{
		field := ui.FieldProps{
			ID:          "booking_on",
			Name:        "booking[on]",
			Value:       d.on,
			Label:       "Appointment date",
			Description: "The day you would like to come.",
		}
		if d.used && d.on == "" {
			field.Errors = []string{"can't be blank"}
		}
	}}
	<div id="example" class="w-full max-w-xs">
		<form
			id="example-form"
			{ moja.On("change", moja.Post("validate"))... }
			{ moja.On("submit", moja.Post("save"))... }
			class="grid gap-6"
		>
			@ui.Field(field) {
				@ui.DateInput(ui.DateInputProps{Control: field.Control(), Calendar: true})
			}
			@ui.Button(ui.ButtonProps{Type: "submit", Class: "w-fit"}) {
				Save
			}
			if d.saved != "" {
				<p id="example-saved" role="status" class="text-sm font-medium">
					Saved: <span dir="ltr">{ d.saved }</span>
				</p>
			}
		</form>
	</div>
}
```

### Thamani iliyowekwa na seva

Seva inaweka tarehe.

```elixir
defmodule MyAppWeb.DateInputServerValue do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.DateInput
  import MyAppWeb.Components.UI.Label

  def mount(socket), do: {:ok, assign(socket, tick: 0, value: nil, changes: 0)}

  def handle_event("set", %{"to" => value}, socket) do
    {:noreply, assign(socket, :value, if(value == "", do: nil, else: value))}
  end

  # phx-change on the form: the person's typing.
  def handle_event("changed", %{"date" => value}, socket) do
    {:noreply, assign(socket, value: value, changes: socket.assigns.changes + 1)}
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-xs flex-col gap-4">
      <form id={"#{@id}-form"} phx-change="changed" phx-target={@myself} class="grid gap-2">
        <.label id={"#{@id}-date-label"} for={"#{@id}-date"}>
          Due date
        </.label>
        <.date_input id={"#{@id}-date"} name="date" value={@value} calendar />
      </form>
      <div class="flex flex-wrap gap-2">
        <.button
          variant="outline"
          size="sm"
          id={"#{@id}-set"}
          phx-click="set"
          phx-value-to="2027-02-15"
          phx-target={@myself}
        >
          Set a date
        </.button>
        <.button
          variant="outline"
          size="sm"
          id={"#{@id}-clear"}
          phx-click="set"
          phx-value-to=""
          phx-target={@myself}
        >
          Clear
        </.button>
      </div>
      <p class="text-sm text-muted-foreground">
        Value on the server:
        <span id={"#{@id}-value"} dir="ltr" class="font-medium text-foreground">{@value}</span>
        <span id={"#{@id}-changes"} class="sr-only">{@changes}</span>
        <span id={"#{@id}-tick"} class="sr-only">{@tick}</span>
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
	"strconv"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openDateInputServerValue() Example { return &dateInputServerValue{} }

type dateInputServerValue struct {
	value          string
	changes, count int
}

func (d *dateInputServerValue) tick(n int) { d.count = n }

func (d *dateInputServerValue) handle(e *Event) {
	switch e.Name {
	case "set":
		d.value = e.get("to")
	case "changed":
		d.value = e.get("date")
		d.changes++
	}
}

templ (d *dateInputServerValue) view() {
	<div id="example" class="flex w-full max-w-xs flex-col gap-4">
		<form id="example-form" { moja.On("change", moja.Post("changed"))... } class="grid gap-2">
			@ui.Label(ui.LabelProps{ID: "example-date-label", For: "example-date"}) {
				Due date
			}
			@ui.DateInput(ui.DateInputProps{
				Control:  ui.Control{ID: "example-date", Name: "date", Value: d.value},
				Calendar: true,
			})
		</form>
		<div class="flex flex-wrap gap-2">
			@ui.Button(ui.ButtonProps{
				Variant: "outline", Size: "sm", ID: "example-set",
				Attrs: moja.Attrs(moja.OnClick(moja.Post("set")), templ.Attributes{"phx-value-to": "2027-02-15"}),
			}) {
				Set a date
			}
			@ui.Button(ui.ButtonProps{
				Variant: "outline", Size: "sm", ID: "example-clear",
				Attrs: moja.Attrs(moja.OnClick(moja.Post("set")), templ.Attributes{"phx-value-to": ""}),
			}) {
				Clear
			}
		</div>
		<p class="text-sm text-muted-foreground">
			Value on the server:
			<span id="example-value" dir="ltr" class="font-medium text-foreground">{ d.value }</span>
			<span id="example-changes" class="sr-only">{ strconv.Itoa(d.changes) }</span>
			<span id="example-tick" class="sr-only">{ strconv.Itoa(d.count) }</span>
		</p>
	</div>
}
```

### Kulia kwenda kushoto

Lebo inaanzia kulia.

```elixir
defmodule MyAppWeb.DateInputRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DateInput
  import MyAppWeb.Components.UI.Label

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="grid w-full max-w-xs gap-2 p-6">
      <.label for="date-input-rtl">Delivery date</.label>
      <.date_input
        id="date-input-rtl"
        name="date"
        value="2027-03-10"
        label="Delivery date"
      />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ dateInputRTL() {
	<div id="example" dir="rtl" class="grid w-full max-w-xs gap-2 p-6">
		@ui.Label(ui.LabelProps{For: "date-input-rtl"}) {
			Delivery date
		}
		@ui.DateInput(ui.DateInputProps{
			Control: ui.Control{ID: "date-input-rtl", Name: "date", Value: "2027-03-10"},
			Label:   "Delivery date",
		})
	</div>
}
```

## Kuhusu

Sehemu ni zile za `time_input` (hook yetu), na `calendar` huongeza kitufe kinachofungua `calendar` ndani ya `popover`.

```heex
<.field :let={c} field={@form[:born_on]} label="Tarehe ya kuzaliwa">
  <.date_input {c} calendar />
</.field>
```

Mpangilio wa sehemu unafuata lugha ya ukurasa. `order="mdy"` au `"ymd"` huchagua mpangilio kwa uga mmoja.

Seva hupokea tarehe ya ISO (`"2026-12-22"`) kupitia `<input hidden>`. Tarehe isiyokamilika, isiyokuwepo, au iliyo nje ya `min` na `max` hutumwa kama `""`; kijenzi hueleza tatizo chini ya kisanduku na fomu haitumwi nayo. Unaweza pia kubandika tarehe.

Kisanduku ni kundi linalopewa jina na `"<id>-label"`. Sehemu ya kwanza ina `id` unayotoa.

## Marejeo ya API

### `<.date_input>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` | `string` | `nil` | id ya sehemu ya kwanza. Inahitajika kama hakuna `field`. |
| `field` | `Phoenix.HTML.FormField` | `nil` | uga wa fomu, unatoa id, jina, thamani na makosa. |
| `name` | `string` | `nil` | jina ambalo thamani hutumwa nalo. |
| `value` | `any` | `nil` | tarehe, `"2026-12-22"` au `Date`; `nil` kama hakuna. |
| `min` | `any` | `nil` | tarehe ya mapema kabisa. |
| `max` | `any` | `nil` | tarehe ya mwisho kabisa. |
| `order` | `nil \| "dmy" \| "mdy" \| "ymd"` | `nil` | mpangilio wa sehemu. Chaguo-msingi ni wa lugha ya ukurasa, siku kwanza. |
| `calendar` | `boolean` | `false` | huongeza kitufe cha kufungua kalenda. |
| `caption` | `"label" \| "dropdown"` | `"dropdown"` | kichwa cha kalenda, kama kwenye `calendar`. |
| `size` | `"default" \| "sm"` | `"default"` | `default` au `sm`. |
| `disabled` | `boolean` | `false` | huzima sehemu na kitufe. |
| `required` | `boolean` | `false` | sehemu lazima zijazwe. |
| `label` | `string` | `nil` | jina la kundi pale ambapo hakuna lebo inayoonekana. |
| `class` | `any` | `nil` | huunganishwa na madarasa ya kisanduku. |
| `rest` | `global` | `—` | sifa nyingine za kipengele cha nje. |

## Marejeo ya API (Go)

### `ui.DateInput`

`DateInput(p DateInputProps)`

DateInput is a date field made of spin-button parts for day, month and year.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Control.ID` | `string` | Control.ID is the id of the first part, so a Label's For focuses it. |
| `Control.Name` | `string` | Jina la sehemu kwenye fomu. |
| `Control.Value` | `string` | Thamani inayoonyesha. |
| `Control.DescribedBy` | `string` | DescribedBy holds the ids of the description and of the error. |
| `Control.Invalid` | `bool` | Kama thamani ina kosa. |
| `Control.Disabled` | `bool` | Kama kimezimwa. |
| `Min` | `string` | tarehe ya mapema kabisa. |
| `Max` | `string` | tarehe ya mwisho kabisa. |
| `Order` | `string` | mpangilio wa sehemu. Chaguo-msingi ni wa lugha ya ukurasa, siku kwanza. |
| `Calendar` | `bool` | huongeza kitufe cha kufungua kalenda. |
| `Caption` | `string` | kichwa cha kalenda, kama kwenye `calendar`. |
| `Size` | `string` | `default` au `sm`. |
| `Required` | `bool` | sehemu lazima zijazwe. |
| `Label` | `string` | jina la kundi pale ambapo hakuna lebo inayoonekana. |
| `Class` | `string` | huunganishwa na madarasa ya kisanduku. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

## Kibodi

Mtindo: Spin Button

| Kitufe | Kitendo |
| --- | --- |
| `ArrowUp`, `ArrowDown` | Huongeza au hupunguza sehemu kwa moja, ikizunguka mwishoni |
| `ArrowLeft`, `ArrowRight` | Huhamia sehemu iliyotangulia au inayofuata |
| `Home`, `End` | Huweka thamani ya chini au ya juu ya sehemu |
| `0` to `9` | Huandika sehemu, kisha huendelea ikikamilika |
| `/` | Huhamia sehemu inayofuata |
| `Backspace` | Hufuta tarakimu ya mwisho; kwenye sehemu tupu, hurudi nyuma |
| `Delete` | Hufuta sehemu |
| `Enter`, `Space` | Kwenye kitufe cha kalenda: hufungua kalenda; kwenye siku: huichagua |
| `Escape` | Hufunga kalenda na kurudi kwenye kitufe chake |
