# Collapsible

Sehemu ambayo kichochezi kimoja huonyesha na kuficha, juu ya kipengele cha details cha kawaida.

```elixir
defmodule MyAppWeb.CollapsibleBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Collapsible
  import MyAppWeb.Components.UI.Button, only: [button_variants: 1]
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-sm flex-col gap-2 p-6">
      <h3 class="text-sm font-semibold">Starred repositories</h3>
      <div class="rounded-md border px-4 py-2 font-mono text-sm">{"acme/ui"}</div>
      <div class="rounded-md border px-4 py-2 font-mono text-sm">{"acme/docs"}</div>
      <.collapsible id="collapsible-basic" class="group flex flex-col gap-2">
        <.collapsible_trigger
          id="collapsible-basic-trigger"
          class={button_variants(variant: "ghost", size: "sm") <> " self-start"}
        >
          <span class="group-open:hidden">Show 3 more</span>
          <span class="hidden group-open:inline">Show less</span>
          <.icon name="chevrons-up-down" />
        </.collapsible_trigger>
        <.collapsible_content class="flex flex-col gap-2">
          <div class="rounded-md border px-4 py-2 font-mono text-sm">{"acme/billing"}</div>
          <div class="rounded-md border px-4 py-2 font-mono text-sm">{"acme/sms-gateway"}</div>
          <div class="rounded-md border px-4 py-2 font-mono text-sm">{"acme/dashboards"}</div>
        </.collapsible_content>
      </.collapsible>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ collapsibleBasic() {
	<div id="example" class="flex w-full max-w-sm flex-col gap-2 p-6">
		<h3 class="text-sm font-semibold">Starred repositories</h3>
		<div class="rounded-md border px-4 py-2 font-mono text-sm">acme/ui</div>
		<div class="rounded-md border px-4 py-2 font-mono text-sm">acme/docs</div>
		@ui.Collapsible(ui.CollapsibleProps{ID: "collapsible-basic", Class: "group flex flex-col gap-2"}) {
			@ui.CollapsibleTrigger(ui.CollapsibleTriggerProps{
				Class: collapsibleBtn("ghost", "sm", "self-start"),
				Attrs: templ.Attributes{"id": "collapsible-basic-trigger"},
			}) {
				<span class="group-open:hidden">Show 3 more</span>
				<span class="hidden group-open:inline">Show less</span>
				@ui.Icon(ui.IconProps{Name: "chevrons-up-down"})
			}
			@ui.CollapsibleContent(ui.PartProps{Class: "flex flex-col gap-2"}) {
				<div class="rounded-md border px-4 py-2 font-mono text-sm">acme/billing</div>
				<div class="rounded-md border px-4 py-2 font-mono text-sm">acme/sms-gateway</div>
				<div class="rounded-md border px-4 py-2 font-mono text-sm">acme/dashboards</div>
			}
		}
	</div>
}

func collapsibleBtn(variant, size, extra string) string {
	cls, _ := ui.ButtonClasses(variant, size)
	return cls + " " + extra
}
```

## Usakinishaji

```bash
mix moja_ui.add collapsible
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

```heex
<.collapsible id="more">
  <.collapsible_trigger>Onyesha zaidi</.collapsible_trigger>
  <.collapsible_content>Sehemu iliyobaki.</.collapsible_content>
