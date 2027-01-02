# Toggle Group

Safu ya vitufe vya kuwasha na kuzima vinavyoshiriki thamani moja, kimoja au vingi, vyenye aikoni ukipenda.

```elixir
defmodule MyAppWeb.ToggleGroupSingle do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ToggleGroup
  import MyAppWeb.Components.UI.Button

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, value: "week", changes: 0)}

  @impl true
  def handle_event("set", %{"period" => period}, socket) do
    {:noreply, assign(socket, :value, if(period == "", do: nil, else: period))}
  end

  # on_change: the person's choice, a string or nil.
  def handle_event("changed", %{"value" => value}, socket) do
    {:noreply, assign(socket, value: value, changes: socket.assigns.changes + 1)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-4">
      <.toggle_group
        id="toggle-group-single"
        type="single"
        value={@value}
        on_change="changed"
        target={@myself}
        label="Period"
      >
        <:item value="day">Day</:item>
        <:item value="week">Week</:item>
        <:item value="month">Month</:item>
      </.toggle_group>
      <div class="flex flex-wrap gap-2">
        <.button
          id="toggle-group-single-set-month"
          variant="outline"
          size="sm"
          phx-click="set"
          phx-value-period="month"
          phx-target={@myself}
        >
          Choose month
        </.button>
        <.button
          id="toggle-group-single-clear"
          variant="outline"
          size="sm"
          phx-click="set"
          phx-value-period=""
          phx-target={@myself}
        >
          Clear
        </.button>
      </div>
      <p class="text-sm text-muted-foreground">
        Value on the server:
        <span id="toggle-group-single-value" class="font-medium text-foreground">{@value}</span>
        <span id="toggle-group-single-changes" class="sr-only">{@changes}</span>
        <span id="toggle-group-single-tick" class="sr-only">{@tick}</span>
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

func openToggleGroupSingle() Example { return &toggleGroupSingle{value: "week"} }

type toggleGroupSingle struct {
	value          string
	changes, count int
}

func (t *toggleGroupSingle) tick(n int) { t.count = n }

func (t *toggleGroupSingle) handle(e *Event) {
	switch e.Name {
	case "set":
		t.value = e.get("period")
	case "changed":
		t.value = e.get("value")
		t.changes++
	}
}

templ (t *toggleGroupSingle) view() {
	<div id="example" class="flex flex-col items-start gap-4">
		@ui.ToggleGroup(ui.ToggleGroupProps{
			ID:       "toggle-group-single",
			Type:     "single",
			Value:    t.value,
			OnChange: moja.Post("changed"),
			Label:    "Period",
			Items: []ui.ToggleGroupItem{
				{Value: "day", Text: "Day"},
				{Value: "week", Text: "Week"},
				{Value: "month", Text: "Month"},
			},
		})
		<div class="flex flex-wrap gap-2">
			@ui.Button(ui.ButtonProps{
				ID: "toggle-group-single-set-month", Variant: "outline", Size: "sm",
				Attrs: moja.Attrs(moja.OnClick(moja.Post("set")), templ.Attributes{"phx-value-period": "month"}),
			}) {
				Choose month
			}
			@ui.Button(ui.ButtonProps{
				ID: "toggle-group-single-clear", Variant: "outline", Size: "sm",
				Attrs: moja.Attrs(moja.OnClick(moja.Post("set")), templ.Attributes{"phx-value-period": ""}),
			}) {
				Clear
			}
		</div>
		<p class="text-sm text-muted-foreground">
			Value on the server:
			<span id="toggle-group-single-value" class="font-medium text-foreground">{ t.value }</span>
			<span id="toggle-group-single-changes" class="sr-only">{ strconv.Itoa(t.changes) }</span>
			<span id="toggle-group-single-tick" class="sr-only">{ strconv.Itoa(t.count) }</span>
		</p>
	</div>
}
```

## Usakinishaji

