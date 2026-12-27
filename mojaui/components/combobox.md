# Combobox

A searchable list of options, opened from a button or typed into directly, filtered in the browser or searched on the server.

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

## Installation

```bash
mix moja_ui.add combobox
```

## Usage

```heex
<.combobox id="fruit" name="fruit" label="Fruit" options={[{"Mango", "mango"}]} />
```

With `on_search` the server searches; `multiple` takes a list. `clearable` adds a button that empties it.

## Two shapes

The default is a button that opens a search. `variant="input"` puts the text field on the page; with `multiple`, the choices are chips in it.

```heex
<.combobox
  id="towns"
  name="towns"
  variant="input"
  multiple
  label="Towns"
  options={[{"Arusha", "arusha"}, {"Mwanza", "mwanza"}]}
/>
```

## Composition

```text
combobox
├─ :leading
└─ :item
```

An `:item` slot draws an option and is given what you passed for it, so an option may be a map with a picture or a second line. Results of a server search show their label only.

## Accessibility

Give it a `label`. The arrows move through the options and `Enter` chooses.

## Combobox or select

Use `select` for a short list and `combobox` when people need to search.

## Examples

### Typed into directly

The text field is on the page, with an icon before it.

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

### Choices as chips

Each choice is a chip in the field. Backspace in the empty field removes the last one.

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

### Several values

Several choices; the list stays open.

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

### Clear button

A cross removes the choice, and the focus stays on the button.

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

### Groups

Options under headings, from the same shapes options_for_select takes.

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

### Options with more than text

A slot draws each option. Typing also matches its keywords, here the user name.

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

### Searched on the server

The server searches while the person types.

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

### First match

The first field marks the first match, so Enter takes it. The second waits for the arrow keys.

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

### A filter with an All option

A combobox that filters what the page shows.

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

### In a form

Inside a form, with validation.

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

### Invalid

The error of a field shows under the button and marks it.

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

### Disabled

A combobox that cannot be opened.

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

### Small

size="sm" for toolbars and rows.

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

### Right to left

The list and the chevron follow the direction.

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

## About

The behaviour (opening, the keyboard, the search field, top-layer positioning,
the value submitted with a form) comes from UI SDK's `ui-combobox`, with its
input inside the popup; the shape is shadcn/ui's combobox: a `popover` opened
by a button, holding a `command` (a search field above the list).

Static options are filtered in the browser:

    <.combobox id="fruit" name="fruit" label="Fruit"
      options={[{"Apple", "apple"}, {"Banana", "banana"}]} />

With `on_search`, the server searches. Each query is pushed after `debounce`
ms without typing, as `%{"id" => id, "q" => query, "seq" => n}`. The server
answers by assigning `items` with the same `seq`; a reply older than the
last one shown is dropped, so the list always ends on the results for the
last query typed:

    <.combobox id="person" field={@form[:person]} on_search="search"
      items={@results} value_label={@person_label} />

    def handle_event("search", %{"q" => q, "seq" => seq}, socket) do
      {:noreply, assign(socket, :results, %{seq: seq, items: People.search(q)})}
    end

`items` is `%{seq: n, items: [...]}`, or a plain list for the first results.
Each item is `{label, value}` or a map with `:label` and `:value`. A value
whose item is not in the current results shows `value_label`.

`options` takes what `Phoenix.HTML.Form.options_for_select/2` takes, groups
included. Values are compared as strings. An option whose value is `""`
(`{"All", ""}`) is a choice like the others, as in `select`. With `multiple`, the value is a
list, choosing an option toggles it and keeps the list open, and the form
receives `name[]`.

### Typed into directly

`variant="input"` puts the text field on the page, as shadcn/ui's
`ComboboxInput`; the list opens under it while the person types. With
`multiple`, each choice is a chip in the field: the arrow keys reach the
chips, and `Backspace` in the empty field removes the last one. A `:leading`
slot holds an icon before the text.

    <.combobox id="skills" name="skills" variant="input" multiple label="Skills"
      options={@skills} value={["elixir"]} />

`clearable` adds a button that empties either variant. The first match is
highlighted while the person types, so `Enter` takes it; `auto_highlight={false}`
leaves that to the arrow keys.

### Options with more than text

An `:item` slot draws each option, and is given what you passed for it, so a
map may carry more than its label and value. The label is still what the
field shows and what typing is matched with; `keywords` in the map adds words
that match too:

    <.combobox id="owner" name="owner" label="Owner"
      options={[%{label: "Amina Juma", value: "amina", role: "Editor", keywords: ["amina@example.com"]}]}>
      <:item :let={person}>
        {person.label} <span class="text-muted-foreground">{person.role}</span>
      </:item>
    </.combobox>

Results of a server search show their label only.

In a form, pass `field={@form[:fruit]}`, or put the combobox in a `<.field>`
and spread its attributes. The combobox is a form-associated element, so
`phx-change` and submit receive its value with no hook; the search field's
own typing never reaches `phx-change`. With `on_change`, the server is also
sent `%{"id" => id, "value" => value}`.