</.collapsible>
```

Kwa `on_open_change` seva inamiliki `open`; eneza `:let` kwenye kitufe.

## Muundo

```text
collapsible
├─ collapsible_trigger
└─ collapsible_content
```

## Ufikikaji

Kitufe kinaripoti kama iko wazi. Andika maandishi yenye maana katika hali zote mbili.

## Collapsible au accordion

Tumia `collapsible` kwa sehemu moja na `accordion` kwa seti ya sehemu zenye vichwa.

## Mifano

### Paneli ya mipangilio

Mipangilio ya kila siku inaonekana; mingine inasubiri nyuma ya kichwa.

```elixir
defmodule MyAppWeb.CollapsibleSettings do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Collapsible
  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Input

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm p-6">
      <.card>
        <.card_header>
          <.card_title>Call settings</.card_title>
        </.card_header>
        <.card_content class="grid gap-4">
          <.field
            :let={c}
            id="collapsible-settings-ring"
            name="ring"
            label="Ring for (seconds)"
          >
            <.input {c} type="number" value="20" />
          </.field>
          <.collapsible id="collapsible-settings" class="group grid gap-4">
            <.collapsible_trigger class="flex w-full items-center justify-between rounded-md text-sm font-medium">
              Advanced <.icon name="chevrons-up-down" />
            </.collapsible_trigger>
            <.collapsible_content class="grid gap-4">
              <.field
                :let={c}
                id="collapsible-settings-retry"
                name="retry"
                label="Retry after (minutes)"
              >
                <.input {c} type="number" value="5" />
              </.field>
              <.field
                :let={c}
                id="collapsible-settings-limit"
                name="limit"
                label="Calls at once"
              >
                <.input {c} type="number" value="3" />
              </.field>
            </.collapsible_content>
          </.collapsible>
        </.card_content>
      </.card>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ collapsibleSettings() {
	{{
		ring := ui.FieldProps{ID: "collapsible-settings-ring", Name: "ring", Label: "Ring for (seconds)"}
		retry := ui.FieldProps{ID: "collapsible-settings-retry", Name: "retry", Label: "Retry after (minutes)"}
		limit := ui.FieldProps{ID: "collapsible-settings-limit", Name: "limit", Label: "Calls at once"}
	}}
	<div id="example" class="w-full max-w-sm p-6">
		@ui.Card(ui.CardProps{}) {
			@ui.CardHeader(ui.PartProps{}) {
				@ui.CardTitle(ui.CardTitleProps{}) {
					Call settings
				}
			}
			@ui.CardContent(ui.PartProps{Class: "grid gap-4"}) {
				@ui.Field(ring) {
					@ui.Input(ui.InputProps{Control: ui.Control{ID: ring.ID, Name: ring.Name, Value: "20"}, Type: "number"})
				}
				@ui.Collapsible(ui.CollapsibleProps{ID: "collapsible-settings", Class: "group grid gap-4"}) {
					@ui.CollapsibleTrigger(ui.CollapsibleTriggerProps{
						Class: "flex w-full items-center justify-between rounded-md text-sm font-medium",
					}) {
						Advanced
						@ui.Icon(ui.IconProps{Name: "chevrons-up-down"})
					}
					@ui.CollapsibleContent(ui.PartProps{Class: "grid gap-4"}) {
						@ui.Field(retry) {
							@ui.Input(ui.InputProps{Control: ui.Control{ID: retry.ID, Name: retry.Name, Value: "5"}, Type: "number"})
						}
						@ui.Field(limit) {
							@ui.Input(ui.InputProps{Control: ui.Control{ID: limit.ID, Name: limit.Name, Value: "3"}, Type: "number"})
						}
					}
				}
			}
		}
	</div>
}
```

### Mti wa faili

Folda zinazofunguka moja ndani ya nyingine.

```elixir
defmodule MyAppWeb.CollapsibleFileTree do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Collapsible
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xs p-6">
      <.collapsible id="collapsible-tree-lib" open class="group">
        <.collapsible_trigger class="flex w-full items-center gap-2 rounded-md px-2 py-1 text-sm hover:bg-accent">
          <.icon
            name="chevron-right"
            class="transition-transform group-open:rotate-90 rtl:-scale-x-100"
          />{"lib"}
        </.collapsible_trigger>
        <.collapsible_content class="ms-4 border-s ps-2">
          <.collapsible id="collapsible-tree-web" class="group/web">
            <.collapsible_trigger class="flex w-full items-center gap-2 rounded-md px-2 py-1 text-sm hover:bg-accent">
              <.icon
                name="chevron-right"
                class="transition-transform group-open/web:rotate-90 rtl:-scale-x-100"
              />{"web"}
            </.collapsible_trigger>
            <.collapsible_content class="ms-4 border-s ps-2">
              <p class="flex items-center gap-2 px-2 py-1 text-sm">
                <.icon name="file-text" />{"router.ex"}
              </p>
            </.collapsible_content>
          </.collapsible>
          <p class="flex items-center gap-2 px-2 py-1 text-sm">
            <.icon name="file-text" />{"app.ex"}
          </p>
        </.collapsible_content>
      </.collapsible>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ collapsibleFileTree() {
	<div id="example" class="w-full max-w-xs p-6">
		@ui.Collapsible(ui.CollapsibleProps{ID: "collapsible-tree-lib", Open: true, Class: "group"}) {
			@ui.CollapsibleTrigger(ui.CollapsibleTriggerProps{
				Class: "flex w-full items-center gap-2 rounded-md px-2 py-1 text-sm hover:bg-accent",
			}) {
				@ui.Icon(ui.IconProps{
					Name:  "chevron-right",
					Class: "transition-transform group-open:rotate-90 rtl:-scale-x-100",
				})
				lib
			}
			@ui.CollapsibleContent(ui.PartProps{Class: "ms-4 border-s ps-2"}) {
				@ui.Collapsible(ui.CollapsibleProps{ID: "collapsible-tree-web", Class: "group/web"}) {
					@ui.CollapsibleTrigger(ui.CollapsibleTriggerProps{
						Class: "flex w-full items-center gap-2 rounded-md px-2 py-1 text-sm hover:bg-accent",
					}) {
						@ui.Icon(ui.IconProps{
							Name:  "chevron-right",
							Class: "transition-transform group-open/web:rotate-90 rtl:-scale-x-100",
						})
						web
					}
					@ui.CollapsibleContent(ui.PartProps{Class: "ms-4 border-s ps-2"}) {
						<p class="flex items-center gap-2 px-2 py-1 text-sm">
							@ui.Icon(ui.IconProps{Name: "file-text"})
							router.ex
						</p>
					}
				}
				<p class="flex items-center gap-2 px-2 py-1 text-sm">
					@ui.Icon(ui.IconProps{Name: "file-text"})
					app.ex
				</p>
			}
		}
	</div>
}
```

### Inamilikiwa na seva

Seva ndiyo inamiliki hali ya wazi.

```elixir
defmodule MyAppWeb.CollapsibleServerOwned do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Collapsible
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  def mount(socket), do: {:ok, assign(socket, tick: 0, open: false, changes: 0)}

  def handle_event("open-change", %{"open" => open}, socket) do
    {:noreply, assign(socket, open: open == "true", changes: socket.assigns.changes + 1)}
  end

  def handle_event("server-open", _params, socket), do: {:noreply, assign(socket, :open, true)}
  def handle_event("server-close", _params, socket), do: {:noreply, assign(socket, :open, false)}

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-sm flex-col items-start gap-3 p-6" data-tick={@tick}>
      <div class="flex flex-wrap gap-2">
        <.button
          id="collapsible-server-open"
          variant="outline"
          size="sm"
          phx-click="server-open"
          phx-target={@myself}
        >
          Open from the server
        </.button>
        <.button
          id="collapsible-server-close"
          variant="ghost"
          size="sm"
          phx-click="server-close"
          phx-target={@myself}
        >
          Close from the server
        </.button>
      </div>
      <p id="collapsible-server-state" class="text-sm text-muted-foreground">
        {if @open,
          do: "The server sees the section open.",
          else: "The server sees the section closed."}
      </p>
      <p id="collapsible-server-changes" class="text-sm text-muted-foreground">
        {gettext("Changes by the person: %{count}", count: @changes)}
      </p>
      <.collapsible
        :let={c}
        id="collapsible-server"
        open={@open}
        on_open_change="open-change"
        target={@myself}
        class="flex w-full flex-col gap-2"
      >
        <.collapsible_trigger
          {c}
          id="collapsible-server-trigger"
          label="Toggle details"
          class={button_variants(variant: "outline", size: "icon") <> " self-start"}
        >
          <.icon name="chevrons-up-down" />
        </.collapsible_trigger>
        <.collapsible_content class="rounded-md border px-4 py-3 text-sm">
          {gettext("Server updates: %{count}", count: @tick)}
        </.collapsible_content>
      </.collapsible>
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

