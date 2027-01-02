# Code Block

Kizuizi cha msimbo chenye kichwa na vitufe, namba za mistari, mistari yenye alama na iliyobadilika, kitufe cha kuona iliyobaki, maandishi yanayoingia taratibu, na rangi zinazotengenezwa kwenye seva.

```elixir
defmodule MyAppWeb.CodeBlockDemo do
  use MyAppWeb, :live_component

  # The colours in the preview come from this site's own highlighter. For
  # colours in your app, give code_block a `highlight` function.

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.CodeBlock
  import MyAppWeb.Components.UI.Icon

  @code """
  def handle_event("send", %{"text" => text}, socket) do
    order = socket.assigns.order

    case Orders.add_note(order, text) do
      {:ok, note} ->
        {:noreply, stream_insert(socket, :notes, note)}

      {:error, changeset} ->
        {:noreply, assign(socket, :form, to_form(changeset))}
    end
  end
  """

  @impl true
  def mount(socket), do: {:ok, assign(socket, wrap: false, code: String.trim_trailing(@code))}

  @impl true
  def handle_event("wrap", _params, socket),
    do: {:noreply, update(socket, :wrap, &(!&1))}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.code_block
        id={"#{@id}-block"}
        code={@code}
        language="elixir"
        title="order_live.ex"
        icon="file-code"
        line_numbers
        highlight_lines={[4, 5, 6]}
        wrap={@wrap}
      >
        <:actions>
          <.button
            id={"#{@id}-wrap"}
            variant="ghost"
            size="icon-xs"
            label="Wrap long lines"
            aria-pressed={to_string(@wrap)}
            phx-click="wrap"
            phx-target={@myself}
          >
            <.icon name="text-wrap" />
          </.button>
        </:actions>
      </.code_block>
    </div>
    """
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"regexp"
	"strconv"
	"strings"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openCodeBlockDemo() Example { return &codeBlockDemo{} }

type codeBlockDemo struct{ wrap bool }

func (d *codeBlockDemo) handle(e *Event) {
	if e.Name == "wrap" {
		d.wrap = !d.wrap
	}
}

func (d *codeBlockDemo) view() templ.Component { return codeBlockDemoView(d.wrap) }

const codeBlockDemoCode = `def handle_event("send", %{"text" => text}, socket) do
  order = socket.assigns.order

  case Orders.add_note(order, text) do
    {:ok, note} ->
      {:noreply, stream_insert(socket, :notes, note)}

    {:error, changeset} ->
      {:noreply, assign(socket, :form, to_form(changeset))}
  end
end`

var (
	codeBlockDemoWords = map[string]bool{
		"def": true, "defp": true, "defmodule": true, "do": true, "end": true,
		"fn": true, "if": true, "else": true, "case": true, "cond": true,
		"with": true, "for": true, "when": true, "and": true, "or": true,
		"not": true, "in": true, "nil": true, "true": true, "false": true,
	}
	codeBlockElixirSpace  = regexp.MustCompile(`^\s+`)
	codeBlockElixirStr    = regexp.MustCompile(`^"(?:\\.|[^"\\])*"`)
	codeBlockElixirAtom   = regexp.MustCompile(`^:[a-zA-Z_][\w@]*[?!]?`)
	codeBlockElixirModule = regexp.MustCompile(`^[A-Z]\w*(?:\.[A-Z]\w*)*`)
	codeBlockElixirIdent  = regexp.MustCompile(`^[a-z_]\w*[?!]?`)
)

func codeBlockHighlightElixir(code, _ string) [][]ui.CodeToken {
	code = strings.ReplaceAll(code, "\r\n", "\n")
	var raw []ui.CodeToken
	for len(code) > 0 {
		var tok ui.CodeToken
		switch {
		case codeBlockElixirSpace.FindString(code) != "":
			tok = ui.CodeToken{Text: codeBlockElixirSpace.FindString(code)}
		case codeBlockElixirStr.FindString(code) != "":
			tok = ui.CodeToken{Class: "hl-s", Text: codeBlockElixirStr.FindString(code)}
		case codeBlockElixirAtom.FindString(code) != "":
			tok = ui.CodeToken{Class: "hl-n", Text: codeBlockElixirAtom.FindString(code)}
		case codeBlockElixirModule.FindString(code) != "":
			tok = ui.CodeToken{Class: "hl-n", Text: codeBlockElixirModule.FindString(code)}
		case codeBlockElixirIdent.FindString(code) != "":
			word := codeBlockElixirIdent.FindString(code)
			rest := code[len(word):]
			switch {
			case codeBlockDemoWords[word]:
				tok = ui.CodeToken{Class: "hl-k", Text: word}
			case strings.HasPrefix(rest, "("):
				tok = ui.CodeToken{Class: "hl-f", Text: word}
			default:
				tok = ui.CodeToken{Text: word}
			}
		default:
			tok = ui.CodeToken{Text: code[:1]}
		}
		code = code[len(tok.Text):]
		if len(raw) > 0 && raw[len(raw)-1].Class == tok.Class {
			raw[len(raw)-1].Text += tok.Text
		} else {
			raw = append(raw, tok)
		}
	}
	lines := [][]ui.CodeToken{{}}
	for _, tok := range raw {
		parts := strings.Split(tok.Text, "\n")
		if parts[0] != "" {
			lines[len(lines)-1] = append(lines[len(lines)-1], ui.CodeToken{Class: tok.Class, Text: parts[0]})
		}
		for _, part := range parts[1:] {
			var next []ui.CodeToken
			if part != "" {
				next = []ui.CodeToken{{Class: tok.Class, Text: part}}
			}
			lines = append(lines, next)
		}
	}
	return lines
}

