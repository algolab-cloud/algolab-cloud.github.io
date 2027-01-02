# Trace

Orodha ya hatua zilizopangwa ndani ya nyingine, zinazofunguka na kufungika, zenye hali na muda wake, kama vile alichofanya msaidizi.

```elixir
defmodule MyAppWeb.TraceBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Trace

  @impl true
  def mount(socket), do: {:ok, assign(socket, :tick, 0)}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md">
      <.trace label="What the assistant did">
        <.trace_step
          id="trace-thought"
          title="Thought about the question"
          duration={seconds("4")}
        >
          The question is about opening hours, so the notes and the calendar should have the answer.
        </.trace_step>
        <.trace_step
          id="trace-search"
          title="Searched the workspace"
          duration={seconds("1.2")}
          open
        >
          <.trace>
            <.trace_step title="Read the notes" duration={seconds("0.3")} />
            <.trace_step
              id="trace-calendar"
              title="Open the calendar"
              status="error"
              duration={seconds("0.9")}
            >
              The calendar did not answer. The assistant went on without it.
            </.trace_step>
          </.trace>
        </.trace_step>
        <.trace_step
          id="trace-write"
          title="Write the answer"
          status="running"
          duration={seconds(@tick)}
        />
        <.trace_step title="Check the answer" status="pending" />
      </.trace>
    </div>
    """
  end

  defp seconds(number), do: gettext("%{number} s", number: number)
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

func openTraceBasic() Example { return &traceBasic{} }

type traceBasic struct{ n int }

func (t *traceBasic) tick(n int) { t.n = n }

func (t *traceBasic) view() templ.Component { return traceBasicView(t.n) }

templ traceBasicView(tick int) {
	<div id="example" class="w-full max-w-md">
		@ui.Trace(ui.TraceProps{Label: "What the assistant did"}) {
			@ui.TraceStep(ui.TraceStepProps{
				ID:       "trace-thought",
				Title:    "Thought about the question",
				Duration: fmt.Sprintf("%v s", "4"),
				Content:  traceText("The question is about opening hours, so the notes and the calendar should have the answer."),
			})
			@ui.TraceStep(ui.TraceStepProps{
				ID:       "trace-search",
				Title:    "Searched the workspace",
				Duration: fmt.Sprintf("%v s", "1.2"),
				Open:     true,
				Content:  traceBasicNested(),
			})
			@ui.TraceStep(ui.TraceStepProps{
				ID:       "trace-write",
				Title:    "Write the answer",
				Status:   "running",
				Duration: fmt.Sprintf("%v s", strconv.Itoa(tick)),
			})
			@ui.TraceStep(ui.TraceStepProps{
				Title:  "Check the answer",
				Status: "pending",
			})
		}
	</div>
}

templ traceBasicNested() {
	@ui.Trace(ui.TraceProps{}) {
		@ui.TraceStep(ui.TraceStepProps{
			Title:    "Read the notes",
			Duration: fmt.Sprintf("%v s", "0.3"),
		})
		@ui.TraceStep(ui.TraceStepProps{
			ID:       "trace-calendar",
			Title:    "Open the calendar",
			Status:   "error",
			Duration: fmt.Sprintf("%v s", "0.9"),
			Content:  traceText("The calendar did not answer. The assistant went on without it."),
		})
	}
}

templ traceText(s string) {
	{ s }
}
```

## Usakinishaji

```bash
mix moja_ui.add trace
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

```heex
<.trace label="Hatua za oda">
  <.trace_step title="Malipo yamekaguliwa" status="done" duration="1 s" />
  <.trace_step title="Inafungwa" status="running" />
</.trace>
```

Hatua yenye maudhui inahitaji `id`.

## Muundo

```text
trace
└── trace_step
    └── trace (ndani)
