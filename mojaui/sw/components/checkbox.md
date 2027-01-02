# Checkbox

Kisanduku cha kuteua asilia katika umbo la shadcn, chenye id, jina, hali na hali ya kosa kutoka kwa uga wa fomu.

```elixir
defmodule MyAppWeb.CheckboxBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Checkbox
  import MyAppWeb.Components.UI.Label

  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <div class="flex items-center gap-3">
        <.checkbox id={"#{@id}-terms"} name="terms" />
        <.label for={"#{@id}-terms"}>Accept terms and conditions</.label>
      </div>
      <div class="flex items-center gap-3">
        <.checkbox id={"#{@id}-news"} name="news" checked />
        <.label for={"#{@id}-news"}>Send me the newsletter</.label>
      </div>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ checkboxBasic() {
	<div id="example" class="grid w-full max-w-sm gap-6">
		<div class="flex items-center gap-3">
			@ui.Checkbox(ui.CheckboxProps{Control: ui.Control{ID: "example-terms", Name: "terms"}})
			@ui.Label(ui.LabelProps{For: "example-terms"}) {
				Accept terms and conditions
			}
		</div>
		<div class="flex items-center gap-3">
			@ui.Checkbox(ui.CheckboxProps{Control: ui.Control{ID: "example-news", Name: "news"}, Checked: true})
			@ui.Label(ui.LabelProps{For: "example-news"}) {
				Send me the newsletter
			}
		</div>
	</div>
}
```

## Usakinishaji

```bash
mix moja_ui.add checkbox
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

```heex
<.field :let={c} id="news" name="news" orientation="horizontal" label="Nitumie habari">
  <.checkbox {c} />
