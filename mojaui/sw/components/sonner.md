# Sonner

Arifa fupi kwenye kona ya skrini, kutoka kwenye flash au push_event, zinazojificha zenyewe.

```elixir
defmodule MyAppWeb.SonnerAction do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, archived: 0, undone: 0)}

  # The action's `target` is this component's root, so the Undo event comes
  # back here and not to the page's LiveView.
  @impl true
  def handle_event("archive", _params, socket) do
    {:noreply,
     socket
     |> update(:archived, &(&1 + 1))
     |> MojaUI.Toast.push("Message archived",
       action: [
         label: "Undo",
         event: "undo",
         target: "#" <> socket.assigns.id
       ]
     )}
  end

  def handle_event("undo", %{"id" => _toast_id}, socket) do
    {:noreply, socket |> update(:archived, &max(&1 - 1, 0)) |> update(:undone, &(&1 + 1))}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-3">
      <.button id="sonner-archive" variant="outline" phx-click="archive" phx-target={@myself}>
        Archive message
      </.button>
      <p id="sonner-archived" class="text-sm text-muted-foreground">
        {gettext("Archived: %{count}", count: @archived)}
      </p>
      <p id="sonner-undone" class="text-sm text-muted-foreground">
        {gettext("Undone: %{count}", count: @undone)}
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

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openSonnerAction() Example { return &sonnerAction{} }

type sonnerAction struct{ archived, undone int }

func (s *sonnerAction) handle(e *Event) {
	switch e.Name {
	case "archive":
		s.archived++
		e.then(moja.Toast{
			Title: "Message archived", Action: "Undo", ActionPost: "undo", ActionTarget: "#example",
		}.Show())
	case "undo":
		s.archived = max(s.archived-1, 0)
		s.undone++
	}
}

templ (s *sonnerAction) view() {
	<div id="example" class="flex flex-col items-start gap-3">
		@ui.Button(ui.ButtonProps{ID: "sonner-archive", Variant: "outline", Attrs: moja.OnClick(moja.Post("archive"))}) {
			Archive message
		}
		<p id="sonner-archived" class="text-sm text-muted-foreground">
			{ fmt.Sprintf("Archived: %v", s.archived) }
		</p>
		<p id="sonner-undone" class="text-sm text-muted-foreground">
			{ fmt.Sprintf("Undone: %v", s.undone) }
		</p>
	</div>
}
```

## Usakinishaji

```bash
mix moja_ui.add sonner
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

Weka `toaster/1` moja kwenye mpangilio wako, kisha tuma toast kutoka seva.

```heex
<.toaster id="toaster" flash={%{}} />
```

Ndani ya kishughulikia tukio: `MojaUI.Toast.push(socket, "Imehifadhiwa", variant: "success")`.

## Cha kusema

Toast inatoweka. Itumie kuthibitisha kilichofanyika, kamwe si kama nakala pekee ya kosa ambalo mtu lazima alishughulikie.

## Mifano

### Aina

Kawaida, mafanikio, taarifa, onyo na kosa.

```elixir
defmodule MyAppWeb.SonnerVariants do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button

  @impl true
  def handle_event("show", %{"variant" => variant}, socket) do
    {:noreply, MojaUI.Toast.push(socket, text(variant), variant: variant)}
  end

  defp text("default"), do: "Event has been created"
  defp text("success"), do: "Event has been created"
  defp text("info"), do: "Be at the area 10 minutes before the event time"
  defp text("warning"), do: "Event start time cannot be earlier than 8am"
  defp text("error"), do: "Event has not been created"

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center gap-2">
      <.button
        :for={
          {variant, label} <- [
            {"default", "Default"},
            {"success", "Success"},
            {"info", "Info"},
            {"warning", "Warning"},
            {"error", "Error"}
          ]
        }
        id={"sonner-variant-" <> variant}
        variant="outline"
        phx-click="show"
        phx-value-variant={variant}
        phx-target={@myself}
      >
        {label}
      </.button>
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

func openSonnerVariants() Example { return sonnerVariants{} }

type sonnerVariants struct{}