```bash
mix moja_ui.add toggle_group
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

```heex
<.toggle_group id="align" type="single" value="start" label="Mpangilio">
  <:item value="start">Mwanzo</:item>
  <:item value="end">Mwisho</:item>
</.toggle_group>
```

`type` ni `single` au `multiple`.

## Muundo

```text
toggle_group
└── item (value, label, icon)
```

## Mifano

### Mstari wa nje, kwa ukubwa tatu

Vitufe vilivyounganishwa vyenye mpaka.

```elixir
defmodule MyAppWeb.ToggleGroupOutline do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ToggleGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-4">
      <.toggle_group
        :for={size <- ~w(sm default lg)}
        id={"toggle-group-outline-#{size}"}
        variant="outline"
        size={size}
        value="left"
        label="Alignment"
      >
        <:item value="left">Left</:item>
        <:item value="center">Centre</:item>
        <:item value="right">Right</:item>
      </.toggle_group>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ toggleGroupOutline() {
	<div id="example" class="flex flex-col items-start gap-4">
		for _, size := range []string{"sm", "default", "lg"} {
			@ui.ToggleGroup(ui.ToggleGroupProps{
				ID:      "toggle-group-outline-" + size,
				Variant: "outline",
				Size:    size,
				Value:   "left",
				Label:   "Alignment",
				Items: []ui.ToggleGroupItem{
					{Value: "left", Text: "Left"},
					{Value: "center", Text: "Centre"},
					{Value: "right", Text: "Right"},
				},
			})
		}
	</div>
}
```

### Vingi kwa pamoja

Vyovyote vinaweza kubonyezwa.

```elixir
defmodule MyAppWeb.ToggleGroupMultiple do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ToggleGroup

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, value: ["bold"])}

  # on_change: the pressed values, a list in the buttons' order.
  @impl true
  def handle_event("changed", %{"value" => value}, socket),
    do: {:noreply, assign(socket, :value, value)}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-4">
      <.toggle_group
        id="toggle-group-multiple"
        type="multiple"
        value={@value}
        on_change="changed"
        target={@myself}
        label="Text formatting"
      >
        <:item value="bold">Bold</:item>
        <:item value="italic">Italic</:item>
        <:item value="underline">Underline</:item>
      </.toggle_group>
      <p class="text-sm text-muted-foreground">
        Value on the server:
        <span id="toggle-group-multiple-value" class="font-medium text-foreground">
          {Enum.join(@value, ", ")}
        </span>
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
	"strings"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openToggleGroupMultiple() Example { return &toggleGroupMultiple{value: []string{"bold"}} }

type toggleGroupMultiple struct{ value []string }

func (t *toggleGroupMultiple) handle(e *Event) {
	if e.Name == "changed" {
		t.value = e.all("value")
	}
}

