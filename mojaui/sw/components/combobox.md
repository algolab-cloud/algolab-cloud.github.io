# Combobox

Orodha ya chaguo inayotafutika, inayofunguliwa kwa kitufe au kwa kuandika moja kwa moja, inayochujwa kwenye kivinjari au kutafutwa kwenye seva.

```elixir
defmodule MyAppWeb.ComboboxStatic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Combobox

  def render(assigns) do
    assigns =
      assign(assigns, :fruits, [
        {"Apple", "apple"},
        {"Banana", "banana"},
        {"Mango", "mango"},
        {"Orange", "orange"},
        {"Passion fruit", "passion"},
        {"Pineapple", "pineapple"}
      ])

    ~H"""
    <div id={@id} class="p-6">
      <.combobox
        id="static-fruit"
        name="fruit"
        label="Fruit"
        placeholder="Select a fruit"
        search_placeholder="Search fruits…"
        empty_text="No fruit found."
        options={@fruits}
        class="w-[200px]"
      />
    </div>
    """
  end
end
```

```templ
package main

import (
	"context"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ comboboxStatic() {
	<div id="example" class="p-6">
		@ui.Combobox(ui.ComboboxProps{
			Control:           ui.Control{ID: "static-fruit", Name: "fruit"},
			Label:             "Fruit",
			Placeholder:       "Select a fruit",
			SearchPlaceholder: "Search fruits…",
			EmptyText:         "No fruit found.",
			Options:           comboboxFruits(ctx),
			Class:             "w-[200px]",
		})
	</div>
}

func comboboxFruits(ctx context.Context) []ui.ComboboxOption {
	return []ui.ComboboxOption{
		{Label: "Apple", Value: "apple"},
		{Label: "Banana", Value: "banana"},
		{Label: "Mango", Value: "mango"},
		{Label: "Orange", Value: "orange"},
		{Label: "Passion fruit", Value: "passion"},
		{Label: "Pineapple", Value: "pineapple"},
	}
}
```

## Usakinishaji

```bash
mix moja_ui.add combobox
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

```heex
<.combobox id="fruit" name="fruit" label="Tunda" options={[{"Embe", "mango"}]} />
```

Kwa `on_search` seva inatafuta; `multiple` inachukua orodha. `clearable` huongeza kitufe cha kuondoa chaguo.

## Maumbo mawili

Chaguo-msingi ni kitufe kinachofungua utafutaji. `variant="input"` huweka sehemu ya maandishi kwenye ukurasa; ukiwa na `multiple`, chaguo huwa vibandiko ndani yake.

```heex
<.combobox
  id="towns"
  name="towns"
  variant="input"
  multiple
  label="Miji"
  options={[{"Arusha", "arusha"}, {"Mwanza", "mwanza"}]}
/>
```

## Muundo

```text
combobox
├─ :leading
└─ :item
```

Slot ya `:item` huchora chaguo na hupewa ulichotoa kwa chaguo hilo, kwa hiyo chaguo linaweza kuwa ramani yenye picha au mstari wa pili. Matokeo ya utafutaji wa seva huonyesha jina lake tu.

## Ufikikaji

Ipe `label`. Mishale inapita kwenye chaguo na `Enter` inachagua.

## Combobox au select

Tumia `select` kwa orodha fupi na `combobox` watu wanapohitaji kutafuta.

## Mifano

### Ya kuandikia moja kwa moja

Sehemu ya maandishi iko kwenye ukurasa, na alama kabla yake.

```elixir
defmodule MyAppWeb.ComboboxTyped do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Combobox
  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Icon

  def mount(socket), do: {:ok, assign(socket, tick: 0, value: "arusha")}

  def handle_event("changed", %{"value" => value}, socket),
    do: {:noreply, assign(socket, :value, value)}

  def handle_event("home", _params, socket), do: {:noreply, assign(socket, :value, "mwanza")}

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-xs flex-col items-start gap-4 p-6" data-tick={@tick}>
      <.field :let={c} id="typed-town" name="town" label="Town">
        <.combobox
          {c}
          variant="input"
          clearable
          value={@value}
          on_change="changed"
          target={@myself}
          placeholder="Choose a town"
          options={[
            {"Arusha", "arusha"},
            {"Dar es Salaam", "dar"},
            {"Dodoma", "dodoma"},
            {"Mbeya", "mbeya"},
            {"Morogoro", "morogoro"},
            {"Mwanza", "mwanza"},
            {"Tanga", "tanga"}
          ]}
        >
          <:leading><.icon name="search" class="size-4 text-muted-foreground" /></:leading>
        </.combobox>
      </.field>
      <.button id="typed-town-home" variant="outline" size="sm" phx-click="home" phx-target={@myself}>
        Choose Mwanza
      </.button>
      <span id="typed-town-value" class="sr-only">{@value || "-"}</span>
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

func openComboboxTyped() Example { return &comboboxTyped{value: "arusha"} }

type comboboxTyped struct {
	count int
	value string
}

func (c *comboboxTyped) tick(n int) { c.count = n }

func (c *comboboxTyped) handle(e *Event) {
	switch e.Name {
	case "changed":
		c.value = e.get("value")
	case "home":
		c.value = "mwanza"
	}
}

templ (c *comboboxTyped) view() {
	{{
		field := ui.FieldProps{ID: "typed-town", Name: "town", Value: c.value, Label: "Town"}
		shown := c.value
		if shown == "" {
			shown = "-"
		}
	}}
	<div id="example" class="flex w-full max-w-xs flex-col items-start gap-4 p-6" data-tick={ strconv.Itoa(c.count) }>
		@ui.Field(field) {
			@ui.Combobox(ui.ComboboxProps{
				Control:     field.Control(),
				Variant:     "input",
				Clearable:   true,
				OnChange:    moja.Post("changed"),
				Placeholder: "Choose a town",
				Leading:     comboboxSearchLeading(),
				Options: []ui.ComboboxOption{
					{Label: "Arusha", Value: "arusha"},
					{Label: "Dar es Salaam", Value: "dar"},
					{Label: "Dodoma", Value: "dodoma"},
					{Label: "Mbeya", Value: "mbeya"},
					{Label: "Morogoro", Value: "morogoro"},
					{Label: "Mwanza", Value: "mwanza"},
					{Label: "Tanga", Value: "tanga"},
				},
			})
		}
		@ui.Button(ui.ButtonProps{ID: "typed-town-home", Variant: "outline", Size: "sm", Attrs: moja.OnClick(moja.Post("home"))}) {
			Choose Mwanza
		}
		<span id="typed-town-value" class="sr-only">{ shown }</span>
	</div>
}

templ comboboxSearchLeading() {
	@ui.Icon(ui.IconProps{Name: "search", Class: "size-4 text-muted-foreground"})
}
```

### Chaguo kama vibandiko

Kila chaguo ni kibandiko ndani ya sehemu. Backspace kwenye sehemu tupu huondoa cha mwisho.

```elixir
defmodule MyAppWeb.ComboboxChips do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Combobox
  import MyAppWeb.Components.UI.Field

  def mount(socket), do: {:ok, assign(socket, tick: 0, value: ["swahili", "english"])}

  def handle_event("changed", %{"value" => value}, socket),
    do: {:noreply, assign(socket, :value, value || [])}

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm p-6">
      <.field
        :let={c}
        id="chips-languages"
        name="languages"
        label="Languages you speak"
      >
        <.combobox
          {c}
          variant="input"
          multiple
          value={@value}
          on_change="changed"
          target={@myself}
          placeholder="Add a language"
          options={[
            {"Kiswahili", "swahili"},
            {"English", "english"},
            {"French", "french"},
            {"Arabic", "arabic"},
            {"Portuguese", "portuguese"},
            {"Hindi", "hindi"}
          ]}
        />
      </.field>
      <span id="chips-value" class="sr-only">{Enum.join(@value, ",")}</span>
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

