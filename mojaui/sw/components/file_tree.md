# File Tree

Faili ambazo msaidizi alibadilisha, kama folda, na iliyochaguliwa kando yake.

```elixir
defmodule MyAppWeb.FileTreeDemo do
  use MyAppWeb, :live_component

  # The colours in the preview come from this site's own highlighter. For
  # colours in your app, give code_block a `highlight` function.

  import MyAppWeb.Components.UI.CodeBlock
  import MyAppWeb.Components.UI.Tree

  @files %{
    "lib/shop/orders.ex" => """
     defmodule Shop.Orders do
       def total(order) do
    -    Enum.sum_by(order.lines, & &1.price)
    +    Enum.sum_by(order.lines, &(&1.price * &1.count))
       end
     end
    """,
    "lib/shop/stock.ex" => """
     defmodule Shop.Stock do
    -  def low?(item), do: item.count == 0
    +  def low?(item), do: item.count < item.minimum
     end
    """,
    "test/orders_test.exs" => """
    +test "the total counts every line" do
    +  order = %{lines: [%{price: 500, count: 2}]}
    +  assert Shop.Orders.total(order) == 1000
    +end
    """
  }

  @impl true
  def mount(socket), do: {:ok, assign(socket, file: "lib/shop/orders.ex")}

  @impl true
  def handle_event("file", %{"value" => file}, socket) when is_map_key(@files, file),
    do: {:noreply, assign(socket, file: file)}

  # A folder was chosen: the file that shows stays.
  def handle_event("file", _params, socket), do: {:noreply, socket}

  defp items do
    [
      %{
        value: "lib",
        label: "lib",
        icon: "folder",
        children: [
          %{
            value: "lib/shop",
            label: "shop",
            icon: "folder",
            children: [
              %{value: "lib/shop/orders.ex", label: "orders.ex", icon: "file-code"},
              %{value: "lib/shop/stock.ex", label: "stock.ex", icon: "file-code"}
            ]
          }
        ]
      },
      %{
        value: "test",
        label: "test",
        icon: "folder",
        children: [
          %{value: "test/orders_test.exs", label: "orders_test.exs", icon: "file-code"}
        ]
      }
    ]
  end

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :code, String.trim_trailing(@files[assigns.file]))

    ~H"""
    <div id={@id} class="grid w-full max-w-2xl items-start gap-4 sm:grid-cols-[13rem_minmax(0,1fr)]">
      <.tree
        id={"#{@id}-tree"}
        label="Changed files"
        items={items()}
        open={~w(lib lib/shop test)}
        value={@file}
        on_change="file"
        target={@myself}
      />
      <.code_block
        id={"#{@id}-code"}
        title={@file}
        code={@code}
        language="elixir"
        diff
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
	"regexp"
	"strings"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openFileTreeDemo() Example { return &fileTreeDemo{file: "lib/shop/orders.ex"} }

type fileTreeDemo struct {
	file string
}

func (f *fileTreeDemo) handle(e *Event) {
	if e.Name == "file" {
		if v := e.get("value"); fileTreeFiles[v] != "" {
			f.file = v
		}
	}
}

templ (f *fileTreeDemo) view() {
	<div id="example" class="grid w-full max-w-2xl items-start gap-4 sm:grid-cols-[13rem_minmax(0,1fr)]">
		@ui.Tree(ui.TreeProps{
			Control:  ui.Control{ID: "example-tree", Value: f.file},
			Label:    "Changed files",
			Items:    fileTreeItems(),
			Open:     []string{"lib", "lib/shop", "test"},
			OnChange: moja.Post("file"),
		})
		@ui.CodeBlock(ui.CodeBlockProps{
			ID:        "example-code",
			Title:     f.file,
			Code:      fileTreeFiles[f.file],
			Language:  "elixir",
			Diff:      true,
			Highlight: fileTreeHighlightElixir,
		})
	</div>
}

var fileTreeFiles = map[string]string{
	"lib/shop/orders.ex": ` defmodule Shop.Orders do
   def total(order) do
-    Enum.sum_by(order.lines, & &1.price)
+    Enum.sum_by(order.lines, &(&1.price * &1.count))
   end
 end`,
	"lib/shop/stock.ex": ` defmodule Shop.Stock do
-  def low?(item), do: item.count == 0
+  def low?(item), do: item.count < item.minimum
 end`,
	"test/orders_test.exs": `+test "the total counts every line" do
