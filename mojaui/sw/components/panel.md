# Panel

Sehemu ya ukurasa yenye kichwa, mwili na chini, yenye fremu au wazi, pamoja na mstari wa jina, orodha ya ukweli na fremu.

```elixir
defmodule MyAppWeb.PanelBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Panel

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.panel id="panel-boxed" class="max-w-xl">
        <:header
          title="December estimate"
          description="Up to 2 December"
        >
          <.button size="sm" variant="outline">Details</.button>
        </:header>
        <.facts>
          <:row label="Plan">{"TZS 350,000"}</:row>
          <:row label="Calls">{"TZS 63,142"}</:row>
          <:row label="Total">
            <b>{"TZS 413,142"}</b>
          </:row>
        </.facts>
        <:footer>Prices include VAT.</:footer>
      </.panel>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ panelBasic() {
	<div id="example" class="p-6">
		@ui.Panel(ui.PanelProps{
			ID:    "panel-boxed",
			Class: "max-w-xl",
			Header: &ui.PanelHeader{
				Title:       "December estimate",
				Description: "Up to 2 December",
				Actions:     panelDetailsButton(),
			},
			Footer: panelText("Prices include VAT."),
		}) {
			@ui.Facts(ui.FactsProps{
				Rows: []ui.FactsRow{
					{Label: "Plan", Value: "TZS 350,000"},
					{Label: "Calls", Value: "TZS 63,142"},
					{Label: "Total", Content: panelBold("TZS 413,142")},
				},
			})
		}
	</div>
}

templ panelText(s string) {
	{ s }
}

templ panelBold(s string) {
	<b>{ s }</b>
}

templ panelDetailsButton() {
	@ui.Button(ui.ButtonProps{Size: "sm", Variant: "outline"}) {
		Details
	}
}
```

## Usakinishaji

```bash
mix moja_ui.add panel
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

```heex
<.panel>
  <:header title="Mwezi huu" description="Hadi leo" />
  <.facts>
    <:row label="Kifurushi">Kawaida</:row>
  </.facts>
  <:footer>Bei zinajumuisha kodi.</:footer>
</.panel>
```

## Muundo

```text
panel (:header, :footer)
├── facts (:row)
└── band

frame
└── frame_panel
    ├── frame_header: frame_title, frame_description
    └── frame_footer
```

## Panel au card

Tumia `framed={false}` ukurasa ukiwa tayari na visanduku vya kutosha. Tumia `card/1` kwa kitu kinachosimama peke yake.

## Mifano

### Wazi, bila fremu

Maudhui yale yale bila kisanduku.

```elixir
defmodule MyAppWeb.PanelOpen do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Panel

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex max-w-xl flex-col gap-8 p-6">
      <.band
        title="Today"
        note="Updated a minute ago"
      />
      <.panel id="panel-open" framed={false}>
        <:header
          title="December estimate"
          description="Up to 2 December"
        />
        <.facts>
          <:row label="Plan">{"TZS 350,000"}</:row>
          <:row label="Total">
            <b>{"TZS 413,142"}</b>
          </:row>
        </.facts>
        <:footer>Prices include VAT.</:footer>
      </.panel>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ panelOpen() {
	<div id="example" class="flex max-w-xl flex-col gap-8 p-6">
		@ui.Band(ui.BandProps{
			Title: "Today",
			Note:  "Updated a minute ago",
		})
		@ui.Panel(ui.PanelProps{
			ID:       "panel-open",
			Unframed: true,
			Header: &ui.PanelHeader{
				Title:       "December estimate",
				Description: "Up to 2 December",
			},
			Footer: panelText("Prices include VAT."),
		}) {
			@ui.Facts(ui.FactsProps{
				Rows: []ui.FactsRow{
					{Label: "Plan", Value: "TZS 350,000"},
					{Label: "Total", Content: panelBold("TZS 413,142")},
				},
			})
		}
	</div>
}

templ panelText(s string) {
	{ s }
}