templ codeBlockWrapButton(id string, wrap bool) {
	@ui.Button(ui.ButtonProps{
		ID:      id,
		Variant: "ghost",
		Size:    "icon-xs",
		Label:   "Wrap long lines",
		Attrs: moja.Attrs(
			templ.Attributes{"aria-pressed": strconv.FormatBool(wrap)},
			moja.OnClick(moja.Post("wrap")),
		),
	}) {
		@ui.Icon(ui.IconProps{Name: "text-wrap"})
	}
}

templ codeBlockDemoView(wrap bool) {
	<div id="example" class="w-full max-w-xl p-6">
		@ui.CodeBlock(ui.CodeBlockProps{
			ID:             "example-block",
			Code:           codeBlockDemoCode,
			Language:       "elixir",
			Title:          "order_live.ex",
			Icon:           "file-code",
			LineNumbers:    true,
			HighlightLines: []int{4, 5, 6},
			Highlight:      codeBlockHighlightElixir,
			Wrap:           wrap,
			Actions:        codeBlockWrapButton("example-wrap", wrap),
		})
	</div>
}
```

## Usakinishaji

```bash
mix moja_ui.add code_block
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

```heex
<.code_block id="install" code="mix deps.get" title="shell" />
```

## Rangi

Rangi hutengenezwa kwenye seva. Pitisha mistari iliyo tayari, kila mmoja ukiwa orodha ya tokeni `{class, text}`, au kazi inayoitengeneza:

```heex
<.code_block id="run" code={@code} lines={@coloured_lines} />
<.code_block id="run" code={@code} language="elixir" highlight={&MyApp.Code.highlight/2} />
```

## Mistari iliyobadilika

```heex
<.code_block id="change" code={@diff} diff line_numbers start_line={12} />
```

Kila mstari huanza na `+`, `-` au nafasi. Kitufe cha kunakili hunakili toleo jipya, bila alama.

## Maandishi yanayoingia taratibu

```heex
<.code_block id="answer" code={@text} streaming={@writing} max_lines={12} />
```

Ongeza kwenye `@text` yanapofika. Mistari iliyobadilika tu ndiyo hutumwa kwenye ukurasa.

## Ufikikaji

Eneo linalosogea hupokea kitovu, na unakili hutangazwa kwa visoma skrini.

## Mifano

### Kizuizi chenye kichwa

Msimbo wenye kitufe cha kunakili.

```elixir
defmodule MyAppWeb.CodeBlockBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.CodeBlock

  @code """
  defmodule Greeter do
    def hello(name), do: "Hello, \#{name}!"
  end
  """

  def render(assigns) do
    assigns = assign(assigns, :code, String.trim_trailing(@code))

    ~H"""
    <div id={@id} class="flex w-full max-w-xl flex-col gap-6 p-6">
      <.code_block id={"#{@id}-titled"} code={@code} language="elixir" title="greeter.ex" />
      <.code_block id={"#{@id}-plain"} code="mix moja_ui.add button" />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ codeBlockBasic() {
	<div id="example" class="flex w-full max-w-xl flex-col gap-6 p-6">
		@ui.CodeBlock(ui.CodeBlockProps{
			ID:       "example-titled",
			Code:     codeBlockBasicCode,
			Language: "elixir",
			Title:    "greeter.ex",
		})
		@ui.CodeBlock(ui.CodeBlockProps{
			ID:   "example-plain",
			Code: "mix moja_ui.add button",
		})
	</div>
}

const codeBlockBasicCode = "defmodule Greeter do\n  def hello(name), do: \"Hello, #{name}!\"\nend"
```

### Kichwa

Jina la faili juu ya msimbo.

```elixir
defmodule MyAppWeb.CodeBlockHeader do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.CodeBlock

  defp code do
    String.trim_trailing("""
    config :my_app, :mailer,
      from: "hello@example.com",
      retries: 3
    """)
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.code_block id="code-block-header" code={code()} title="config.exs" language="elixir" />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ codeBlockHeader() {
	<div id="example" class="w-full max-w-xl p-6">
		@ui.CodeBlock(ui.CodeBlockProps{
			ID:       "code-block-header",
			Code:     codeBlockHeaderCode,
			Title:    "config.exs",
			Language: "elixir",
		})
	</div>
}

const codeBlockHeaderCode = `config :my_app, :mailer,
  from: "hello@example.com",
  retries: 3`
```