</.field>
```

Kikiwa hakina alama, kisanduku kimoja hutuma `"false"`, kwa hiyo sehemu ipo kila wakati.

## Ufikikaji

Kila kisanduku kiwe na lebo, au `aria-label` kwenye jedwali. `Space` huweka alama.

## Checkbox au switch

`checkbox` huchaguliwa kisha hutumwa. `switch` hufanya kazi mara moja.

## Mifano

### Alama kwenye seva

Seva inashikilia hali na kusoma kila badiliko.

```elixir
defmodule MyAppWeb.CheckboxCheckedState do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Checkbox
  import MyAppWeb.Components.UI.Label

  def mount(socket), do: {:ok, assign(socket, tick: 0, on: true)}

  def handle_event("toggle", params, socket),
    do: {:noreply, assign(socket, :on, params["on"] == "true")}

  def render(assigns) do
    ~H"""
    <div id={@id} class="grid gap-3 p-6">
      <form
        id="checkbox-checked-form"
        phx-change="toggle"
        phx-target={@myself}
        class="flex items-center gap-3"
      >
        <.checkbox id="checkbox-checked" name="on" checked={@on} />
        <.label for="checkbox-checked">
          Accept calls outside working hours
        </.label>
      </form>
      <p role="status" class="text-sm text-muted-foreground">
        {if @on,
          do: "The server sees it ticked.",
          else: "The server sees it empty."}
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

func openCheckboxCheckedState() Example { return &checkboxCheckedState{on: true} }

type checkboxCheckedState struct{ on bool }

func (c *checkboxCheckedState) handle(e *Event) {
	c.on = e.get("on") == "true"
}

templ (c *checkboxCheckedState) view() {
	<div id="example" class="grid gap-3 p-6">
		<form
			id="checkbox-checked-form"
			{ moja.On("change", moja.Post("toggle"))... }
			class="flex items-center gap-3"
		>
			@ui.Checkbox(ui.CheckboxProps{Control: ui.Control{ID: "checkbox-checked", Name: "on"}, Checked: c.on})
			@ui.Label(ui.LabelProps{For: "checkbox-checked"}) {
				Accept calls outside working hours
			}
		</form>
		<p role="status" class="text-sm text-muted-foreground">
			if c.on {
				The server sees it ticked.
			} else {
				The server sees it empty.
			}
		</p>
	</div>
}
```

### Na maelezo

Mstari chini ya lebo unaeleza kinachotokea ukiweka alama.

```elixir
defmodule MyAppWeb.CheckboxDescription do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Checkbox
  import MyAppWeb.Components.UI.Field

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm p-6">
      <.field
        :let={c}
        id="checkbox-description"
        orientation="horizontal"
        label="Weekly summary"
        description="We email you the week's calls every Monday."
      >
        <.checkbox {c} name="checkbox-description" checked />
      </.field>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ checkboxDescription() {
	{{
		summary := ui.FieldProps{
			ID: "checkbox-description", Name: "checkbox-description", Orientation: "horizontal",
			Label: "Weekly summary", Description: "We email you the week's calls every Monday.",
		}
	}}
	<div id="example" class="w-full max-w-sm p-6">
		@ui.Field(summary) {
			@ui.Checkbox(ui.CheckboxProps{Control: summary.Control(), Checked: true})
		}
	</div>
}
```

### Si sahihi

Kisanduku na ujumbe vinaonyesha kinachohitaji kurekebishwa.

```elixir
defmodule MyAppWeb.CheckboxInvalid do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Checkbox
  import MyAppWeb.Components.UI.Field

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm p-6">
      <.field
        :let={c}
        id="checkbox-invalid"
        orientation="horizontal"
        label="Confirm the address is correct"
        errors={["Tick this box to continue."]}
      >
        <.checkbox {c} name="checkbox-invalid" />
      </.field>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ checkboxInvalid() {
	{{
		confirm := ui.FieldProps{
			ID: "checkbox-invalid", Name: "checkbox-invalid", Orientation: "horizontal",
			Label:  "Confirm the address is correct",
			Errors: []string{"Tick this box to continue."},
		}
	}}
	<div id="example" class="w-full max-w-sm p-6">
		@ui.Field(confirm) {
			@ui.Checkbox(ui.CheckboxProps{Control: confirm.Control()})
		}
	</div>
}
```

### Imezimwa

Visanduku visivyoweza kubadilishwa.

```elixir
defmodule MyAppWeb.CheckboxDisabled do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Checkbox
  import MyAppWeb.Components.UI.Label

  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <div class="group flex items-center gap-3" data-disabled="true">
        <.checkbox id={"#{@id}-off"} disabled />
        <.label for={"#{@id}-off"}>Not available</.label>
      </div>
      <div class="group flex items-center gap-3" data-disabled="true">
        <.checkbox id={"#{@id}-on"} disabled checked />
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

templ checkboxDisabled() {
	<div id="example" class="grid w-full max-w-sm gap-6">
		<div class="group flex items-center gap-3" data-disabled="true">
			@ui.Checkbox(ui.CheckboxProps{Control: ui.Control{ID: "example-off", Disabled: true}})
			@ui.Label(ui.LabelProps{For: "example-off"}) {
				Not available
			}
		</div>
		<div class="group flex items-center gap-3" data-disabled="true">
			@ui.Checkbox(ui.CheckboxProps{Control: ui.Control{ID: "example-on", Disabled: true}, Checked: true})
			@ui.Label(ui.LabelProps{For: "example-on"}) {
				Always on
			}
		</div>
	</div>
}
```

### Hali ya kati

Hali ya tatu kwa "baadhi ya vipengee".

```elixir
defmodule MyAppWeb.CheckboxIndeterminate do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Checkbox
  import MyAppWeb.Components.UI.Label

  @rows ~w(mon tue wed)

  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:picked, fn -> MapSet.new(["tue"]) end)}
  end

  # The server owns the state: "all" is on when every row is, off when none is,
  # and indeterminate in between.
  def handle_event("toggle_all", _params, socket) do
    picked =
      if MapSet.size(socket.assigns.picked) == length(@rows),
        do: MapSet.new(),
        else: MapSet.new(@rows)

    {:noreply, assign(socket, :picked, picked)}
  end

  def handle_event("toggle", %{"row" => row}, socket) do
    picked = socket.assigns.picked

    picked =
      if MapSet.member?(picked, row),
        do: MapSet.delete(picked, row),
        else: MapSet.put(picked, row)

    {:noreply, assign(socket, :picked, picked)}
  end

  def render(assigns) do
    count = MapSet.size(assigns.picked)

    assigns =
      assigns
      |> assign(:rows, [
        {"mon", "Monday"},
        {"tue", "Tuesday"},
        {"wed", "Wednesday"}
      ])
      |> assign(:all?, count == length(@rows))
      |> assign(:some?, count > 0 and count < length(@rows))

    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-3">
      <div class="flex items-center gap-3">
        <.checkbox
          id={"#{@id}-all"}
          checked={@all?}
          indeterminate={@some?}
          phx-click="toggle_all"
          phx-target={@myself}
        />
        <.label for={"#{@id}-all"}>All days</.label>
      </div>
      <div :for={{row, name} <- @rows} class="ms-7 flex items-center gap-3">
        <.checkbox
          id={"#{@id}-#{row}"}
          checked={MapSet.member?(@picked, row)}
          phx-click="toggle"
          phx-value-row={row}
          phx-target={@myself}
        />
        <.label for={"#{@id}-#{row}"}>{name}</.label>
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
	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openCheckboxIndeterminate() Example {
	return &checkboxIndeterminate{picked: map[string]bool{"tue": true}}
}

type checkboxIndeterminate struct {
	picked map[string]bool
}

func (c *checkboxIndeterminate) handle(e *Event) {
	switch e.Name {
	case "toggle_all":
		if len(c.picked) == len(checkboxIndeterminateRows) {
			c.picked = map[string]bool{}
		} else {
			c.picked = map[string]bool{"mon": true, "tue": true, "wed": true}
		}
	case "toggle":
		row := e.get("row")
		if c.picked[row] {
			delete(c.picked, row)
		} else if row != "" {
			c.picked[row] = true
		}
	}
}

templ (c *checkboxIndeterminate) view() {
	{{ count := len(c.picked) }}
	{{
		rows := []struct{ id, name string }{
			{"mon", "Monday"},
			{"tue", "Tuesday"},
			{"wed", "Wednesday"},
		}
	}}
	<div id="example" class="grid w-full max-w-sm gap-3">
		<div class="flex items-center gap-3">
			@ui.Checkbox(ui.CheckboxProps{
				Control:       ui.Control{ID: "example-all"},
				Checked:       count == len(rows),
				Indeterminate: count > 0 && count < len(rows),
				Attrs:         moja.OnClick(moja.Post("toggle_all")),
			})
			@ui.Label(ui.LabelProps{For: "example-all"}) {
				All days
			}
		</div>
		for _, row := range rows {
			<div class="ms-7 flex items-center gap-3">
				@ui.Checkbox(ui.CheckboxProps{
					Control: ui.Control{ID: "example-" + row.id},
					Checked: c.picked[row.id],
					Attrs:   moja.Attrs(moja.OnClick(moja.Post("toggle")), templ.Attributes{"phx-value-row": row.id}),
				})
				@ui.Label(ui.LabelProps{For: "example-" + row.id}) {
					{ row.name }
				}
			</div>
		}
	</div>
}

var checkboxIndeterminateRows = []string{"mon", "tue", "wed"}
```

### Kikundi

Visanduku kadhaa chini ya kichwa kimoja, vinavyotumwa kama orodha.

```elixir
defmodule MyAppWeb.CheckboxGroup do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Checkbox
  import MyAppWeb.Components.UI.Label

  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <fieldset class="grid gap-3">
        <legend class="mb-3 text-sm font-medium">Tell me about</legend>
        <div
          :for={
            {value, label} <- [
              {"missed", "Missed calls"},
              {"voicemail", "Voice messages"},
              {"billing", "Bills and receipts"}
            ]
          }
          class="flex items-center gap-3"
        >
          <.checkbox
            id={"checkbox-group-" <> value}
            name="about[]"
            value={value}
            checked={value != "billing"}
          />
          <.label for={"checkbox-group-" <> value}>{label}</.label>
        </div>
      </fieldset>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ checkboxGroup() {
	{{
		items := []struct{ value, label string }{
			{"missed", "Missed calls"},
			{"voicemail", "Voice messages"},
			{"billing", "Bills and receipts"},
		}
	}}
	<div id="example" class="p-6">
		<fieldset class="grid gap-3">
			<legend class="mb-3 text-sm font-medium">Tell me about</legend>
			for _, item := range items {
				<div class="flex items-center gap-3">
					@ui.Checkbox(ui.CheckboxProps{
						Control: ui.Control{ID: "checkbox-group-" + item.value, Name: "about[]", Value: item.value},
						Checked: item.value != "billing",
					})
					@ui.Label(ui.LabelProps{For: "checkbox-group-" + item.value}) {
						{ item.label }
					}
				</div>
			}
		</fieldset>
	</div>
}
```

### Ndani ya jedwali

Mistari huchaguliwa kwa kisanduku chake na kimoja cha yote.

```elixir
defmodule MyAppWeb.CheckboxTable do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Checkbox
  import MyAppWeb.Components.UI.Table

  def mount(socket), do: {:ok, assign(socket, tick: 0, picked: MapSet.new(["1"]))}

  def handle_event("pick", %{"row" => id}, socket) do
    picked = socket.assigns.picked

    picked =
      if MapSet.member?(picked, id), do: MapSet.delete(picked, id), else: MapSet.put(picked, id)

    {:noreply, assign(socket, :picked, picked)}
  end

  def handle_event("all", _params, socket) do
    picked = if MapSet.size(socket.assigns.picked) == 3, do: [], else: ["1", "2", "3"]
    {:noreply, assign(socket, :picked, MapSet.new(picked))}
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md p-6">
      <.table>
        <.table_header>
          <.table_row>
            <.table_head class="w-8">
              <.checkbox
                id="checkbox-table-all"
                aria-label="Select all rows"
                checked={MapSet.size(@picked) == 3}
                indeterminate={MapSet.size(@picked) in 1..2}
                phx-click="all"
                phx-target={@myself}
              />
            </.table_head>
            <.table_head>Name</.table_head>
            <.table_head>Branch</.table_head>
          </.table_row>
        </.table_header>
        <.table_body>
          <.table_row
            :for={
              {id, name, branch} <- [
                {"1", "Amina Juma", "Central"},
                {"2", "Baraka Mushi", "North"},
                {"3", "Neema Kileo", "South"}
              ]
            }
            data-state={MapSet.member?(@picked, id) && "selected"}
          >
            <.table_cell>
              <.checkbox
                id={"checkbox-table-" <> id}
                aria-label={gettext("Select %{name}", name: name)}
                checked={MapSet.member?(@picked, id)}
                phx-click="pick"
                phx-value-row={id}
                phx-target={@myself}
              />
            </.table_cell>
            <.table_cell class="font-medium">{name}</.table_cell>
            <.table_cell>{branch}</.table_cell>
          </.table_row>
        </.table_body>
      </.table>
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

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openCheckboxTable() Example { return &checkboxTable{picked: map[string]bool{"1": true}} }

type checkboxTable struct {
	picked map[string]bool
}

func (c *checkboxTable) handle(e *Event) {
	switch e.Name {
	case "pick":
		id := e.get("row")
		if c.picked[id] {
			delete(c.picked, id)
		} else if id != "" {
			c.picked[id] = true
		}
	case "all":
		if len(c.picked) == 3 {
			c.picked = map[string]bool{}
		} else {
			c.picked = map[string]bool{"1": true, "2": true, "3": true}
		}
	}
}

templ (c *checkboxTable) view() {
	{{
		rows := []struct{ id, name, branch string }{
			{"1", "Amina Juma", "Central"},
			{"2", "Baraka Mushi", "North"},
			{"3", "Neema Kileo", "South"},
		}
		count := len(c.picked)
	}}
	<div id="example" class="w-full max-w-md p-6">
		@ui.Table(ui.TableProps{}) {
			@ui.TableHeader(ui.PartProps{}) {
				@ui.TableRow(ui.TableRowProps{}) {
					@ui.TableHead(ui.PartProps{Class: "w-8"}) {
						@ui.Checkbox(ui.CheckboxProps{
							Control:       ui.Control{ID: "checkbox-table-all"},
							Checked:       count == 3,
							Indeterminate: count >= 1 && count <= 2,
							Attrs: moja.Attrs(
								moja.OnClick(moja.Post("all")),
								templ.Attributes{"aria-label": "Select all rows"},
							),
						})
					}
					@ui.TableHead(ui.PartProps{}) {
						Name
					}
					@ui.TableHead(ui.PartProps{}) {
						Branch
					}
				}
			}
			@ui.TableBody(ui.PartProps{}) {
				for _, row := range rows {
					@ui.TableRow(ui.TableRowProps{Attrs: checkboxTableRowAttrs(c.picked[row.id])}) {
						@ui.TableCell(ui.PartProps{}) {
							@ui.Checkbox(ui.CheckboxProps{
								Control: ui.Control{ID: "checkbox-table-" + row.id},
								Checked: c.picked[row.id],
								Attrs: moja.Attrs(
									moja.OnClick(moja.Post("pick")),
									templ.Attributes{
										"aria-label":    fmt.Sprintf("Select %v", row.name),
										"phx-value-row": row.id,
									},
								),
							})
						}
						@ui.TableCell(ui.PartProps{Class: "font-medium"}) {
							{ row.name }
						}
						@ui.TableCell(ui.PartProps{}) {
							{ row.branch }
						}
					}
				}
			}
		}
	</div>
}

func checkboxTableRowAttrs(selected bool) templ.Attributes {
	if selected {
		return templ.Attributes{"data-state": "selected"}
	}
	return nil
}
```

### Ndani ya uga

Lebo, maelezo na kosa kutoka field.

```elixir
defmodule MyAppWeb.CheckboxWithField do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Checkbox
  import MyAppWeb.Components.UI.Field

  def render(assigns) do
    assigns = assign(assigns, :errors, ["You must accept the terms."])

    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-8">
      <.field
        :let={c}
        id={"#{@id}-news"}
        orientation="horizontal"
        label="Send me the newsletter"
        description="One short email a month. Leave any time."
      >
        <.checkbox {c} name="news" />
      </.field>

      <.field
        :let={c}
        id={"#{@id}-terms"}
        orientation="horizontal"
        label="Accept terms and conditions"
        description="You can read them at any time."
        errors={@errors}
      >
        <.checkbox {c} name="terms" />
      </.field>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ checkboxWithField() {
	{{
		news := ui.FieldProps{
			ID: "example-news", Name: "news", Orientation: "horizontal",
			Label:       "Send me the newsletter",
			Description: "One short email a month. Leave any time.",
		}
	}}
	{{
		terms := ui.FieldProps{
			ID: "example-terms", Name: "terms", Orientation: "horizontal",
			Label:       "Accept terms and conditions",
			Description: "You can read them at any time.",
			Errors:      []string{"You must accept the terms."},
		}
	}}
	<div id="example" class="grid w-full max-w-sm gap-8">
		@ui.Field(news) {
			@ui.Checkbox(ui.CheckboxProps{Control: news.Control()})
		}
		@ui.Field(terms) {
			@ui.Checkbox(ui.CheckboxProps{Control: terms.Control()})
		}
	</div>
}
```

### Ukubwa, alama na rangi

Ukubwa tatu, tiki au msalaba, na rangi inayosema chaguo linafanya nini.

```elixir
defmodule MyAppWeb.CheckboxSizes do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Checkbox
  import MyAppWeb.Components.UI.Label

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-4">
      <div class="flex items-center gap-2">
        <.checkbox id={"#{@id}-small"} name="small" size="sm" checked />
        <.label for={"#{@id}-small"} class="text-xs">Small</.label>
      </div>
      <div class="flex items-center gap-2">
        <.checkbox id={"#{@id}-done"} name="done" tone="success" checked />
        <.label for={"#{@id}-done"}>Order delivered</.label>
      </div>
      <div class="flex items-center gap-2.5">
        <.checkbox
          id={"#{@id}-delete"}
          name="delete"
          size="lg"
          tone="destructive"
          mark="x"
          checked
        />
        <.label for={"#{@id}-delete"} class="text-base">
          Delete the draft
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

templ checkboxSizes() {
	<div id="example" class="grid w-full max-w-sm gap-4">
		<div class="flex items-center gap-2">
			@ui.Checkbox(ui.CheckboxProps{Control: ui.Control{ID: "example-small", Name: "small"}, Size: "sm", Checked: true})
			@ui.Label(ui.LabelProps{For: "example-small", Class: "text-xs"}) {
				Small
			}
		</div>
		<div class="flex items-center gap-2">
			@ui.Checkbox(ui.CheckboxProps{Control: ui.Control{ID: "example-done", Name: "done"}, Tone: "success", Checked: true})
			@ui.Label(ui.LabelProps{For: "example-done"}) {
				Order delivered
			}
		</div>
		<div class="flex items-center gap-2.5">
			@ui.Checkbox(ui.CheckboxProps{
				Control: ui.Control{ID: "example-delete", Name: "delete"},
				Size:    "lg", Tone: "destructive", Mark: "x", Checked: true,
			})
			@ui.Label(ui.LabelProps{For: "example-delete", Class: "text-base"}) {
				Delete the draft
			}
		</div>
	</div>
}
```

### Kulia kwenda kushoto

Kisanduku kinaanzia upande wa kulia.

```elixir
defmodule MyAppWeb.CheckboxRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Checkbox
  import MyAppWeb.Components.UI.Field

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="w-full max-w-sm p-6">
      <.field
        :let={c}
        id="checkbox-rtl"
        orientation="horizontal"
        label="Remember me"
        description="Stay signed in on this device."
      >
        <.checkbox {c} name="checkbox-rtl" />
      </.field>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ checkboxRtl() {
	{{
		remember := ui.FieldProps{
			ID: "checkbox-rtl", Name: "checkbox-rtl", Orientation: "horizontal",
			Label: "Remember me", Description: "Stay signed in on this device.",
		}
	}}
	<div id="example" dir="rtl" class="w-full max-w-sm p-6">
		@ui.Field(remember) {
			@ui.Checkbox(ui.CheckboxProps{Control: remember.Control()})
		}
	</div>
}
```

## Kuhusu

HTML tu, hakuna JavaScript. Kinatoa `<input type="checkbox">` asilia, kwa hiyo `Space` kinakibadilisha, fomu inakituma, na kisoma-skrini kinakitangaza bila msaada wowote. Alama ya tiki ni aikoni ya Lucide `check` ambayo CSS inaionyesha kisanduku kikiwa `:checked` (`peer-checked:`).

Umbo ni la shadcn: `size-4 rounded-xs border border-input shadow-xs`, na `bg-primary` pamoja na tiki kikiwa kimewashwa.

`size` ni `sm` (px 14), `default` (px 16) au `lg` (px 20). `mark` ni alama ya ndani, `check` au `x`; inachorwa kama mstari kisanduku kinapoteuliwa. `tone` ni rangi kikiteuliwa: `primary`, `success` kwa jambo lililokamilika, au `destructive` kwa kitu kitakachofutwa.

Ukiweka `field={@form[:terms]}`, id, jina na hali vinatoka kwenye uga wa fomu. Uga wa kweli/siyo kweli hutuma `"false"` kutoka kwa input iliyofichwa kwanza, kwa hiyo kisanduku ambacho hakijateuliwa bado kinamfikia seva, kama `<.input type="checkbox">` ya Phoenix. Ndani ya `<.field>` lebo, maelezo na maandishi ya kosa vinaunganishwa kwa ajili yako:

```heex
<.field :let={c} field={@form[:terms]} label="Kubali masharti" orientation="horizontal">
  <.checkbox {c} />
</.field>
```

### Hali

`checked` ndiyo hali. Isipowekwa, `value` inasomwa kama thamani ya fomu: `true` na `"true"` vinakiteua kisanduku. `value` yoyote nyingine ni maandishi ambayo kisanduku kinatuma kikiwa kimeteuliwa, kwa kundi la visanduku vyenye jina moja (`name="roles[]" value="admin"`); weka `checked` kwa hivyo, au acha thamani ya orodha ya `field` iamue. Kisanduku cha kundi hakitumi `"false"` iliyofichwa.

### Hali ya kati

`indeterminate` inaonyesha kistari badala ya tiki na inaweka `data-indeterminate="true"`. HTML haina sifa kwa hali hii, ina mali ya skripti tu, na `aria-checked="mixed"` ya ARIA hairuhusiwi kwenye kisanduku asilia ambacho mali yake ya skripti haijawekwa (axe inaripoti). Kwa hiyo kisoma-skrini kinaambiwa kupitia maelezo ya kisanduku: "Imechaguliwa kwa sehemu" (`dgettext`), yaliyounganishwa na `aria-describedby` ya kisanduku chenyewe. `id` inahitajika kwa hilo. Seva ndiyo inayoimiliki hali hii: ichore kutoka kwa data yako (kisanduku cha "chagua vyote" juu ya safu kadhaa zilizochaguliwa) na iisasishe kutoka `phx-click` au `phx-change`. Baada ya kubofya kivinjari tayari kimekibadilisha kisanduku, kwa hiyo kisanduku kinachobaki katika hali ya kati hadi seva ijibu kinaweza kuonyesha kistari cha zamani kwa muda mfupi.

Kisanduku kisicho na maandishi yanayoonekana karibu nacho kinahitaji jina: `<.label for={id}>`, `<.field>`, au `aria-label` kwenye sifa.

## Marejeo ya API

### `<.checkbox>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` | `string` | `nil` | id ya kisanduku. Ukiweka `field`, inachukuliwa kutoka kwenye uga. |
| `name` | `string` | `—` | jina ambalo kivinjari kinatuma. Ukiweka `field`, linatoka kwenye uga. |
| `value` | `any` | `—` | thamani ya fomu (`true` au `"true"` inakiteua kisanduku), au maandishi ambayo kisanduku cha kundi kinatuma kikiteuliwa. Ukiweka `field`, inatoka kwenye uga. |
| `field` | `Phoenix.HTML.FormField` | `—` | uga wa fomu, kama `@form[:terms]`. Unatoa id, jina, hali na `aria-invalid`. |
| `checked` | `any` | `nil` | hali. Ikiwa `nil`, inasomwa kutoka `value`, au kutoka kwenye orodha ya uga kwa kundi. |
| `indeterminate` | `boolean` | `false` | inaonyesha kistari na kinaelezwa kama "Imechaguliwa kwa sehemu". Inahitaji `id`. Seva inamiliki hali hii. |
| `hidden_input` | `boolean` | `nil` | kama kutuma `"false"` kutoka kwa input iliyofichwa kisanduku kikiwa hakijateuliwa. Kwa kawaida inatumwa kwa kisanduku kimoja chenye jina, na haitumwi kwa kundi. |
| `size` | `"default" \| "sm" \| "lg"` | `"default"` | px 16 (`default`), px 14 (`sm`) au px 20 (`lg`). |
| `mark` | `"check" \| "x"` | `"check"` | alama kwenye kisanduku kilichoteuliwa: `check` au `x`. |
| `tone` | `"primary" \| "success" \| "destructive"` | `"primary"` | rangi ya kisanduku kilichoteuliwa: `primary`, `success` au `destructive`. |
| `disabled` | `boolean` | `false` | kinazima kisanduku. |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa baada ya madarasa ya msingi, kwenye `input`. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye `input`: `aria-*` (kama `aria-label`), `phx-*`. |

## Marejeo ya API (Go)

### `ui.Checkbox`

`Checkbox(p CheckboxProps)`

Checkbox is a native checkbox with optional indeterminate state and hidden false input.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Control.ID` | `string` | Id ya kidhibiti, ambayo lebo yake inaielekezea. |
| `Control.Name` | `string` | Jina la sehemu kwenye fomu. |
| `Control.Value` | `string` | Thamani inayoonyesha. |
| `Control.DescribedBy` | `string` | DescribedBy holds the ids of the description and of the error. |
| `Control.Invalid` | `bool` | Kama thamani ina kosa. |
| `Control.Disabled` | `bool` | Kama kimezimwa. |
| `Checked` | `bool` | Checked sets the checked state. When false, Value "true" or "on" also checks a single box. |
| `Group` | `bool` | Group says that the box is one of several that share a name: Value is what it sends, only Checked ticks it, and no hidden "false" goes with it. |
| `Indeterminate` | `bool` | inaonyesha kistari na kinaelezwa kama "Imechaguliwa kwa sehemu". Inahitaji `id`. Seva inamiliki hali hii. |
| `HiddenInput` | `*bool` | kama kutuma `"false"` kutoka kwa input iliyofichwa kisanduku kikiwa hakijateuliwa. Kwa kawaida inatumwa kwa kisanduku kimoja chenye jina, na haitumwi kwa kundi. |
| `Size` | `string` | px 16 (`default`), px 14 (`sm`) au px 20 (`lg`). |
| `Mark` | `string` | alama kwenye kisanduku kilichoteuliwa: `check` au `x`. |
| `Tone` | `string` | rangi ya kisanduku kilichoteuliwa: `primary`, `success` au `destructive`. |
| `Class` | `string` | madarasa ya ziada. Yanaunganishwa baada ya madarasa ya msingi, kwenye `input`. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

## Kibodi

Mtindo: Checkbox

| Kitufe | Kitendo |
| --- | --- |
| `Space` | Hukibadilisha kisanduku |
