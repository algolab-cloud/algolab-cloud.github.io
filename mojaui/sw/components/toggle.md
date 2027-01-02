# Toggle

Kitufe chenye hali mbili chenye aria-pressed, katika aina mbili na ukubwa tatu.

```elixir
defmodule MyAppWeb.ToggleWithText do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Toggle
  import MyAppWeb.Components.UI.Icon

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex items-center gap-2 p-6">
      <.toggle id="toggle-text-italic">
        <.icon name="italic" />Italic
      </.toggle>
      <.toggle id="toggle-text-bold" pressed>
        <.icon name="bold" />Bold
      </.toggle>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ toggleWithText() {
	<div id="example" class="flex items-center gap-2 p-6">
		@ui.Toggle(ui.ToggleProps{ID: "toggle-text-italic"}) {
			@ui.Icon(ui.IconProps{Name: "italic"})
			Italic
		}
		@ui.Toggle(ui.ToggleProps{ID: "toggle-text-bold", Pressed: true}) {
			@ui.Icon(ui.IconProps{Name: "bold"})
			Bold
		}
	</div>
}
```

## Usakinishaji

```bash
mix moja_ui.add toggle
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

```heex
<.toggle id="bold" label="Nene">B</.toggle>
```

Ipe toggle yenye aikoni tu `label`. Hali yake ya kubonyezwa inatangazwa na visoma skrini.

## Toggle au switch

Toggle ni kitufe kinachobaki kimebonyezwa, kama herufi nene. Swichi inawasha au kuzima mpangilio.

## Mifano

### Aikoni

Kitufe kinachobaki kimebonyezwa, chenye aikoni tu.

```elixir
defmodule MyAppWeb.ToggleIcon do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Toggle
  import MyAppWeb.Components.UI.Icon

  @impl true
  def mount(socket), do: {:ok, assign(socket, :tick, 0)}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex items-center gap-2 p-6" data-tick={@tick}>
      <.toggle id="toggle-bold" label="Bold"><.icon name="bold" /></.toggle>
      <.toggle id="toggle-italic" label="Italic" pressed>
        <.icon name="italic" />
      </.toggle>
      <.toggle id="toggle-underline" label="Underline">
        <.icon name="underline" />
      </.toggle>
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

	"github.com/algolab-cloud/mojaui/go/ui"
)

func openToggleIcon() Example { return &toggleIcon{} }

type toggleIcon struct{ count int }

func (t *toggleIcon) tick(n int) { t.count = n }