### Namba za mistari na maandishi hatari

title inataja faili na line_numbers inahesabu mistari.

```elixir
defmodule MyAppWeb.CodeBlockLineNumbers do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.CodeBlock

  @code """
  <script>alert("not run")</script>
  <p class="note">
    Tom & Jerry
  </p>

  <!-- a very long line that is wider than the block, so the code scrolls sideways instead of wrapping around -->
  """

  def render(assigns) do
    assigns = assign(assigns, :code, String.trim_trailing(@code))

    ~H"""
    <div id={@id} class="w-full max-w-md p-6">
      <.code_block
        id={"#{@id}-block"}
        code={@code}
        language="html"
        title="Markup is shown, never run"
        line_numbers
      />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ codeBlockLineNumbers() {
	<div id="example" class="w-full max-w-md p-6">
		@ui.CodeBlock(ui.CodeBlockProps{
			ID:          "example-block",
			Code:        codeBlockUnsafeCode,
			Language:    "html",
			Title:       "Markup is shown, never run",
			LineNumbers: true,
		})
	</div>
}

const codeBlockUnsafeCode = `<script>alert("not run")</script>
<p class="note">
  Tom & Jerry
</p>

<!-- a very long line that is wider than the block, so the code scrolls sideways instead of wrapping around -->`
```

### Imeangaziwa kwenye seva

highlight hupaka msimbo rangi kwenye seva, bila kipaka rangi kwenye kivinjari.

```elixir
defmodule MyAppWeb.CodeBlockHighlighted do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.CodeBlock

  @code """
  def total(items) do
    # add up the prices
    Enum.reduce(items, 0, fn item, sum -> sum + item.price end)
  end
  """

  # The host's own highlighter: any function from code and language to lines
  # of `{class, text}` tokens. This one only knows a few Elixir words.
  def highlight(code, _language) do
    for line <- String.split(code, "\n") do
      case String.split(line, "#", parts: 2) do
        [code, comment] -> tokens(code) ++ [{"text-muted-foreground italic", "#" <> comment}]
        [code] -> tokens(code)
      end
    end
  end

  defp tokens(text) do
    ~r/\b(def|do|end|fn)\b|[^\w]+|\w+/
    |> Regex.scan(text)
    |> Enum.map(fn
      [word, _keyword] -> {"font-semibold text-primary", word}
      [other] -> {nil, other}
    end)
  end

  def render(assigns) do
    assigns = assign(assigns, :code, String.trim_trailing(@code))

    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.code_block
        id={"#{@id}-block"}
        code={@code}
        language="elixir"
        title="cart.ex"
        line_numbers
        highlight={&highlight/2}
      />
    </div>
    """
  end
end
```

```templ
package main

import (
	"regexp"
	"strings"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ codeBlockHighlighted() {
	<div id="example" class="w-full max-w-xl p-6">
		@ui.CodeBlock(ui.CodeBlockProps{
			ID:          "example-block",
			Code:        codeBlockHighlightedCode,
			Language:    "elixir",
			Title:       "cart.ex",
			LineNumbers: true,
			Highlight:   codeBlockSimpleHighlight,
		})
	</div>
}

const codeBlockHighlightedCode = `def total(items) do
  # add up the prices
  Enum.reduce(items, 0, fn item, sum -> sum + item.price end)
end`

var codeBlockHighlightTokenRe = regexp.MustCompile(`\b(def|do|end|fn)\b|[^\w]+|\w+`)

func codeBlockSimpleHighlight(code, _ string) [][]ui.CodeToken {
	lines := strings.Split(code, "\n")
	out := make([][]ui.CodeToken, len(lines))
	for i, line := range lines {
		var row []ui.CodeToken
		head, comment, hasComment := strings.Cut(line, "#")
		for _, m := range codeBlockHighlightTokenRe.FindAllStringSubmatch(head, -1) {
			if m[1] != "" {
				row = append(row, ui.CodeToken{Class: "font-semibold text-primary", Text: m[0]})
			} else {
				row = append(row, ui.CodeToken{Text: m[0]})
			}
		}
		if hasComment {
			row = append(row, ui.CodeToken{Class: "text-muted-foreground italic", Text: "#" + comment})
		}
		out[i] = row
	}
	return out
}
```

### Mistari iliyotiwa mwanga

Mistari muhimu imewekwa alama, na namba huanza pale faili inapoanzia.

```elixir
defmodule MyAppWeb.CodeBlockHighlightedLines do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.CodeBlock

  defp code do
    String.trim_trailing("""
    def mount(_params, _session, socket) do
      {:ok, assign(socket, :count, 0)}
    end
    """)
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.code_block
        id="code-block-marked"
        code={code()}
        title="counter.ex"
        line_numbers
        start_line={12}
        highlight_lines={[13]}
      />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ codeBlockHighlightedLines() {
	<div id="example" class="w-full max-w-xl p-6">
		@ui.CodeBlock(ui.CodeBlockProps{
			ID:             "code-block-marked",
			Code:           codeBlockMarkedCode,
			Title:          "counter.ex",
			LineNumbers:    true,
			StartLine:      12,
			HighlightLines: []int{13},
		})
	</div>
}

const codeBlockMarkedCode = `def mount(_params, _session, socket) do
  {:ok, assign(socket, :count, 0)}
