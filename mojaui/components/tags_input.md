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

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ tagsInputBasic() {
	<div id="example" class="grid w-full max-w-sm gap-6">
		<div class="grid gap-2">
			@ui.Label(ui.LabelProps{For: "example-topics"}) {
				Topics
			}
			@ui.TagsInput(ui.TagsInputProps{
				Control: ui.Control{ID: "example-topics", Name: "topics"},
				Values:  []string{"Water", "Roads"},
				Attrs:   templ.Attributes{"placeholder": "Add a topic"},
			})
		</div>
		<div class="grid gap-2">
			@ui.Label(ui.LabelProps{For: "example-off"}) {
				Disabled
			}
			@ui.TagsInput(ui.TagsInputProps{
				Control: ui.Control{ID: "example-off", Name: "off", Disabled: true},
				Values:  []string{"Schools"},
			})
		</div>
	</div>
}
```

## Installation

```bash
mix moja_ui.add tags_input
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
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

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ tagsInputLimit() {
	<div id="example" class="grid w-full max-w-sm gap-2">
		@ui.Label(ui.LabelProps{For: "example-days"}) {
			Market days
		}
		@ui.TagsInput(ui.TagsInputProps{
			Control: ui.Control{ID: "example-days", Name: "days"},
			Max:     new(3),
			Attrs:   templ.Attributes{"placeholder": "Such as Monday"},
		})
		<p class="text-sm text-muted-foreground">Up to three.</p>
	</div>
}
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

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"context"
	"strings"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openTagsInputSuggestions() Example { return &tagsInputSuggestions{} }

type tagsInputSuggestions struct {
	typed string
}

func (t *tagsInputSuggestions) handle(e *Event) {
	if e.Name == "search" {
		t.typed = e.get("q")
	}
}

templ (t *tagsInputSuggestions) view() {
	<div id="example" class="grid w-full max-w-sm gap-2">
		@ui.Label(ui.LabelProps{For: "example-crops"}) {
			Crops
		}
		@ui.TagsInput(ui.TagsInputProps{
			Control:     ui.Control{ID: "example-crops", Name: "crops"},
			Suggestions: tagsInputFilterCrops(ctx, t.typed),
			OnSearch:    moja.Post("search"),
		})
	</div>
}

func tagsInputFilterCrops(ctx context.Context, query string) []string {
	all := []string{
		"Maize",
		"Rice",
		"Beans",
		"Cassava",
		"Bananas",
	}
	q := strings.ToLower(query)
	var out []string
	for _, crop := range all {
		if strings.Contains(strings.ToLower(crop), q) {
			out = append(out, crop)
		}
	}
	return out
}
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

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"strings"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openTagsInputForm() Example { return &tagsInputForm{} }

type tagsInputForm struct {
	tags  []string
	saved []string
	used  bool
}

func (t *tagsInputForm) handle(e *Event) {
	t.tags = tagsInputNonEmpty(e.all("post[tags][]"))
	switch e.Name {
	case "validate":
		t.saved = nil
		t.used = moja.Used(e.Form, "post[tags][]")
	case "save":
		t.used = true
		if len(t.tags) > 0 {
			t.saved = append([]string(nil), t.tags...)
		} else {
			t.saved = nil
		}
	}
}

templ (t *tagsInputForm) view() {
	{{
		field := ui.FieldProps{
			ID:          "post_tags",
			Name:        "post[tags]",
			Label:       "Topics",
			Description: "Enter or a comma adds one.",
		}
		if t.used && len(t.tags) == 0 {
			field.Errors = []string{"can't be blank"}
		}
	}}
	<div id="example" class="w-full max-w-sm">
		<form
			id="example-form"
			{ moja.On("change", moja.Post("validate"))... }
			{ moja.On("submit", moja.Post("save"))... }
			class="grid gap-4"
		>
			@ui.Field(field) {
				@ui.TagsInput(ui.TagsInputProps{
					Control: field.Control(),
					Values:  t.tags,
					Max:     new(5),
				})
			}
			@ui.Button(ui.ButtonProps{Type: "submit", Class: "w-fit"}) {
				Save
			}
			if len(t.saved) > 0 {
				<p id="example-saved" role="status" class="text-sm font-medium">
					Saved: { strings.Join(t.saved, ", ") }
				</p>
			}
		</form>
	</div>
}

func tagsInputNonEmpty(list []string) []string {
	var out []string
	for _, s := range list {
		if s != "" {
			out = append(out, s)
		}
	}
	return out
}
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

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"strconv"
	"strings"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openTagsInputServerValue() Example { return &tagsInputServerValue{} }

type tagsInputServerValue struct {
	value          []string
	changes, count int
}

func (t *tagsInputServerValue) tick(n int) { t.count = n }