```

## Ufikivu

Badiliko la hali halitangazwi. Mtu anaposubiri matokeo, yaseme kwenye `role="status"` yako mwenyewe.

## Mifano

### Hali

Imekamilika, inaendelea, kosa na inasubiri, kila moja na aikoni na neno la kusomwa.

```elixir
defmodule MyAppWeb.TraceStatus do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Trace

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md">
      <.trace label="Order steps">
        <.trace_step title="Payment checked" status="done" duration="1 s" />
        <.trace_step title="Packing" status="running" />
        <.trace_step title="Text message failed" status="error" />
        <.trace_step title="Delivery" status="pending" />
      </.trace>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ traceStatus() {
	<div id="example" class="w-full max-w-md">
		@ui.Trace(ui.TraceProps{Label: "Order steps"}) {
			@ui.TraceStep(ui.TraceStepProps{Title: "Payment checked", Status: "done", Duration: "1 s"})
			@ui.TraceStep(ui.TraceStepProps{Title: "Packing", Status: "running"})
			@ui.TraceStep(ui.TraceStepProps{Title: "Text message failed", Status: "error"})
			@ui.TraceStep(ui.TraceStepProps{Title: "Delivery", Status: "pending"})
		}
	</div>
}
```

### Hatua zinazokunjika

Hatua yenye maudhui inafunguka na kufunga. Ipe id ili ibaki kama mtu alivyoiacha.

```elixir
defmodule MyAppWeb.TraceCollapsible do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Trace

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md">
      <.trace label="Import steps">
        <.trace_step id={"#{@id}-read"} title="Read the file" duration="2 s">
          248 rows found, 3 of them empty.
        </.trace_step>
        <.trace_step
          id={"#{@id}-check"}
          title="Checked the phone numbers"
          duration="5 s"
          open
        >
          5 numbers have too few digits and were set aside.
        </.trace_step>
      </.trace>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ traceCollapsible() {
	<div id="example" class="w-full max-w-md">
		@ui.Trace(ui.TraceProps{Label: "Import steps"}) {
			@ui.TraceStep(ui.TraceStepProps{
				ID:       "example-read",
				Title:    "Read the file",
				Duration: "2 s",
				Content:  traceText("248 rows found, 3 of them empty."),
			})
			@ui.TraceStep(ui.TraceStepProps{
				ID:       "example-check",
				Title:    "Checked the phone numbers",
				Duration: "5 s",
				Open:     true,
				Content:  traceText("5 numbers have too few digits and were set aside."),
			})
		}
	</div>
}

templ traceText(s string) {
	{ s }
}
```

### Pamoja na viungo vya vyanzo

Maudhui ya hatua yanaweza kuwa chochote, kama orodha ya viungo.

```elixir
defmodule MyAppWeb.TraceSources do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Trace

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md">
      <.trace label="Research">
        <.trace_step id={"#{@id}-sources"} title="Read two pages" open>
          <ul class="grid gap-1">
            <li>
              <a class="underline underline-offset-4" href="#hours">Opening hours</a>
            </li>
            <li>
              <a class="underline underline-offset-4" href="#returns">Returns</a>
            </li>
          </ul>
        </.trace_step>
        <.trace_step title="Wrote the answer" />
      </.trace>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ traceSources() {
	<div id="example" class="w-full max-w-md">
		@ui.Trace(ui.TraceProps{Label: "Research"}) {
			@ui.TraceStep(ui.TraceStepProps{
				ID:      "example-sources",
				Title:   "Read two pages",
				Open:    true,
				Content: traceSourcesLinks(),
			})
			@ui.TraceStep(ui.TraceStepProps{Title: "Wrote the answer"})
		}
	</div>
}

