# Tags Input

Sehemu ya orodha ya lebo: ongeza kwa Enter, koma au orodha iliyobandikwa, ondoa kwa kitufe au Backspace, kwa kikomo na mapendekezo ya seva.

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

## Usakinishaji

```bash
mix moja_ui.add tags_input
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

```heex
<.tags_input id="labels" name="labels" value={["haraka"]} aria-label="Lebo" />
```

## Thamani

Fomu inapokea orodha. Weka `max` kusimama baada ya idadi fulani ya lebo, na ukague orodha tena kwenye seva.

## Mifano

### Zisizozidi tatu

Idadi ya juu ya lebo.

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

### Mapendekezo kutoka kwa seva

Seva inapendekeza unapoandika.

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

### Ndani ya fomu

Lebo zinatumwa na fomu na kukaguliwa na seva.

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

### Thamani iliyowekwa na seva

Seva inaweka lebo.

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

### Mionekano

Mionekano ya sehemu ya kuandika, na lebo zinazosogea mahali pake.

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

## Kuhusu

HTML pamoja na hook yetu (`.TagsInput`) iliyo ndani ya faili ya kijenzi, bila UI SDK. Hakuna mtindo wa APG kwa hiki. Umbo ni la `input`, na hukua lebo zinapojaa mstari.

```heex
<.field :let={c} field={@form[:tags]} label="Mada">
  <.tags_input {c} max={5} />
</.field>
```

`variant` (`outline`, `filled`, `underline`) na `size` (`sm`, `default`, `lg`) ni zile za `input`. Ukiweka `animate` lebo mpya inapanda mahali pake, na moja ikiondolewa nyingine zinasogea kuziba pengo.

### Kuongeza na kuondoa

`Enter` au koma huongeza neno lililoandikwa. Maandishi yaliyobandikwa yenye koma, nukta-mkato, tabo au mistari mipya hugawanywa kuwa lebo kadhaa. Kilichoandikwa bado wakati wa kutoka kwenye sehemu nacho huongezwa. Neno ambalo tayari lipo (kwa herufi zozote) hukataliwa, na pia lililozidi `max`; sehemu husema kwa nini.

Lebo huondolewa kwa kitufe chake, au ya mwisho kwa `Backspace` kwenye sehemu tupu.

### Fomu inatuma nini

Orodha ya kawaida chini ya `name[]`, kwa hiyo uga `post[tags]` hufika kama `%{"post" => %{"tags" => ["a", "b"]}}`. Bila lebo hutuma `[""]`, kama vikundi vya visanduku vya Phoenix; `Ecto.Changeset.cast/4` hufanya hiyo kuwa orodha tupu.

### Mapendekezo

`suggestions` huchora safu ya vitufe chini ya sehemu; lililokwisha chaguliwa hufichwa. Ili seva itafute mtu anapoandika, weka `on_search`: hupokea `%{"id" => id, "q" => text}` na seva hujibu kwa kuweka `suggestions` nyingine.

### Seva ndiyo inayomiliki thamani

`value` (au thamani ya uga wa fomu) hufika kupitia `data-moja-value`. Lebo zilizoongezwa kwenye kivinjari hubaki baada ya viraka; hubadilishwa tu orodha ya seva inapobadilika. Kuandika orodha ya seva hakutumi tukio.

## Marejeo ya API

### `<.tags_input>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` | `string` | `nil` | id ya sehemu ya kuandika, ili `<label for>` iipe jina. Kipengele cha hook ni `"#{id}-root"`. |
| `name` | `string` | `—` | orodha hutumwa chini ya jina hili pamoja na `[]`. Ukiweka `field`, linatoka kwenye uga. |
| `value` | `any` | `—` | lebo ambazo seva inazo: orodha ya maandishi. Ukiweka `field`, inatoka kwenye uga. |
| `field` | `Phoenix.HTML.FormField` | `—` | uga wa fomu, kama `@form[:tags]`. Unatoa id, jina, thamani na `aria-invalid`. |
| `max` | `integer` | `nil` | idadi kubwa ya lebo inayoruhusiwa, au `nil` bila kikomo. |
| `suggestions` | `list` | `[]` | maneno yanayotolewa kama vitufe chini ya sehemu. |
| `on_search` | `any` | `nil` | jina la tukio au `%JS{}`, hutumwa mtu anapoandika. |
| `target` | `any` | `nil` | `phx-target` ya `on_search`. |
| `variant` | `"outline" \| "filled" \| "underline"` | `"outline"` | mwonekano wa umbo: `outline` ina mpaka, `filled` ina usuli wa kijivu na `underline` ina mstari mmoja chini. Majina ni yale yale kwenye kila sehemu ya maandishi. |
| `size` | `"default" \| "sm" \| "lg"` | `"default"` | urefu wa chini kabisa wa umbo: px 36 (`default`), px 32 (`sm`) au px 40 (`lg`). |
| `animate` | `boolean` | `false` | lebo mpya inapanda mahali pake, na nyingine zinasogea moja ikiondolewa. |
| `disabled` | `boolean` | `false` | huzima sehemu, vitufe na thamani inayotumwa. |
| `class` | `any` | `nil` | huunganishwa na madarasa ya kisanduku, kwa hiyo yako yanashinda. |
| `rest` | `global` | `—` | sifa zinazopelekwa kwenye sehemu ya kuandika: `placeholder`, `maxlength` (ya lebo moja), `aria-*`. |

## Marejeo ya API (Go)

### `ui.TagsInput`

`TagsInput(p TagsInputProps)`

TagsInput is a field for a list of short words drawn as removable tags.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Control.ID` | `string` | Control.ID is the text field's id: a Label's For names it. |
| `Control.Name` | `string` | Jina la sehemu kwenye fomu. |
| `Control.Value` | `string` | Thamani inayoonyesha. |
| `Control.DescribedBy` | `string` | DescribedBy holds the ids of the description and of the error. |
| `Control.Invalid` | `bool` | Kama thamani ina kosa. |
| `Control.Disabled` | `bool` | Kama kimezimwa. |
| `Values` | `[]string` | Values is the list of tags. If empty and Control.Value is set, that single tag is used. |
| `Max` | `*int` | Max is the most tags allowed, or nil for no limit. |
| `Suggestions` | `[]string` | maneno yanayotolewa kama vitufe chini ya sehemu. |
| `OnSearch` | `moja.JS` | OnSearch runs while the person types, receiving id and q. |
| `Variant` | `string` | mwonekano wa umbo: `outline` ina mpaka, `filled` ina usuli wa kijivu na `underline` ina mstari mmoja chini. Majina ni yale yale kwenye kila sehemu ya maandishi. |
| `Size` | `string` | urefu wa chini kabisa wa umbo: px 36 (`default`), px 32 (`sm`) au px 40 (`lg`). |
| `Animate` | `bool` | lebo mpya inapanda mahali pake, na nyingine zinasogea moja ikiondolewa. |
| `Class` | `string` | huunganishwa na madarasa ya kisanduku, kwa hiyo yako yanashinda. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

## Kibodi

Mtindo: hakuna

| Kitufe | Kitendo |
| --- | --- |
| `Enter`, `,` | Huongeza neno lililoandikwa kuwa lebo; `Enter` kwenye sehemu tupu hutuma fomu |
| `Backspace` | Kwenye sehemu tupu, huondoa lebo ya mwisho |
| `Tab`, `Shift+Tab` | Huhama kati ya sehemu, vitufe vya kuondoa na mapendekezo |
| `Enter`, `Space`, `Backspace`, `Delete` | Kwenye kitufe cha kuondoa, huondoa lebo hiyo |