func openCollapsibleServerOwned() Example { return &collapsibleServerOwned{} }

type collapsibleServerOwned struct {
	count   int
	open    bool
	changes int
}

func (c *collapsibleServerOwned) tick(n int) { c.count = n }

func (c *collapsibleServerOwned) handle(e *Event) {
	switch e.Name {
	case "open-change":
		c.open = e.get("open") == "true"
		c.changes++
	case "server-open":
		c.open = true
	case "server-close":
		c.open = false
	}
}

templ (c *collapsibleServerOwned) view() {
	<div id="example" class="flex w-full max-w-sm flex-col items-start gap-3 p-6" data-tick={ strconv.Itoa(c.count) }>
		<div class="flex flex-wrap gap-2">
			@ui.Button(ui.ButtonProps{
				ID:      "collapsible-server-open",
				Variant: "outline",
				Size:    "sm",
				Attrs:   moja.OnClick(moja.Post("server-open")),
			}) {
				Open from the server
			}
			@ui.Button(ui.ButtonProps{
				ID:      "collapsible-server-close",
				Variant: "ghost",
				Size:    "sm",
				Attrs:   moja.OnClick(moja.Post("server-close")),
			}) {
				Close from the server
			}
		</div>
		<p id="collapsible-server-state" class="text-sm text-muted-foreground">
			if c.open {
				The server sees the section open.
			} else {
				The server sees the section closed.
			}
		</p>
		<p id="collapsible-server-changes" class="text-sm text-muted-foreground">
			{ fmt.Sprintf("Changes by the person: %v", c.changes) }
		</p>
		@ui.Collapsible(ui.CollapsibleProps{
			ID:           "collapsible-server",
			Open:         c.open,
			OnOpenChange: moja.Post("open-change"),
			Class:        "flex w-full flex-col gap-2",
		}) {
			@ui.CollapsibleTrigger(ui.CollapsibleTriggerProps{
				For:          "collapsible-server",
				Open:         c.open,
				OnOpenChange: moja.Post("open-change"),
				Label:        "Toggle details",
				Class:        collapsibleBtn("outline", "icon", "self-start"),
				Attrs:        templ.Attributes{"id": "collapsible-server-trigger"},
			}) {
				@ui.Icon(ui.IconProps{Name: "chevrons-up-down"})
			}
			@ui.CollapsibleContent(ui.PartProps{Class: "rounded-md border px-4 py-3 text-sm"}) {
				{ fmt.Sprintf("Server updates: %v", c.count) }
			}
		}
	</div>
}