end`
```

### Mistari iliyoongezwa na kuondolewa

Alama ya kujumlisha au kutoa mwanzoni mwa mstari huuweka alama. Kunakili huchukua toleo jipya.

```elixir
defmodule MyAppWeb.CodeBlockDiff do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.CodeBlock

  defp code do
    String.trim_trailing("""
     defp deps do
       [
    -    {:phoenix, "~> 1.7"},
    +    {:phoenix, "~> 1.8"},
       ]
     end
    """)
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.code_block id="code-block-diff" code={code()} title="mix.exs" diff line_numbers />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ codeBlockDiff() {
	<div id="example" class="w-full max-w-xl p-6">
		@ui.CodeBlock(ui.CodeBlockProps{
			ID:          "code-block-diff",
			Code:        codeBlockDiffCode,
			Title:       "mix.exs",
			Diff:        true,
			LineNumbers: true,
		})
	</div>
}

const codeBlockDiffCode = ` defp deps do
   [
-    {:phoenix, "~> 1.7"},
+    {:phoenix, "~> 1.8"},
   ]
 end`
```

### Vitufe kwenye kichwa

Vitufe vyako hukaa kabla ya kitufe cha kunakili. Hiki hukunja mistari mirefu.

```elixir
defmodule MyAppWeb.CodeBlockActions do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.CodeBlock
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  def mount(socket), do: {:ok, assign(socket, tick: 0, wrap: false)}

  def handle_event("wrap", _params, socket),
    do: {:noreply, update(socket, :wrap, &(!&1))}

  defp code do
    String.trim_trailing("""
    $ mix test
    Running ExUnit with seed: 48213, max_cases: 16

      1) test an order without items is refused (Shop.OrdersTest)
         Assertion with == failed, expected {:error, :no_items} and the function returned {:ok, order}

    Finished in 0.4 seconds
    42 tests, 1 failure
    """)
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.code_block id="code-block-actions" code={code()} title="Terminal" icon="terminal" wrap={@wrap}>
        <:actions>
          <.button
            id="code-block-wrap-toggle"
            variant="ghost"
            size="icon-xs"
            label="Wrap long lines"
            aria-pressed={to_string(@wrap)}
            phx-click="wrap"
            phx-target={@myself}
          >
            <.icon name="text-wrap" />
          </.button>
        </:actions>
      </.code_block>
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

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openCodeBlockActions() Example { return &codeBlockActions{} }

type codeBlockActions struct{ wrap bool }

func (a *codeBlockActions) handle(e *Event) {
	if e.Name == "wrap" {
		a.wrap = !a.wrap
	}
}

func (a *codeBlockActions) view() templ.Component { return codeBlockActionsView(a.wrap) }

templ codeBlockWrapButton(id string, wrap bool) {
	@ui.Button(ui.ButtonProps{
		ID:      id,
		Variant: "ghost",
		Size:    "icon-xs",
		Label:   "Wrap long lines",
		Attrs: moja.Attrs(
			templ.Attributes{"aria-pressed": strconv.FormatBool(wrap)},
			moja.OnClick(moja.Post("wrap")),
		),
	}) {
		@ui.Icon(ui.IconProps{Name: "text-wrap"})
	}
}

const codeBlockActionsCode = `$ mix test
Running ExUnit with seed: 48213, max_cases: 16

  1) test an order without items is refused (Shop.OrdersTest)
     Assertion with == failed, expected {:error, :no_items} and the function returned {:ok, order}

Finished in 0.4 seconds
42 tests, 1 failure`

templ codeBlockActionsView(wrap bool) {
	<div id="example" class="w-full max-w-xl p-6">
		@ui.CodeBlock(ui.CodeBlockProps{
			ID:      "code-block-actions",
			Code:    codeBlockActionsCode,
			Title:   "Terminal",
			Icon:    "terminal",
			Wrap:    wrap,
			Actions: codeBlockWrapButton("code-block-wrap-toggle", wrap),
		})
	</div>
}
```

### Kukunja mistari

Mistari mirefu inakunjwa badala ya kusogea pembeni.

```elixir
defmodule MyAppWeb.CodeBlockWrap do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.CodeBlock

  defp code do
    String.trim_trailing("""
    The visit is booked for Tuesday morning. Please have someone at home between 9 and 11, and keep the meter box unlocked so that the technician can reach it.
    """)
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.code_block
        id="code-block-wrap"
        code={code()}
        title="request.txt"
        wrap
      />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ codeBlockWrap() {
	<div id="example" class="w-full max-w-xl p-6">
		@ui.CodeBlock(ui.CodeBlockProps{
			ID:    "code-block-wrap",
			Code:  "The visit is booked for Tuesday morning. Please have someone at home between 9 and 11, and keep the meter box unlocked so that the technician can reach it.",
			Title: "request.txt",
			Wrap:  true,
		})
	</div>
}
```