templ (t *toggleIcon) view() {
	<div id="example" class="flex items-center gap-2 p-6" data-tick={ strconv.Itoa(t.count) }>
		@ui.Toggle(ui.ToggleProps{ID: "toggle-bold", Label: "Bold"}) {
			@ui.Icon(ui.IconProps{Name: "bold"})
		}
		@ui.Toggle(ui.ToggleProps{ID: "toggle-italic", Label: "Italic", Pressed: true}) {
			@ui.Icon(ui.IconProps{Name: "italic"})
		}
		@ui.Toggle(ui.ToggleProps{ID: "toggle-underline", Label: "Underline"}) {
			@ui.Icon(ui.IconProps{Name: "underline"})
		}
	</div>
}
```

### Ya mstari

Chenye mpaka.

```elixir
defmodule MyAppWeb.ToggleOutline do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Toggle
  import MyAppWeb.Components.UI.Icon

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex items-center gap-2 p-6">
      <.toggle id="toggle-outline-italic" variant="outline" label="Italic">
        <.icon name="italic" />
      </.toggle>
      <.toggle
        id="toggle-outline-bold"
        variant="outline"
        label="Bold"
        pressed
      >
        <.icon name="bold" />
      </.toggle>
      <.toggle id="toggle-outline-text" variant="outline">
        <.icon name="underline" />Underline
      </.toggle>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ toggleOutline() {
	<div id="example" class="flex items-center gap-2 p-6">
		@ui.Toggle(ui.ToggleProps{ID: "toggle-outline-italic", Variant: "outline", Label: "Italic"}) {
			@ui.Icon(ui.IconProps{Name: "italic"})
		}
		@ui.Toggle(ui.ToggleProps{ID: "toggle-outline-bold", Variant: "outline", Label: "Bold", Pressed: true}) {
			@ui.Icon(ui.IconProps{Name: "bold"})
		}
		@ui.Toggle(ui.ToggleProps{ID: "toggle-outline-text", Variant: "outline"}) {
			@ui.Icon(ui.IconProps{Name: "underline"})
			Underline
		}
	</div>
}
```

### Ukubwa

Ndogo, kawaida na kubwa.

```elixir
defmodule MyAppWeb.ToggleSizes do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Toggle
  import MyAppWeb.Components.UI.Icon

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex items-center gap-2 p-6">
      <.toggle id="toggle-size-sm" size="sm" variant="outline" label="Bold">
        <.icon name="bold" />
      </.toggle>
      <.toggle id="toggle-size-default" variant="outline" label="Bold">
        <.icon name="bold" />
      </.toggle>
      <.toggle id="toggle-size-lg" size="lg" variant="outline" label="Bold">
        <.icon name="bold" />
      </.toggle>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ toggleSizes() {
	<div id="example" class="flex items-center gap-2 p-6">
		@ui.Toggle(ui.ToggleProps{ID: "toggle-size-sm", Size: "sm", Variant: "outline", Label: "Bold"}) {
			@ui.Icon(ui.IconProps{Name: "bold"})
		}
		@ui.Toggle(ui.ToggleProps{ID: "toggle-size-default", Variant: "outline", Label: "Bold"}) {
			@ui.Icon(ui.IconProps{Name: "bold"})
		}
		@ui.Toggle(ui.ToggleProps{ID: "toggle-size-lg", Size: "lg", Variant: "outline", Label: "Bold"}) {
			@ui.Icon(ui.IconProps{Name: "bold"})
		}
	</div>
}
```

### Imezimwa

Toggle isiyobonyezeka.

```elixir
defmodule MyAppWeb.ToggleDisabled do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Toggle
  import MyAppWeb.Components.UI.Icon

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex items-center gap-2 p-6">
      <.toggle id="toggle-disabled" disabled>
        <.icon name="underline" />Underline
      </.toggle>
      <.toggle id="toggle-disabled-pressed" variant="outline" disabled pressed>
        <.icon name="underline" />Underline
      </.toggle>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ toggleDisabled() {
	<div id="example" class="flex items-center gap-2 p-6">
		@ui.Toggle(ui.ToggleProps{ID: "toggle-disabled", Disabled: true}) {
			@ui.Icon(ui.IconProps{Name: "underline"})
			Underline
		}
		@ui.Toggle(ui.ToggleProps{ID: "toggle-disabled-pressed", Variant: "outline", Disabled: true, Pressed: true}) {
			@ui.Icon(ui.IconProps{Name: "underline"})
			Underline
		}
	</div>
}
```

### Inamilikiwa na seva

Seva inakibonyeza na kukiachilia.

```elixir
defmodule MyAppWeb.ToggleServerSet do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Toggle
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, pressed: false, changes: 0)}

  @impl true
  def handle_event("change", %{"value" => "bold", "pressed" => pressed}, socket) do
    {:noreply, assign(socket, pressed: pressed == "true", changes: socket.assigns.changes + 1)}
  end

  def handle_event("server-set", %{"pressed" => pressed}, socket),
    do: {:noreply, assign(socket, :pressed, pressed == "true")}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-3 p-6" data-tick={@tick}>
      <.toggle
        id="toggle-server"
        value="bold"
        pressed={@pressed}
        on_change="change"
        target={@myself}
        variant="outline"
        label="Bold"
      >
        <.icon name="bold" />
      </.toggle>
      <div class="flex flex-wrap gap-2">
        <.button
          id="toggle-server-on"
          variant="outline"
          size="sm"
          phx-click="server-set"
          phx-value-pressed="true"
          phx-target={@myself}
        >
          Press from the server
        </.button>
        <.button
          id="toggle-server-off"
          variant="ghost"
          size="sm"
          phx-click="server-set"
          phx-value-pressed="false"
          phx-target={@myself}
        >
          Release from the server
        </.button>
      </div>
      <p id="toggle-server-state" class="text-sm text-muted-foreground">
        {if @pressed,
          do: "The server sees the toggle pressed.",
          else: "The server sees the toggle not pressed."}
      </p>
      <p id="toggle-server-changes" class="text-sm text-muted-foreground">
        {gettext("Changes by the person: %{count}", count: @changes)}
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
	"fmt"
	"strconv"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openToggleServerSet() Example { return &toggleServerSet{} }

