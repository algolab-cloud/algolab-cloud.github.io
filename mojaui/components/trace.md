# Trace

A nested, collapsible list of steps with their status and duration, such as what an assistant did.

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

## Installation

```bash
mix moja_ui.add trace
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

```heex
<.trace label="Order steps">
  <.trace_step title="Payment checked" status="done" duration="1 s" />
  <.trace_step title="Packing" status="running" />
</.trace>
```

A step with content needs an `id`.

## Composition

```text
trace
└── trace_step
    └── trace (nested)
```

## Accessibility

A change of status is not announced. When the person is waiting for the result, say it in a `role="status"` of your own.

## Examples

### Status

Done, running, error and pending, each with an icon and a spoken word.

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

### Collapsible steps

A step with content opens and closes. Give it an id so it stays as the person left it.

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

### With links to sources

A step's content can be anything, such as a list of links.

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

### In a dialog

Keep the steps out of the way until someone asks.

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

### In a sheet

A long run fits a side panel.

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

### Right to left

Icons start at the right.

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

## About

Markup only, no JavaScript. A step with content is a `collapsible`, a native
`<details>`, so the browser opens and closes it.

    <.trace label="What the assistant did">
      <.trace_step id="search" title="Searched the notes" status="done" duration="1.2 s">
        <.trace>
          <.trace_step title="Read plan.md" status="done" duration="0.3 s" />
          <.trace_step title="Read old.md" status="error" duration="0.1 s" />
        </.trace>
      </.trace_step>
      <.trace_step title="Writing the answer" status="running" />
    </.trace>

A step's content is anything: text, code, or another `trace` for the steps
inside it. A step without content is a plain line.

A step with content needs an `id`, so that it stays open, or closed, as the
person left it while the server adds steps and changes their status. `open` is
only the state it starts in.

`duration` is text you have formatted, in the reader's language. The status has
an icon and the same word for a screen reader; `icon` draws another one, for the
kind of step, and the word stays. A calm shine passes over the title of a step
that runs, and stands still under reduced motion. A change of status is not
announced: when the reader waits for the result, say it in a `role="status"`
of your own.

## API Reference

### `<.trace>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `label` | `string` | `nil` | The accessible name of the list. Give the outer one a name; an inner one has its step's. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | The `trace_step`s. |

### `<.trace_step>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `string` | `nil` | Required when the step has content. |
| `title` (Required) | `string` | `—` | What the step does or did. |
| `status` | `"pending" \| "running" \| "done" \| "error" \| "skipped"` | `"done"` | Shown as an icon and spoken as a word. `skipped` is for a step left out or not allowed. |
| `icon` | `string` | `nil` | An icon for the kind of step, such as `terminal`, in place of the one for its status. While the step runs, the turning icon stays. |
| `duration` | `string` | `nil` | How long it took, as text: `1.2 s`. |
| `open` | `boolean` | `false` | Whether the content starts open. The browser owns it after that. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` |  | What the step shows when it is opened. |

## API Reference (Go)

### `ui.Trace`

`Trace(p TraceProps)`

Trace renders the ordered list of steps.

| Field | Type | Description |
| --- | --- | --- |
| `Label` | `string` | Label is the accessible name of the list. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.TraceStep`

`TraceStep(p TraceStepProps)`

TraceStep is one step in a Trace. With Content, it is a native collapsible.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | Required when the step has content. |
| `Title` | `string` | What the step does or did. |
| `Status` | `string` | pending, running, done (the default), error or skipped. |
| `Icon` | `string` | Icon overrides the status icon except while running. |
| `Duration` | `string` | Duration is already formatted in the reader's language, such as "1.2 s". |
| `Open` | `bool` | Open is whether the content starts open. |
| `Content` | `templ.Component` |  |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

## Keyboard

Pattern: Disclosure (Show/Hide)

| Key | Action |
| --- | --- |
| `Enter`, `Space` | Opens or closes the focused step |
| `Tab`, `Shift+Tab` | Moves to the next or the previous step that opens |