templ panelBold(s string) {
	<b>{ s }</b>
}
```

### Fremu kuzunguka sehemu

Fremu laini kuzunguka paneli moja au zaidi za ndani.

```elixir
defmodule MyAppWeb.PanelFrame do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Panel

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.frame id="frame" class="max-w-xl">
        <.frame_header>
          <.frame_title>Create your account</.frame_title>
          <.frame_description>
            We will send you a code.
          </.frame_description>
        </.frame_header>
        <.frame_panel>
          <.panel framed={false}>
            <.facts>
              <:row label="Plan">{"TZS 350,000"}</:row>
            </.facts>
          </.panel>
        </.frame_panel>
        <.frame_footer class="text-sm text-muted-foreground">
          You can change this later.
        </.frame_footer>
      </.frame>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ panelFrame() {
	<div id="example" class="p-6">
		@ui.Frame(ui.FrameProps{ID: "frame", Class: "max-w-xl"}) {
			@ui.FrameHeader(ui.PartProps{}) {
				@ui.FrameTitle(ui.PartProps{}) {
					Create your account
				}
				@ui.FrameDescription(ui.PartProps{}) {
					We will send you a code.
				}
			}
			@ui.FramePanel(ui.PartProps{}) {
				@ui.Panel(ui.PanelProps{Unframed: true}) {
					@ui.Facts(ui.FactsProps{
						Rows: []ui.FactsRow{
							{Label: "Plan", Value: "TZS 350,000"},
						},
					})
				}
			}
			@ui.FrameFooter(ui.PartProps{Class: "text-sm text-muted-foreground"}) {
				You can change this later.
			}
		}
	</div>
}
```

### Taarifa kwa safu wima

Kila jina liko juu ya thamani yake, kwa safu wima zinazotosha.

```elixir
defmodule MyAppWeb.PanelColumns do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Panel

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.panel id="panel-columns">
        <:header title="December estimate" />
        <.facts layout="columns">
          <:row label="Plan">{"TZS 350,000"}</:row>
          <:row label="Total">{"TZS 413,142"}</:row>
          <:row label="Today">{"TZS 12,400"}</:row>
          <:row label="Calls">{"128"}</:row>
        </.facts>
      </.panel>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ panelColumns() {
	<div id="example" class="w-full max-w-xl p-6">
		@ui.Panel(ui.PanelProps{
			ID:     "panel-columns",
			Header: &ui.PanelHeader{Title: "December estimate"},
		}) {
			@ui.Facts(ui.FactsProps{
				Layout: "columns",
				Rows: []ui.FactsRow{
					{Label: "Plan", Value: "TZS 350,000"},
					{Label: "Total", Value: "TZS 413,142"},
					{Label: "Today", Value: "TZS 12,400"},
					{Label: "Calls", Value: "128"},
				},
			})
		}
	</div>
}
```

## Kuhusu

Maandishi ya HTML tu. `panel/1` ni sehemu; `band/1` ni jina lenye mstari; `facts/1` ni orodha ya majina na thamani; `frame/1` na sehemu zake ni ganda la kijivu linaloshika masanduku.

```heex
<.panel>
  <:header title="Makadirio ya Desemba" description="Hadi 2 Des" />
  <.facts><:row label="Mpango">TZS 350,000</:row></.facts>
  <:footer>Bei zinajumuisha VAT.</:footer>