+  order = %{lines: [%{price: 500, count: 2}]}
+  assert Shop.Orders.total(order) == 1000
+end`,
}

var (
	fileTreeElixirWords = map[string]bool{
		"def": true, "defp": true, "defmodule": true, "do": true, "end": true,
		"fn": true, "if": true, "else": true, "case": true, "cond": true,
		"with": true, "for": true, "when": true, "and": true, "or": true,
		"not": true, "in": true, "nil": true, "true": true, "false": true,
	}
	fileTreeElixirSpace  = regexp.MustCompile(`^\s+`)
	fileTreeElixirStr    = regexp.MustCompile(`^"(?:\\.|[^"\\])*"`)
	fileTreeElixirAtom   = regexp.MustCompile(`^:[a-zA-Z_][\w@]*[?!]?`)
	fileTreeElixirModule = regexp.MustCompile(`^[A-Z]\w*(?:\.[A-Z]\w*)*`)
	fileTreeElixirIdent  = regexp.MustCompile(`^[a-z_]\w*[?!]?`)
	fileTreeElixirNum    = regexp.MustCompile(`^\d+(?:_\d+)*(?:\.\d+)?`)
)

func fileTreeHighlightElixir(code, _ string) [][]ui.CodeToken {
	code = strings.ReplaceAll(code, "\r\n", "\n")
	var raw []ui.CodeToken
	for len(code) > 0 {
		var tok ui.CodeToken
		switch {
		case fileTreeElixirSpace.FindString(code) != "":
			tok = ui.CodeToken{Text: fileTreeElixirSpace.FindString(code)}
		case fileTreeElixirStr.FindString(code) != "":
			tok = ui.CodeToken{Class: "hl-s", Text: fileTreeElixirStr.FindString(code)}
		case fileTreeElixirAtom.FindString(code) != "":
			tok = ui.CodeToken{Class: "hl-n", Text: fileTreeElixirAtom.FindString(code)}
		case fileTreeElixirModule.FindString(code) != "":
			tok = ui.CodeToken{Class: "hl-n", Text: fileTreeElixirModule.FindString(code)}
		case fileTreeElixirNum.FindString(code) != "":
			tok = ui.CodeToken{Class: "hl-n", Text: fileTreeElixirNum.FindString(code)}
		case fileTreeElixirIdent.FindString(code) != "":
			word := fileTreeElixirIdent.FindString(code)
			rest := code[len(word):]
			switch {
			case fileTreeElixirWords[word]:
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
				next = append(next, ui.CodeToken{Class: tok.Class, Text: part})
			}
			lines = append(lines, next)
		}
	}
	return lines
}

func fileTreeItems() []ui.TreeItem {
	return []ui.TreeItem{
		{
			Value: "lib",
			Label: "lib",
			Icon:  "folder",
			Children: []ui.TreeItem{
				{
					Value: "lib/shop",
					Label: "shop",
					Icon:  "folder",
					Children: []ui.TreeItem{
						{Value: "lib/shop/orders.ex", Label: "orders.ex", Icon: "file-code"},
						{Value: "lib/shop/stock.ex", Label: "stock.ex", Icon: "file-code"},
					},
				},
			},
		},
		{
			Value: "test",
			Label: "test",
			Icon:  "folder",
			Children: []ui.TreeItem{
				{Value: "test/orders_test.exs", Label: "orders_test.exs", Icon: "file-code"},
			},
		},
	}
}
```

## Usakinishaji

```bash
mix moja_ui.add tree code_block
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

```heex
<div class="grid items-start gap-4 sm:grid-cols-[13rem_minmax(0,1fr)]">
  <.tree id="files" label="Faili zilizobadilika" items={@files} value={@file} on_change="file" />
  <.code_block id="code" title={@file} code={@diff} diff />
</div>
```

Tumia njia nzima kama thamani ya kila faili, na uitafute faili kwa hiyo kwenye seva. Usisome kamwe njia iliyotoka kwenye kivinjari moja kwa moja kwenye diski.

## Muundo

```text
tree
code_block
```

## Ufikikaji

Mti huongozwa kwa vitufe vya mishale na ni kituo kimoja cha `Tab`. Upe `label`.

## Kuhusu

Haya ni mapishi, si kijenzi kipya: nakili msimbo wa mfano. Yametengenezwa kwa `tree` na `code_block`.

## Kibodi

Mtindo: hakuna

Vitufe ni vya vijenzi vilivyotumika.