templ (t *toggleGroupMultiple) view() {
	<div id="example" class="flex flex-col items-start gap-4">
		@ui.ToggleGroup(ui.ToggleGroupProps{
			ID:       "toggle-group-multiple",
			Type:     "multiple",
			Values:   t.value,
			OnChange: moja.Post("changed"),
			Label:    "Text formatting",
			Items: []ui.ToggleGroupItem{
				{Value: "bold", Text: "Bold"},
				{Value: "italic", Text: "Italic"},
				{Value: "underline", Text: "Underline"},
			},
		})
		<p class="text-sm text-muted-foreground">
			Value on the server:
			<span id="toggle-group-multiple-value" class="font-medium text-foreground">
				{ strings.Join(t.value, ", ") }
			</span>
		</p>
	</div>
}
```

### Pamoja na aikoni

Aikoni tu, kila moja na jina.

```elixir
defmodule MyAppWeb.ToggleGroupIcons do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ToggleGroup

  # An icon-only item needs `label`, its accessible name.
  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-4">
      <.toggle_group
        id="toggle-group-sort"
        variant="outline"
        value="up"
        label="Sort order"
      >
        <:item value="up" icon="arrow-up" label="Sort ascending" />
        <:item value="down" icon="arrow-down" label="Sort descending" />
      </.toggle_group>
      <.toggle_group
        id="toggle-group-visibility"
        type="multiple"
        value={["shown"]}
        label="Show"
      >
        <:item value="shown" icon="eye">Visible</:item>
        <:item value="hidden" icon="eye-off">Hidden</:item>
      </.toggle_group>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ toggleGroupIcons() {
	<div id="example" class="flex flex-col items-start gap-4">
		@ui.ToggleGroup(ui.ToggleGroupProps{
			ID:      "toggle-group-sort",
			Variant: "outline",
			Value:   "up",
			Label:   "Sort order",
			Items: []ui.ToggleGroupItem{
				{Value: "up", Icon: "arrow-up", Label: "Sort ascending"},
				{Value: "down", Icon: "arrow-down", Label: "Sort descending"},
			},
		})
		@ui.ToggleGroup(ui.ToggleGroupProps{
			ID:     "toggle-group-visibility",
			Type:   "multiple",
			Values: []string{"shown"},
			Label:  "Show",
			Items: []ui.ToggleGroupItem{
				{Value: "shown", Icon: "eye", Text: "Visible"},
				{Value: "hidden", Icon: "eye-off", Text: "Hidden"},
			},
		})
	</div>
}
```

### Ukubwa

Ndogo, kawaida na kubwa.

```elixir
defmodule MyAppWeb.ToggleGroupSize do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ToggleGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid justify-items-center gap-4">
      <.toggle_group
        :for={size <- ["sm", "default", "lg"]}
        id={"#{@id}-#{size}"}
        type="single"
        variant="outline"
        size={size}
        value="day"
        label="Period"
      >
        <:item value="day">Day</:item>
        <:item value="week">Week</:item>
        <:item value="month">Month</:item>
      </.toggle_group>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ toggleGroupSize() {
	<div id="example" class="grid justify-items-center gap-4">
		for _, size := range []string{"sm", "default", "lg"} {
			@ui.ToggleGroup(ui.ToggleGroupProps{
				ID:      "example-" + size,
				Type:    "single",
				Variant: "outline",
				Size:    size,
				Value:   "day",
				Label:   "Period",
				Items: []ui.ToggleGroupItem{
					{Value: "day", Text: "Day"},
					{Value: "week", Text: "Week"},
					{Value: "month", Text: "Month"},
				},
			})
		}
	</div>
}
```

### Yenye nafasi

Nafasi kati ya vitufe badala ya kingo zilizounganishwa.

```elixir
defmodule MyAppWeb.ToggleGroupSpacing do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ToggleGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex justify-center">
      <.toggle_group
        id={"#{@id}-days"}
        type="multiple"
        variant="outline"
        value={["mon", "wed"]}
        label="Delivery days"
        class="gap-2 [&_button]:rounded-md! [&_button]:border!"
      >
        <:item value="mon">Mon</:item>
        <:item value="wed">Wed</:item>
        <:item value="fri">Fri</:item>
      </.toggle_group>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ toggleGroupSpacing() {
	<div id="example" class="flex justify-center">
		@ui.ToggleGroup(ui.ToggleGroupProps{
			ID:      "example-days",
			Type:    "multiple",
			Variant: "outline",
			Values:  []string{"mon", "wed"},
			Label:   "Delivery days",
			Class:   "gap-2 [&_button]:rounded-md! [&_button]:border!",
			Items: []ui.ToggleGroupItem{
				{Value: "mon", Text: "Mon"},
				{Value: "wed", Text: "Wed"},
				{Value: "fri", Text: "Fri"},
			},
		})
	</div>
}
```

### Vipengee maalum

Kila kipengee kinaweza kubeba zaidi ya mstari mmoja.

```elixir
defmodule MyAppWeb.ToggleGroupCustom do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ToggleGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex justify-center">
      <.toggle_group
        id={"#{@id}-weight"}
        type="single"
        variant="outline"
        value="light"
        label="Text weight"
        class="[&_button]:h-auto [&_button]:flex-col [&_button]:gap-1 [&_button]:px-5 [&_button]:py-3"
      >
        <:item value="light">
          <span class="text-2xl font-light">{"Aa"}</span><span class="text-xs">Light</span>
        </:item>
        <:item value="medium">
          <span class="text-2xl font-medium">{"Aa"}</span><span class="text-xs">Medium</span>
        </:item>
        <:item value="bold">
          <span class="text-2xl font-bold">{"Aa"}</span><span class="text-xs">Bold</span>
        </:item>
      </.toggle_group>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ toggleGroupCustom() {
	<div id="example" class="flex justify-center">
		@ui.ToggleGroup(ui.ToggleGroupProps{
			ID:      "example-weight",
			Type:    "single",
			Variant: "outline",
			Value:   "light",
			Label:   "Text weight",
			Class:   "[&_button]:h-auto [&_button]:flex-col [&_button]:gap-1 [&_button]:px-5 [&_button]:py-3",
			Items: []ui.ToggleGroupItem{
				{Value: "light", Content: toggleGroupWeightLabel("font-light", "Light")},
				{Value: "medium", Content: toggleGroupWeightLabel("font-medium", "Medium")},
				{Value: "bold", Content: toggleGroupWeightLabel("font-bold", "Bold")},
			},
		})
	</div>
}

