# Tooltip

Kidokezo kifupi kinachoonekana kikielea juu au kwa kibodi, kinachotaja au kueleza kidhibiti, chenye mshale.

```elixir
defmodule MyAppWeb.TooltipIconButton do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Tooltip
  import MyAppWeb.Components.UI.Button

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex items-center justify-center gap-2 p-16">
      <%!-- The button's label and the tooltip say the same thing, so the
            tooltip is the name (type="label"): a screen reader hears it once. --%>
      <.tooltip :for={{name, label} <- buttons()} id={"icon-button-#{name}"} type="label">
        <.tooltip_trigger>
          <.button variant="outline" size="icon" label={label}>
            <.icon name={name} />
          </.button>
        </.tooltip_trigger>
        <.tooltip_content>{label}</.tooltip_content>
      </.tooltip>
    </div>
    """
  end

  defp buttons do
    [
      {"plus", "Add item"},
      {"copy", "Copy link"},
      {"search", "Search the library"}
    ]
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ tooltipIconButton() {
	{{
		buttons := []struct{ name, label string }{
			{"plus", "Add item"},
			{"copy", "Copy link"},
			{"search", "Search the library"},
		}
	}}
	<div id="example" class="flex items-center justify-center gap-2 p-16">
		for _, b := range buttons {
			@ui.Tooltip(ui.TooltipProps{ID: "icon-button-" + b.name, Type: "label"}) {
				@ui.TooltipTrigger(ui.PartProps{}) {
					@ui.Button(ui.ButtonProps{Variant: "outline", Size: "icon", Label: b.label}) {
						@ui.Icon(ui.IconProps{Name: b.name})
					}
				}
				@ui.TooltipContent(ui.TooltipContentProps{}) {
					{ b.label }
				}
			}
		}
	</div>
}
```

## Usakinishaji

```bash
mix moja_ui.add tooltip
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

```heex
<.tooltip id="save-tip">
  <.tooltip_trigger><button type="button" aria-label="Hifadhi">H</button></.tooltip_trigger>
  <.tooltip_content>Hifadhi</.tooltip_content>
</.tooltip>
```

## Muundo

```text
tooltip
├── tooltip_trigger
└── tooltip_content
```

## Ufikivu

Tooltip ni nyongeza, si jina la kidhibiti: kitufe cha aikoni bado kinahitaji `label` yake. Skrini za kugusa huenda zisiionyeshe kamwe.

## Mifano

### Kidokezo cha msingi

Maneno machache yanayotokea juu ya kitufe.

```elixir
defmodule MyAppWeb.TooltipBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Tooltip
  import MyAppWeb.Components.UI.Button

  @impl true
  def mount(socket), do: {:ok, assign(socket, :tick, 0)}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} data-tick={@tick} class="flex items-center justify-center p-16">
      <.tooltip id="basic-tooltip">
        <.tooltip_trigger>
          <.button variant="outline">
            Hover here
          </.button>
        </.tooltip_trigger>
        <.tooltip_content>
          <p>Add to library</p>
        </.tooltip_content>
      </.tooltip>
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

func openTooltipBasic() Example { return &tooltipBasic{} }

type tooltipBasic struct{ count int }

func (t *tooltipBasic) tick(n int) { t.count = n }