templ traceSourcesLinks() {
	<ul class="grid gap-1">
		<li>
			<a class="underline underline-offset-4" href="#hours">Opening hours</a>
		</li>
		<li>
			<a class="underline underline-offset-4" href="#returns">Returns</a>
		</li>
	</ul>
}
```

### Ndani ya dirisha

Weka hatua pembeni hadi mtu aziombe.

```elixir
defmodule MyAppWeb.TraceDialog do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Dialog
  import MyAppWeb.Components.UI.Trace

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id}>
      <.dialog id={"#{@id}-dialog"}>
        <.dialog_trigger for={"#{@id}-dialog"}>
          See how it was done
        </.dialog_trigger>
        <.dialog_content for={"#{@id}-dialog"}>
          <.dialog_header>
            <.dialog_title for={"#{@id}-dialog"}>Steps</.dialog_title>
            <.dialog_description for={"#{@id}-dialog"}>
              What happened to this request.
            </.dialog_description>
          </.dialog_header>
          <.trace label="Steps">
            <.trace_step title="Request received" />
            <.trace_step title="Sent to the front desk" />
          </.trace>
        </.dialog_content>
      </.dialog>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ traceDialog() {
	<div id="example">
		@ui.Dialog(ui.DialogProps{ID: "example-dialog"}) {
			@ui.DialogTrigger(ui.DialogTriggerProps{For: "example-dialog"}) {
				See how it was done
			}
			@ui.DialogContent(ui.DialogContentProps{For: "example-dialog"}) {
				@ui.DialogHeader(ui.PartProps{}) {
					@ui.DialogTitle(ui.DialogPartProps{For: "example-dialog"}) {
						Steps
					}
					@ui.DialogDescription(ui.DialogPartProps{For: "example-dialog"}) {
						What happened to this request.
					}
				}
				@ui.Trace(ui.TraceProps{Label: "Steps"}) {
					@ui.TraceStep(ui.TraceStepProps{Title: "Request received"})
					@ui.TraceStep(ui.TraceStepProps{Title: "Sent to the front desk"})
				}
			}
		}
	</div>
}
```

### Ndani ya sheet

Mfululizo mrefu unafaa paneli ya pembeni.

```elixir
defmodule MyAppWeb.TraceSheet do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Sheet
  import MyAppWeb.Components.UI.Trace

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id}>
      <.sheet id={"#{@id}-sheet"}>
        <.sheet_trigger for={"#{@id}-sheet"} variant="outline">
          Activity
        </.sheet_trigger>
        <.sheet_content for={"#{@id}-sheet"}>
          <.sheet_header>
            <.sheet_title for={"#{@id}-sheet"}>Activity</.sheet_title>
            <.sheet_description for={"#{@id}-sheet"}>
              Today, newest last.
            </.sheet_description>
          </.sheet_header>
          <div class="px-4">
            <.trace label="Activity">
              <.trace_step :for={n <- 1..6} title={gettext("Call %{n} answered", n: n)} />
            </.trace>
          </div>
        </.sheet_content>
      </.sheet>
    </div>
    """
  end
end
```

```templ
package main

import (
	"fmt"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ traceSheet() {
	<div id="example">
		@ui.Sheet(ui.SheetProps{ID: "example-sheet"}) {
			@ui.SheetTrigger(ui.SheetTriggerProps{For: "example-sheet", Variant: "outline"}) {
				Activity
			}
			@ui.SheetContent(ui.SheetContentProps{For: "example-sheet"}) {
				@ui.SheetHeader(ui.PartProps{}) {
					@ui.SheetTitle(ui.SheetPartProps{For: "example-sheet"}) {
						Activity
					}
					@ui.SheetDescription(ui.SheetPartProps{For: "example-sheet"}) {
						Today, newest last.
					}
				}
				<div class="px-4">
					@ui.Trace(ui.TraceProps{Label: "Activity"}) {
						for n := 1; n <= 6; n++ {
							@ui.TraceStep(ui.TraceStepProps{Title: fmt.Sprintf("Call %v answered", n)})
						}
					}
				</div>
			}
		}
	</div>
}
```

### Kulia kwenda kushoto

Aikoni zinaanzia kulia.

```elixir
defmodule MyAppWeb.TraceRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Trace

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" lang="ar" class="w-full max-w-md">
      <.trace label="خطوات الطلب">
        <.trace_step title="تم الدفع" status="done" />
        <.trace_step title="قيد التجهيز" status="running" />
      </.trace>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ traceRTL() {
	<div id="example" dir="rtl" lang="ar" class="w-full max-w-md">
		@ui.Trace(ui.TraceProps{Label: "خطوات الطلب"}) {
			@ui.TraceStep(ui.TraceStepProps{Title: "تم الدفع", Status: "done"})
			@ui.TraceStep(ui.TraceStepProps{Title: "قيد التجهيز", Status: "running"})
		}
	</div>
}
```

## Kuhusu

HTML tu, hakuna JavaScript. Hatua yenye maudhui ni `collapsible`,
`<details>` asilia, kwa hiyo kivinjari huifungua na kuifunga.

```heex
<.trace label="Alichofanya msaidizi">
  <.trace_step id="search" title="Alitafuta madokezo" status="done" duration="sek. 1.2">
    <.trace>
      <.trace_step title="Kusoma plan.md" status="done" duration="sek. 0.3" />
      <.trace_step title="Kusoma old.md" status="error" duration="sek. 0.1" />
    </.trace>
  </.trace_step>
  <.trace_step title="Kuandika jibu" status="running" />
</.trace>
```

Maudhui ya hatua ni chochote: maandishi, msimbo, au `trace` nyingine ya hatua
zilizo ndani yake. Hatua isiyo na maudhui ni mstari tu.

Hatua yenye maudhui inahitaji `id`, ili ibaki wazi au imefungwa jinsi mtu
alivyoiacha, wakati seva inaongeza hatua na kubadilisha hali zake. `open` ni hali
ya kuanzia tu.

`duration` ni maandishi uliyoyapanga mwenyewe, kwa lugha ya msomaji. Hali ina
ikoni, na neno lake kwa kisoma skrini; `icon` huchora nyingine, ya aina ya hatua, na neno
hubaki. Mng'ao mtulivu hupita juu ya kichwa cha hatua inayoendelea, na husimama mtu
akipunguza mwendo. Mabadiliko ya hali hayatangazwi: msomaji
akisubiri matokeo, yaseme katika `role="status"` yako mwenyewe.

## Marejeo ya API

### `<.trace>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `label` | `string` | `nil` | Jina la orodha kwa visoma skrini. Ipe jina ile ya nje; ya ndani ina jina la hatua yake. |
| `class` | `any` | `nil` | Huunganishwa baada ya madarasa ya msingi. |
| `rest` | `global` | `—` | Huwekwa kwenye `<ol>`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | Hatua, yaani `trace_step`. |

### `<.trace_step>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` | `string` | `nil` | Lazima hatua ikiwa na maudhui. |
| `title` (Inahitajika) | `string` | `—` | Kile ambacho hatua hufanya au ilifanya. |
| `status` | `"pending" \| "running" \| "done" \| "error" \| "skipped"` | `"done"` | Huonyeshwa kama ikoni na kusomwa kama neno: `pending`, `running`, `done`, `error` au `skipped`. `skipped` ni ya hatua iliyorukwa au isiyoruhusiwa. |
| `icon` | `string` | `nil` | Ikoni ya aina ya hatua, kama `terminal`, badala ya ile ya hali. Hatua inapoendelea, ikoni inayozunguka hubaki. |
| `duration` | `string` | `nil` | Muda uliotumika, kama maandishi: `sek. 1.2`. |
| `open` | `boolean` | `false` | Kama maudhui huanza yakiwa wazi. Baada ya hapo ni ya kivinjari. |
| `class` | `any` | `nil` | Huunganishwa baada ya madarasa ya msingi. |
| `rest` | `global` | `—` | Huwekwa kwenye `<li>`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` |  | Kile ambacho hatua huonyesha ikifunguliwa. |

## Marejeo ya API (Go)

### `ui.Trace`

`Trace(p TraceProps)`

Trace renders the ordered list of steps.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Label` | `string` | Jina la orodha kwa visoma skrini. Ipe jina ile ya nje; ya ndani ina jina la hatua yake. |
| `Class` | `string` | Huunganishwa baada ya madarasa ya msingi. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.TraceStep`

`TraceStep(p TraceStepProps)`

TraceStep is one step in a Trace. With Content, it is a native collapsible.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | Lazima hatua ikiwa na maudhui. |
| `Title` | `string` | Kile ambacho hatua hufanya au ilifanya. |
| `Status` | `string` | Huonyeshwa kama ikoni na kusomwa kama neno: `pending`, `running`, `done`, `error` au `skipped`. `skipped` ni ya hatua iliyorukwa au isiyoruhusiwa. |
| `Icon` | `string` | Ikoni ya aina ya hatua, kama `terminal`, badala ya ile ya hali. Hatua inapoendelea, ikoni inayozunguka hubaki. |
| `Duration` | `string` | Muda uliotumika, kama maandishi: `sek. 1.2`. |
| `Open` | `bool` | Kama maudhui huanza yakiwa wazi. Baada ya hapo ni ya kivinjari. |
| `Content` | `templ.Component` |  |
| `Class` | `string` | Huunganishwa baada ya madarasa ya msingi. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

## Kibodi

Mtindo: Disclosure (Show/Hide)

| Kitufe | Kitendo |
| --- | --- |
| `Enter`, `Space` | Hufungua au hufunga hatua yenye kitovu |
| `Tab`, `Shift+Tab` | Husogea hadi hatua inayofuata au iliyotangulia inayofunguka |