</.panel>
```

`framed` (kawaida `true`) huchora sanduku: mpaka, rangi ya kadi na pembe za `rounded-xl`. Kwa `framed={false}` sehemu ni wazi: hakuna sanduku, ni mistari tu chini ya kichwa na juu ya sehemu ya chini, ili ukurasa uwe na kadi chache. Inafanya kazi vivyo hivyo ndani ya `frame_panel` au kwenye ukurasa wazi. Kichwa ni `h2`; `heading` huweka kiwango kingine.

`<.facts layout="columns">` huweka kila jina juu ya thamani yake, kwa safu wima zinazotosha: kwa rekodi yenye thamani nyingi fupi.

## Marejeo ya API

### `<.panel>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `framed` | `boolean` | `true` | huchora sanduku. `false` ni mpangilio wazi. |
| `flush` | `boolean` | `false` | hakuna nafasi kuzunguka mwili, kwa jedwali au orodha. |
| `heading` | `"h2" \| "h3" \| "h4" \| "h5" \| "h6"` | `"h2"` | kipengele cha kichwa. Kawaida `h2`. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye `<section>`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `header` | `title`, `description` | kichwa. `title` na `description` ni sifa; yaliyomo ni vitendo mwishoni. |
| `inner_block` (Inahitajika) |  | mwili. |
| `footer` |  | sehemu ya chini. |

### `<.band>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `title` (Inahitajika) | `string` | `—` | jina. |
| `note` | `string` | `nil` | maelezo mwishoni. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

### `<.facts>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `layout` | `"rows" \| "columns"` | `"rows"` | `rows` (jina mwanzoni, thamani mwishoni) au `columns` (jina juu ya thamani, kwa safu wima zinazotosha). |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `row` (Inahitajika) | `label` | jina (`label`) na thamani; yaliyomo ni thamani. |

### `<.frame>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | sehemu za fremu. |

### `<.frame_panel>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | yaliyomo. |

### `<.frame_header>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | yaliyomo. |

### `<.frame_title>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | yaliyomo. |

### `<.frame_description>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | yaliyomo. |

### `<.frame_footer>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | yaliyomo. |

## Marejeo ya API (Go)

### `ui.Panel`

`Panel(p PanelProps)`

Panel renders a page section with an optional header, body and footer.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | Id ya elementi. |
| `Unframed` | `bool` | Unframed removes the outer border and card surface, leaving rules under the header and over the footer. |
| `Flush` | `bool` | hakuna nafasi kuzunguka mwili, kwa jedwali au orodha. |
| `Heading` | `string` | kipengele cha kichwa. Kawaida `h2`. |
| `Header` | `*PanelHeader` | kichwa. `title` na `description` ni sifa; yaliyomo ni vitendo mwishoni. |
| `Footer` | `templ.Component` | sehemu ya chini. |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.Band`

`Band(p BandProps)`

Band renders an uppercase label followed by a rule and an optional trailing note.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Title` | `string` | jina. |
| `Note` | `string` | maelezo mwishoni. |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.Facts`

`Facts(p FactsProps)`

Facts renders a definition list of labels and values.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Layout` | `string` | `rows` (jina mwanzoni, thamani mwishoni) au `columns` (jina juu ya thamani, kwa safu wima zinazotosha). |
| `Rows` | `[]FactsRow` |  |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.Frame`

`Frame(p FrameProps)`

Frame renders a muted shell that holds FramePanel boxes between a header and a footer.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | Id ya elementi. |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.FramePanel`

`FramePanel(p PartProps)`

FramePanel renders an inset box inside a Frame.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.FrameHeader`

`FrameHeader(p PartProps)`

FrameHeader renders the header band of a Frame.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.FrameTitle`

`FrameTitle(p PartProps)`

FrameTitle renders the title inside a FrameHeader.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.FrameDescription`

`FrameDescription(p PartProps)`

FrameDescription renders the subtitle inside a FrameHeader.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.FrameFooter`

`FrameFooter(p PartProps)`

FrameFooter renders the footer band of a Frame.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.PanelHeader`

PanelHeader holds the title, optional description and optional trailing actions of a Panel.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Title` | `string` |  |
| `Description` | `string` |  |
| `Actions` | `templ.Component` |  |

### `ui.FactsRow`

FactsRow is one label and value pair in Facts.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Label` | `string` |  |
| `Value` | `string` |  |
| `Content` | `templ.Component` |  |

## Kibodi

Mtindo: hakuna

Hakuna vitufe vyake. Haipati kitovu.
