# Typography

Maandishi yenye mtindo kwa makala: vichwa vinne, aya, nukuu, orodha, msimbo ndani ya mstari na mitindo ya maandishi madogo.

```elixir
defmodule MyAppWeb.TypographyArticle do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Typography

  @impl true
  def render(assigns) do
    ~H"""
    <article id={@id} class="max-w-2xl p-6">
      <.typography_h1 class="text-start">
        Keeping the books on a small shop
      </.typography_h1>
      <.typography_lead class="mt-4">
        A few habits that save an hour every week.
      </.typography_lead>
      <.typography_h2 class="mt-10">
        Write it down the same day
      </.typography_h2>
      <.typography_p>
        A sale you note tonight is a sale you do not have to remember on Friday.
        Keep one notebook, or open the
        <.typography_code>Sales</.typography_code>
        page, and use it for everything.
      </.typography_p>
      <.typography_blockquote>
        What is not written down did not happen.
      </.typography_blockquote>
      <.typography_h3 class="mt-8">What to note</.typography_h3>
      <.typography_list>
        <li>Every sale, however small</li>
        <li>Money you took out for yourself</li>
        <li>Stock that came in</li>
      </.typography_list>
      <.typography_h4 class="mt-8">A note on mobile money</.typography_h4>
      <.typography_p>
        Record the fee as its own line, so your profit stays honest.
      </.typography_p>
    </article>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ typographyArticle() {
	<article id="example" class="max-w-2xl p-6">
		@ui.TypographyH1(ui.PartProps{Class: "text-start"}) {
			Keeping the books on a small shop
		}
		@ui.TypographyLead(ui.PartProps{Class: "mt-4"}) {
			A few habits that save an hour every week.
		}
		@ui.TypographyH2(ui.PartProps{Class: "mt-10"}) {
			Write it down the same day
		}
		@ui.TypographyP(ui.PartProps{}) {
			A sale you note tonight is a sale you do not have to remember on Friday.
			{ " " }
			Keep one notebook, or open the
			{ " " }
			@ui.TypographyCode(ui.PartProps{}) {
				Sales
			}
			{ " " }
			page, and use it for everything.
		}
		@ui.TypographyBlockquote(ui.PartProps{}) {
			What is not written down did not happen.
		}
		@ui.TypographyH3(ui.PartProps{Class: "mt-8"}) {
			What to note
		}
		@ui.TypographyList(ui.PartProps{}) {
			<li>Every sale, however small</li>
			<li>Money you took out for yourself</li>
			<li>Stock that came in</li>
		}
		@ui.TypographyH4(ui.PartProps{Class: "mt-8"}) {
			A note on mobile money
		}
		@ui.TypographyP(ui.PartProps{}) {
			Record the fee as its own line, so your profit stays honest.
		}
	</article>
}
```

## Usakinishaji