func collapsibleBtn(variant, size, extra string) string {
	cls, _ := ui.ButtonClasses(variant, size)
	return cls + " " + extra
}
```

### Hubaki wazi seva ikisasisha

Inabaki wazi seva ikisasisha ukurasa.

```elixir
defmodule MyAppWeb.CollapsibleTick do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Collapsible
  import MyAppWeb.Components.UI.Button, only: [button_variants: 1]
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6" data-tick={@tick}>
      <.collapsible id="collapsible-tick" class="flex w-full max-w-sm flex-col gap-2">
        <.collapsible_trigger
          id="collapsible-tick-trigger"
          label="Toggle details"
          class={button_variants(variant: "outline", size: "icon") <> " self-start"}
        >
          <.icon name="chevrons-up-down" />
        </.collapsible_trigger>
        <.collapsible_content class="rounded-md border px-4 py-3 text-sm">
          <p id="collapsible-tick-count">
            {gettext("Server updates: %{count}", count: @tick)}
          </p>
        </.collapsible_content>
      </.collapsible>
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

	"github.com/algolab-cloud/mojaui/go/ui"
)

func openCollapsibleTick() Example { return &collapsibleTick{} }

type collapsibleTick struct{ count int }

func (c *collapsibleTick) tick(n int) { c.count = n }

