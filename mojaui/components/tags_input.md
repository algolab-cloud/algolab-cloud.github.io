# Tags Input

A field for a list of tags: add with Enter, a comma or a pasted list, remove with a button or Backspace, with a limit and server suggestions.

```elixir
defmodule MyAppWeb.TagsInputBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.TagsInput

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <div class="grid gap-2">
        <.label for={"#{@id}-topics"}>Topics</.label>
        <.tags_input
          id={"#{@id}-topics"}
          name="topics"
          value={["Water", "Roads"]}
          placeholder="Add a topic"
        />
      </div>
      <div class="grid gap-2">
        <.label for={"#{@id}-off"}>Disabled</.label>
        <.tags_input id={"#{@id}-off"} name="off" value={["Schools"]} disabled />
      </div>
    </div>
    """
  end
end
```

## Installation

```bash
mix moja_ui.add tags_input
```

## Usage

```heex
<.tags_input id="labels" name="labels" value={["urgent"]} aria-label="Labels" />
```

## The value

The form receives a list. Set `max` to stop after a number of tags, and check the list again on the server.

## Examples

### At most three

A highest number of tags.

```elixir
defmodule MyAppWeb.TagsInputLimit do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.TagsInput

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-2">
      <.label for={"#{@id}-days"}>Market days</.label>
      <.tags_input
        id={"#{@id}-days"}
        name="days"
        max={3}
        placeholder="Such as Monday"
      />
      <p class="text-sm text-muted-foreground">Up to three.</p>
    </div>
    """
  end
end
```

### Suggestions from the server

The server suggests as you type.

```elixir
defmodule MyAppWeb.TagsInputSuggestions do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.TagsInput

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, typed: "")}

  @impl true
  def handle_event("search", %{"q" => query}, socket) do
    {:noreply, assign(socket, :typed, query)}
  end

  defp suggestions(query) do
    [
      "Maize",
      "Rice",
      "Beans",
      "Cassava",
      "Bananas"
    ]
    |> Enum.filter(&String.contains?(String.downcase(&1), String.downcase(query)))
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-2">
      <.label for={"#{@id}-crops"}>Crops</.label>
      <.tags_input
        id={"#{@id}-crops"}
        name="crops"
        suggestions={suggestions(@typed)}
        on_search="search"
        target={@myself}
      />
    </div>
    """
  end
end
```

### In a form

The tags are sent with the form and checked by the server.

```elixir
defmodule MyAppWeb.TagsInputForm do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.TagsInput

  @impl true
  def mount(socket) do
    {:ok, assign(socket, tick: 0, saved: nil, form: to_form(%{"tags" => []}, as: "post"))}
  end

  @impl true
  def handle_event("validate", %{"post" => params}, socket) do
    {:noreply, assign(socket, saved: nil, form: changed_form(params))}
  end

  def handle_event("save", %{"post" => params}, socket) do
    params = Map.reject(params, fn {key, _} -> String.starts_with?(key, "_unused_") end)
    saved = if errors(params) == [], do: tags(params)

    {:noreply, assign(socket, saved: saved, form: changed_form(params))}
  end

  defp changed_form(params),
    do: to_form(%{"tags" => tags(params)}, as: "post", errors: shown_errors(params))

  # The list arrives with one empty string when there is no tag.
  defp tags(params), do: params |> Map.get("tags", []) |> Enum.reject(&(&1 == ""))

  defp errors(params) do
    if tags(params) == [], do: [tags: {"can't be blank", []}], else: []
  end

  # An error shows only once the field has been used.
  defp shown_errors(%{"_unused_tags" => _}), do: []
  defp shown_errors(params), do: errors(params)

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.form
        for={@form}
        id={"#{@id}-form"}
        phx-change="validate"
        phx-submit="save"
        phx-target={@myself}
        class="grid gap-4"
      >
        <.field
          :let={c}
          field={@form[:tags]}
          label="Topics"
          description="Enter or a comma adds one."
        >
          <.tags_input {c} max={5} />
        </.field>
        <.button type="submit" class="w-fit">Save</.button>
        <p :if={@saved} id={"#{@id}-saved"} role="status" class="text-sm font-medium">
          Saved: {Enum.join(@saved, ", ")}
        </p>
      </.form>
    </div>
    """
  end
end
```

### Value set by the server

The server sets the tags.