### Urefu wa juu

Faili ndefu inasogea ndani ya urefu uliowekwa.

```elixir
defmodule MyAppWeb.CodeBlockHeight do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.CodeBlock

  defp code do
    Enum.map_join(1..30, "\n", &"get \"/pages/#{&1}\", PageController, :show")
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.code_block
        id="code-block-height"
        code={code()}
        title="routes.ex"
        line_numbers
        max_lines={8}
      />
    </div>
    """
  end
end
```

```templ
package main

import (
	"fmt"
	"strings"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ codeBlockHeight() {
	<div id="example" class="w-full max-w-xl p-6">
		@ui.CodeBlock(ui.CodeBlockProps{
			ID:          "code-block-height",
			Code:        codeBlockHeightCode(),
			Title:       "routes.ex",
			LineNumbers: true,
			MaxLines:    8,
		})
	</div>
}

func codeBlockHeightCode() string {
	lines := make([]string, 30)
	for i := range lines {
		lines[i] = fmt.Sprintf(`get "/pages/%d", PageController, :show`, i+1)
	}
	return strings.Join(lines, "\n")
}
```

### Onyesha zaidi

Faili ndefu hufunguka kwa urefu wake wote, na hubaki wazi seva ikituma kitu.

```elixir
defmodule MyAppWeb.CodeBlockShowMore do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.CodeBlock

  def mount(socket), do: {:ok, assign(socket, tick: 0)}

  defp code do
    String.trim_trailing("""
    defmodule Shop.Orders do
      alias Shop.Repo

      def place(customer, items) do
        total = Enum.sum_by(items, & &1.price)

        %Order{customer_id: customer.id, total: total}
        |> Order.changeset(%{items: items})
        |> Repo.insert()
        |> notify()
      end

      defp notify({:ok, order}) do
        Mailer.deliver(order)
        {:ok, order}
      end

      defp notify(error), do: error
    end
    """)
  end

  def render(assigns) do
    ~H"""
    <div id={@id} data-tick={@tick} class="w-full max-w-xl p-6">
      <.code_block
        id="code-block-more"
        code={code()}
        title="orders.ex"
        icon="file-code"
        line_numbers
        max_lines={8}
        expandable
      />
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

func openCodeBlockShowMore() Example { return &codeBlockShowMore{} }

type codeBlockShowMore struct{ n int }

func (s *codeBlockShowMore) tick(n int) { s.n = n }

func (s *codeBlockShowMore) view() templ.Component { return codeBlockShowMoreView(s.n) }

const codeBlockShowMoreCode = `defmodule Shop.Orders do
  alias Shop.Repo

  def place(customer, items) do
    total = Enum.sum_by(items, & &1.price)

    %Order{customer_id: customer.id, total: total}
    |> Order.changeset(%{items: items})
    |> Repo.insert()
    |> notify()
  end

  defp notify({:ok, order}) do
    Mailer.deliver(order)
    {:ok, order}
  end

  defp notify(error), do: error
end`

templ codeBlockShowMoreView(tick int) {
	<div id="example" data-tick={ strconv.Itoa(tick) } class="w-full max-w-xl p-6">
		@ui.CodeBlock(ui.CodeBlockProps{
			ID:          "code-block-more",
			Code:        codeBlockShowMoreCode,
			Title:       "orders.ex",
			Icon:        "file-code",
			LineNumbers: true,
			MaxLines:    8,
			Expandable:  true,
		})
	</div>
}
```

### Maandishi yanayoingia taratibu

Seva huongeza kidogo kila sekunde. Mwisho hubaki ukionekana yanapoongezeka.