The server owns the value. A new `value` reaches the open page through
`data-moja-value` and is not sent back. The inside is rendered once and then
left to UI SDK (`phx-update="ignore"`), so the typed query, the open list
and the focus survive every patch. Errors and the description reach the
button through `data-moja-invalid` and `data-moja-describedby`, without a
remount. When `options`, the texts, `name`, `multiple` or `disabled` change,
the wrapper's id changes and the combobox mounts again.

`Phoenix.LiveViewTest`'s `form/3` does not see the combobox, because it is a
custom element. Send its value with `MojaUI.Test.change_value/4`.

## API Reference

### `<.combobox>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` | The id of the combobox element. A `<label for>` with this id names it. The wrapper's id is derived from it; the button is `<id>-trigger`. |
| `field` | `Phoenix.HTML.FormField` | `nil` | A form field (`@form[:person]`): gives the name, the value and the errors. |
| `name` | `string` | `nil` | The name the value submits under. |
| `value` | `any` | `nil` | The selected value: a string or an atom, `nil` for none; a list with `multiple`. |
| `value_label` | `string` | `nil` | The label of `value` when its item is not among `options` or `items`. |
| `options` | `list` | `[]` | Options filtered in the browser, as `Phoenix.HTML.Form.options_for_select/2` takes them. |
| `items` | `any` | `nil` | Server results: `%{seq: n, items: [...]}` with the `seq` of the search it answers, or a list for the first results. Items are `{label, value}` or maps. |
| `on_search` | `any` | `nil` | An event name or a `%JS{}`; receives `%{"id" => id, "q" => query, "seq" => n}`. With it, the server filters and the browser does not. |
| `debounce` | `integer` | `250` | Milliseconds without typing before a search. |
| `placeholder` | `string` | `nil` | Shown on the button while nothing is chosen. Defaults to the translated "Select an option". |
| `search_placeholder` | `string` | `nil` | Shown in the empty search field. Defaults to the translated "Search…". |
| `empty_text` | `string` | `nil` | Shown when nothing matches. Defaults to the translated "No results". |
| `label` | `string` | `nil` | The accessible name, read by screen readers and not shown. Leave it out when a visible `<label for>` names the combobox. |
| `variant` | `"button" \| "input"` | `"button"` | A button that opens the search, or a field that is typed into on the page. |
| `size` | `"default" \| "sm"` | `"default"` |  |
| `side` | `"top" \| "right" \| "bottom" \| "left"` | `"bottom"` | The edge the list opens on. It flips to the other side when there is no room. |
| `align` | `"start" \| "center" \| "end"` | `"start"` | How the list lines up along that edge. `start` and `end` follow the page's direction. |
| `clearable` | `boolean` | `false` | Adds a button that removes the choice. |
| `auto_highlight` | `boolean` | `true` | Highlights the first match while the person types, so `Enter` takes it. |
| `separators` | `boolean` | `false` | A line between the groups. |
| `multiple` | `boolean` | `false` | Several values; the value is a list. |
| `disabled` | `boolean` | `false` |  |
| `required` | `boolean` | `false` |  |
| `aria-describedby` | `string` | `nil` | Ids of the text that describes the combobox (`<.field>` passes it). |
| `aria-invalid` | `any` | `nil` | `"true"` while an error shows (`<.field>` passes it). |
| `on_change` | `any` | `nil` | An event name or a `%JS{}`; receives `%{"id" => id, "value" => value}`. |
| `target` | `any` | `nil` | `phx-target` for `on_change` and `on_search`. |
| `class` | `any` | `nil` | Merged into the classes of the button or the field. |
| `content_class` | `any` | `nil` | Merged into the popup's classes. |
| `rest` | `global` | `—` | Spread on the wrapper. |

| Slot | Attributes | Description |
| --- | --- | --- |
| `item` |  | Draws an option, given with `:let` as you passed it. Not for a server search. |
| `leading` |  | Before the text of `variant="input"`, such as an icon. |

## Keyboard

Pattern: Combobox

| Key | Action |
| --- | --- |
| `Enter`, `Space`, `ArrowDown` | On the button: opens the list and moves focus to the search field |
| Printable characters | In the search field: filters the list, or searches on the server |
| `ArrowDown`, `ArrowUp` | In the search field: moves the highlight to the next or the previous option; focus stays in the field |
| `Home`, `End` | In the search field: moves the highlight to the first or the last option |
| `Enter` | In the search field: chooses the highlighted option, closes the list and returns focus to the button |
| `Escape` | Closes the list without choosing and returns focus to the button |
| `Tab` | Closes the list without choosing and moves focus on |
| `Backspace` | In the empty field of `variant="input"` with `multiple`: removes the last choice |
| `ArrowLeft`, `ArrowRight` | In that field: moves between the text and the chips |