templ (c *collapsibleTick) view() {
	<div id="example" class="p-6" data-tick={ strconv.Itoa(c.count) }>
		@ui.Collapsible(ui.CollapsibleProps{
			ID:    "collapsible-tick",
			Class: "flex w-full max-w-sm flex-col gap-2",
		}) {
			@ui.CollapsibleTrigger(ui.CollapsibleTriggerProps{
				Label: "Toggle details",
				Class: collapsibleBtn("outline", "icon", "self-start"),
				Attrs: templ.Attributes{"id": "collapsible-tick-trigger"},
			}) {
				@ui.Icon(ui.IconProps{Name: "chevrons-up-down"})
			}
			@ui.CollapsibleContent(ui.PartProps{Class: "rounded-md border px-4 py-3 text-sm"}) {
				<p id="collapsible-tick-count">
					{ fmt.Sprintf("Server updates: %v", c.count) }
				</p>
			}
		}
	</div>
}

func collapsibleBtn(variant, size, extra string) string {
	cls, _ := ui.ButtonClasses(variant, size)
	return cls + " " + extra
}
```

### Kulia kwenda kushoto

Kichwa kinasomwa kutoka kulia.

```elixir
defmodule MyAppWeb.CollapsibleRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Collapsible
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="w-full max-w-sm p-6">
      <.collapsible id="collapsible-rtl">
        <.collapsible_trigger class="flex w-full items-center justify-between rounded-md border px-3 py-2 text-sm font-medium">
          Order details <.icon name="chevrons-up-down" />
        </.collapsible_trigger>
        <.collapsible_content class="mt-2 rounded-md border px-3 py-2 text-sm">
          Two items, delivered on Friday.
        </.collapsible_content>
      </.collapsible>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ collapsibleRTL() {
	<div id="example" dir="rtl" class="w-full max-w-sm p-6">
		@ui.Collapsible(ui.CollapsibleProps{ID: "collapsible-rtl"}) {
			@ui.CollapsibleTrigger(ui.CollapsibleTriggerProps{
				Class: "flex w-full items-center justify-between rounded-md border px-3 py-2 text-sm font-medium",
			}) {
				Order details
				@ui.Icon(ui.IconProps{Name: "chevrons-up-down"})
			}
			@ui.CollapsibleContent(ui.PartProps{Class: "mt-2 rounded-md border px-3 py-2 text-sm"}) {
				Two items, delivered on Friday.
			}
		}
	</div>
}
```

## Kuhusu

Maandishi ya HTML tu, hakuna JavaScript. Ni `<details>` ya kawaida: kichochezi ni `<summary>` yake, kwa hiyo kivinjari chenyewe hufungua na kufunga, na Enter na Space hufanya kazi bila msimbo wetu.

```heex
<.collapsible id="more">
  <.collapsible_trigger class={button_variants(variant: "ghost", size: "sm")}>
    Onyesha zaidi
  </.collapsible_trigger>
  <.collapsible_content>Sehemu iliyobaki ya orodha</.collapsible_content>
</.collapsible>
```

`<summary>` lazima iwe mtoto wa kwanza wa `<details>`, kwa hiyo kichochezi ni `<summary>` unayoipamba (`button_variants/1` hutoa madarasa ya kitufe), si kitufe ndani ya `<summary>`. Kikiwa na aikoni tu, kipe `label`.

### Nani anamiliki hali ya wazi

Bila `on_open_change`, kivinjari ndicho kinachomiliki. `open` ni hali ya kuanzia tu, na LiveView huiacha sifa ya `open` ya kipengele katika masasisho yanayofuata (`phx-mounted={JS.ignore_attributes("open")}`), kwa hiyo sehemu aliyoifungua mtu hubaki wazi seva inaposasisha kilicho ndani yake.

Kwa `on_open_change`, seva ndiyo inayomiliki. Mbofyo kwenye kichochezi hutuma tukio lenye `%{"id" => id, "open" => "true" | "false"}` (hali mpya, kama maandishi), na kidhibiti chako huweka `open`, ambayo uonyeshaji unaofuata huionyesha. Kichochezi kinahitaji tukio hilo hilo, kwa hiyo eneza ramani ya `:let` ya mzizi kwake:

```heex
<.collapsible :let={c} id="more" open={@open} on_open_change="toggle_more">
  <.collapsible_trigger {c}>Onyesha zaidi</.collapsible_trigger>
  <.collapsible_content>…</.collapsible_content>