```elixir
defmodule MyAppWeb.CodeBlockStreaming do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.CodeBlock
  import MyAppWeb.Components.UI.Button

  @text """
  defmodule Greeter do
    @greetings ~w(Habari Hujambo Karibu)

    def hello(name) do
      greeting = Enum.random(@greetings)
      "\#{greeting}, \#{name}!"
    end

    def goodbye(name) do
      "Kwaheri, \#{name}!"
    end
  end
  """

  @step 45

  def mount(socket), do: {:ok, assign(socket, tick: 0, from: 0)}

  def handle_event("again", _params, socket),
    do: {:noreply, assign(socket, :from, socket.assigns.tick)}

  def render(assigns) do
    text = String.trim_trailing(@text)
    length = (assigns.tick - assigns.from + 1) * @step

    assigns =
      assign(assigns, code: String.slice(text, 0, length), done: length >= String.length(text))

    ~H"""
    <div id={@id} class="flex w-full max-w-xl flex-col items-start gap-3 p-6">
      <.code_block
        id="code-block-streaming"
        class="w-full"
        code={@code}
        title="greeter.ex"
        line_numbers
        max_lines={8}
        streaming={!@done}
      />
      <.button
        id="code-block-again"
        variant="outline"
        size="sm"
        disabled={!@done}
        phx-click="again"
        phx-target={@myself}
      >
        Play again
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

func openCodeBlockStreaming() Example { return &codeBlockStreaming{} }

type codeBlockStreaming struct {
	n    int
	from int
}

func (s *codeBlockStreaming) tick(n int) { s.n = n }

func (s *codeBlockStreaming) handle(e *Event) {
	if e.Name == "again" {
		s.from = s.n
	}
}

func (s *codeBlockStreaming) view() templ.Component {
	length := (s.n - s.from + 1) * 45
	runes := []rune(codeBlockStreamText)
	done := length >= len(runes)
	if length > len(runes) {
		length = len(runes)
	}
	if length < 0 {
		length = 0
	}
	return codeBlockStreamingView(string(runes[:length]), done)
}

const codeBlockStreamText = "defmodule Greeter do\n  @greetings ~w(Habari Hujambo Karibu)\n\n  def hello(name) do\n    greeting = Enum.random(@greetings)\n    \"#{greeting}, #{name}!\"\n  end\n\n  def goodbye(name) do\n    \"Kwaheri, #{name}!\"\n  end\nend"

templ codeBlockStreamingView(code string, done bool) {
	<div id="example" class="flex w-full max-w-xl flex-col items-start gap-3 p-6">
		@ui.CodeBlock(ui.CodeBlockProps{
			ID:          "code-block-streaming",
			Class:       "w-full",
			Code:        code,
			Title:       "greeter.ex",
			LineNumbers: true,
			MaxLines:    8,
			Streaming:   !done,
		})
		@ui.Button(ui.ButtonProps{
			ID:       "code-block-again",
			Variant:  "outline",
			Size:     "sm",
			Disabled: !done,
			Attrs:    moja.OnClick(moja.Post("again")),
		}) {
			Play again
		}
	</div>
}
```

### Maandishi madogo

Ukubwa mdogo kwa paneli ya pembeni.

```elixir
defmodule MyAppWeb.CodeBlockSize do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.CodeBlock

  defp code do
    String.trim_trailing("""
    curl -s https://example.com/health
    """)
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm p-6">
      <.code_block id="code-block-size" code={code()} size="sm" />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ codeBlockSize() {
	<div id="example" class="w-full max-w-sm p-6">
		@ui.CodeBlock(ui.CodeBlockProps{
			ID:   "code-block-size",
			Code: "curl -s https://example.com/health",
			Size: "sm",
		})
	</div>
}
```

### Ya hatari

Nyekundu, kwa hitilafu au matokeo yaliyoshindwa.

```elixir
defmodule MyAppWeb.CodeBlockDestructive do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.CodeBlock

  defp code do
    String.trim_trailing("""
    ** (DBConnection.ConnectionError) connection refused
        (db_connection) lib/db_connection.ex:1141
    """)
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.code_block
        id="code-block-destructive"
        code={code()}
        title="The server did not start"
        icon="terminal"
        variant="destructive"
        wrap
      />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ codeBlockDestructive() {
	<div id="example" class="w-full max-w-xl p-6">
		@ui.CodeBlock(ui.CodeBlockProps{
			ID:      "code-block-destructive",
			Code:    codeBlockDestructiveCode,
			Title:   "The server did not start",
			Icon:    "terminal",
			Variant: "destructive",
			Wrap:    true,
		})
	</div>
}

const codeBlockDestructiveCode = `** (DBConnection.ConnectionError) connection refused
    (db_connection) lib/db_connection.ex:1141`
```

### Ndani ya vichupo

Kichupo kimoja kwa kila njia ya kufanya jambo lilelile.

```elixir
defmodule MyAppWeb.CodeBlockTabs do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.CodeBlock
  import MyAppWeb.Components.UI.Tabs

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.tabs id="code-block-tabs" value="mix" class="gap-0 rounded-lg bg-muted/60">
        <.tabs_list
          for="code-block-tabs"
          variant="line"
          class="px-2"
          label="Ways to install"
        >
          <.tabs_trigger for="code-block-tabs" value="mix">{"Mix"}</.tabs_trigger>
          <.tabs_trigger for="code-block-tabs" value="npm">{"npm"}</.tabs_trigger>
        </.tabs_list>
        <.tabs_content for="code-block-tabs" value="mix">
          <.code_block id="code-block-tab-mix" code="mix deps.get" class="bg-transparent" />
        </.tabs_content>
        <.tabs_content for="code-block-tabs" value="npm">
          <.code_block id="code-block-tab-npm" code="npm install" class="bg-transparent" />
        </.tabs_content>
      </.tabs>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ codeBlockTabs() {
	<div id="example" class="w-full max-w-xl p-6">
		@ui.Tabs(ui.TabsProps{ID: "code-block-tabs", Value: "mix", Class: "gap-0 rounded-lg bg-muted/60"}) {
			@ui.TabsList(ui.TabsListProps{
				For:     "code-block-tabs",
				Variant: "line",
				Class:   "px-2",
				Label:   "Ways to install",
			}) {
				@ui.TabsTrigger(ui.TabsTriggerProps{For: "code-block-tabs", Value: "mix"}) {
					Mix
				}
				@ui.TabsTrigger(ui.TabsTriggerProps{For: "code-block-tabs", Value: "npm"}) {
					npm
				}
			}
			@ui.TabsContent(ui.TabsContentProps{For: "code-block-tabs", Value: "mix"}) {
				@ui.CodeBlock(ui.CodeBlockProps{
					ID:    "code-block-tab-mix",
					Code:  "mix deps.get",
					Class: "bg-transparent",
				})
			}
			@ui.TabsContent(ui.TabsContentProps{For: "code-block-tabs", Value: "npm"}) {
				@ui.CodeBlock(ui.CodeBlockProps{
					ID:    "code-block-tab-npm",
					Code:  "npm install",
					Class: "bg-transparent",
				})
			}
		}
	</div>
}
```