templ toggleGroupWeightLabel(weightClass, text string) {
	<span class={ "text-2xl " + weightClass }>Aa</span>
	<span class="text-xs">{ text }</span>
}
```

### Imezimwa

Kundi au kipengee kimoja kinaweza kuzimwa.

```elixir
defmodule MyAppWeb.ToggleGroupDisabled do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ToggleGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-4">
      <.toggle_group
        id="toggle-group-disabled-item"
        type="multiple"
        value={["bold"]}
        label="Text formatting"
      >
        <:item value="bold">Bold</:item>
        <:item value="italic" disabled>Italic</:item>
        <:item value="underline">Underline</:item>
      </.toggle_group>
      <.toggle_group
        id="toggle-group-disabled-all"
        disabled
        value="week"
        label="Period"
      >
        <:item value="day">Day</:item>
        <:item value="week">Week</:item>
        <:item value="month">Month</:item>
      </.toggle_group>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ toggleGroupDisabled() {
	<div id="example" class="flex flex-col items-start gap-4">
		@ui.ToggleGroup(ui.ToggleGroupProps{
			ID:     "toggle-group-disabled-item",
			Type:   "multiple",
			Values: []string{"bold"},
			Label:  "Text formatting",
			Items: []ui.ToggleGroupItem{
				{Value: "bold", Text: "Bold"},
				{Value: "italic", Text: "Italic", Disabled: true},
				{Value: "underline", Text: "Underline"},
			},
		})
		@ui.ToggleGroup(ui.ToggleGroupProps{
			ID:       "toggle-group-disabled-all",
			Disabled: true,
			Value:    "week",
			Label:    "Period",
			Items: []ui.ToggleGroupItem{
				{Value: "day", Text: "Day"},
				{Value: "week", Text: "Week"},
				{Value: "month", Text: "Month"},
			},
		})
	</div>
}
```

### Seva ndiyo huamua

Seva inaweza kukataa: Jumapili imefungwa, na nyongeza ni mbili tu. Kitufe kinarudi kilivyokuwa.

```elixir
defmodule MyAppWeb.ToggleGroupRefused do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ToggleGroup

  @impl true
  def mount(socket),
    do: {:ok, assign(socket, tick: 0, day: "friday", extras: ["wrapping"], answers: 0)}

  # A refusal changes no value, so nothing new is rendered for the buttons.
  # `data-moja-controlled` tells them that this server always keeps their value.
  @impl true
  def handle_event("day", %{"value" => day}, socket) when day in ~w(friday saturday),
    do: {:noreply, socket |> assign(:day, day) |> update(:answers, &(&1 + 1))}

  def handle_event("extras", %{"value" => extras}, socket) when length(extras) <= 2,
    do: {:noreply, socket |> assign(:extras, extras) |> update(:answers, &(&1 + 1))}

  def handle_event(_refused, _params, socket),
    do: {:noreply, update(socket, :answers, &(&1 + 1))}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-4">
      <.toggle_group
        id="toggle-group-day"
        type="single"
        variant="outline"
        value={@day}
        on_change="day"
        target={@myself}
        label="Delivery day"
        data-moja-controlled
      >
        <:item value="friday">Friday</:item>
        <:item value="saturday">Saturday</:item>
        <:item value="sunday">Sunday</:item>
      </.toggle_group>
      <.toggle_group
        id="toggle-group-extras"
        type="multiple"
        variant="outline"
        value={@extras}
        on_change="extras"
        target={@myself}
        label="Extras"
        data-moja-controlled
      >
        <:item value="wrapping">Wrapping</:item>
        <:item value="card">Card</:item>
        <:item value="ribbon">Ribbon</:item>
      </.toggle_group>
      <p class="text-sm text-muted-foreground">
        Value on the server:
        <span id="toggle-group-day-value" class="font-medium text-foreground">{@day}</span>
        <span id="toggle-group-extras-value" class="font-medium text-foreground">
          {Enum.join(@extras, ", ")}
        </span>
        <span id="toggle-group-refused-answers" class="sr-only">{@answers}</span>
        <span id="toggle-group-refused-tick" class="sr-only">{@tick}</span>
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
	"strings"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openToggleGroupRefused() Example {
	return &toggleGroupRefused{day: "friday", extras: []string{"wrapping"}}
}

