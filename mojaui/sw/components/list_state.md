# List State

Hali tatu za orodha isiyo na safu: hakuna cha kuonyesha, imeshindwa kupakia na kitufe cha kujaribu tena, na inapakia.

```elixir
defmodule MyAppWeb.ListStateEmpty do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.ListState

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full p-6">
      <.list_empty
        class="border"
        icon="phone"
        title="No calls yet"
        description="Calls to your number will show up here."
      >
        <:action>
          <.button variant="outline">Make a test call</.button>
        </:action>
      </.list_empty>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ listStateEmpty() {
	<div id="example" class="w-full p-6">
		@ui.ListEmpty(ui.ListEmptyProps{
			Class:       "border",
			Icon:        "phone",
			Title:       "No calls yet",
			Description: "Calls to your number will show up here.",
			Action:      listStateEmptyAction(),
		})
	</div>
}

templ listStateEmptyAction() {
	@ui.Button(ui.ButtonProps{Variant: "outline"}) {
		Make a test call
	}
}
```

## Usakinishaji

```bash
mix moja_ui.add list_state
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

Hali tatu ambazo orodha inahitaji kabla ya kuwa na safu: inapakia, tupu na imeshindikana.

```heex
<.list_skeleton rows={3} />
<.list_empty title="Hakuna oda bado" description="Oda mpya zinaonekana hapa." />
<.list_error on_retry="reload" />
```

## Kuchagua

Onyesha `list_skeleton/1` unaposubiri, `list_empty/1` jibu likiwa hakuna kitu, na `list_error/1` pasipo na jibu.

## Mifano

### Inapakia

Safu za muda zenye umbo la orodha wakati inapakia.

```elixir
defmodule MyAppWeb.ListStateLoading do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ListState

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full p-6">
      <.list_skeleton class="rounded-md border" />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ listStateLoading() {
	<div id="example" class="w-full p-6">
		@ui.ListSkeleton(ui.ListSkeletonProps{Class: "rounded-md border"})
	</div>
}
```

### Imeshindwa kupakia

Upakiaji ulioshindikana wenye kitufe cha kuiomba seva tena.

```elixir
defmodule MyAppWeb.ListStateError do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ListState

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, loading: false)}

  # "Try again" shows the skeleton. A real list would load its rows here.
  @impl true
  def handle_event("reload", _params, socket), do: {:noreply, assign(socket, :loading, true)}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full p-6">
      <div class="rounded-md border">
        <.list_skeleton :if={@loading} rows={3} />
        <.list_error :if={!@loading} on_retry="reload" target={@myself} />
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

func openListStateError() Example { return &listStateError{} }

type listStateError struct {
	loading bool
}

func (l *listStateError) handle(e *Event) {
	if e.Name == "reload" {
		l.loading = true
	}
}

templ (l *listStateError) view() {
	<div id="example" class="w-full p-6">
		<div class="rounded-md border">
			if l.loading {
				@ui.ListSkeleton(ui.ListSkeletonProps{Rows: 3})
			} else {
				@ui.ListError(ui.ListErrorProps{OnRetry: moja.Post("reload")})
			}
		</div>
	</div>
}
```

## Kuhusu

Maandishi ya HTML tu, hakuna JavaScript. Orodha huwa katika moja ya hali nne: safu zake, au moja ya hizi tatu. Onyesha moja yao mahali pa safu, kamwe si fremu tupu.

```heex
<.list_skeleton :if={@loading} />
<.list_error :if={@error} on_retry="reload" />
<.list_empty :if={@calls == []} title="No calls yet" />
```

`list_empty` ni aikoni, kichwa, mstari wa maelezo na kitendo kisicho cha lazima, imejengwa kwa sehemu za `empty`. Itumie kwa orodha isiyo na kitu bado na pia kwa vichujio visivyopata kitu, na maandishi yaseme ni ipi kati ya hizo.

`list_error` ni ujumbe wenye kitufe cha "Jaribu tena" kinachotuma `on_retry`. Ina `role="alert"`, kwa hiyo inatangazwa inapotokea.

`list_skeleton` ni safu za muda (`rows`) zenye maandishi yaliyofichwa "Inapakia".

Hazina mpaka wake: orodha, kadi au jedwali linalozizunguka ndilo lenye mpaka. Kila maandishi yana chaguo-msingi lililotafsiriwa; pitisha yako kupitia `dgettext` ili kusema orodha ina nini.

## Marejeo ya API

### `<.list_empty>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `icon` | `string` | `"inbox"` | jina la `icon/1` kwenye kigae. |
| `title` | `string` | `nil` | kichwa. Kawaida ni "Hakuna kitu hapa bado" iliyotafsiriwa. |
| `description` | `string` | `nil` | mstari chini ya kichwa. |
| `size` | `"default" \| "sm"` | `"default"` | `sm` huchukua nafasi ndogo, kwa orodha iliyo ndani ya kadi au safu wima. |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye kipengee cha nje. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `action` |  | kitufe chini ya maandishi, kama "Futa vichujio" au "Ongeza cha kwanza". |

### `<.list_error>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `message` | `string` | `nil` | ujumbe. Kawaida ni "Imeshindwa kupakia. Angalia mtandao kisha ujaribu tena." iliyotafsiriwa. |
| `on_retry` | `any` | `nil` | jina la tukio au `%JS{}` ya kitufe cha "Jaribu tena". Bila hiyo hakuna kitufe. |
| `target` | `any` | `nil` | `phx-target` ya `on_retry`. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye kipengee cha nje. |

### `<.list_skeleton>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `rows` | `integer` | `5` | idadi ya safu za muda. |
| `cols` | `integer` | `4` | mistari ya muda kwa kila safu. Skrini nyembamba inaonyesha miwili. |
| `label` | `string` | `nil` | maandishi yaliyofichwa. Kawaida ni "Inapakia" iliyotafsiriwa. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye kipengee cha nje. |

## Marejeo ya API (Go)

### `ui.ListEmpty`

`ListEmpty(p ListEmptyProps)`

ListEmpty renders an icon tile, a title, an optional description and an action.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Icon` | `string` | Icon is the name of the Icon in the tile. Defaults to "inbox". |
| `Title` | `string` | kichwa. Kawaida ni "Hakuna kitu hapa bado" iliyotafsiriwa. |
| `Description` | `string` | mstari chini ya kichwa. |
| `Size` | `string` | `sm` huchukua nafasi ndogo, kwa orodha iliyo ndani ya kadi au safu wima. |
| `Action` | `templ.Component` | kitufe chini ya maandishi, kama "Futa vichujio" au "Ongeza cha kwanza". |
| `Class` | `string` | madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.ListError`

`ListError(p ListErrorProps)`

ListError renders an alert message with an optional "Try again" button.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Message` | `string` | ujumbe. Kawaida ni "Imeshindwa kupakia. Angalia mtandao kisha ujaribu tena." iliyotafsiriwa. |
| `OnRetry` | `moja.JS` | Kinachofanyika hapo, kama `moja.Post("/save")`. |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.ListSkeleton`

`ListSkeleton(p ListSkeletonProps)`

ListSkeleton renders placeholder rows with a screen-reader status label.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Rows` | `int` | idadi ya safu za muda. |
| `Cols` | `int` | mistari ya muda kwa kila safu. Skrini nyembamba inaonyesha miwili. |
| `Label` | `string` | maandishi yaliyofichwa. Kawaida ni "Inapakia" iliyotafsiriwa. |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

## Kibodi

Mtindo: hakuna

Hakuna vitufe vyake. Kitufe cha "Jaribu tena" na kitendo ni vitufe vya kawaida.