### Ndani ya ujumbe

Kipande cha msimbo kilichotumwa ndani ya mazungumzo.

```elixir
defmodule MyAppWeb.CodeBlockMessage do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Bubble
  import MyAppWeb.Components.UI.CodeBlock

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-md flex-col gap-2 p-6">
      <.bubble variant="muted">
        <.bubble_content>
          Run this and tell me what it prints.
        </.bubble_content>
      </.bubble>
      <.code_block id="code-block-message" code="mix test --failed" title="shell" />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ codeBlockMessage() {
	<div id="example" class="flex w-full max-w-md flex-col gap-2 p-6">
		@ui.Bubble(ui.BubbleProps{Variant: "muted"}) {
			@ui.BubbleContent(ui.BubbleContentProps{}) {
				Run this and tell me what it prints.
			}
		}
		@ui.CodeBlock(ui.CodeBlockProps{
			ID:    "code-block-message",
			Code:  "mix test --failed",
			Title: "shell",
		})
	</div>
}
```

### Kulia kwenda kushoto

Fremu inafuata ukurasa na msimbo wenyewe unabaki kushoto kwenda kulia.

```elixir
defmodule MyAppWeb.CodeBlockRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.CodeBlock

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="w-full max-w-xl p-6">
      <p class="mb-2 text-sm">Run this command:</p>
      <.code_block
        id="code-block-rtl"
        code="mix phx.server"
        title="Terminal"
        icon="terminal"
      />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ codeBlockRTL() {
	<div id="example" dir="rtl" class="w-full max-w-xl p-6">
		<p class="mb-2 text-sm">Run this command:</p>
		@ui.CodeBlock(ui.CodeBlockProps{
			ID:    "code-block-rtl",
			Code:  "mix phx.server",
			Title: "Terminal",
			Icon:  "terminal",
		})
	</div>
}
```

## Kuhusu

HTML pamoja na hook iliyowekwa pamoja (`phx-hook=".CodeBlock"`) kwa vitufe vya kunakili na "Onyesha zaidi", hakuna UI SDK.

```heex
<.code_block id="install" code={@code} language="elixir" title="mix.exs" line_numbers />
```

Msimbo huonyeshwa kama maandishi kila wakati, kamwe si kama HTML, ukiwa na uangaziaji au bila. Rangi hutengenezwa kwenye seva, kwa hiyo hakuna JavaScript ya uangaziaji inayoongezwa: pitisha mistari iliyo tayari kama `lines`, au kazi inayoitengeneza kama `highlight`. Kazi hiyo inapokea msimbo na lugha, na hurudisha mistari, kila moja ikiwa orodha ya `{class, text}`. Maandishi ya kila tokeni pia huonyeshwa kama maandishi tu.

Kitufe cha kunakili hunakili `code`, bila namba wala kichwa. Kisha huonyesha alama ya tiki kwa sekunde mbili, na eneo lililofichwa la `role="status"` husema "Msimbo umenakiliwa" ili kisoma skrini kitangaze. Msimbo ukiwa mpana kuliko kizuizi, husogea upande, na eneo hilo hupokea kitovu.

## Marejeo ya API