func (t *tagsInputServerValue) handle(e *Event) {
	switch e.Name {
	case "set":
		raw := e.get("tags")
		t.value = nil
		for _, part := range strings.Split(raw, ",") {
			if part != "" {
				t.value = append(t.value, part)
			}
		}
	case "changed":
		if e.has("topics[]") {
			t.value = tagsInputNonEmpty(e.all("topics[]"))
			t.changes++
		}
	}
}

templ (t *tagsInputServerValue) view() {
	<div id="example" class="flex w-full max-w-sm flex-col gap-4">
		<form id="example-form" { moja.On("change", moja.Post("changed"))... } class="grid gap-2">
			@ui.Label(ui.LabelProps{For: "example-topics"}) {
				Topics
			}
			@ui.TagsInput(ui.TagsInputProps{
				Control: ui.Control{ID: "example-topics", Name: "topics"},
				Values:  t.value,
			})
		</form>
		<div class="flex flex-wrap gap-2">
			@ui.Button(ui.ButtonProps{
				Variant: "outline", Size: "sm", ID: "example-set",
				Attrs: moja.Attrs(moja.OnClick(moja.Post("set")), templ.Attributes{"phx-value-tags": "A,B"}),
			}) {
				Set to A and B
			}
			@ui.Button(ui.ButtonProps{
				Variant: "outline", Size: "sm", ID: "example-clear",
				Attrs: moja.Attrs(moja.OnClick(moja.Post("set")), templ.Attributes{"phx-value-tags": ""}),
			}) {
				Clear
			}
		</div>
		<p class="text-sm text-muted-foreground">
			Value on the server:
			<span id="example-value" class="font-medium text-foreground">{ strings.Join(t.value, ", ") }</span>
			<span id="example-changes" class="sr-only">{ strconv.Itoa(t.changes) }</span>
			<span id="example-tick" class="sr-only">{ strconv.Itoa(t.count) }</span>
		</p>
	</div>
}

func tagsInputNonEmpty(list []string) []string {
	var out []string
	for _, s := range list {
		if s != "" {
			out = append(out, s)
		}
	}
	return out
}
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

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ tagsInputLooks() {
	<div id="example" class="grid w-full max-w-sm gap-6">
		<div class="grid gap-2">
			@ui.Label(ui.LabelProps{For: "example-filled"}) {
				Filled
			}
			@ui.TagsInput(ui.TagsInputProps{
				Control: ui.Control{ID: "example-filled", Name: "filled"},
				Variant: "filled",
				Animate: true,
				Values:  []string{"Water", "Roads", "Schools"},
			})
		</div>
		<div class="grid gap-2">
			@ui.Label(ui.LabelProps{For: "example-underline"}) {
				Underline
			}
			@ui.TagsInput(ui.TagsInputProps{
				Control: ui.Control{ID: "example-underline", Name: "underline"},
				Variant: "underline",
				Animate: true,
				Values:  []string{"Water"},
			})
		</div>
	</div>
}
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

## API Reference (Go)

### `ui.TagsInput`

`TagsInput(p TagsInputProps)`

TagsInput is a field for a list of short words drawn as removable tags.

| Field | Type | Description |
| --- | --- | --- |
| `Control.ID` | `string` | Control.ID is the text field's id: a Label's For names it. |
| `Control.Name` | `string` | The name of the field in the form. |
| `Control.Value` | `string` | The value it shows. |
| `Control.DescribedBy` | `string` | DescribedBy holds the ids of the description and of the error. |
| `Control.Invalid` | `bool` | Whether the value is wrong. |
| `Control.Disabled` | `bool` | Whether it is switched off. |
| `Values` | `[]string` | Values is the list of tags. If empty and Control.Value is set, that single tag is used. |
| `Max` | `*int` | Max is the most tags allowed, or nil for no limit. |
| `Suggestions` | `[]string` | Suggestions are words offered as buttons under the field. |
| `OnSearch` | `moja.JS` | OnSearch runs while the person types, receiving id and q. |
| `Variant` | `string` | outline, filled or underline. |
| `Size` | `string` | default, sm or lg. |
| `Animate` | `bool` | Animate lets a new tag rise into place and slides remaining tags on remove. |
| `Class` | `string` | Class goes to the box, Attrs to the text field. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

## Keyboard

Pattern: none

| Key | Action |
| --- | --- |
| `Enter`, `,` | Adds the typed word as a tag; `Enter` in an empty field submits the form |
| `Backspace` | In an empty field, removes the last tag |
| `Tab`, `Shift+Tab` | Moves between the field, the remove buttons and the suggestions |
| `Enter`, `Space`, `Backspace`, `Delete` | On a remove button, removes that tag |