type toggleGroupRefused struct {
	day            string
	extras         []string
	answers, count int
}

func (t *toggleGroupRefused) tick(n int) { t.count = n }

func (t *toggleGroupRefused) handle(e *Event) {
	t.answers++
	switch e.Name {
	case "day":
		if d := e.get("value"); d == "friday" || d == "saturday" {
			t.day = d
		}
	case "extras":
		if vals := e.all("value"); len(vals) <= 2 {
			t.extras = vals
		}
	}
}

templ (t *toggleGroupRefused) view() {
	<div id="example" class="flex flex-col items-start gap-4">
		@ui.ToggleGroup(ui.ToggleGroupProps{
			ID:       "toggle-group-day",
			Type:     "single",
			Variant:  "outline",
			Value:    t.day,
			OnChange: moja.Post("day"),
			Label:    "Delivery day",
			Attrs:    templ.Attributes{"data-moja-controlled": true},
			Items: []ui.ToggleGroupItem{
				{Value: "friday", Text: "Friday"},
				{Value: "saturday", Text: "Saturday"},
				{Value: "sunday", Text: "Sunday"},
			},
		})
		@ui.ToggleGroup(ui.ToggleGroupProps{
			ID:       "toggle-group-extras",
			Type:     "multiple",
			Variant:  "outline",
			Values:   t.extras,
			OnChange: moja.Post("extras"),
			Label:    "Extras",
			Attrs:    templ.Attributes{"data-moja-controlled": true},
			Items: []ui.ToggleGroupItem{
				{Value: "wrapping", Text: "Wrapping"},
				{Value: "card", Text: "Card"},
				{Value: "ribbon", Text: "Ribbon"},
			},
		})
		<p class="text-sm text-muted-foreground">
			Value on the server:
			<span id="toggle-group-day-value" class="font-medium text-foreground">{ t.day }</span>
			<span id="toggle-group-extras-value" class="font-medium text-foreground">
				{ strings.Join(t.extras, ", ") }
			</span>
			<span id="toggle-group-refused-answers" class="sr-only">{ strconv.Itoa(t.answers) }</span>
			<span id="toggle-group-refused-tick" class="sr-only">{ strconv.Itoa(t.count) }</span>
		</p>
	</div>
}
```

### Kulia kwenda kushoto

Kipengee cha kwanza kiko kulia.

```elixir
defmodule MyAppWeb.ToggleGroupRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ToggleGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" lang="ar" class="flex justify-center">
      <.toggle_group
        id={"#{@id}-align"}
        type="single"
        variant="outline"
        value="one"
        label="العرض"
      >
        <:item value="one">{"يوم"}</:item>
        <:item value="two">{"أسبوع"}</:item>
      </.toggle_group>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ toggleGroupRtl() {
	<div id="example" dir="rtl" lang="ar" class="flex justify-center">
		@ui.ToggleGroup(ui.ToggleGroupProps{
			ID:      "example-align",
			Type:    "single",
			Variant: "outline",
			Value:   "one",
			Label:   "العرض",
			Items: []ui.ToggleGroupItem{
				{Value: "one", Text: "يوم"},
				{Value: "two", Text: "أسبوع"},
			},
		})
	</div>
}
```

## Kuhusu

Kimejengwa juu ya kikundi cha vitufe vya kuwasha cha UI SDK (`import "moja_ui/toggle_group"`).

```heex
<.toggle_group id="format" type="multiple" value={@format} on_change="format"
               label="Muundo wa maandishi" variant="outline">
  <:item value="bold">Herufi nzito</:item>
  <:item value="italic">Herufi za mlalo</:item>
  <:item value="up" icon="arrow-up" label="Panga kwa kupanda" />
