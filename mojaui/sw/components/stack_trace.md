# Stack Trace

Hitilafu pamoja na sehemu za msimbo zilizoileta.

```elixir
defmodule MyAppWeb.StackTraceDemo do
  use MyAppWeb, :live_component

  # The colours in the preview come from this site's own highlighter. For
  # colours in your app, give code_block a `highlight` function.

  import MyAppWeb.Components.UI.CodeBlock
  import MyAppWeb.Components.UI.Trace

  @error "** (KeyError) key :email not found in: %{name: \"Neema\"}"
  @code "def greet(customer) do\n  Mailer.send(customer.email, hello())\nend"

  @library ~w(elixir/lib/enum.ex:2546 elixir/lib/code.ex:1491 mix/lib/mix/tasks/run.ex:151)

  @impl true
  def render(assigns) do
    assigns = assign(assigns, error: @error, code: @code, library: @library)

    ~H"""
    <div id={@id} class="w-full max-w-lg">
      <.trace>
        <.trace_step
          title={gettext("Ran %{command}", command: "mix ecto.migrate")}
          icon="terminal"
        />
        <.trace_step
          id={"#{@id}-error"}
          icon="terminal"
          status="error"
          title={
            gettext("%{command} stopped with an error", command: "mix run seeds.exs")
          }
          open
        >
          <.code_block
            id={"#{@id}-message"}
            code={@error}
            variant="destructive"
            size="sm"
            wrap
            class="mb-3"
          />
          <.trace label="Frames">
            <.trace_step id={"#{@id}-frame"} icon="file-code" title="lib/shop/welcome.ex:8" open>
              <.code_block
                id={"#{@id}-code"}
                code={@code}
                language="elixir"
                line_numbers
                start_line={7}
                highlight_lines={[8]}
                copy={false}
              />
            </.trace_step>
            <.trace_step icon="file-code" title="priv/repo/seeds.exs:21" />
            <.trace_step
              id={"#{@id}-library"}
              icon="layers"
              title="3 frames of libraries"
            >
              <ul dir="ltr" class="grid gap-1 font-mono text-xs">
                <li :for={frame <- @library}>{frame}</li>
              </ul>
            </.trace_step>
          </.trace>
        </.trace_step>
      </.trace>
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

templ stackTraceDemo() {
	<div id="example" class="w-full max-w-lg">
		@ui.Trace(ui.TraceProps{}) {
			@ui.TraceStep(ui.TraceStepProps{
				Title: fmt.Sprintf("Ran %v", "mix ecto.migrate"),
				Icon:  "terminal",
			})
			@ui.TraceStep(ui.TraceStepProps{
				ID:      "example-error",
				Icon:    "terminal",
				Status:  "error",
				Title:   fmt.Sprintf("%v stopped with an error", "mix run seeds.exs"),
				Open:    true,
				Content: stackTraceErrorBody(),
			})
		}
	</div>
}

const (
	stackTraceError = `** (KeyError) key :email not found in: %{name: "Neema"}`
	stackTraceCode  = "def greet(customer) do\n  Mailer.send(customer.email, hello())\nend"
)

var (
	stackTraceLibrary = []string{
		"elixir/lib/enum.ex:2546",
		"elixir/lib/code.ex:1491",
		"mix/lib/mix/tasks/run.ex:151",
	}
	stackTraceCodeLines = [][]ui.CodeToken{
		{
			{Class: "hl-k", Text: "def"},
			{Text: " "},
			{Class: "hl-f", Text: "greet"},
			{Text: "(customer) "},
			{Class: "hl-k", Text: "do"},
		},
		{
			{Text: "  "},
			{Class: "hl-n", Text: "Mailer"},
			{Text: "."},
			{Class: "hl-f", Text: "send"},
			{Text: "(customer.email, "},
			{Class: "hl-f", Text: "hello"},
			{Text: "())"},
		},
		{
			{Class: "hl-k", Text: "end"},
		},
	}
)

templ stackTraceFrameCode() {
	@ui.CodeBlock(ui.CodeBlockProps{
		ID:             "example-code",
		Code:           stackTraceCode,
		Language:       "elixir",
		Lines:          stackTraceCodeLines,
		LineNumbers:    true,
		StartLine:      7,
		HighlightLines: []int{8},
		HideCopy:       true,
	})
}

templ stackTraceLibraryFrames() {
	<ul dir="ltr" class="grid gap-1 font-mono text-xs">
		for _, frame := range stackTraceLibrary {
			<li>{ frame }</li>
		}
	</ul>
}

templ stackTraceErrorBody() {
	@ui.CodeBlock(ui.CodeBlockProps{
		ID:      "example-message",
		Code:    stackTraceError,
		Variant: "destructive",
		Size:    "sm",
		Wrap:    true,
		Class:   "mb-3",
	})
	@ui.Trace(ui.TraceProps{Label: "Frames"}) {
		@ui.TraceStep(ui.TraceStepProps{
			ID:      "example-frame",
			Icon:    "file-code",
			Title:   "lib/shop/welcome.ex:8",
			Open:    true,
			Content: stackTraceFrameCode(),
		})
		@ui.TraceStep(ui.TraceStepProps{
			Icon:  "file-code",
			Title: "priv/repo/seeds.exs:21",
		})
		@ui.TraceStep(ui.TraceStepProps{
			ID:      "example-library",
			Icon:    "layers",
			Title:   "3 frames of libraries",
			Content: stackTraceLibraryFrames(),
		})
	}
}
```

## Usakinishaji

```bash
mix moja_ui.add trace code_block
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

```heex
<.trace>
  <.trace_step id="error" status="error" title="mix run ilisimama kwa hitilafu" open>
    <.code_block id="error-message" code={@message} variant="destructive" wrap />
    <.trace label="Sehemu za msimbo">
      <.trace_step id="frame-1" icon="file-code" title="lib/shop/welcome.ex:8" open>
        <.code_block id="frame-1-code" code={@code} start_line={7} highlight_lines={[8]} line_numbers />
      </.trace_step>
      <.trace_step icon="file-code" title="priv/repo/seeds.exs:21" />
    </.trace>
  </.trace_step>
</.trace>
```

Weka kwanza sehemu za msimbo wako, na ufungue iliyo karibu zaidi na hitilafu. Kunja sehemu za maktaba ndani ya hatua moja.

## Muundo

```text
trace
└── trace_step (hitilafu)
    └── trace
        └── trace_step (moja kwa kila sehemu ya msimbo)
            └── code_block
```

## Ufikikaji

Msimbo na njia za faili husomwa kutoka kushoto kwenda kulia kwa kila lugha: weka `dir="ltr"` kwa zilizo nje ya `code_block`.

## Kuhusu

Haya ni mapishi, si kijenzi kipya: nakili msimbo wa mfano. Yametengenezwa kwa `trace` na `code_block`.

## Kibodi

Mtindo: hakuna

Vitufe ni vya vijenzi vilivyotumika.