func openComboboxChips() Example { return &comboboxChips{values: []string{"swahili", "english"}} }

type comboboxChips struct{ values []string }

func (c *comboboxChips) handle(e *Event) {
	if e.Name == "changed" {
		c.values = e.all("value")
	}
}

templ (c *comboboxChips) view() {
	{{ field := ui.FieldProps{ID: "chips-languages", Name: "languages", Label: "Languages you speak"} }}
	<div id="example" class="w-full max-w-sm p-6">
		@ui.Field(field) {
			@ui.Combobox(ui.ComboboxProps{
				Control:     field.Control(),
				Variant:     "input",
				Multiple:    true,
				Values:      c.values,
				OnChange:    moja.Post("changed"),
				Placeholder: "Add a language",
				Options: []ui.ComboboxOption{
					{Label: "Kiswahili", Value: "swahili"},
					{Label: "English", Value: "english"},
					{Label: "French", Value: "french"},
					{Label: "Arabic", Value: "arabic"},
					{Label: "Portuguese", Value: "portuguese"},
					{Label: "Hindi", Value: "hindi"},
				},
			})
		}
		<span id="chips-value" class="sr-only">{ strings.Join(c.values, ",") }</span>
	</div>
}
```

### Thamani kadhaa

Chaguo kadhaa; orodha inabaki wazi.

```elixir
defmodule MyAppWeb.ComboboxMultiple do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Combobox

  def mount(socket), do: {:ok, assign(socket, tick: 0, value: ["mango"])}

  def handle_event("changed", %{"value" => value}, socket) do
    {:noreply, assign(socket, :value, value || [])}
  end

  def render(assigns) do
    assigns =
      assign(assigns, :fruits, [
        {"Apple", "apple"},
        {"Banana", "banana"},
        {"Mango", "mango"},
        {"Orange", "orange"},
        {"Passion fruit", "passion"},
        {"Pineapple", "pineapple"}
      ])

    ~H"""
    <div id={@id} class="flex flex-col gap-4 p-6">
      <.combobox
        id="multiple-fruit"
        name="fruits"
        multiple
        value={@value}
        on_change="changed"
        target={@myself}
        label="Fruits"
        placeholder="Select fruits"
        search_placeholder="Search fruits…"
        options={@fruits}
        class="w-[280px]"
      />
      <p class="text-sm text-muted-foreground">
        Chosen on the server:
        <span id="multiple-value" class="font-medium text-foreground">{Enum.join(@value, ", ")}</span>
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
	"context"
	"strings"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openComboboxMultiple() Example { return &comboboxMultiple{values: []string{"mango"}} }

type comboboxMultiple struct{ values []string }

func (c *comboboxMultiple) handle(e *Event) {
	if e.Name == "changed" {
		c.values = e.all("value")
	}
}

templ (c *comboboxMultiple) view() {
	<div id="example" class="flex flex-col gap-4 p-6">
		@ui.Combobox(ui.ComboboxProps{
			Control:           ui.Control{ID: "multiple-fruit", Name: "fruits"},
			Multiple:          true,
			Values:            c.values,
			OnChange:          moja.Post("changed"),
			Label:             "Fruits",
			Placeholder:       "Select fruits",
			SearchPlaceholder: "Search fruits…",
			Options:           comboboxFruits(ctx),
			Class:             "w-[280px]",
		})
		<p class="text-sm text-muted-foreground">
			Chosen on the server:
			<span id="multiple-value" class="font-medium text-foreground">{ strings.Join(c.values, ", ") }</span>
		</p>
	</div>
}

func comboboxFruits(ctx context.Context) []ui.ComboboxOption {
	return []ui.ComboboxOption{
		{Label: "Apple", Value: "apple"},
		{Label: "Banana", Value: "banana"},
		{Label: "Mango", Value: "mango"},
		{Label: "Orange", Value: "orange"},
		{Label: "Passion fruit", Value: "passion"},
		{Label: "Pineapple", Value: "pineapple"},
	}
}
```

### Kitufe cha kufuta

Alama ya msalaba huondoa chaguo, na kitovu hubaki kwenye kitufe.

```elixir
defmodule MyAppWeb.ComboboxClear do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Combobox

  def mount(socket), do: {:ok, assign(socket, tick: 0, value: "monthly")}

  def handle_event("changed", %{"value" => value}, socket),
    do: {:noreply, assign(socket, :value, value)}

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col gap-4 p-6">
      <.combobox
        id="clear-interval"
        name="interval"
        clearable
        value={@value}
        on_change="changed"
        target={@myself}
        label="Repeat"
        placeholder="Does not repeat"
        options={[
          {"Every day", "daily"},
          {"Every week", "weekly"},
          {"Every month", "monthly"},
          {"Every year", "yearly"}
        ]}
        class="w-[240px]"
      />
      <span id="clear-value" class="sr-only">{@value || "-"}</span>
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

func openComboboxClear() Example { return &comboboxClear{value: "monthly"} }

type comboboxClear struct{ value string }

func (c *comboboxClear) handle(e *Event) {
	if e.Name == "changed" {
		c.value = e.get("value")
	}
}

templ (c *comboboxClear) view() {
	{{
		shown := c.value
		if shown == "" {
			shown = "-"
		}
	}}
	<div id="example" class="flex flex-col gap-4 p-6">
		@ui.Combobox(ui.ComboboxProps{
			Control:     ui.Control{ID: "clear-interval", Name: "interval", Value: c.value},
			Clearable:   true,
			OnChange:    moja.Post("changed"),
			Label:       "Repeat",
			Placeholder: "Does not repeat",
			Options: []ui.ComboboxOption{
				{Label: "Every day", Value: "daily"},
				{Label: "Every week", Value: "weekly"},
				{Label: "Every month", Value: "monthly"},
				{Label: "Every year", Value: "yearly"},
			},
			Class: "w-[240px]",
		})
		<span id="clear-value" class="sr-only">{ shown }</span>
	</div>
}
```

### Makundi

Chaguo chini ya vichwa, kwa mtindo uleule wa options_for_select.

```elixir
defmodule MyAppWeb.ComboboxGroups do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Combobox

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xs p-6">
      <.combobox
        id="combobox-groups"
        separators
        name="city"
        label="City"
        placeholder="Choose a city"
        class="w-full"
        options={[
          {"Tanzania",
           [{"Dar es Salaam", "dar"}, {"Arusha", "arusha"}, {"Dodoma", "dodoma"}]},
          {"Kenya", [{"Nairobi", "nairobi"}, {"Mombasa", "mombasa"}]}
        ]}
      />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ comboboxGroups() {
	<div id="example" class="w-full max-w-xs p-6">
		@ui.Combobox(ui.ComboboxProps{
			Control:     ui.Control{ID: "combobox-groups", Name: "city"},
			Separators:  true,
			Label:       "City",
			Placeholder: "Choose a city",
			Class:       "w-full",
			Options: []ui.ComboboxOption{
				{
					Label: "Tanzania",
					Options: []ui.ComboboxOption{
						{Label: "Dar es Salaam", Value: "dar"},
						{Label: "Arusha", Value: "arusha"},
						{Label: "Dodoma", Value: "dodoma"},
					},
				},
				{
					Label: "Kenya",
					Options: []ui.ComboboxOption{
						{Label: "Nairobi", Value: "nairobi"},
						{Label: "Mombasa", Value: "mombasa"},
					},
				},
			},
		})
	</div>
}
```

### Chaguo zenye zaidi ya maandishi

Slot huchora kila chaguo. Kuandika pia hulinganisha maneno yake muhimu, hapa jina la mtumiaji.

```elixir
defmodule MyAppWeb.ComboboxPeople do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Avatar
  import MyAppWeb.Components.UI.Combobox

  def render(assigns) do
    assigns =
      assign(assigns, :people, [
        person("Amina Juma", "amina", "Owner"),
        person("Baraka Mushi", "baraka", "Editor"),
        person("Neema Kileo", "neema.k", "Editor"),
        person("Juma Salim", "jsalim", "Viewer")
      ])

    ~H"""
    <div id={@id} class="p-6">
      <.combobox
        id="people-assignee"
        name="assignee"
        label="Assignee"
        placeholder="Choose a person"
        options={@people}
        class="w-[280px]"
      >
        <:item :let={person}>
          <.avatar class="size-7">
            <.avatar_fallback class="text-xs">{person.initials}</.avatar_fallback>
          </.avatar>
          <span class="flex min-w-0 flex-col">
            <span class="truncate">{person.label}</span>
            <span class="truncate text-xs text-muted-foreground">@{person.value}</span>
          </span>
          <span class="ms-auto text-xs text-muted-foreground">{person.role}</span>
        </:item>
      </.combobox>
    </div>
    """
  end

  defp person(name, user, role) do
    initials = name |> String.split() |> Enum.map_join(&String.first/1)
    %{label: name, value: user, role: role, initials: initials, keywords: [user]}
  end
end
```

```templ
package main

import (
	"strings"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ comboboxPeople() {
	{{
		people := []ui.ComboboxOption{
			comboboxPersonOption("Amina Juma", "amina", "Owner"),
			comboboxPersonOption("Baraka Mushi", "baraka", "Editor"),
			comboboxPersonOption("Neema Kileo", "neema.k", "Editor"),
			comboboxPersonOption("Juma Salim", "jsalim", "Viewer"),
		}
	}}
	<div id="example" class="p-6">
		@ui.Combobox(ui.ComboboxProps{
			Control:     ui.Control{ID: "people-assignee", Name: "assignee"},
			Label:       "Assignee",
			Placeholder: "Choose a person",
			Options:     people,
			Item:        comboboxPersonItem,
			Class:       "w-[280px]",
		})
	</div>
}

type comboboxPersonData struct {
	Role     string
	Initials string
}

func comboboxPersonOption(name, user, role string) ui.ComboboxOption {
	var initials strings.Builder
	for _, part := range strings.Fields(name) {
		for _, r := range part {
			initials.WriteRune(r)
			break
		}
	}
	return ui.ComboboxOption{
		Label:    name,
		Value:    user,
		Keywords: []string{user},
		Data:     comboboxPersonData{Role: role, Initials: initials.String()},
	}
}

templ comboboxPersonItem(opt ui.ComboboxOption) {
	{{ data := opt.Data.(comboboxPersonData) }}
	@ui.Avatar(ui.AvatarProps{Class: "size-7"}) {
		@ui.AvatarFallback(ui.PartProps{Class: "text-xs"}) {
			{ data.Initials }
		}
	}
	<span class="flex min-w-0 flex-col">
		<span class="truncate">{ opt.Label }</span>
		<span class="truncate text-xs text-muted-foreground">{ "@" + opt.Value }</span>
	</span>
	<span class="ms-auto text-xs text-muted-foreground">{ data.Role }</span>
}
```

### Hutafutwa kwenye seva

Seva inatafuta mtu anapoandika.

```elixir
defmodule MyAppWeb.ComboboxServerSearch do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Combobox
  import MyAppWeb.Components.UI.Button

  @towns [
    "Arusha",
    "Babati",
    "Bagamoyo",
    "Bariadi",
    "Bukoba",
    "Chake",
    "Chato",
    "Dar es Salaam",
    "Dodoma",
    "Geita",
    "Handeni",
    "Ifakara",
    "Iringa",
    "Kahama",
    "Kasulu",
    "Katavi",
    "Kibaha",
    "Kibondo",
    "Kigoma",
    "Kilosa",
    "Kilwa",
    "Kondoa",
    "Korogwe",
    "Lindi",
    "Mafinga",
    "Makambako",
    "Masasi",
    "Mbeya",
    "Mbinga",
    "Morogoro",
    "Moshi",
    "Mpanda",
    "Mtwara",
    "Musoma",
    "Mwanza",
    "Nachingwea",
    "Newala",
    "Njombe",
    "Nzega",
    "Pangani",
    "Same",
    "Shinyanga",
    "Singida",
    "Songea",
    "Sumbawanga",
    "Tabora",
    "Tanga",
    "Tarime",
    "Tunduma",
    "Tunduru",
    "Ujiji",
    "Unguja",
    "Urambo",
    "Usa River",
    "Wete"
  ]

  @doc false
  # Towns whose name contains the query, as combobox items.
  def search(query) do
    q = query |> String.trim() |> String.downcase()

    for town <- @towns, String.contains?(String.downcase(town), q) do
      %{value: town |> String.downcase() |> String.replace(" ", "-"), label: town}
    end
  end

  # A shorter query matches more towns, so this pretend server answers it
  # more slowly: 600 ms for every letter short of five. Typed letter by
  # letter, the replies come back newest first, and the combobox drops the
  # older ones that land after it.
  defp delay(query), do: max(0, 5 - String.length(query)) * 600

  def mount(socket) do
    {:ok,
     assign(socket,
       tick: 0,
       value: nil,
       value_label: nil,
       results: %{seq: 0, items: search("")},
       searches: 0,
       replies: 0,
       changes: 0
     )}
  end

  def update(%{reply: {seq, query}}, socket) do
    {:ok,
     assign(socket,
       results: %{seq: seq, items: search(query)},
       replies: socket.assigns.replies + 1
     )}
  end

  def update(assigns, socket), do: {:ok, assign(socket, assigns)}

  def handle_event("search", %{"q" => query, "seq" => seq}, socket) do
    send_update_after(__MODULE__, [id: socket.assigns.id, reply: {seq, query}], delay(query))
    {:noreply, assign(socket, :searches, socket.assigns.searches + 1)}
  end

  # on_change: the user's choice.
  def handle_event("changed", %{"value" => value}, socket) do
    {:noreply,
     assign(socket, value: value, value_label: label(value), changes: socket.assigns.changes + 1)}
  end

  def handle_event("set", %{"town" => value}, socket) do
    value = if value == "", do: nil, else: value
    {:noreply, assign(socket, value: value, value_label: label(value))}
  end

  defp label(nil), do: nil
  defp label(value), do: Enum.find_value(search(""), &(&1.value == value && &1.label))

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col gap-4 p-6">
      <.combobox
        id="search-town"
        name="town"
        value={@value}
        value_label={@value_label}
        items={@results}
        on_search="search"
        on_change="changed"
        target={@myself}
        label="Town"
        placeholder="Select a town"
        search_placeholder="Search towns…"
        class="w-[240px]"
      />
      <div class="flex flex-wrap gap-2">
        <.button
          variant="outline"
          size="sm"
          id="search-set-wete"
          phx-click="set"
          phx-value-town="wete"
          phx-target={@myself}
        >
          Choose Wete
        </.button>
        <.button
          variant="outline"
          size="sm"
          id="search-clear"
          phx-click="set"
          phx-value-town=""
          phx-target={@myself}
        >
          Clear
        </.button>
      </div>
      <p class="text-sm text-muted-foreground">
        Value on the server:
        <span id="search-value" class="font-medium text-foreground">{@value}</span>
        <span id="search-changes" class="sr-only">{@changes}</span>
        <span id="search-searches" class="sr-only">{@searches}</span>
        <span id="search-replies" class="sr-only">{@replies}</span>
        <span id="search-tick" class="sr-only">{@tick}</span>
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
	"time"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openComboboxServerSearch() Example {
	return &comboboxServerSearch{
		results: &ui.ComboboxResults{Seq: new(0), Items: comboboxSearchTowns("")},
	}
}

func comboboxSearchTowns(query string) []ui.ComboboxItem {
	q := strings.ToLower(strings.TrimSpace(query))
	out := []ui.ComboboxItem{}
	for _, town := range comboboxAllTowns {
		if strings.Contains(strings.ToLower(town), q) {
			val := strings.ReplaceAll(strings.ToLower(town), " ", "-")
			out = append(out, ui.ComboboxItem{Value: val, Label: town})
		}
	}
	return out
}

type comboboxServerSearch struct {
	tickCount         int
	value, valueLabel string
	results           *ui.ComboboxResults
	searches, replies int
	changes           int
}

func (c *comboboxServerSearch) tick(n int) { c.tickCount = n }

func (c *comboboxServerSearch) handle(e *Event) {
	switch e.Name {
	case "search":
		// A shorter query matches more towns, so this pretend server answers it
		// later. The replies come back newest first, and the older ones are dropped.
		q := e.get("q")
		c.searches++
		e.after(time.Duration(max(0, 5-len([]rune(q)))*600)*time.Millisecond, "found", map[string]any{"q": q, "seq": e.int("seq")})
	case "found":
		seq := e.int("seq")
		c.replies++
		c.results = &ui.ComboboxResults{Seq: &seq, Items: comboboxSearchTowns(e.get("q"))}
	case "changed":
		v := e.get("value")
		c.value = v
		c.valueLabel = comboboxTownLabel(v)
		c.changes++
	case "set":
		v := e.get("town")
		c.value = v
		c.valueLabel = comboboxTownLabel(v)
	}
}

templ (c *comboboxServerSearch) view() {
	<div id="example" class="flex flex-col gap-4 p-6">
		@ui.Combobox(ui.ComboboxProps{
			Control:           ui.Control{ID: "search-town", Name: "town", Value: c.value},
			ValueLabel:        c.valueLabel,
			Items:             c.results,
			OnSearch:          moja.Post("search"),
			OnChange:          moja.Post("changed"),
			Label:             "Town",
			Placeholder:       "Select a town",
			SearchPlaceholder: "Search towns…",
			Class:             "w-[240px]",
		})
		<div class="flex flex-wrap gap-2">
			@ui.Button(ui.ButtonProps{
				Variant: "outline", Size: "sm", ID: "search-set-wete",
				Attrs: moja.Attrs(moja.OnClick(moja.Post("set")), templ.Attributes{"phx-value-town": "wete"}),
			}) {
				Choose Wete
			}
			@ui.Button(ui.ButtonProps{
				Variant: "outline", Size: "sm", ID: "search-clear",
				Attrs: moja.Attrs(moja.OnClick(moja.Post("set")), templ.Attributes{"phx-value-town": ""}),
			}) {
				Clear
			}
		</div>
		<p class="text-sm text-muted-foreground">
			Value on the server:
			<span id="search-value" class="font-medium text-foreground">{ c.value }</span>
			<span id="search-changes" class="sr-only">{ strconv.Itoa(c.changes) }</span>
			<span id="search-searches" class="sr-only">{ strconv.Itoa(c.searches) }</span>
			<span id="search-replies" class="sr-only">{ strconv.Itoa(c.replies) }</span>
			<span id="search-tick" class="sr-only">{ strconv.Itoa(c.tickCount) }</span>
		</p>
	</div>
}

var comboboxAllTowns = []string{
	"Arusha", "Babati", "Bagamoyo", "Bariadi", "Bukoba", "Chake", "Chato",
	"Dar es Salaam", "Dodoma", "Geita", "Handeni", "Ifakara", "Iringa", "Kahama",
	"Kasulu", "Katavi", "Kibaha", "Kibondo", "Kigoma", "Kilosa", "Kilwa",
	"Kondoa", "Korogwe", "Lindi", "Mafinga", "Makambako", "Masasi", "Mbeya",
	"Mbinga", "Morogoro", "Moshi", "Mpanda", "Mtwara", "Musoma", "Mwanza",
	"Nachingwea", "Newala", "Njombe", "Nzega", "Pangani", "Same", "Shinyanga",
	"Singida", "Songea", "Sumbawanga", "Tabora", "Tanga", "Tarime", "Tunduma",
	"Tunduru", "Ujiji", "Unguja", "Urambo", "Usa River", "Wete",
}

func comboboxTownLabel(val string) string {
	if val == "" {
		return ""
	}
	for _, item := range comboboxSearchTowns("") {
		if item.Value == val {
			return item.Label
		}
	}
	return ""
}
```

### Linalolingana kwanza

Sehemu ya kwanza huweka alama kwenye linalolingana kwanza, kwa hiyo Enter hulichukua. Ya pili husubiri vitufe vya mishale.

```elixir
defmodule MyAppWeb.ComboboxAutoHighlight do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Combobox

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-xs flex-col gap-4 p-6">
      <.combobox
        :for={{id, auto} <- [{"highlight-on", true}, {"highlight-off", false}]}
        id={id}
        name={id}
        variant="input"
        auto_highlight={auto}
        label={
          if auto,
            do: "Marks the first match",
            else: "Marks nothing by itself"
        }
        placeholder={
          if auto,
            do: "Marks the first match",
            else: "Marks nothing by itself"
        }
        options={[
          {"Coffee", "coffee"},
          {"Tea", "tea"},
          {"Water", "water"},
          {"Juice", "juice"}
        ]}
      />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ comboboxAutoHighlight() {
	{{
		drinks := []ui.ComboboxOption{
			{Label: "Coffee", Value: "coffee"},
			{Label: "Tea", Value: "tea"},
			{Label: "Water", Value: "water"},
			{Label: "Juice", Value: "juice"},
		}
	}}
	<div id="example" class="flex w-full max-w-xs flex-col gap-4 p-6">
		@ui.Combobox(ui.ComboboxProps{
			Control:     ui.Control{ID: "highlight-on", Name: "highlight-on"},
			Variant:     "input",
			Label:       "Marks the first match",
			Placeholder: "Marks the first match",
			Options:     drinks,
		})
		@ui.Combobox(ui.ComboboxProps{
			Control:         ui.Control{ID: "highlight-off", Name: "highlight-off"},
			Variant:         "input",
			NoAutoHighlight: true,
			Label:           "Marks nothing by itself",
			Placeholder:     "Marks nothing by itself",
			Options:         drinks,
		})
	</div>
}
```

### Kichujio chenye chaguo la Yote

Combobox inayochuja kinachoonyeshwa na ukurasa.

```elixir
defmodule MyAppWeb.ComboboxFilter do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Combobox

  @towns ~w(Arusha Dodoma Iringa Kigoma Mbeya Morogoro Moshi Mwanza Tabora Tanga)

  def mount(socket), do: {:ok, assign(socket, tick: 0, town: "")}

  def handle_event("change", %{"town" => town}, socket),
    do: {:noreply, assign(socket, town: town)}

  def handle_event("change", _params, socket), do: {:noreply, socket}
  def handle_event("reset", _params, socket), do: {:noreply, assign(socket, town: "")}

  def render(assigns) do
    assigns = assign(assigns, :towns, Enum.map(@towns, &{&1, String.downcase(&1)}))

    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <form
        id="town-form"
        phx-change="change"
        phx-auto-recover="ignore"
        phx-target={@myself}
        class="grid gap-4"
      >
        <.combobox
          id="filter-town"
          name="town"
          value={@town}
          label="Town"
          options={[{"All towns", ""} | @towns]}
        />
        <p class="text-sm text-muted-foreground">
          Chosen on the server:
          <span id="filter-chosen" class="font-medium text-foreground">{inspect(@town)}</span>
        </p>
        <.button id="filter-reset" phx-click="reset" phx-target={@myself} variant="outline">
          Show all
        </.button>
      </form>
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

func openComboboxFilter() Example { return &comboboxFilter{} }

type comboboxFilter struct{ town string }

func (c *comboboxFilter) handle(e *Event) {
	switch e.Name {
	case "change":
		if e.has("town") {
			c.town = e.get("town")
		}
	case "reset":
		c.town = ""
	}
}

templ (c *comboboxFilter) view() {
	{{
		opts := make([]ui.ComboboxOption, 0, len(comboboxFilterTowns)+1)
		opts = append(opts, ui.ComboboxOption{Label: "All towns", Value: ""})
		for _, t := range comboboxFilterTowns {
			opts = append(opts, ui.ComboboxOption{Label: t, Value: strings.ToLower(t)})
		}
	}}
	<div id="example" class="w-full max-w-sm">
		<form
			id="town-form"
			{ moja.On("change", moja.Post("change"))... }
			phx-auto-recover="ignore"
			class="grid gap-4"
		>
			@ui.Combobox(ui.ComboboxProps{
				Control: ui.Control{ID: "filter-town", Name: "town", Value: c.town},
				Label:   "Town",
				Options: opts,
			})
			<p class="text-sm text-muted-foreground">
				Chosen on the server:
				<span id="filter-chosen" class="font-medium text-foreground">{ strconv.Quote(c.town) }</span>
			</p>
			@ui.Button(ui.ButtonProps{ID: "filter-reset", Variant: "outline", Attrs: moja.OnClick(moja.Post("reset"))}) {
				Show all
			}
		</form>
	</div>
}

var comboboxFilterTowns = []string{
	"Arusha", "Dodoma", "Iringa", "Kigoma", "Mbeya", "Morogoro", "Moshi", "Mwanza", "Tabora", "Tanga",
}
```

### Ndani ya fomu

Ndani ya fomu, yenye ukaguzi.

```elixir
defmodule MyAppWeb.ComboboxForm do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Combobox
  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Input

  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:form, fn -> to_form(%{}, as: "order") end)
     |> assign_new(:saved, fn -> nil end)}
  end

  def handle_event("validate", %{"order" => params}, socket) do
    {:noreply,
     assign(socket, form: to_form(params, as: "order", errors: errors(params)), saved: nil)}
  end

  def handle_event("save", %{"order" => params}, socket) do
    # A submit counts every field as used, so every error shows. A combobox
    # with nothing chosen submits nothing, so its key is added.
    params =
      params
      |> Map.reject(fn {key, _} -> String.starts_with?(key, "_unused_") end)
      |> Map.put_new("fruit", "")

    case errors(params) do
      [] ->
        {:noreply, assign(socket, form: to_form(params, as: "order"), saved: params["fruit"])}

      errors ->
        {:noreply, assign(socket, form: to_form(params, as: "order", errors: errors), saved: nil)}
    end
  end

  defp errors(params) do
    if params["fruit"] in [nil, ""], do: [fruit: {"can't be blank", []}], else: []
  end

  def render(assigns) do
    assigns =
      assign(assigns, :fruits, [
        {"Apple", "apple"},
        {"Banana", "banana"},
        {"Mango", "mango"},
        {"Orange", "orange"},
        {"Passion fruit", "passion"},
        {"Pineapple", "pineapple"}
      ])

    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.form
        for={@form}
        id="order-form"
        phx-change="validate"
        phx-submit="save"
        phx-target={@myself}
        class="grid gap-6"
      >
        <.field :let={c} field={@form[:name]} label="Name">
          <.input {c} placeholder="Your name" />
        </.field>
        <.field
          :let={c}
          field={@form[:fruit]}
          label="Favourite fruit"
          description="We deliver it every week."
        >
          <.combobox
            {c}
            placeholder="Select a fruit"
            search_placeholder="Search fruits…"
            options={@fruits}
          />
        </.field>
        <.button type="submit">Save</.button>
        <p class="text-sm text-muted-foreground">
          Chosen on the server:
          <span id="order-chosen" class="font-medium text-foreground">{@form[:fruit].value}</span>
          <span id="order-saved" class="sr-only">{@saved}</span>
          <span id="order-tick" class="sr-only">{@tick}</span>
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
	"context"
	"net/url"
	"strconv"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openComboboxForm() Example { return &comboboxForm{} }

type comboboxForm struct {
	name, fruit, saved string
	submitted          bool
	used               url.Values
	tickCount          int
}

func (c *comboboxForm) tick(n int) { c.tickCount = n }

func (c *comboboxForm) handle(e *Event) {
	c.used = e.Form
	switch e.Name {
	case "validate":
		c.name = e.get("order[name]")
		c.fruit = e.get("order[fruit]")
		c.saved = ""
	case "save":
		c.name = e.get("order[name]")
		c.fruit = e.get("order[fruit]")
		c.submitted = true
		if c.fruit != "" {
			c.saved = c.fruit
		} else {
			c.saved = ""
		}
	}
}

templ (c *comboboxForm) view() {
	{{
		nameField := ui.FieldProps{ID: "order_name", Name: "order[name]", Value: c.name, Label: "Name"}
		fruitField := ui.FieldProps{
			ID:          "order_fruit",
			Name:        "order[fruit]",
			Value:       c.fruit,
			Label:       "Favourite fruit",
			Description: "We deliver it every week.",
		}
		if c.fruit == "" && (c.submitted || moja.Used(c.used, "order[fruit]")) {
			fruitField.Errors = []string{"can't be blank"}
		}
	}}
	<div id="example" class="w-full max-w-sm">
		<form
			id="order-form"
			{ moja.On("change", moja.Post("validate"))... }
			{ moja.On("submit", moja.Post("save"))... }
			class="grid gap-6"
		>
			@ui.Field(nameField) {
				@ui.Input(ui.InputProps{
					Control: nameField.Control(),
					Attrs:   templ.Attributes{"placeholder": "Your name"},
				})
			}
			@ui.Field(fruitField) {
				@ui.Combobox(ui.ComboboxProps{
					Control:           fruitField.Control(),
					Placeholder:       "Select a fruit",
					SearchPlaceholder: "Search fruits…",
					Options:           comboboxFruits(ctx),
				})
			}
			@ui.Button(ui.ButtonProps{Type: "submit"}) {
				Save
			}
			<p class="text-sm text-muted-foreground">
				Chosen on the server:
				<span id="order-chosen" class="font-medium text-foreground">{ c.fruit }</span>
				<span id="order-saved" class="sr-only">{ c.saved }</span>
				<span id="order-tick" class="sr-only">{ strconv.Itoa(c.tickCount) }</span>
			</p>
		</form>
	</div>
}

func comboboxFruits(ctx context.Context) []ui.ComboboxOption {
	return []ui.ComboboxOption{
		{Label: "Apple", Value: "apple"},
		{Label: "Banana", Value: "banana"},
		{Label: "Mango", Value: "mango"},
		{Label: "Orange", Value: "orange"},
		{Label: "Passion fruit", Value: "passion"},
		{Label: "Pineapple", Value: "pineapple"},
	}
}
```

### Si sahihi

Kosa la sehemu linaonekana chini ya kitufe na kukiwekea alama.

```elixir
defmodule MyAppWeb.ComboboxInvalid do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Combobox
  import MyAppWeb.Components.UI.Field

  defp people do
    [
      {"Amina Juma", "amina"},
      {"Baraka Mushi", "baraka"},
      {"Neema Kileo", "neema"},
      {"Juma Salim", "juma"}
    ]
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xs p-6">
      <.field
        :let={c}
        id="combobox-invalid"
        name="owner"
        label="Owner"
        errors={["Choose who owns this."]}
      >
        <.combobox
          {c}
          placeholder="Choose a person"
          options={people()}
          class="w-full"
        />
      </.field>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ comboboxInvalid() {
	{{
		field := ui.FieldProps{
			ID:     "combobox-invalid",
			Name:   "owner",
			Label:  "Owner",
			Errors: []string{"Choose who owns this."},
		}
	}}
	<div id="example" class="w-full max-w-xs p-6">
		@ui.Field(field) {
			@ui.Combobox(ui.ComboboxProps{
				Control:     field.Control(),
				Placeholder: "Choose a person",
				Options:     comboboxOwners(),
				Class:       "w-full",
			})
		}
	</div>
}

func comboboxOwners() []ui.ComboboxOption {
	return []ui.ComboboxOption{
		{Label: "Amina Juma", Value: "amina"},
		{Label: "Baraka Mushi", Value: "baraka"},
		{Label: "Neema Kileo", Value: "neema"},
		{Label: "Juma Salim", Value: "juma"},
	}
}
```

### Imezimwa

Combobox isiyoweza kufunguliwa.

```elixir
defmodule MyAppWeb.ComboboxDisabled do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Combobox

  defp people do
    [
      {"Amina Juma", "amina"},
      {"Baraka Mushi", "baraka"},
      {"Neema Kileo", "neema"},
      {"Juma Salim", "juma"}
    ]
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xs p-6">
      <.combobox
        id="combobox-disabled"
        name="owner"
        label="Owner"
        value="amina"
        options={people()}
        disabled
        class="w-full"
      />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ comboboxDisabled() {
	<div id="example" class="w-full max-w-xs p-6">
		@ui.Combobox(ui.ComboboxProps{
			Control: ui.Control{ID: "combobox-disabled", Name: "owner", Value: "amina", Disabled: true},
			Label:   "Owner",
			Options: comboboxOwners(),
			Class:   "w-full",
		})
	</div>
}

func comboboxOwners() []ui.ComboboxOption {
	return []ui.ComboboxOption{
		{Label: "Amina Juma", Value: "amina"},
		{Label: "Baraka Mushi", Value: "baraka"},
		{Label: "Neema Kileo", Value: "neema"},
		{Label: "Juma Salim", Value: "juma"},
	}
}
```

### Ndogo

size="sm" kwa zana na mistari.

```elixir
defmodule MyAppWeb.ComboboxSmall do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Combobox

  defp people do
    [
      {"Amina Juma", "amina"},
      {"Baraka Mushi", "baraka"},
      {"Neema Kileo", "neema"},
      {"Juma Salim", "juma"}
    ]
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xs p-6">
      <.combobox
        id="combobox-small"
        name="owner"
        size="sm"
        label="Owner"
        placeholder="Assign to"
        options={people()}
        class="w-full"
      />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ comboboxSmall() {
	<div id="example" class="w-full max-w-xs p-6">
		@ui.Combobox(ui.ComboboxProps{
			Control:     ui.Control{ID: "combobox-small", Name: "owner"},
			Size:        "sm",
			Label:       "Owner",
			Placeholder: "Assign to",
			Options:     comboboxOwners(),
			Class:       "w-full",
		})
	</div>
}

func comboboxOwners() []ui.ComboboxOption {
	return []ui.ComboboxOption{
		{Label: "Amina Juma", Value: "amina"},
		{Label: "Baraka Mushi", Value: "baraka"},
		{Label: "Neema Kileo", Value: "neema"},
		{Label: "Juma Salim", Value: "juma"},
	}
}
```

### Kulia kwenda kushoto

Orodha na mshale vinafuata mwelekeo.

```elixir
defmodule MyAppWeb.ComboboxRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Combobox

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="w-full max-w-xs p-6">
      <.combobox
        id="combobox-rtl"
        name="fruit"
        label="Fruit"
        placeholder="Select a fruit"
        class="w-full"
        options={[
          {"Mango", "mango"},
          {"Banana", "banana"},
          {"Orange", "orange"}
        ]}
      />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ comboboxRTL() {
	<div id="example" dir="rtl" class="w-full max-w-xs p-6">
		@ui.Combobox(ui.ComboboxProps{
			Control:     ui.Control{ID: "combobox-rtl", Name: "fruit"},
			Label:       "Fruit",
			Placeholder: "Select a fruit",
			Class:       "w-full",
			Options: []ui.ComboboxOption{
				{Label: "Mango", Value: "mango"},
				{Label: "Banana", Value: "banana"},
				{Label: "Orange", Value: "orange"},
			},
		})
	</div>
}
```

## Kuhusu

Tabia yake (kufungua, kibodi, sehemu ya kutafuta, kukaa juu ya ukurasa, thamani inayotumwa na fomu) inatoka kwa `ui-combobox` ya UI SDK, ambayo sehemu yake ya kuandika iko ndani ya dirisha dogo; umbo ni la combobox ya shadcn/ui: `popover` inayofunguliwa na kitufe, ikiwa na `command` ndani (sehemu ya kutafuta juu ya orodha).

Machaguo yasiyobadilika huchujwa kwenye kivinjari:

```heex
<.combobox id="fruit" name="fruit" label="Tunda"
  options={[{"Tufaha", "apple"}, {"Ndizi", "banana"}]} />
```

Ukiweka `on_search`, seva ndiyo inayotafuta. Kila swali hutumwa baada ya `debounce` ms bila kuandika, kama `%{"id" => id, "q" => swali, "seq" => n}`. Seva hujibu kwa kuweka `items` yenye `seq` ileile; jibu lililo la zamani kuliko lile lililokwisha onyeshwa hutupwa, kwa hiyo orodha huishia kwenye matokeo ya swali la mwisho lililoandikwa:

```heex
<.combobox id="person" field={@form[:person]} on_search="search"
  items={@results} value_label={@person_label} />
```

```elixir
def handle_event("search", %{"q" => q, "seq" => seq}, socket) do
  {:noreply, assign(socket, :results, %{seq: seq, items: People.search(q)})}
end
```

`items` ni `%{seq: n, items: [...]}`, au orodha ya kawaida kwa matokeo ya kwanza. Kila kipengee ni `{label, value}` au ramani yenye `:label` na `:value`. Thamani ambayo kipengee chake hakimo kwenye matokeo ya sasa huonyesha `value_label`.

`options` hupokea kile ambacho `Phoenix.HTML.Form.options_for_select/2` hupokea, pamoja na makundi. Thamani hulinganishwa kama maandishi. Chaguo lenye thamani `""` (`{"Zote", ""}`) ni chaguo kama mengine, kama kwenye `select`. Ukiweka `multiple`, thamani ni orodha, kuchagua chaguo hukiwasha au kukizima na orodha hubaki wazi, na fomu hupokea `name[]`.

Ndani ya fomu, tumia `field={@form[:fruit]}`, au weka combobox ndani ya `<.field>` na usambaze sifa zake. Combobox ni kipengele kinachoshiriki katika fomu, kwa hiyo `phx-change` na kutuma fomu hupokea thamani yake bila hook; maandishi yanayoandikwa kwenye sehemu ya kutafuta hayafiki `phx-change`. Ukiweka `on_change`, seva pia hupokea `%{"id" => id, "value" => value}`.

Seva ndiyo inayomiliki thamani. `value` mpya hufika kwenye ukurasa ulio wazi kupitia `data-moja-value` na hairudishwi kwa seva. Sehemu ya ndani huchorwa mara moja kisha huachiwa UI SDK (`phx-update="ignore"`), kwa hiyo swali lililoandikwa, orodha iliyo wazi na kitovu hubaki baada ya kila sasisho. Makosa na maelezo hufika kwenye kitufe kupitia `data-moja-invalid` na `data-moja-describedby`, bila kuchorwa upya. `options`, maandishi, `name`, `multiple` au `disabled` yakibadilika, kitambulisho cha kifuniko hubadilika na combobox huchorwa upya.

`form/3` ya `Phoenix.LiveViewTest` haioni combobox, kwa sababu ni kipengele maalum (custom element). Tuma thamani yake kwa `MojaUI.Test.change_value/4`.

### Kuandikia moja kwa moja

`variant="input"` huweka sehemu ya maandishi kwenye ukurasa, kama `ComboboxInput` ya shadcn/ui; orodha hufunguka chini yake mtu anapoandika. Ukiwa na `multiple`, kila chaguo ni kibandiko ndani ya sehemu: mishale hufikia vibandiko, na `Backspace` kwenye sehemu tupu huondoa cha mwisho. Slot ya `:leading` hushika alama kabla ya maandishi.

`clearable` huongeza kitufe cha kuondoa chaguo kwa maumbo yote mawili. La kwanza linalolingana huangazwa mtu anapoandika, kwa hiyo `Enter` hulichukua; `auto_highlight={false}` huachia vitufe vya mishale.

### Chaguo zenye zaidi ya maandishi

Slot ya `:item` huchora kila chaguo, na hupewa ulichotoa kwa chaguo hilo, kwa hiyo ramani inaweza kubeba zaidi ya jina na thamani. Jina bado ndilo linaloonyeshwa na kulinganishwa na maandishi; `keywords` kwenye ramani huongeza maneno mengine yanayolingana. Matokeo ya utafutaji wa seva huonyesha jina lake tu.

## Marejeo ya API

### `<.combobox>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | Kitambulisho cha kipengele cha combobox. `<label for>` yenye kitambulisho hiki huipa jina. Kitambulisho cha kifuniko hutokana nacho; kitufe ni `<id>-trigger`. |
| `field` | `Phoenix.HTML.FormField` | `nil` | Sehemu ya fomu (`@form[:person]`): hutoa jina, thamani na makosa. |
| `name` | `string` | `nil` | Jina ambalo thamani hutumwa nalo. |
| `value` | `any` | `nil` | Thamani iliyochaguliwa: maandishi au atomu, `nil` kama hakuna; orodha ukiweka `multiple`. |
| `value_label` | `string` | `nil` | Jina la `value` pale kipengee chake hakimo kwenye `options` wala `items`. |
| `options` | `list` | `[]` | Machaguo yanayochujwa kwenye kivinjari, kama `Phoenix.HTML.Form.options_for_select/2` inavyoyapokea. |
| `items` | `any` | `nil` | Matokeo ya seva: `%{seq: n, items: [...]}` yenye `seq` ya utafutaji inaoujibu, au orodha kwa matokeo ya kwanza. Vipengee ni `{label, value}` au ramani. |
| `on_search` | `any` | `nil` | Jina la tukio au `%JS{}`; hupokea `%{"id" => id, "q" => swali, "seq" => n}`. Ukiiweka, seva huchuja na kivinjari hakichuji. |
| `debounce` | `integer` | `250` | Milisekunde bila kuandika kabla ya kutafuta. Chaguo-msingi ni 250. |
| `placeholder` | `string` | `nil` | Huonyeshwa kwenye kitufe wakati hakuna kilichochaguliwa. Chaguo-msingi ni "Chagua chaguo" kwa lugha ya ukurasa. |
| `search_placeholder` | `string` | `nil` | Huonyeshwa kwenye sehemu tupu ya kutafuta. Chaguo-msingi ni "Tafuta…" kwa lugha ya ukurasa. |
| `empty_text` | `string` | `nil` | Huonyeshwa pale hakuna kinacholingana. Chaguo-msingi ni "Hakuna matokeo" kwa lugha ya ukurasa. |
| `label` | `string` | `nil` | Jina linalosomwa na visoma skrini, halionyeshwi. Liache ikiwa `<label for>` inayoonekana tayari inaipa jina. |
| `variant` | `"button" \| "input"` | `"button"` | `button` hufungua utafutaji, `input` ni sehemu inayoandikiwa kwenye ukurasa. |
| `size` | `"default" \| "sm"` | `"default"` | `default` (urefu wa 36 px) au `sm` (32 px). |
| `side` | `"top" \| "right" \| "bottom" \| "left"` | `"bottom"` | ukingo ambapo orodha hufunguka: `top`, `right`, `bottom` (kawaida) au `left`. Hugeuka upande wa pili nafasi ikikosekana. |
| `align` | `"start" \| "center" \| "end"` | `"start"` | jinsi inavyojipanga kwenye ukingo huo: `start` (kawaida), `center` au `end`. |
| `clearable` | `boolean` | `false` | Huongeza kitufe cha kuondoa chaguo. |
| `auto_highlight` | `boolean` | `true` | Huangaza la kwanza linalolingana mtu anapoandika, ili `Enter` ilichukue. |
| `separators` | `boolean` | `false` | Mstari kati ya makundi. |
| `multiple` | `boolean` | `false` | Thamani kadhaa; thamani ni orodha. |
| `disabled` | `boolean` | `false` | Huzima kidhibiti: hakipati kitovu wala hakibadiliki, na thamani yake haitumwi. |
| `required` | `boolean` | `false` | Fomu haitumwi mpaka kitu kichaguliwe. |
| `aria-describedby` | `string` | `nil` | Vitambulisho vya maandishi yanayoeleza combobox (`<.field>` huvitoa). |
| `aria-invalid` | `any` | `nil` | `"true"` wakati kosa linaonyeshwa (`<.field>` huitoa). |
| `on_change` | `any` | `nil` | Jina la tukio au `%JS{}`; hupokea `%{"id" => id, "value" => value}`. |
| `target` | `any` | `nil` | `phx-target` kwa `on_change` na `on_search`. |
| `class` | `any` | `nil` | Huunganishwa na madarasa ya kitufe au sehemu ya maandishi. |
| `content_class` | `any` | `nil` | Huunganishwa na madarasa ya dirisha dogo. |
| `rest` | `global` | `—` | Sifa nyingine, huwekwa kwenye kifuniko. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `item` |  | Huchora chaguo, unalopewa kwa `:let` kama ulivyolitoa. Si kwa utafutaji wa seva. |
| `leading` |  | Kabla ya maandishi ya `variant="input"`, kama vile alama. |

## Marejeo ya API (Go)

### `ui.Combobox`

`Combobox(p ComboboxProps)`

Combobox is a searchable list of options, opened from a button or typed into directly.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Control.ID` | `string` | Control.ID is the id of the combobox element: a Label's For names it. |
| `Control.Name` | `string` | Jina la sehemu kwenye fomu. |
| `Control.Value` | `string` | Thamani inayoonyesha. |
| `Control.DescribedBy` | `string` | DescribedBy holds the ids of the description and of the error. |
| `Control.Invalid` | `bool` | Kama thamani ina kosa. |
| `Control.Disabled` | `bool` | Kama kimezimwa. |
| `Values` | `[]string` | Values holds the chosen values when Multiple is true. |
| `ValueLabel` | `string` | Jina la `value` pale kipengee chake hakimo kwenye `options` wala `items`. |
| `Options` | `[]ComboboxOption` | Options are filtered in the browser. |
| `Items` | `*ComboboxResults` | Items are results from a server search. |
| `OnSearch` | `moja.JS` | OnSearch runs while the person types, with id, q and seq. With it, the server filters instead of the browser. |
| `Debounce` | `int` | Milisekunde bila kuandika kabla ya kutafuta. Chaguo-msingi ni 250. |
| `Placeholder` | `string` | Huonyeshwa kwenye kitufe wakati hakuna kilichochaguliwa. Chaguo-msingi ni "Chagua chaguo" kwa lugha ya ukurasa. |
| `SearchPlaceholder` | `string` | Huonyeshwa kwenye sehemu tupu ya kutafuta. Chaguo-msingi ni "Tafuta…" kwa lugha ya ukurasa. |
| `EmptyText` | `string` | Huonyeshwa pale hakuna kinacholingana. Chaguo-msingi ni "Hakuna matokeo" kwa lugha ya ukurasa. |
| `Label` | `string` | Jina linalosomwa na visoma skrini, halionyeshwi. Liache ikiwa `<label for>` inayoonekana tayari inaipa jina. |
| `Variant` | `string` | `button` hufungua utafutaji, `input` ni sehemu inayoandikiwa kwenye ukurasa. |
| `Size` | `string` | `default` (urefu wa 36 px) au `sm` (32 px). |
| `Side` | `string` | ukingo ambapo orodha hufunguka: `top`, `right`, `bottom` (kawaida) au `left`. Hugeuka upande wa pili nafasi ikikosekana. |
| `Align` | `string` | jinsi inavyojipanga kwenye ukingo huo: `start` (kawaida), `center` au `end`. |
| `Clearable` | `bool` | Huongeza kitufe cha kuondoa chaguo. |
| `NoAutoHighlight` | `bool` | NoAutoHighlight turns off highlighting the first match while typing. |
| `Separators` | `bool` | Mstari kati ya makundi. |
| `Multiple` | `bool` | Thamani kadhaa; thamani ni orodha. |
| `Required` | `bool` | Fomu haitumwi mpaka kitu kichaguliwe. |
| `OnChange` | `moja.JS` | OnChange runs when the choice changes, with id and value. |
| `Item` | `func(ComboboxOption) templ.Component` | Item draws each static option instead of its plain Label. |
| `Leading` | `templ.Component` | Kabla ya maandishi ya `variant="input"`, kama vile alama. |
| `Class` | `string` | Huunganishwa na madarasa ya kitufe au sehemu ya maandishi. |
| `ContentClass` | `string` | Huunganishwa na madarasa ya dirisha dogo. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.ComboboxOption`

ComboboxOption is one choice, or with Options a group of them named by Label. An option with an empty Value ("All") is a choice like the others.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Label` | `string` |  |
| `Value` | `string` |  |
| `Disabled` | `bool` | Kama kimezimwa. |
| `Keywords` | `[]string` |  |
| `Data` | `any` | Data holds extra values for the Item renderer. |
| `Options` | `[]ComboboxOption` |  |

### `ui.ComboboxResults`

ComboboxResults is a server search reply, with an optional sequence number so stale replies are dropped.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Items` | `[]ComboboxItem` |  |
| `Seq` | `*int` |  |

### `ui.ComboboxItem`

ComboboxItem is one option returned by a server search.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Value` | `string` |  |
| `Label` | `string` |  |
| `Disabled` | `bool` | Kama kimezimwa. |

## Kibodi

Mtindo: Combobox

| Kitufe | Kitendo |
| --- | --- |
| `Enter`, `Space`, `ArrowDown` | Kwenye kitufe: hufungua orodha na kupeleka kitovu kwenye sehemu ya kutafuta |
| Herufi | Kwenye sehemu ya kutafuta: huchuja orodha, au hutafuta kwenye seva |
| `ArrowDown`, `ArrowUp` | Kwenye sehemu ya kutafuta: huangaza chaguo linalofuata au lililotangulia; kitovu hubaki kwenye sehemu hiyo |
| `Home`, `End` | Kwenye sehemu ya kutafuta: huangaza chaguo la kwanza au la mwisho |
| `Enter` | Kwenye sehemu ya kutafuta: huchagua chaguo lililoangazwa, hufunga orodha na kurudisha kitovu kwenye kitufe |
| `Escape` | Hufunga orodha bila kuchagua na kurudisha kitovu kwenye kitufe |
| `Tab` | Hufunga orodha bila kuchagua na kupeleka kitovu mbele |
| `Backspace` | Kwenye sehemu tupu ya `variant="input"` yenye `multiple`: huondoa chaguo la mwisho |
| `ArrowLeft`, `ArrowRight` | Kwenye sehemu hiyo: huhama kati ya maandishi na vibandiko |