</.toggle_group>
```

Kila `:item` ni kitufe chenye `aria-pressed`. Kwa `type="single"` kubonyeza kimoja huachilia vingine, na kubonyeza kilichobonyezwa tena hukiachilia; kwa `type="multiple"` kila kimoja hubaki kimebonyezwa hadi kibonyezwe tena. Kikundi ni kituo kimoja cha `Tab`, na vitufe vya mishale husogeza kati ya vitufe vyake bila kuvibonyeza.

Kitufe kinaweza kuwa na aikoni ya Lucide (`icon`), inayoonyeshwa kabla ya maandishi yake. Kitufe chenye aikoni bila maandishi kinahitaji `label`, jina lake kwa teknolojia saidizi: kukitoa bila jina hilo hurusha `ArgumentError`. Weka `label` ileile hali yoyote: kisoma skrini tayari kinasema kama kitufe kimebonyezwa.

### Thamani

- `type="single"`: `value` ni thamani ya kitufe kilichobonyezwa au `nil`, na `on_change` inapokea `%{"id" => id, "value" => "bold"}` (au `nil`).
- `type="multiple"`: `value` ni orodha, na `on_change` inapokea `%{"id" => id, "value" => ["bold", "italic"]}`, kwa mpangilio wa vitufe.
- Seva ndiyo inayomiliki `value`. Ikibadilisha, vitufe vingine hubonyezwa bila tukio lolote kurudi. Bila `on_change` seva haiambiwi.
- Seva ikikataa chaguo, vitufe vinarudi kwenye thamani yake. Ongeza `data-moja-controlled` kama inaweza kukataa hata chaguo la kwanza kabisa.
- Thamani hulinganishwa kama maneno; atomu zinakubaliwa.

Kifuniko kina `phx-update="ignore"`, kwa hiyo sasisho halifuti kamwe kile UI SDK iliandika. Vitufe vikibadilika (thamani, majina, aikoni au maandishi mengine), `id` ya kifuniko hubeba hashi fupi yake, ili LiveView ikiweke upya kikundi. Kubadilika kwa `value` peke yake hakukiweki upya.

## Marejeo ya API

### `<.toggle_group>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | `id` ya kikundi, inayotumwa katika kila `on_change`. Kifuniko huongeza hashi vitufe vikibadilika. |
| `type` | `"single" \| "multiple"` | `"single"` | `single`: kitufe kimoja tu kwa wakati. `multiple`: idadi yoyote. |
| `value` | `any` | `nil` | thamani ya kitufe kilichobonyezwa (`single`, au `nil`) au orodha ya thamani (`multiple`). Seva ndiyo inayoimiliki; ikibadilisha, hakuna tukio linalorudi. |
| `on_change` | `any` | `nil` | jina la tukio au `%JS{}`, linalotumwa mtumiaji akibonyeza kitufe: `%{"id" => id, "value" => value}`. |
| `target` | `any` | `nil` | `phx-target` ya `on_change`. |
| `label` | `string` | `nil` | jina la kikundi kwa teknolojia saidizi (`aria-label`), kama "Muundo wa maandishi". |
| `variant` | `"default" \| "outline"` | `"default"` | `default`: vitufe vya kawaida. `outline`: vitufe vyenye mpaka vilivyounganishwa kuwa upau mmoja. |
| `size` | `"default" \| "sm" \| "lg"` | `"default"` | ukubwa wa vitufe: `default`, `sm` au `lg`. |
| `disabled` | `boolean` | `false` | hakuna kitufe kinachoweza kubonyezwa. Vinabaki kufikiwa kwa kitovu. |
| `class` | `any` | `nil` | madarasa ya ziada kwenye kikundi. |
| `rest` | `global` | `—` | sifa nyingine kwenye kifuniko. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `item` (Inahitajika) | `value`, `label`, `icon`, `disabled`, `class` | kitufe kimoja cha kuwasha, chenye `value`, na `label`, `icon`, `disabled` na `class` ukipenda. Maudhui yake ni maandishi yake. |