func (sonnerVariants) handle(e *Event) {
	text := map[string]string{
		"default": "Event has been created",
		"success": "Event has been created",
		"info":    "Be at the area 10 minutes before the event time",
		"warning": "Event start time cannot be earlier than 8am",
		"error":   "Event has not been created",
	}[e.get("variant")]
	if text != "" {
		e.then(moja.Toast{Title: text, Variant: e.get("variant")}.Show())
	}
}

templ (sonnerVariants) view() {
	<div id="example" class="flex flex-wrap items-center gap-2">
		for _, variant := range [][2]string{
			{"default", "Default"}, {"success", "Success"}, {"info", "Info"},
			{"warning", "Warning"}, {"error", "Error"},
		} {
			@ui.Button(ui.ButtonProps{
				ID: "sonner-variant-" + variant[0], Variant: "outline",
				Attrs: templ.Attributes{"phx-click": "show", "phx-value-variant": variant[0]},
			}) {
				{ variant[1] }
			}
		}
	</div>
}
```

### Inapakia, kisha imekamilika

Toast ya upakiaji inayogeuka kuwa matokeo seva ikimaliza.

```elixir
defmodule MyAppWeb.SonnerPromiseLike do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, saving: false)}

  # A loading toast first; when the work is done, a toast with the same id
  # replaces it in place. The "work" here is a timer.
  @impl true
  def update(%{saved: true}, socket) do
    {:ok,
     socket
     |> assign(:saving, false)
     |> MojaUI.Toast.push("Settings saved",
       id: "settings-save",
       variant: "success",
       description: "Your changes are live."
     )}
  end

  def update(assigns, socket), do: {:ok, assign(socket, assigns)}

  @impl true
  def handle_event("save", _params, socket) do
    send_update_after(__MODULE__, [id: socket.assigns.id, saved: true], 1500)

    {:noreply,
     socket
     |> assign(:saving, true)
     |> MojaUI.Toast.push("Saving settings…",
       id: "settings-save",
       variant: "loading"
     )}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id}>
      <.button id="sonner-save" phx-click="save" phx-target={@myself} loading={@saving}>
        Save settings
      </.button>
    </div>
    """
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"time"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openSonnerPromiseLike() Example { return &sonnerPromiseLike{} }

// While the work goes on, the page asks for its end. The work here is a timer.
type sonnerPromiseLike struct{ saving bool }

func (s *sonnerPromiseLike) handle(e *Event) {
	switch e.Name {
	case "save":
		s.saving = true
		e.then(moja.Toast{Title: "Saving settings…", ID: "settings-save", Variant: "loading"}.Show())
		e.after(1500*time.Millisecond, "saved", nil)
	case "saved":
		s.saving = false
		e.then(moja.Toast{
			Title: "Settings saved", Description: "Your changes are live.", ID: "settings-save", Variant: "success",
		}.Show())
	}
}

templ (s *sonnerPromiseLike) view() {
	<div id="example">
		@ui.Button(ui.ButtonProps{ID: "sonner-save", Loading: s.saving, Attrs: moja.OnClick(moja.Post("save"))}) {
			Save settings
		}
	</div>
}
```

### Kutoka kwenye push_event

Seva inatuma toast kutoka tukio lolote.

```elixir
defmodule MyAppWeb.SonnerPushEvent do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button

  # The raw event, without the MojaUI.Toast helper. Two seconds, so the
  # browser test can watch it hide.
  @impl true
  def handle_event("show", _params, socket) do
    {:noreply,
     push_event(socket, "moja:toast", %{
       title: "Event has been created",
       description: "Sunday, December 03, 2023 at 9:00 AM",
       duration: 2000
     })}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id}>
      <.button id="sonner-push" variant="outline" phx-click="show" phx-target={@myself}>
        Show toast
      </.button>
    </div>
    """
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"time"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openSonnerPushEvent() Example { return sonnerPushEvent{} }

type sonnerPushEvent struct{}

func (sonnerPushEvent) handle(e *Event) {
	e.then(moja.Toast{
		Title: "Event has been created", Description: "Sunday, December 03, 2023 at 9:00 AM",
		Duration: 2 * time.Second,
	}.Show())
}