### `<.code_block>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | `id` ya kizuizi. Lazima. |
| `code` (Inahitajika) | `string` | `—` | msimbo, kama maandishi ya kawaida. Lazima. |
| `language` | `string` | `nil` | huonyeshwa kando ya kichwa na hupewa `highlight`. |
| `title` | `string` | `nil` | jina la kizuizi, kama jina la faili. `icon` ni aikoni ya Lucide kabla yake. |
| `icon` | `string` | `nil` | A Lucide icon before the title, such as `terminal`. |
| `line_numbers` | `boolean` | `false` | huweka namba kwenye mistari, kuanzia `start_line`. Hazinakiliwi. |
| `start_line` | `integer` | `1` | The number of the first line. |
| `highlight_lines` | `list` | `[]` | mistari ya kuwekea alama, kwa namba inayoonekana: `[2, 6..10]`. |
| `diff` | `boolean` | `false` | husoma `+`, `-` au nafasi mwanzoni mwa kila mstari: umeongezwa, umeondolewa au hakuna. |
| `wrap` | `boolean` | `false` | hukunja mistari mirefu badala ya kusogea upande. |
| `max_lines` | `integer` | `nil` | urefu, kwa mistari. Iliyobaki husogea. Kwa `expandable`, kitufe cha "Onyesha zaidi" huufungua. |
| `expandable` | `boolean` | `false` | With `max_lines`: a "Show more" button instead of scrolling. |
| `streaming` | `boolean` | `false` | maandishi bado yanaingia: kielekezi mwishoni, `aria-busy`, na mwisho hubaki ukionekana. |
| `size` | `"default" \| "sm"` | `"default"` | `sm` kwa paneli ya pembeni. `variant`: `destructive` kwa hitilafu. |
| `variant` | `"default" \| "destructive"` | `"default"` | `destructive` for errors and output that failed. |
| `lines` | `list` | `nil` | mistari iliyo tayari yenye rangi: `[[{class \| nil, text}]]`. |
| `highlight` | `any` | `nil` | `fn code, language -> [[{class \| nil, text}]] end`. Hufanya kazi kwenye seva. |
| `copy` | `boolean` | `true` | huonyesha kitufe cha kunakili. `copy_label`, `copied_text`, `failed_text`, `more_label`, `less_label`: maneno yake. |
| `copy_label` | `string` | `nil` | The copy button's name. Defaults to the translated "Copy code". |
| `copied_text` | `string` | `nil` | Announced after a copy. Defaults to the translated "Code copied". |
| `failed_text` | `string` | `nil` | Announced when the copy fails. Defaults to the translated "Could not copy". |
| `more_label` | `string` | `nil` | The button that opens the block. Defaults to the translated "Show more". |
| `less_label` | `string` | `nil` | The button that closes it again. Defaults to the translated "Show less". |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `actions` |  | vitufe kabla ya kitufe cha kunakili. `footer`: maudhui chini ya msimbo. |
| `footer` |  | Content below the code. |

## Marejeo ya API (Go)

### `ui.CodeBlock`

`CodeBlock(p CodeBlockProps)`

CodeBlock renders escaped code with optional line numbers, diff marks, server-side syntax highlighting, and a copy button.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | `id` ya kizuizi. Lazima. |
| `Code` | `string` | msimbo, kama maandishi ya kawaida. Lazima. |
| `Language` | `string` | huonyeshwa kando ya kichwa na hupewa `highlight`. |
| `Title` | `string` | jina la kizuizi, kama jina la faili. `icon` ni aikoni ya Lucide kabla yake. |
| `Icon` | `string` |  |
| `LineNumbers` | `bool` |  |
| `StartLine` | `int` | The number of the first line. |
| `HighlightLines` | `[]int` | mistari ya kuwekea alama, kwa namba inayoonekana: `[2, 6..10]`. |
| `Diff` | `bool` | husoma `+`, `-` au nafasi mwanzoni mwa kila mstari: umeongezwa, umeondolewa au hakuna. |
| `Wrap` | `bool` | hukunja mistari mirefu badala ya kusogea upande. |
| `MaxLines` | `int` | urefu, kwa mistari. Iliyobaki husogea. Kwa `expandable`, kitufe cha "Onyesha zaidi" huufungua. |
| `Expandable` | `bool` |  |
| `Streaming` | `bool` | maandishi bado yanaingia: kielekezi mwishoni, `aria-busy`, na mwisho hubaki ukionekana. |
| `Size` | `string` | default or sm. |
| `Variant` | `string` | `destructive` for errors and output that failed. |
| `Lines` | `[][]CodeToken` |  |
| `Highlight` | `func(code, language string) [][]CodeToken` |  |
| `HideCopy` | `bool` | HideCopy hides the copy button (shown by default). |
| `CopyLabel` | `string` | The copy button's name. Defaults to the translated "Copy code". |
| `CopiedText` | `string` | Announced after a copy. Defaults to the translated "Code copied". |
| `FailedText` | `string` | Announced when the copy fails. Defaults to the translated "Could not copy". |
| `MoreLabel` | `string` | The button that opens the block. Defaults to the translated "Show more". |
| `LessLabel` | `string` | The button that closes it again. Defaults to the translated "Show less". |
| `Actions` | `templ.Component` |  |
| `Footer` | `templ.Component` | Content below the code. |
| `Class` | `string` | Klasi za ziada. Zinashinda zake mwenyewe. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.CodeToken`

CodeToken is one escaped piece of text with an optional CSS class.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | Klasi za ziada. Zinashinda zake mwenyewe. |
| `Text` | `string` |  |

## Kibodi

Mtindo: hakuna

Haina vitufe vyake yenyewe. `Tab` hufikia kitufe cha kunakili kisha msimbo (husogea kwa vitufe vya mishale), kisha "Onyesha zaidi"; `Enter` au `Space` hubonyeza kitufe.
