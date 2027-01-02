# Hover Card

Muhtasari wa kile ambacho kiungo kinaelekea, unaoonekana kishale au fokasi ya kibodi ikikaa juu yake kwa muda mfupi.

```elixir
defmodule MyAppWeb.HoverCardBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.HoverCard
  import MyAppWeb.Components.UI.Icon

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="text-sm">
      <div class="flex items-center gap-1">
        <span>Written by</span>
        <.hover_card id="hover-card-basic">
          <.hover_card_trigger>
            <a
              id="hover-card-basic-link"
              href="#amani"
              class="font-medium underline underline-offset-4"
            >
              {"@amani"}
            </a>
          </.hover_card_trigger>
          <.hover_card_content class="w-80">
            <div class="flex justify-between gap-4">
              <span
                aria-hidden="true"
                class="flex size-10 shrink-0 items-center justify-center rounded-full bg-muted text-sm font-medium"
              >
                {"AM"}
              </span>
              <div class="space-y-1">
                <h4 class="text-sm font-semibold">{"@amani"}</h4>
                <p class="text-sm">
                  Amani Mushi designs forms and writes about them.
                </p>
                <div class="flex items-center gap-2 pt-2 text-xs text-muted-foreground">
                  <.icon name="calendar" class="size-4" />
                  <span>Joined December 2021</span>
                </div>
              </div>
            </div>
          </.hover_card_content>
        </.hover_card>
      </div>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ hoverCardBasic() {
	<div id="example" class="text-sm">
		<div class="flex items-center gap-1">
			<span>Written by</span>
			@ui.HoverCard(ui.HoverCardProps{ID: "hover-card-basic"}) {
				@ui.HoverCardTrigger(ui.PartProps{}) {
					<a
						id="hover-card-basic-link"
						href="#amani"
						class="font-medium underline underline-offset-4"
					>
						{ "@amani" }
					</a>
				}
				@ui.HoverCardContent(ui.HoverCardContentProps{Class: "w-80"}) {
					<div class="flex justify-between gap-4">
						<span
							aria-hidden="true"
							class="flex size-10 shrink-0 items-center justify-center rounded-full bg-muted text-sm font-medium"
						>
							AM
						</span>
						<div class="space-y-1">
							<h4 class="text-sm font-semibold">{ "@amani" }</h4>
							<p class="text-sm">
								Amani Mushi designs forms and writes about them.
							</p>
							<div class="flex items-center gap-2 pt-2 text-xs text-muted-foreground">
								@ui.Icon(ui.IconProps{Name: "calendar", Class: "size-4"})
								<span>Joined December 2021</span>
							</div>
						</div>
					</div>
				}
			}
		</div>
	</div>
}
```

## Usakinishaji

```bash
mix moja_ui.add hover_card
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

`hover_card/1` inaonyesha muhtasari wa kilicho nyuma ya kiungo. Kichochezi kiwe kiungo au kitufe halisi, ili kadi ifunguke kwa kibodi pia.

```heex
<.hover_card id="profile">
  <.hover_card_trigger>
    <a href="/team">Mapokezi</a>
  </.hover_card_trigger>
  <.hover_card_content>Inajibu simu hadi saa 12:00 jioni.</.hover_card_content>