```bash
mix moja_ui.add typography
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

```heex
<.typography_h1>Kituo cha msaada</.typography_h1>
<.typography_lead>Majibu mafupi ya maswali ya kawaida.</.typography_lead>
<.typography_p>Tuandikie wakati wowote.</.typography_p>
```

## Vichwa

Vijenzi vinaweka mwonekano, si muundo wa ukurasa wako: weka `h1` moja na usiruke ngazi.

## Mifano

### Mitindo ya maandishi

Maandishi ya utangulizi, makubwa, madogo na hafifu.

```elixir
defmodule MyAppWeb.TypographyTextStyles do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Typography

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col gap-4 p-6">
      <.typography_lead>Lead: the opening line of a page.</.typography_lead>
      <.typography_large>Large: a line that matters.</.typography_large>
      <.typography_small>Small: fine print.</.typography_small>
      <.typography_muted>Muted: help text, dimmed.</.typography_muted>
      <p class="text-sm">
        Inline code looks like
        <.typography_code>{"mix moja_ui.add button"}</.typography_code>
      </p>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ typographyTextStyles() {
	<div id="example" class="flex flex-col gap-4 p-6">
		@ui.TypographyLead(ui.PartProps{}) {
			Lead: the opening line of a page.
		}
		@ui.TypographyLarge(ui.PartProps{}) {
			Large: a line that matters.
		}
		@ui.TypographySmall(ui.PartProps{}) {
			Small: fine print.
		}
		@ui.TypographyMuted(ui.PartProps{}) {
			Muted: help text, dimmed.
		}
		<p class="text-sm">
			Inline code looks like
			{ " " }
			@ui.TypographyCode(ui.PartProps{}) {
				mix moja_ui.add button
			}
		</p>
	</div>
}
```

### Jedwali linalojibadili

Jedwali pana linasogea kando ndani ya kisanduku chake, si ukurasa.

```elixir
defmodule MyAppWeb.TypographyTable do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Table
  import MyAppWeb.Components.UI.Typography

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md">
      <.typography_h3>Delivery prices</.typography_h3>
      <.typography_p>Prices are for one parcel.</.typography_p>
      <div class="mt-4 overflow-x-auto">
        <.table label="Delivery prices">
          <.table_header>
            <.table_row>
              <.table_head>Area</.table_head><.table_head>
                Time
              </.table_head><.table_head class="text-end">
                Price
              </.table_head>
            </.table_row>
          </.table_header>
          <.table_body>
            <.table_row>
              <.table_cell>City centre</.table_cell><.table_cell>
                Same day
              </.table_cell><.table_cell class="text-end">{"TZS 3,000"}</.table_cell>
            </.table_row>
            <.table_row>
              <.table_cell>Outer areas</.table_cell><.table_cell>
                Next day
              </.table_cell><.table_cell class="text-end">{"TZS 6,000"}</.table_cell>
            </.table_row>
          </.table_body>
        </.table>
      </div>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ typographyTable() {
	<div id="example" class="w-full max-w-md">
		@ui.TypographyH3(ui.PartProps{}) {
			Delivery prices
		}
		@ui.TypographyP(ui.PartProps{}) {
			Prices are for one parcel.
		}
		<div class="mt-4 overflow-x-auto">
			@ui.Table(ui.TableProps{Label: "Delivery prices"}) {
				@ui.TableHeader(ui.PartProps{}) {
					@ui.TableRow(ui.TableRowProps{}) {
						@ui.TableHead(ui.PartProps{}) {
							Area
						}
						@ui.TableHead(ui.PartProps{}) {
							Time
						}
						@ui.TableHead(ui.PartProps{Class: "text-end"}) {
							Price
						}
					}
				}
				@ui.TableBody(ui.PartProps{}) {
					@ui.TableRow(ui.TableRowProps{}) {
						@ui.TableCell(ui.PartProps{}) {
							City centre
						}
						@ui.TableCell(ui.PartProps{}) {
							Same day
						}
						@ui.TableCell(ui.PartProps{Class: "text-end"}) {
							TZS 3,000
						}
					}
					@ui.TableRow(ui.TableRowProps{}) {
						@ui.TableCell(ui.PartProps{}) {
							Outer areas
						}
						@ui.TableCell(ui.PartProps{}) {
							Next day
						}
						@ui.TableCell(ui.PartProps{Class: "text-end"}) {
							TZS 6,000
						}
					}
				}
			}
		</div>
	</div>
}
```

### Kulia kwenda kushoto

Vichwa, nukuu na orodha vinaakisi ukurasa.

```elixir
defmodule MyAppWeb.TypographyRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Typography

  @impl true
  def render(assigns) do
    ~H"""
    <article id={@id} dir="rtl" lang="ar" class="w-full max-w-md">
      <.typography_h3>{"دليل الاستخدام"}</.typography_h3>
      <.typography_p>{"هذه فقرة قصيرة لتجربة الخط."}</.typography_p>
      <.typography_blockquote>{"الوضوح أهم من الزخرفة."}</.typography_blockquote>
      <.typography_list>
        <li>{"سهل القراءة"}</li><li>{"متوازن"}</li>
      </.typography_list>
    </article>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ typographyRTL() {
	<article id="example" dir="rtl" lang="ar" class="w-full max-w-md">
		@ui.TypographyH3(ui.PartProps{}) {
			دليل الاستخدام
		}
		@ui.TypographyP(ui.PartProps{}) {
			هذه فقرة قصيرة لتجربة الخط.
		}
		@ui.TypographyBlockquote(ui.PartProps{}) {
			الوضوح أهم من الزخرفة.
		}
		@ui.TypographyList(ui.PartProps{}) {
			<li>سهل القراءة</li>
			<li>متوازن</li>
		}
	</article>
}
```

## Kuhusu

Maandishi ya HTML tu, hakuna JavaScript. Ukurasa wa typography wa shadcn/ui ni mkusanyiko wa madarasa, si kijenzi, kwa hiyo mojaui inageuza kila moja kuwa kijenzi cha kazi cha moduli hii moja, vyote vikiitwa `typography_*`:

```heex
<.typography_h1>Maelezo ya toleo</.typography_h1>
<.typography_lead>Kilichobadilika mwezi huu.</.typography_lead>
<.typography_p>Fungua ukurasa wa <.typography_code>settings</.typography_code>.</.typography_p>
<.typography_list>
  <li>Utafutaji wa haraka</li>
  <li>Kubofya kidogo</li>
</.typography_list>
```

| Kazi | Kipengele | Matumizi |
|---|---|---|
| `typography_h1` hadi `typography_h4` | `h1` hadi `h4` | Vichwa. Kiwango ni kipengele, kwa hiyo kichague kwa muundo wa ukurasa, si kwa ukubwa: badilisha ukubwa kwa `class` |
| `typography_p` | `p` | Aya, yenye nafasi juu isipokuwa ikiwa ya kwanza |
| `typography_blockquote` | `blockquote` | Nukuu, yenye mstari upande wa mwanzo |
| `typography_list` | `ul` | Orodha ya vitone; andika vipengee vya `li` mwenyewe |
| `typography_code` | `code` | Msimbo ndani ya mstari |
| `typography_lead` | `p` | Aya ya kwanza, kubwa na hafifu |
| `typography_large` | `div` | Mstari mkubwa wenye uzito wa kati |
| `typography_small` | `small` | Maandishi madogo ya masharti |
| `typography_muted` | `p` | Maelezo ya msaada yaliyofifishwa |

Kipengele ni cha kudumu kwa kila kazi, kwa sababu kipengele kinabeba maana. Kila kazi inapokea `class`, inayounganishwa ili yako ishinde, na `rest`.

## Marejeo ya API

### `<.typography_h1>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye kipengele. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maandishi. |

### `<.typography_h2>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye kipengele. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maandishi. |

### `<.typography_h3>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye kipengele. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maandishi. |

### `<.typography_h4>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye kipengele. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maandishi. |

### `<.typography_p>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye kipengele. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maandishi. |

### `<.typography_blockquote>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye kipengele. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maandishi. |

### `<.typography_list>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | vipengee vya `li`. |

### `<.typography_code>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye kipengele. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maandishi. |

### `<.typography_lead>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye kipengele. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maandishi. |

### `<.typography_large>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye kipengele. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maandishi. |

### `<.typography_small>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye kipengele. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maandishi. |

### `<.typography_muted>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye kipengele. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maandishi. |

## Marejeo ya API (Go)

### `ui.TypographyH1`

`TypographyH1(p PartProps)`

TypographyH1 renders an h1 heading.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.TypographyH2`

`TypographyH2(p PartProps)`

TypographyH2 renders an h2 heading.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.TypographyH3`

`TypographyH3(p PartProps)`

TypographyH3 renders an h3 heading.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.TypographyH4`

`TypographyH4(p PartProps)`

TypographyH4 renders an h4 heading.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.TypographyP`

`TypographyP(p PartProps)`

TypographyP renders a body paragraph.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.TypographyBlockquote`

`TypographyBlockquote(p PartProps)`

TypographyBlockquote renders a quotation with a leading border.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.TypographyList`

`TypographyList(p PartProps)`

TypographyList renders a bulleted list; pass li items as children.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.TypographyCode`

`TypographyCode(p PartProps)`

TypographyCode renders inline code.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.TypographyLead`

`TypographyLead(p PartProps)`

TypographyLead renders a larger, muted opening paragraph.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.TypographyLarge`

`TypographyLarge(p PartProps)`

TypographyLarge renders a large, semibold line.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.TypographySmall`

`TypographySmall(p PartProps)`

TypographySmall renders fine print.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.TypographyMuted`

`TypographyMuted(p PartProps)`

TypographyMuted renders dimmed help text.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

## Kibodi

Mtindo: hakuna

Haina vitufe vyake yenyewe. Haipati kitovu cha kibodi.