type toggleServerSet struct {
	count, changes int
	pressed        bool
}

func (t *toggleServerSet) tick(n int) { t.count = n }

func (t *toggleServerSet) handle(e *Event) {
	switch e.Name {
	case "change":
		if e.get("value") == "bold" {
			t.pressed = e.get("pressed") == "true"
			t.changes++
		}
	case "server-set":
		t.pressed = e.get("pressed") == "true"
	}
}

templ (t *toggleServerSet) view() {
	<div id="example" class="flex flex-col items-start gap-3 p-6" data-tick={ strconv.Itoa(t.count) }>
		@ui.Toggle(ui.ToggleProps{
			ID:       "toggle-server",
			Value:    "bold",
			Pressed:  t.pressed,
			OnChange: moja.Post("change"),
			Variant:  "outline",
			Label:    "Bold",
		}) {
			@ui.Icon(ui.IconProps{Name: "bold"})
		}
		<div class="flex flex-wrap gap-2">
			@ui.Button(ui.ButtonProps{
				ID: "toggle-server-on", Variant: "outline", Size: "sm",
				Attrs: moja.Attrs(moja.OnClick(moja.Post("server-set")), templ.Attributes{"phx-value-pressed": "true"}),
			}) {
				Press from the server
			}
			@ui.Button(ui.ButtonProps{
				ID: "toggle-server-off", Variant: "ghost", Size: "sm",
				Attrs: moja.Attrs(moja.OnClick(moja.Post("server-set")), templ.Attributes{"phx-value-pressed": "false"}),
			}) {
				Release from the server
			}
		</div>
		<p id="toggle-server-state" class="text-sm text-muted-foreground">
			if t.pressed {
				The server sees the toggle pressed.
			} else {
				The server sees the toggle not pressed.
			}
		</p>
		<p id="toggle-server-changes" class="text-sm text-muted-foreground">
			{ fmt.Sprintf("Changes by the person: %v", t.changes) }
		</p>
	</div>
}
```

### Kulia kwenda kushoto

Aikoni inakaa kulia kwa neno lake.

```elixir
defmodule MyAppWeb.ToggleRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Toggle

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" lang="ar">
      <.toggle id={"#{@id}-bold"} variant="outline"><.icon name="bold" />{"عريض"}</.toggle>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ toggleRtl() {
	<div id="example" dir="rtl" lang="ar">
		@ui.Toggle(ui.ToggleProps{ID: "example-bold", Variant: "outline"}) {
			@ui.Icon(ui.IconProps{Name: "bold"})
			عريض
		}
	</div>
}
```

## Kuhusu

Maandishi ya HTML tu, hakuna JavaScript yetu. Ni `<button>` yenye `aria-pressed`, ambayo msomaji wa skrini hutangaza kama "kimebonyezwa". Aina na ukubwa ni vya shadcn/ui new-york v4.

```heex
<.toggle label="Nzito" value="bold" on_change="format" target={@myself} pressed={@bold}>
  <.icon name="bold" />