</.collapsible>
```

Sehemu inayomilikiwa na seva, ikipokea usasishaji katika kipindi kifupi kati ya mbofyo na jibu la kidhibiti chako, inaweza kumulika mara moja.

## Marejeo ya API

### `<.collapsible>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` | `string` | `nil` | Inahitajika kwa `on_open_change`, ambayo huirudisha kama `id`. |
| `open` | `boolean` | `false` | Hali ya wazi: hali ya kuanzia, au hali ya seva kwa `on_open_change`. |
| `on_open_change` | `any` | `nil` | Jina la tukio au `%JS{}`; seva ndiyo humiliki `open`. Hupokea `%{"id" => id, "open" => "true" \| "false"}`, hali ambayo mbofyo unaomba. |
| `target` | `any` | `nil` | `phx-target` kwa `on_open_change`. |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine, huwekwa kwenye `<details>`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | `collapsible_trigger` na `collapsible_content`. `:let` hutoa `%{for:, open:, on_open_change:, target:}`: ieneze kwenye kichochezi. |

### `<.collapsible_trigger>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `label` | `string` | `nil` | Jina kwa teknolojia saidizi (`aria-label`). Linahitajika kichochezi kikiwa na aikoni tu. |
| `for` | `string` | `nil` | Kitambulisho cha mzizi, kutoka `:let` ya mzizi. |
| `open` | `boolean` | `false` | Hali ya wazi ya seva, kutoka `:let` ya mzizi. |
| `on_open_change` | `any` | `nil` | Kutoka `:let` ya mzizi. |
| `target` | `any` | `nil` | Kutoka `:let` ya mzizi. |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine, huwekwa kwenye `<summary>`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | Maudhui ya kichochezi. |

### `<.collapsible_content>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | Maudhui ya sehemu. |

## Marejeo ya API (Go)

### `ui.Collapsible`

`Collapsible(p CollapsibleProps)`

Collapsible is a section that one trigger shows and hides.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | Id ya elementi. |
| `Open` | `bool` |  |
| `OnOpenChange` | `moja.JS` | Kinachofanyika hapo, kama `moja.Post("/save")`. |
| `Class` | `string` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.CollapsibleTrigger`

`CollapsibleTrigger(p CollapsibleTriggerProps)`

CollapsibleTrigger is the summary element of a Collapsible.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Label` | `string` | Jina kwa teknolojia saidizi (`aria-label`). Linahitajika kichochezi kikiwa na aikoni tu. |
| `For` | `string` | `ID` ya kijenzi ambacho hiki ni sehemu yake. |
| `Open` | `bool` |  |
| `OnOpenChange` | `moja.JS` | Kinachofanyika hapo, kama `moja.Post("/save")`. |
| `Class` | `string` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.CollapsibleContent`

`CollapsibleContent(p PartProps)`

CollapsibleContent is the body shown when the Collapsible is open.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

## Kibodi

Mtindo: Disclosure (Show/Hide)

| Kitufe | Kitendo |
| --- | --- |
| `Enter`, `Space` | Hufungua au hufunga sehemu inayodhibitiwa na kichochezi chenye kitovu |
| `Tab`, `Shift+Tab` | Huhamisha kitovu hadi kipengele kinachofuata au kilichotangulia kinachoweza kupewa kitovu |