```elixir
defmodule MyAppWeb.TagsInputServerValue do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.TagsInput

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, value: [], changes: 0)}

  @impl true
  def handle_event("set", %{"tags" => tags}, socket) do
    {:noreply, assign(socket, :value, String.split(tags, ",", trim: true))}
  end

  # phx-change on the form: the person's adding and removing.
  def handle_event("changed", %{"topics" => tags}, socket) do
    {:noreply,
     assign(socket,
       value: Enum.reject(tags, &(&1 == "")),
       changes: socket.assigns.changes + 1
     )}
  end

  def handle_event("changed", _params, socket), do: {:noreply, socket}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-sm flex-col gap-4">
      <form id={"#{@id}-form"} phx-change="changed" phx-target={@myself} class="grid gap-2">
        <.label for={"#{@id}-topics"}>Topics</.label>
        <.tags_input id={"#{@id}-topics"} name="topics" value={@value} />
      </form>
      <div class="flex flex-wrap gap-2">
        <.button
          variant="outline"
          size="sm"
          id={"#{@id}-set"}
          phx-click="set"
          phx-value-tags="A,B"
          phx-target={@myself}
        >
          Set to A and B
        </.button>
        <.button
          variant="outline"
          size="sm"
          id={"#{@id}-clear"}
          phx-click="set"
          phx-value-tags=""
          phx-target={@myself}
        >
          Clear
        </.button>
      </div>
      <p class="text-sm text-muted-foreground">
        Value on the server:
        <span id={"#{@id}-value"} class="font-medium text-foreground">{Enum.join(@value, ", ")}</span>
        <span id={"#{@id}-changes"} class="sr-only">{@changes}</span>
        <span id={"#{@id}-tick"} class="sr-only">{@tick}</span>
      </p>
    </div>
    """
  end
end
```

### Looks

The looks of an input, and tags that move into place.

```elixir
defmodule MyAppWeb.TagsInputLooks do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.TagsInput

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <div class="grid gap-2">
        <.label for={"#{@id}-filled"}>Filled</.label>
        <.tags_input
          id={"#{@id}-filled"}
          name="filled"
          variant="filled"
          animate
          value={[
            "Water",
            "Roads",
            "Schools"
          ]}
        />
      </div>
      <div class="grid gap-2">
        <.label for={"#{@id}-underline"}>Underline</.label>
        <.tags_input
          id={"#{@id}-underline"}
          name="underline"
          variant="underline"
          animate
          value={["Water"]}
        />
      </div>
    </div>
    """
  end
end
```

## About

Markup plus a colocated hook (`.TagsInput`), no UI SDK. There is no APG
pattern for it. The box is `input`'s, and grows as tags wrap.

    <.field :let={c} field={@form[:tags]} label="Topics">
      <.tags_input {c} max={5} />
    </.field>

`variant` (`outline`, `filled`, `underline`) and `size` (`sm`, `default`, `lg`) are those of
`input`. With `animate` a new tag rises into its place, and when one is removed the
others slide to close the gap.

### Adding and removing

`Enter` or a comma adds the typed word. Pasted text with commas, semicolons,
tabs or new lines is split into several tags. What is still typed when the
field is left is added too. A word that is already there (in any letter case)
is refused, and so is one more than `max`; the field says why.

A tag is removed with its button, or the last one with `Backspace` in the
empty field.

### What the form sends

An ordinary list under `name[]`, so a field `post[tags]` arrives as
`%{"post" => %{"tags" => ["a", "b"]}}`. With no tags it sends `[""]`, as
Phoenix's own checkbox groups do; `Ecto.Changeset.cast/4` turns that into an
empty list.

### Suggestions

`suggestions` draws a row of buttons under the field; one already chosen is
hidden. To have the server search while the person types, set `on_search`: it
receives `%{"id" => id, "q" => text}` and the server answers by assigning
other `suggestions`.

### The server owns the value

`value` (or the form field's value) reaches the page through `data-moja-value`.
Tags added in the browser stay across patches; they are replaced only when the
server's list has changed since the last patch. Writing the server's list
sends no event.

## API Reference

### `<.tags_input>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `string` | `nil` | The text field's id, so a `<label for>` names it. Required unless `field` is given. The hook's element is `"#{id}-root"`. |
| `name` | `string` | `—` | The list is sent under this name with `[]`. With `field`, it comes from it. |
| `value` | `any` | `—` | The tags the server holds: a list of strings. With `field`, from it. |
| `field` | `Phoenix.HTML.FormField` | `—` | A form field, such as `@form[:tags]`. Gives id, name, value and `aria-invalid`. |
| `max` | `integer` | `nil` | The most tags allowed, or `nil` for no limit. |
| `suggestions` | `list` | `[]` | Words offered as buttons under the field. |
| `on_search` | `any` | `nil` | An event name or a `%JS{}`, sent while the person types; receives `%{"id" => id, "q" => text}`. |
| `target` | `any` | `nil` | `phx-target` for `on_search`. |
| `variant` | `"outline" \| "filled" \| "underline"` | `"outline"` | The look of the box: `outline` has a border, `filled` a grey ground and `underline` one line below. The same names on every text field. |
| `size` | `"default" \| "sm" \| "lg"` | `"default"` | The least height of the box: 36 px, 32 px or 40 px. |
| `animate` | `boolean` | `false` | A new tag rises into its place, and the others slide when one is removed. |
| `disabled` | `boolean` | `false` |  |
| `class` | `any` | `nil` | Merged into the classes of the box, so the caller wins. |
| `rest` | `global` | `—` | Spread on the text field: `placeholder`, `maxlength` (of one tag), `aria-*`. |

## Keyboard

Pattern: none

| Key | Action |
| --- | --- |
| `Enter`, `,` | Adds the typed word as a tag; `Enter` in an empty field submits the form |
| `Backspace` | In an empty field, removes the last tag |
| `Tab`, `Shift+Tab` | Moves between the field, the remove buttons and the suggestions |
| `Enter`, `Space`, `Backspace`, `Delete` | On a remove button, removes that tag |