templ (sonnerPushEvent) view() {
	<div id="example">
		@ui.Button(ui.ButtonProps{ID: "sonner-push", Variant: "outline", Attrs: moja.OnClick(moja.Post("show"))}) {
			Show toast
		}
	</div>
}
```

### Kutoka kwenye flash

Ujumbe wa flash wa LiveView unaoonyeshwa kama toast.

```elixir
defmodule MyAppWeb.SonnerFlash do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button

  @impl true
  def handle_event("flash", %{"kind" => kind}, socket) when kind in ~w(info success error) do
    {:noreply,
     socket |> put_flash(kind, message(kind)) |> push_navigate(to: socket.assigns.this_page)}
  end

  def handle_event("save-and-continue", _params, socket) do
    {:noreply,
     socket
     |> put_flash(:success, "Saved. This is the next page.")
     |> push_navigate(to: socket.assigns.next_page)}
  end

  def handle_event("continue", _params, socket),
    do: {:noreply, push_navigate(socket, to: socket.assigns.next_page)}

  defp message("info"), do: "Your profile was updated."
  defp message("success"), do: "The invoice was sent."
  defp message("error"), do: "The payment failed."

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center gap-2">
      <.button
        :for={
          {kind, label} <- [
            {"info", "Info"},
            {"success", "Success"},
            {"error", "Error"}
          ]
        }
        id={"sonner-flash-" <> kind}
        variant="outline"
        phx-click="flash"
        phx-value-kind={kind}
        phx-target={@myself}
      >
        {label}
      </.button>
      <.button id="sonner-flash-save" phx-click="save-and-continue" phx-target={@myself}>
        Save and continue
      </.button>
      <.button id="sonner-flash-continue" variant="ghost" phx-click="continue" phx-target={@myself}>
        Continue without saving
      </.button>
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

func openSonnerFlash() Example { return sonnerFlash{} }

// Messages for the page that comes next. On the same page, a toast with the
// answer is enough.
type sonnerFlash struct{}

func (sonnerFlash) handle(e *Event) {
	to := "/next"
	switch e.Name {
	case "flash":
		to = "/"
		switch e.get("kind") {
		case "info":
			e.Flash.Set("info", "Your profile was updated.")
		case "success":
			e.Flash.Set("success", "The invoice was sent.")
		case "error":
			e.Flash.Set("error", "The payment failed.")
		}
	case "save-and-continue":
		e.Flash.Set("success", "Saved. This is the next page.")
	}
	e.then(moja.Visit(to))
}