## Marejeo ya API (Go)

### `ui.ToggleGroup`

`ToggleGroup(p ToggleGroupProps)`

ToggleGroup is a row of toggle buttons built on UI SDK's ui-toggle-group.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | Id ya elementi. |
| `Type` | `string` | single (default) or multiple. |
| `Value` | `string` | Value is the pressed item's value for Type "single". |
| `Values` | `[]string` | Values holds the pressed values for Type "multiple". |
| `OnChange` | `moja.JS` | Kinachofanyika hapo, kama `moja.Post("/save")`. |
| `Label` | `string` | jina la kikundi kwa teknolojia saidizi (`aria-label`), kama "Muundo wa maandishi". |
| `Variant` | `string` | default or outline. |
| `Size` | `string` | ukubwa wa vitufe: `default`, `sm` au `lg`. |
| `Disabled` | `bool` | hakuna kitufe kinachoweza kubonyezwa. Vinabaki kufikiwa kwa kitovu. |
| `Items` | `[]ToggleGroupItem` |  |
| `Class` | `string` | madarasa ya ziada kwenye kikundi. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.ToggleGroupItem`

ToggleGroupItem is one button inside a ToggleGroup.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Value` | `string` |  |
| `Text` | `string` | Text is the button's plain text; use Content for richer markup. |
| `Content` | `templ.Component` |  |
| `Label` | `string` | Label is aria-label; required when Text is empty and Content is nil. |
| `Icon` | `string` |  |
| `Disabled` | `bool` | Kama kimezimwa. |
| `Class` | `string` | Klasi za ziada. Zinashinda zake mwenyewe. |

## Kibodi

Mtindo: Toolbar

| Kitufe | Kitendo |
| --- | --- |
| `Tab` | Huingiza kitovu kwenye kikundi, kwenye kitufe cha kwanza kilichobonyezwa (au kitufe cha kwanza), na hukitoa |
| `ArrowRight`, `ArrowLeft` | Huhamishia kitovu kwenye kitufe kinachofuata au kilichotangulia, bila kukibonyeza. Kitovu huzunguka pande zote mbili |
| `Home`, `End` | Huhamishia kitovu kwenye kitufe cha kwanza au cha mwisho |
| `Enter`, `Space` | Hubonyeza au huachilia kitufe chenye kitovu |