</.toggle>
```

Njia mbili za kumiliki hali:

- Kwa `on_change`, seva ndiyo humiliki. Mbofyo hutuma tukio lenye `%{"value" => value, "pressed" => "true" | "false"}` (hali ambayo mbofyo unaomba, kama maandishi), na kidhibiti chako huweka `pressed`, ambayo uonyeshaji unaofuata huionyesha. Seva inaweza pia kuweka `pressed` yenyewe.
- Bila hiyo, kivinjari ndicho humiliki. `pressed` ni hali ya kuanzia tu: mbofyo hubadilisha `aria-pressed` kwa amri ya JS ya LiveView (`JS.toggle_attribute`), na LiveView huiacha sifa hiyo katika masasisho yanayofuata (`phx-mounted={JS.ignore_attributes("aria-pressed")}`).

Kitufe cha kubadilisha kisicho na maandishi yanayoonekana hakina jina, kwa hiyo kinatoa `ArgumentError` wakati wa kuonyesha isipokuwa kikiwa na `label` (`aria-label` yake).

`toggle_variants/1` hurudisha madarasa yale yale kama maandishi, ili kijenzi kingine kiyatumie.

## Marejeo ya API

### `<.toggle>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `pressed` | `boolean` | `false` | kama kitufe kimewashwa. Hali ya kuanzia, au hali ya seva kwa `on_change`. |
| `value` | `string` | `nil` | `value` ya kitufe. LiveView huituma kama `value` pamoja na tukio, ili kidhibiti kimoja kihudumie vitufe vingi. |
| `on_change` | `any` | `nil` | jina la tukio au `%JS{}`; seva ndiyo humiliki `pressed`. Hupokea `%{"value" => value, "pressed" => "true" \| "false"}`, hali ambayo mbofyo unaomba. |
| `target` | `any` | `nil` | `phx-target` kwa `on_change`. |
| `variant` | `"default" \| "outline"` | `"default"` | mwonekano: `default` au `outline`. |
| `size` | `"default" \| "sm" \| "lg"` | `"default"` | ukubwa: `default`, `sm` au `lg`. |
| `disabled` | `boolean` | `false` | huzima kitufe. |
| `label` | `string` | `nil` | jina kwa teknolojia saidizi (`aria-label`). Linahitajika kitufe kisipokuwa na maandishi yanayoonekana. |
| `id` | `string` | `nil` | inahitajika bila `on_change` (kivinjari ndicho kinachomiliki hali). |
| `class` | `any` | `nil` | madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | sifa nyingine, huwekwa kwenye `<button>`: `form`, `name`, `aria-*`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maudhui ya kitufe. |

## Marejeo ya API (Go)

### `ui.Toggle`

`Toggle(p ToggleProps)`

Toggle is a two-state button that is on or off.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | Id ya elementi. |
| `Pressed` | `bool` |  |
| `Value` | `string` |  |
| `OnChange` | `moja.JS` | OnChange makes the server own Pressed; without it, clicks toggle aria-pressed in the browser. |
| `Variant` | `string` | mwonekano: `default` au `outline`. |
| `Size` | `string` | ukubwa: `default`, `sm` au `lg`. |
| `Disabled` | `bool` | huzima kitufe. |
| `Label` | `string` | jina kwa teknolojia saidizi (`aria-label`). Linahitajika kitufe kisipokuwa na maandishi yanayoonekana. |
| `Class` | `string` | madarasa ya ziada, yanaunganishwa mwisho. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.ToggleVariants`

`ToggleVariants(variant, size string) (string, error)`

ToggleVariants returns the merged classes for a toggle variant and size.

## Kibodi

Mtindo: Button

| Kitufe | Kitendo |
| --- | --- |
| `Enter`, `Space` | Hubadilisha kitufe kati ya kimebonyezwa na hakijabonyezwa |