templ (sonnerFlash) view() {
	<div id="example" class="flex flex-wrap items-center gap-2">
		for _, kind := range [][2]string{{"info", "Info"}, {"success", "Success"}, {"error", "Error"}} {
			@ui.Button(ui.ButtonProps{
				ID: "sonner-flash-" + kind[0], Variant: "outline",
				Attrs: templ.Attributes{"phx-click": "flash", "phx-value-kind": kind[0]},
			}) {
				{ kind[1] }
			}
		}
		@ui.Button(ui.ButtonProps{ID: "sonner-flash-save", Attrs: moja.OnClick(moja.Post("save-and-continue"))}) {
			Save and continue
		}
		@ui.Button(ui.ButtonProps{ID: "sonner-flash-continue", Variant: "ghost", Attrs: moja.OnClick(moja.Post("continue"))}) {
			Continue without saving
		}
	</div>
}
```

## Kuhusu

Maandishi ya HTML pamoja na hook iliyo ndani ya faili la kijenzi (`phx-hook=".Sonner"`), bila UI SDK. Weka `toaster` moja kwenye mpangilio wa programu, mahali ambapo flash ilikuwa:

```heex
<.toaster id="toaster" flash={@flash} />
```

Arifa zinatoka sehemu mbili:

- **Flash.** `put_flash(socket, :info, "Imehifadhiwa")`, na `:error`, `:success` na `:warning` vivyo hivyo. Seva inaandika ujumbe na hook inauonyesha, kisha inafuta flash kwa `lv:clear-flash`, ili arifa iliyokwisha onyeshwa isionyeshwe tena baada ya kuhamia ukurasa mwingine. Flash iliyowekwa kabla tu ya `push_navigate/2` inaonekana kwenye ukurasa unaofuata.
- **Tukio.** `MojaUI.Toast.push(socket, "Imehifadhiwa", description: "…", variant: "success")`, au tukio lenyewe: `push_event(socket, "moja:toast", %{title: "Imehifadhiwa", variant: "success"})`. Data ya tukio inapokea `title`, `description`, `variant` (`default`, `success`, `info`, `warning`, `error`, `loading`), `duration` (milisekunde, au `"infinity"`), `id` na `action` (`%{label: "Tendua", event: "undo"}`, pamoja na `target`, kichaguzi cha CSS ndani ya live component, kwa `phx-target`). Kitufe cha kitendo kinatuma `event` yake pamoja na `%{"id" => toast_id}` na kufunga arifa. Arifa yenye `id` ya arifa iliyokwisha onyeshwa inaibadilisha papo hapo, kwa hiyo arifa ya `loading` inaweza kugeuka kuwa arifa ya `success`.

Arifa inajificha baada ya `duration` yake (sekunde 4 isipowekwa; arifa ya `loading` inabaki hadi ibadilishwe). Saa inasimama wakati kiashiria cha kipanya kiko juu ya arifa au focus iko ndani yake. Arifa `visible` (3) tu zinaonekana kwa wakati mmoja; nyingine zinasubiri na kuonekana zile za kwanza zikifungwa. Eneo lina `aria-live="polite"`, na `assertive` wakati arifa ya hitilafu inaonyeshwa. Mwendo unazimwa mtu akiomba mwendo mdogo.

Mwonekano ni wa `sonner` ya shadcn/ui new-york v4: kadi ya px 356, `rounded-lg`, `bg-popover`, `shadow-lg`, px 14 kati ya arifa, aikoni ya Lucide kwa kila aina. Kila arifa ina pia kitufe cha kufunga.

## Marejeo ya API

### `<.toaster>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | kitambulisho cha eneo. Toaster moja kwa kila ukurasa. |
| `flash` | `map` | `%{}` | `@flash` ya LiveView. `info`, `success`, `warning` na `error` zinakuwa arifa. |
| `position` | `"top-start" \| "top-center" \| "top-end" \| "bottom-start" \| "bottom-center" \| "bottom-end"` | `"bottom-end"` | kona au ukingo. `start` na `end` hufuata mwelekeo wa maandishi. |
| `duration` | `integer` | `4000` | muda arifa inakaa, kwa milisekunde, isipowekwa `duration` kwenye data yake. |
| `visible` | `integer` | `3` | idadi ya arifa zinazoonekana kwa wakati mmoja. Nyingine zinasubiri. |
| `label` | `string` | `nil` | jina la eneo kwa teknolojia saidizi. Kwa kawaida ni "Arifa". |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye eneo. |

## Marejeo ya API (Go)

### `ui.Toaster`

`Toaster(p ToasterProps)`

Toaster is the corner of the page where toasts show.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | kitambulisho cha eneo. Toaster moja kwa kila ukurasa. |
| `Flash` | `map[string]string` | Flash are messages to show when the page opens, such as after a redirect: info, success, warning or error, and the text. The app keeps them in its session and forgets them when it draws the page. |
| `Position` | `string` | kona au ukingo. `start` na `end` hufuata mwelekeo wa maandishi. |
| `Duration` | `int` | muda arifa inakaa, kwa milisekunde, isipowekwa `duration` kwenye data yake. |
| `Visible` | `int` | idadi ya arifa zinazoonekana kwa wakati mmoja. Nyingine zinasubiri. |
| `Label` | `string` | jina la eneo kwa teknolojia saidizi. Kwa kawaida ni "Arifa". |
| `Class` | `string` | madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

## Kibodi

Mtindo: hakuna

| Kitufe | Kitendo |
| --- | --- |
| `Alt + T` | Huhamisha focus kwenye arifa mpya zaidi |
| `Tab` | Huhama kati ya arifa na vitufe vyake |
| `Escape` | Hufunga arifa yenye focus na kuhamisha focus kwenye inayofuata, au kurudi ilipokuwa |
| `Enter`, `Space` | Kwenye kitufe cha kufunga, hufunga arifa; kwenye kitufe cha kitendo, hutuma kitendo |