templ (t *tooltipBasic) view() {
	<div id="example" data-tick={ strconv.Itoa(t.count) } class="flex items-center justify-center p-16">
		@ui.Tooltip(ui.TooltipProps{ID: "basic-tooltip"}) {
			@ui.TooltipTrigger(ui.PartProps{}) {
				@ui.Button(ui.ButtonProps{Variant: "outline"}) {
					Hover here
				}
			}
			@ui.TooltipContent(ui.TooltipContentProps{}) {
				<p>Add to library</p>
			}
		}
	</div>
}
```

### Pande

Upande wowote kati ya minne.

```elixir
defmodule MyAppWeb.TooltipSides do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Tooltip
  import MyAppWeb.Components.UI.Button

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center justify-center gap-4 p-20">
      <.tooltip :for={{side, label} <- sides()} id={"sides-#{side}"}>
        <.tooltip_trigger>
          <.button variant="outline">
            {label}
          </.button>
        </.tooltip_trigger>
        <.tooltip_content side={side}>
          <p>Add to library</p>
        </.tooltip_content>
      </.tooltip>
    </div>
    """
  end

  defp sides do
    [
      {"left", "Left"},
      {"top", "Top"},
      {"bottom", "Bottom"},
      {"right", "Right"}
    ]
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ tooltipSides() {
	{{
		sides := []struct{ side, label string }{
			{"left", "Left"},
			{"top", "Top"},
			{"bottom", "Bottom"},
			{"right", "Right"},
		}
	}}
	<div id="example" class="flex flex-wrap items-center justify-center gap-4 p-20">
		for _, s := range sides {
			@ui.Tooltip(ui.TooltipProps{ID: "sides-" + s.side}) {
				@ui.TooltipTrigger(ui.PartProps{}) {
					@ui.Button(ui.ButtonProps{Variant: "outline"}) {
						{ s.label }
					}
				}
				@ui.TooltipContent(ui.TooltipContentProps{Side: s.side}) {
					<p>Add to library</p>
				}
			}
		}
	</div>
}
```

### Pamoja na njia ya mkato

Taja kitendo na uonyeshe vitufe vyake.

```elixir
defmodule MyAppWeb.TooltipShortcut do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Kbd
  import MyAppWeb.Components.UI.Tooltip

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex justify-center p-12">
      <.tooltip id={"#{@id}-tip"}>
        <.tooltip_trigger>
          <.button variant="outline" size="icon" label="Save"><.icon name="download" /></.button>
        </.tooltip_trigger>
        <.tooltip_content>
          Save
          <.kbd>{"Ctrl S"}</.kbd>
        </.tooltip_content>
      </.tooltip>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ tooltipShortcut() {
	<div id="example" class="flex justify-center p-12">
		@ui.Tooltip(ui.TooltipProps{ID: "example-tip"}) {
			@ui.TooltipTrigger(ui.PartProps{}) {
				@ui.Button(ui.ButtonProps{Variant: "outline", Size: "icon", Label: "Save"}) {
					@ui.Icon(ui.IconProps{Name: "download"})
				}
			}
			@ui.TooltipContent(ui.TooltipContentProps{}) {
				Save
				@ui.Kbd(ui.KbdProps{}) {
					Ctrl S
				}
			}
		}
	</div>
}
```

### Kitufe kilichozimwa

Kitufe kilichozimwa hakipokei matukio, kwa hiyo kizungushie kipengee kinachoweza kulengwa.

```elixir
defmodule MyAppWeb.TooltipDisabledButton do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Tooltip

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex justify-center p-12">
      <.tooltip id={"#{@id}-tip"}>
        <.tooltip_trigger>
          <span tabindex="0" class="inline-block rounded-md">
            <.button disabled>Send</.button>
          </span>
        </.tooltip_trigger>
        <.tooltip_content>Add a phone number first.</.tooltip_content>
      </.tooltip>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ tooltipDisabledButton() {
	<div id="example" class="flex justify-center p-12">
		@ui.Tooltip(ui.TooltipProps{ID: "example-tip"}) {
			@ui.TooltipTrigger(ui.PartProps{}) {
				<span tabindex="0" class="inline-block rounded-md">
					@ui.Button(ui.ButtonProps{Disabled: true}) {
						Send
					}
				</span>
			}
			@ui.TooltipContent(ui.TooltipContentProps{}) {
				Add a phone number first.
			}
		}
	</div>
}
```

### Ukubwa na rangi zake

Kidogo, kimoja chenye rangi za menyu, na kirefu zaidi bila mshale.

```elixir
defmodule MyAppWeb.TooltipLooks do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Tooltip
  import MyAppWeb.Components.UI.Button

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center justify-center gap-4 p-16">
      <.tooltip id="tooltip-looks-small">
        <.tooltip_trigger>
          <.button variant="outline">Small</.button>
        </.tooltip_trigger>
        <.tooltip_content size="sm">Add to library</.tooltip_content>
      </.tooltip>
      <.tooltip id="tooltip-looks-popover">
        <.tooltip_trigger>
          <.button variant="outline">Quiet</.button>
        </.tooltip_trigger>
        <.tooltip_content variant="popover">
          Add to library
        </.tooltip_content>
      </.tooltip>
      <.tooltip id="tooltip-looks-large">
        <.tooltip_trigger>
          <.button variant="outline">Long</.button>
        </.tooltip_trigger>
        <.tooltip_content variant="popover" size="lg" arrow={false}>
          Orders you place today keep the old price.
        </.tooltip_content>
      </.tooltip>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ tooltipLooks() {
	<div id="example" class="flex flex-wrap items-center justify-center gap-4 p-16">
		@ui.Tooltip(ui.TooltipProps{ID: "tooltip-looks-small"}) {
			@ui.TooltipTrigger(ui.PartProps{}) {
				@ui.Button(ui.ButtonProps{Variant: "outline"}) {
					Small
				}
			}
			@ui.TooltipContent(ui.TooltipContentProps{Size: "sm"}) {
				Add to library
			}
		}
		@ui.Tooltip(ui.TooltipProps{ID: "tooltip-looks-popover"}) {
			@ui.TooltipTrigger(ui.PartProps{}) {
				@ui.Button(ui.ButtonProps{Variant: "outline"}) {
					Quiet
				}
			}
			@ui.TooltipContent(ui.TooltipContentProps{Variant: "popover"}) {
				Add to library
			}
		}
		@ui.Tooltip(ui.TooltipProps{ID: "tooltip-looks-large"}) {
			@ui.TooltipTrigger(ui.PartProps{}) {
				@ui.Button(ui.ButtonProps{Variant: "outline"}) {
					Long
				}
			}
			@ui.TooltipContent(ui.TooltipContentProps{Variant: "popover", Size: "lg", HideArrow: true}) {
				Orders you place today keep the old price.
			}
		}
	</div>
}
```

### Kulia kwenda kushoto

Maneno yanasomwa kutoka kulia.

```elixir
defmodule MyAppWeb.TooltipRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Tooltip

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" lang="ar" class="flex justify-center p-12">
      <.tooltip id={"#{@id}-tip"}>
        <.tooltip_trigger><.button variant="outline">{"مرر هنا"}</.button></.tooltip_trigger>
        <.tooltip_content>{"إضافة إلى القائمة"}</.tooltip_content>
      </.tooltip>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ tooltipRTL() {
	<div id="example" dir="rtl" lang="ar" class="flex justify-center p-12">
		@ui.Tooltip(ui.TooltipProps{ID: "example-tip"}) {
			@ui.TooltipTrigger(ui.PartProps{}) {
				@ui.Button(ui.ButtonProps{Variant: "outline"}) {
					مرر هنا
				}
			}
			@ui.TooltipContent(ui.TooltipContentProps{}) {
				إضافة إلى القائمة
			}
		}
	</div>
}
```

## Kuhusu

Kimejengwa juu ya `ui-tooltip` ya UI SDK. Maumbo na madarasa ni ya shadcn/ui new-york v4: kiputo cha `bg-foreground` chenye mshale mdogo.

```heex
<.tooltip id="save-tip">
  <.tooltip_trigger>
    <button type="button">Hifadhi</button>
  </.tooltip_trigger>
  <.tooltip_content>Hifadhi mabadiliko yako</.tooltip_content>
</.tooltip>
```

`tooltip_trigger` inafunika kitufe au kiungo chako mwenyewe, kinachobaki kilivyo. Maudhui yapo ndani ya ukurasa tangu mwanzo, yakiwa yamefichwa, na `aria-describedby` ya kichochezi inayaelekeza, kwa hiyo msomaji wa skrini husikia kidokezo pamoja na kidhibiti. Kichochezi kisicho na jina lake chenyewe (kitufe chenye aikoni tu) kinapewa jina na kidokezo (`aria-labelledby`); weka `type="label"` ili kutaja kichochezi chenye `aria-label` pia, ili maneno yale yale yasisomwe mara mbili.

Kinaonekana pale kielekezi kinapokaa juu ya kichochezi (baada ya `delay`, milisekunde 0 kama mtoaji wa shadcn), na mara moja pale kitovu cha kibodi kinapofika. Kinaendelea kuonekana kielekezi kinapohama kutoka kwa kichochezi hadi kwenye kiputo, na `Escape` kinakificha bila kuhamisha kitovu (WCAG 1.4.13: kinaweza kufungwa, kinaweza kuelekezwa, kinadumu).

Kiambatanishi kina `phx-update="ignore"`, kwa hiyo sasisho la ukurasa halifuti alichoandika UI SDK. Seva ikibadilisha maandishi ya ndani, kitambulisho cha kiambatanishi kinabeba muhtasari mfupi wa maudhui, hivyo LiveView inapachika kijenzi upya na maandishi mapya. Kijenzi chenyewe kinabaki na `id={@id}`, kwa hiyo `MojaUI.JS.open("#save-tip")` na majaribio hutumia kitambulisho ulichoandika.

Kidokezo hakiwezi kupokea kitovu, na hakionyeshi chochote kwenye skrini ya kugusa (kugusa kunabonyeza kichochezi tu). Usiweke nakala pekee ya taarifa anayoihitaji mtumiaji wa kugusa ndani ya kidokezo: kinapokea maandishi matupu tu, bila viungo wala vitufe. Tumia popover kwa chochote kinachohitaji mwingiliano.

`variant="popover"` ni kiputo tulivu chenye rangi za menyu na mstari kukizunguka, kwa kidokezo kirefu zaidi. `size` ni `sm`, `default` au `lg`, inayokunja mistari kwenye 20rem. Ukiweka `arrow={false}` kiputo hakina mshale na hukaa karibu zaidi:

```heex
<.tooltip_content variant="popover" size="lg" arrow={false}>…</.tooltip_content>
```

## Marejeo ya API

### `<.tooltip>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | Kitambulisho cha kidokezo. Kijenzi kinabaki nacho; kiambatanishi kinaongeza muhtasari. |
| `delay` | `integer` | `0` | Milisekunde ambazo kielekezi kinakaa juu ya kichochezi kabla kidokezo hakijaonekana (chaguo-msingi la mtoaji wa shadcn ni 0). Kitovu cha kibodi kinakionyesha mara moja. |
| `type` | `nil \| "label" \| "description"` | `nil` | `"label"` hufanya maudhui kuwa jina la kichochezi (`aria-labelledby`), `"description"` hufanya kuwa maelezo yake (`aria-describedby`). Ukiacha `nil`, UI SDK huamua: kichochezi kisicho na jina lake kinapewa jina, kingine kinaelezwa. |
| `class` | `any` | `nil` | Huunganishwa baada ya `inline-flex` kwenye kiambatanishi. |
| `rest` | `global` | `—` | Huwekwa kwenye kiambatanishi. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | `tooltip_trigger` na `tooltip_content`. |

### `<.tooltip_trigger>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | Madarasa ya ziada. |
| `rest` | `global` | `—` | Sifa nyingine zinazopelekwa kwenye kichochezi. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | Kitufe au kiungo chako mwenyewe, kinachobaki kipengele hicho hicho. |

### `<.tooltip_content>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `side` | `"top" \| "right" \| "bottom" \| "left"` | `"top"` | Mahali kiputo kinapofunguka. Kinahamia upande wa pili pasipo nafasi, na mshale unafuata. |
| `align` | `"start" \| "center" \| "end"` | `"center"` | jinsi inavyojipanga kwenye ukingo huo: `start`, `center` (kawaida) au `end`. |
| `align_offset` | `integer` | `0` | huisogeza kando ya ukingo huo, kwa px. |
| `variant` | `"default" \| "popover"` | `"default"` | `default`, au `popover`: rangi za menyu, na mstari kukizunguka. |
| `size` | `"sm" \| "default" \| "lg"` | `"default"` | Nafasi na maandishi: `sm`, `default` au `lg`, ambayo ni ya sentensi. |
| `arrow` | `boolean` | `true` | Mshale unaoelekeza kwenye kichochezi. Kawaida upo. |
| `side_offset` | `integer` | `0` | Pikseli kati ya ncha ya mshale na kichochezi, kama `sideOffset` ya shadcn. |
| `class` | `any` | `nil` | Madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `rest` | `global` | `—` | Sifa nyingine zinazopelekwa kwenye kiputo. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | Maandishi matupu. |

## Marejeo ya API (Go)

### `ui.Tooltip`

`Tooltip(p TooltipProps)`

Tooltip wraps a trigger and its hint bubble.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | Kitambulisho cha kidokezo. Kijenzi kinabaki nacho; kiambatanishi kinaongeza muhtasari. |
| `Delay` | `int` | Milisekunde ambazo kielekezi kinakaa juu ya kichochezi kabla kidokezo hakijaonekana (chaguo-msingi la mtoaji wa shadcn ni 0). Kitovu cha kibodi kinakionyesha mara moja. |
| `Type` | `string` | "", "label" (aria-labelledby) or "description" (aria-describedby). |
| `Class` | `string` | Huunganishwa baada ya `inline-flex` kwenye kiambatanishi. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.TooltipTrigger`

`TooltipTrigger(p PartProps)`

TooltipTrigger wraps the caller's button or link.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | Madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.TooltipContent`

`TooltipContent(p TooltipContentProps)`

TooltipContent is the bubble shown on hover or focus.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Side` | `string` | Mahali kiputo kinapofunguka. Kinahamia upande wa pili pasipo nafasi, na mshale unafuata. |
| `Align` | `string` | jinsi inavyojipanga kwenye ukingo huo: `start`, `center` (kawaida) au `end`. |
| `AlignOffset` | `int` | huisogeza kando ya ukingo huo, kwa px. |
| `Variant` | `string` | default or popover. |
| `Size` | `string` | Nafasi na maandishi: `sm`, `default` au `lg`, ambayo ni ya sentensi. |
| `HideArrow` | `bool` | HideArrow omits the arrow pointing at the trigger. |
| `SideOffset` | `int` | Pikseli kati ya ncha ya mshale na kichochezi, kama `sideOffset` ya shadcn. |
| `Class` | `string` | Madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

## Kibodi

Mtindo: Tooltip

| Kitufe | Kitendo |
| --- | --- |
| `Escape` | Hukificha kidokezo. Kitovu kinabaki kwenye kichochezi |