</.hover_card>
```

## Muundo

```text
hover_card
├── hover_card_trigger
└── hover_card_content
```

## Hover card, tooltip au popover

Tooltip inataja kidhibiti kwa maneno machache. Hover card inaonyesha kiungo kinaenda wapi. Popover inashikilia vitu vya kubonyeza au kujaza. Usiweke nakala pekee ya kitu muhimu kwenye hover card: skrini za kugusa huenda zisiionyeshe.

## Mifano

### Muda wa kusubiri

Weka muda wa kusubiri kabla ya kufunguka na kabla ya kufunga.

```elixir
defmodule MyAppWeb.HoverCardDelays do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.HoverCard
  import MyAppWeb.Components.UI.Button

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, open: false)}

  @impl true
  def handle_event("server-open", _params, socket), do: {:noreply, assign(socket, :open, true)}
  def handle_event("server-close", _params, socket), do: {:noreply, assign(socket, :open, false)}

  def handle_event("open-change", %{"open" => open}, socket),
    do: {:noreply, assign(socket, :open, open)}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid gap-6 text-sm">
      <div class="flex flex-wrap items-center gap-6">
        <.hover_card
          :for={{key, label, delay, close_delay} <- cards()}
          id={"hover-card-#{key}"}
          delay={delay}
          close_delay={close_delay}
        >
          <.hover_card_trigger>
            <a
              id={"hover-card-#{key}-link"}
              href={"##{key}"}
              class="font-medium underline underline-offset-4"
            >
              {label}
            </a>
          </.hover_card_trigger>
          <.hover_card_content>
            <p>
              {gettext("Opens after %{open} ms, closes %{close} ms after you leave.",
                open: delay,
                close: close_delay
              )}
            </p>
          </.hover_card_content>
        </.hover_card>
      </div>
      <div class="flex flex-wrap items-center gap-4">
        <.hover_card
          id="hover-card-server"
          open={@open}
          on_open_change="open-change"
          target={@myself}
        >
          <.hover_card_trigger>
            <a
              id="hover-card-server-link"
              href="#server"
              class="font-medium underline underline-offset-4"
            >
              Server card
            </a>
          </.hover_card_trigger>
          <.hover_card_content>
            <p>The server can open this card too.</p>
          </.hover_card_content>
        </.hover_card>
        <.button
          id="hover-card-server-open"
          variant="outline"
          size="sm"
          phx-click="server-open"
          phx-target={@myself}
        >
          Open from the server
        </.button>
        <.button
          id="hover-card-server-close"
          variant="outline"
          size="sm"
          phx-click="server-close"
          phx-target={@myself}
        >
          Close from the server
        </.button>
      </div>
      <p id="hover-card-server-state" class="text-muted-foreground">
        {if @open,
          do: "The server sees the card open.",
          else: "The server sees the card closed."}
      </p>
      <p id="hover-card-tick" class="text-xs text-muted-foreground">
        {gettext("Server updates: %{count}", count: @tick)}
      </p>
    </div>
    """
  end

  defp cards do
    [
      {"instant", "No delay", 0, 0},
      {"default", "Default delay", 700, 300},
      {"slow", "Long delay", 1200, 600}
    ]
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

func openHoverCardDelays() Example { return &hoverCardDelays{} }

type hoverCardDelays struct {
	count int
	open  bool
}

func (h *hoverCardDelays) tick(n int) { h.count = n }

func (h *hoverCardDelays) handle(e *Event) {
	switch e.Name {
	case "server-open":
		h.open = true
	case "server-close":
		h.open = false
	case "open-change":
		h.open = e.get("open") == "true"
	}
}

templ (h *hoverCardDelays) view() {
	{{
		cards := []struct {
			key, label        string
			delay, closeDelay int
		}{
			{"instant", "No delay", 0, 0},
			{"default", "Default delay", 700, 300},
			{"slow", "Long delay", 1200, 600},
		}
	}}
	<div id="example" class="grid gap-6 text-sm">
		<div class="flex flex-wrap items-center gap-6">
			for _, c := range cards {
				@ui.HoverCard(ui.HoverCardProps{
					ID:         "hover-card-" + c.key,
					Delay:      new(c.delay),
					CloseDelay: new(c.closeDelay),
				}) {
					@ui.HoverCardTrigger(ui.PartProps{}) {
						<a
							id={ "hover-card-" + c.key + "-link" }
							href={ "#" + c.key }
							class="font-medium underline underline-offset-4"
						>
							{ c.label }
						</a>
					}
					@ui.HoverCardContent(ui.HoverCardContentProps{}) {
						<p>
							{ fmt.Sprintf("Opens after %v ms, closes %v ms after you leave.", c.delay, c.closeDelay) }
						</p>
					}
				}
			}
		</div>
		<div class="flex flex-wrap items-center gap-4">
			@ui.HoverCard(ui.HoverCardProps{
				ID:           "hover-card-server",
				Open:         h.open,
				OnOpenChange: moja.Post("open-change"),
			}) {
				@ui.HoverCardTrigger(ui.PartProps{}) {
					<a
						id="hover-card-server-link"
						href="#server"
						class="font-medium underline underline-offset-4"
					>
						Server card
					</a>
				}
				@ui.HoverCardContent(ui.HoverCardContentProps{}) {
					<p>The server can open this card too.</p>
				}
			}
			@ui.Button(ui.ButtonProps{
				ID:      "hover-card-server-open",
				Variant: "outline",
				Size:    "sm",
				Attrs:   moja.OnClick(moja.Post("server-open")),
			}) {
				Open from the server
			}
			@ui.Button(ui.ButtonProps{
				ID:      "hover-card-server-close",
				Variant: "outline",
				Size:    "sm",
				Attrs:   moja.OnClick(moja.Post("server-close")),
			}) {
				Close from the server
			}
		</div>
		<p id="hover-card-server-state" class="text-muted-foreground">
			if h.open {
				The server sees the card open.
			} else {
				The server sees the card closed.
			}
		</p>
		<p id="hover-card-tick" class="text-xs text-muted-foreground">
			{ fmt.Sprintf("Server updates: %v", h.count) }
		</p>
	</div>
}
```

### Mahali inapofunguka

Kadi inaweza kufunguka upande wowote na kujipanga mwanzoni, katikati au mwishoni mwa kichochezi.

```elixir
defmodule MyAppWeb.HoverCardPositioning do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.HoverCard

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center justify-center gap-3 p-20">
      <.hover_card
        :for={
          {align, label} <- [
            {"start", "Align start"},
            {"center", "Align centre"},
            {"end", "Align end"}
          ]
        }
        id={"#{@id}-#{align}"}
        delay={100}
      >
        <.hover_card_trigger>
          <.button variant="outline">{label}</.button>
        </.hover_card_trigger>
        <.hover_card_content align={align} side="top">
          <p class="text-sm">This card sits above its button.</p>
        </.hover_card_content>
      </.hover_card>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ hoverCardPositioning() {
	{{
		items := []struct{ align, label string }{
			{"start", "Align start"},
			{"center", "Align centre"},
			{"end", "Align end"},
		}
	}}
	<div id="example" class="flex flex-wrap items-center justify-center gap-3 p-20">
		for _, item := range items {
			@ui.HoverCard(ui.HoverCardProps{ID: "example-" + item.align, Delay: new(100)}) {
				@ui.HoverCardTrigger(ui.PartProps{}) {
					@ui.Button(ui.ButtonProps{Variant: "outline"}) {
						{ item.label }
					}
				}
				@ui.HoverCardContent(ui.HoverCardContentProps{Align: item.align, Side: "top"}) {
					<p class="text-sm">This card sits above its button.</p>
				}
			}
		}
	</div>
}
```

### Pande

Fungua juu, chini au kando ya kichochezi. Inahamia upande mwingine pasipo na nafasi.

```elixir
defmodule MyAppWeb.HoverCardSides do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.HoverCard

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center justify-center gap-3 p-24">
      <.hover_card
        :for={
          {side, label} <- [
            {"left", "Left"},
            {"top", "Top"},
            {"bottom", "Bottom"},
            {"right", "Right"}
          ]
        }
        id={"#{@id}-#{side}"}
        delay={100}
      >
        <.hover_card_trigger>
          <.button variant="outline">{label}</.button>
        </.hover_card_trigger>
        <.hover_card_content side={side} class="w-48">
          <p class="text-sm font-medium">Delivery window</p>
          <p class="text-sm text-muted-foreground">
            Between 9:00 and 12:00.
          </p>
        </.hover_card_content>
      </.hover_card>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ hoverCardSides() {
	{{
		items := []struct{ side, label string }{
			{"left", "Left"},
			{"top", "Top"},
			{"bottom", "Bottom"},
			{"right", "Right"},
		}
	}}
	<div id="example" class="flex flex-wrap items-center justify-center gap-3 p-24">
		for _, item := range items {
			@ui.HoverCard(ui.HoverCardProps{ID: "example-" + item.side, Delay: new(100)}) {
				@ui.HoverCardTrigger(ui.PartProps{}) {
					@ui.Button(ui.ButtonProps{Variant: "outline"}) {
						{ item.label }
					}
				}
				@ui.HoverCardContent(ui.HoverCardContentProps{Side: item.side, Class: "w-48"}) {
					<p class="text-sm font-medium">Delivery window</p>
					<p class="text-sm text-muted-foreground">
						Between 9:00 and 12:00.
					</p>
				}
			}
		}
	</div>
}
```

### Imesogezwa kando ya kichochezi

Mwisho wa kadi umejipanga na mwisho wa kiungo, kisha umesogezwa kwa px 8.

```elixir
defmodule MyAppWeb.HoverCardPosition do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.HoverCard

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex justify-center p-6 pt-40">
      <.hover_card id="hover-position">
        <.hover_card_trigger>
          <a href="#arusha" class="text-sm font-medium underline underline-offset-4">
            Branch in Arusha
          </a>
        </.hover_card_trigger>
        <.hover_card_content side="top" align="end" align_offset={8} class="w-60">
          <p class="text-sm font-medium">Branch in Arusha</p>
          <p class="text-sm text-muted-foreground">
            Open from 08:00 to 17:00.
          </p>
        </.hover_card_content>
      </.hover_card>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ hoverCardPosition() {
	<div id="example" class="flex justify-center p-6 pt-40">
		@ui.HoverCard(ui.HoverCardProps{ID: "hover-position"}) {
			@ui.HoverCardTrigger(ui.PartProps{}) {
				<a href="#arusha" class="text-sm font-medium underline underline-offset-4">
					Branch in Arusha
				</a>
			}
			@ui.HoverCardContent(ui.HoverCardContentProps{Side: "top", Align: "end", AlignOffset: 8, Class: "w-60"}) {
				<p class="text-sm font-medium">Branch in Arusha</p>
				<p class="text-sm text-muted-foreground">
					Open from 08:00 to 17:00.
				</p>
			}
		}
	</div>
}
```

### Ukubwa

Ndogo kwa mstari mmoja au miwili, kubwa kwa wasifu.

```elixir
defmodule MyAppWeb.HoverCardSizes do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.HoverCard

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center gap-8 text-sm">
      <.hover_card
        :for={
          {size, name} <- [
            {"sm", "Small"},
            {"default", "Medium"},
            {"lg", "Large"}
          ]
        }
        id={"hover-card-size-#{size}"}
        delay={100}
      >
        <.hover_card_trigger>
          <a
            id={"hover-card-size-#{size}-link"}
            href="#amani"
            class="font-medium underline underline-offset-4"
          >
            {name}
          </a>
        </.hover_card_trigger>
        <.hover_card_content size={size}>
          <p class="font-semibold">{"@amani"}</p>
          <p class="text-muted-foreground">
            Amani Mushi designs forms and writes about them.
          </p>
        </.hover_card_content>
      </.hover_card>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ hoverCardSizes() {
	{{
		sizes := []struct{ size, name string }{
			{"sm", "Small"},
			{"default", "Medium"},
			{"lg", "Large"},
		}
	}}
	<div id="example" class="flex flex-wrap items-center gap-8 text-sm">
		for _, s := range sizes {
			@ui.HoverCard(ui.HoverCardProps{ID: "hover-card-size-" + s.size, Delay: new(100)}) {
				@ui.HoverCardTrigger(ui.PartProps{}) {
					<a
						id={ "hover-card-size-" + s.size + "-link" }
						href="#amani"
						class="font-medium underline underline-offset-4"
					>
						{ s.name }
					</a>
				}
				@ui.HoverCardContent(ui.HoverCardContentProps{Size: s.size}) {
					<p class="font-semibold">{ "@amani" }</p>
					<p class="text-muted-foreground">
						Amani Mushi designs forms and writes about them.
					</p>
				}
			}
		}
	</div>
}
```

### Kulia kwenda kushoto

Ndani ya sehemu ya kulia kwenda kushoto, kadi na maandishi yake hufuata mwelekeo wa kusoma.

```elixir
defmodule MyAppWeb.HoverCardRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.HoverCard

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" lang="ar" class="flex justify-center p-16">
      <.hover_card id={"#{@id}-card"}>
        <.hover_card_trigger>
          <.button variant="link">{"مركز المساعدة"}</.button>
        </.hover_card_trigger>
        <.hover_card_content class="w-64">
          <p class="text-sm font-semibold">{"مركز المساعدة"}</p>
          <p class="text-sm text-muted-foreground">{"إجابات قصيرة عن الأسئلة الأكثر تكرارًا."}</p>
        </.hover_card_content>
      </.hover_card>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ hoverCardRTL() {
	<div id="example" dir="rtl" lang="ar" class="flex justify-center p-16">
		@ui.HoverCard(ui.HoverCardProps{ID: "example-card"}) {
			@ui.HoverCardTrigger(ui.PartProps{}) {
				@ui.Button(ui.ButtonProps{Variant: "link"}) {
					مركز المساعدة
				}
			}
			@ui.HoverCardContent(ui.HoverCardContentProps{Class: "w-64"}) {
				<p class="text-sm font-semibold">مركز المساعدة</p>
				<p class="text-sm text-muted-foreground">إجابات قصيرة عن الأسئلة الأكثر تكرارًا.</p>
			}
		}
	</div>
}
```

## Kuhusu

Kimejengwa juu ya `ui-hover-card` ya UI SDK. Maumbo na madarasa ni ya shadcn/ui new-york v4.

```heex
<.hover_card id="author-card">
  <.hover_card_trigger>
    <.link navigate="/people/amani">@amani</.link>
  </.hover_card_trigger>
  <.hover_card_content>
    <p class="text-sm font-semibold">Amani Mushi</p>
    <p class="text-sm">Husanifu fomu na huandika kuzihusu.</p>
  </.hover_card_content>
</.hover_card>
```

`hover_card_trigger` inafunika kiungo chako, ambacho kinabaki kiungo: ukikibonyeza kinakupeleka. Kadi hufunguka kiashiria kikikaa juu ya kiungo kwa ms `delay`, au kitovu kikikaa juu yake kwa muda huo, na hufungwa ms `close_delay` baada ya kiashiria kuondoka kwenye kiungo na kadi. Kiashiria kinaweza kuvuka pengo hadi kwenye kadi bila kuifunga. `Escape` huifunga na kuacha kitovu kwenye kiungo.

Kadi hukaa chini ya kiungo (`side="bottom"`), ukingo wake wa mwanzo ukijipanga na ule wa kiungo (`align="start"`), pikseli 4 mbali (`side_offset`).

Kifuniko kina `phx-update="ignore"`, kwa hiyo sasisho halifuti kamwe kile UI SDK iliandika. Seva ikibadilisha kilicho ndani, `id` ya kifuniko hubeba alama fupi ya maudhui, kwa hiyo LiveView huiweka upya. Kipengele chenyewe kinabaki na `id={@id}`, kwa hiyo `MojaUI.JS.open("#author-card")` na majaribio hutumia `id` uliyoandika.

Kadi ya kuelea huongeza muhtasari tu. Skrini za kugusa hazina kuelea, na kisoma skrini huenda kisiifungue kamwe, kwa hiyo kila kilicho ndani yake kiwe pia kwenye ukurasa ambao kiungo kinaelekea. Tumia kidirisha (popover) kwa maudhui ambayo mtu lazima ayafikie.

`size` kwenye maudhui ni upana na nafasi yake: `sm` kwa mstari mmoja au miwili, `default`, au `lg` kwa wasifu wenye picha.

## Marejeo ya API

### `<.hover_card>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | `id` ya kadi. Kipengele kinaibaki nayo; kifuniko huongeza alama. |
| `open` | `boolean` | `false` | kama kadi iko wazi. Seva ndiyo inayoimiliki; ikibadilisha, hakuna tukio linalorudi. |
| `on_open_change` | `any` | `nil` | jina la tukio au `%JS{}`, linalotumwa mtumiaji akifungua au kufunga: `%{"id" => id, "open" => boolean}`. |
| `target` | `any` | `nil` | `phx-target` ya `on_open_change`. |
| `delay` | `integer` | `700` | milisekunde ambazo kiashiria hukaa juu ya kiungo, au kitovu hukaa juu yake, kabla kadi haijafunguka (700 kama shadcn). |
| `close_delay` | `integer` | `300` | milisekunde kabla kadi haijafungwa baada ya kiashiria kuondoka kwenye kiungo na kadi. |
| `class` | `any` | `nil` | madarasa ya ziada kwenye kifuniko, baada ya `inline-flex`. |
| `rest` | `global` | `—` | sifa nyingine kwenye kifuniko. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | `hover_card_trigger` na `hover_card_content`. |

### `<.hover_card_trigger>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | kiungo chako (`<.link>` au `<a href>`), kinachobaki kiungo. |

### `<.hover_card_content>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `side` | `"top" \| "right" \| "bottom" \| "left"` | `"bottom"` | ukingo wa kiungo ambapo hufunguka. Hugeukia upande mwingine pasipo nafasi. |
| `align` | `"start" \| "center" \| "end"` | `"start"` | jinsi inavyojipanga na kiungo kwenye ukingo huo. `start` na `end` hufuata `dir`. |
| `side_offset` | `integer` | `4` | pikseli kati ya kiungo na kadi. |
| `align_offset` | `integer` | `0` | huisogeza kando ya ukingo huo, kwa px. |
| `size` | `"sm" \| "default" \| "lg"` | `"default"` | upana na nafasi ya ndani: `sm` (13rem), `default` (16rem) au `lg` (20rem). |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa na ya kadi, na yako yanashinda (`w-80`). |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maudhui ya kadi. |

## Marejeo ya API (Go)

### `ui.HoverCard`

`HoverCard(p HoverCardProps)`

HoverCard wraps a link trigger and its preview card.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | `id` ya kadi. Kipengele kinaibaki nayo; kifuniko huongeza alama. |
| `Open` | `bool` | kama kadi iko wazi. Seva ndiyo inayoimiliki; ikibadilisha, hakuna tukio linalorudi. |
| `OnOpenChange` | `moja.JS` | Kinachofanyika hapo, kama `moja.Post("/save")`. |
| `Delay` | `*int` | milisekunde ambazo kiashiria hukaa juu ya kiungo, au kitovu hukaa juu yake, kabla kadi haijafunguka (700 kama shadcn). |
| `CloseDelay` | `*int` | milisekunde kabla kadi haijafungwa baada ya kiashiria kuondoka kwenye kiungo na kadi. |
| `Class` | `string` | madarasa ya ziada kwenye kifuniko, baada ya `inline-flex`. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.HoverCardTrigger`

`HoverCardTrigger(p PartProps)`

HoverCardTrigger wraps the caller's link.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.HoverCardContent`

`HoverCardContent(p HoverCardContentProps)`

HoverCardContent is the floating preview panel.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Side` | `string` | ukingo wa kiungo ambapo hufunguka. Hugeukia upande mwingine pasipo nafasi. |
| `Align` | `string` | jinsi inavyojipanga na kiungo kwenye ukingo huo. `start` na `end` hufuata `dir`. |
| `SideOffset` | `*int` | pikseli kati ya kiungo na kadi. |
| `AlignOffset` | `int` | huisogeza kando ya ukingo huo, kwa px. |
| `Size` | `string` | upana na nafasi ya ndani: `sm` (13rem), `default` (16rem) au `lg` (20rem). |
| `Class` | `string` | madarasa ya ziada. Yanaunganishwa na ya kadi, na yako yanashinda (`w-80`). |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

## Kibodi

Mtindo: hakuna

| Kitufe | Kitendo |
| --- | --- |
| `Tab` | Kwenye kiungo: hufungua kadi baada ya `delay`. Kadi ikiwa wazi: huingia ndani yake |
| `Enter` | Hufuata kiungo |
| `Escape` | Hufunga kadi. Kitovu kinabaki kwenye kiungo |
