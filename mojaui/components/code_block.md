# Code Block

A block of code with a title and buttons, line numbers, marked and changed lines, a button for the rest, text that streams in, and colours made on the server.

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

## Installation

```bash
mix moja_ui.add code_block
```

## Usage

```heex
<.code_block id="install" code="mix deps.get" title="shell" />
```

## Colours

Colours are made on the server. Pass lines that are ready, each a list of `{class, text}` tokens, or a function that makes them:

```heex
<.code_block id="run" code={@code} lines={@coloured_lines} />
<.code_block id="run" code={@code} language="elixir" highlight={&MyApp.Code.highlight/2} />
```

## Changed lines

```heex
<.code_block id="change" code={@diff} diff line_numbers start_line={12} />
```

Each line starts with `+`, `-` or a space. The copy button copies the new version, without the marks.

## Text that streams in

```heex
<.code_block id="answer" code={@text} streaming={@writing} max_lines={12} />
```

Append to `@text` as it arrives. Only the lines that changed are sent to the page.

## Accessibility

The scrolling area takes focus, and a copy is announced to screen readers.

## Examples

### A titled block

Code with a copy button.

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

### Header

A file name above the code.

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

### Line numbers and unsafe text

title names the file and line_numbers counts the lines.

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

### Highlighted on the server

highlight colours the code on the server, with no highlighter in the browser.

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

### Highlighted lines

The lines that matter are marked, and the numbers start where the file does.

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

### Added and removed lines

A plus or a minus at the start of a line marks it. Copy takes the new version.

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

### Buttons in the header

Your own buttons sit before the copy button. This one wraps the long lines.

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

### Wrapping lines

Long lines wrap instead of scrolling sideways.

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

### Maximum height

A long file scrolls inside a fixed height.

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

### Show more

A long file opens to its full height, and stays open when the server sends something.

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

### Text that streams in

The server adds a little every second. The end stays in view while it grows.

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

### Small text

A smaller size for a side panel.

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

### Destructive

Red, for an error or output that failed.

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

### In tabs

One tab for each way of doing the same thing.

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

### In a message

A snippet sent as part of a conversation.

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

### Right to left

The frame follows the page and the code itself stays left to right.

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

## About

Markup plus a colocated hook (`phx-hook=".CodeBlock"`) for the copy
and "Show more" buttons, no UI SDK. The shape is shadcn's code block: a quiet
grey surface without a border, the title and the buttons on one line above
the code.

    <.code_block id="install" code={@code} language="elixir" title="mix.exs" line_numbers />

The code is always escaped. It is rendered as text, never as HTML, with or
without colours. It always runs from left to right, also in a right-to-left
page.

### Colours

Colours come from the server, so no JavaScript highlighter is bundled. Pass
lines that are ready, each a list of `{class, text}` tokens (`class` may be
`nil`), as `lines`:

    <.code_block id="c" code={@code} lines={[[{"text-info", "def"}, {nil, " run"}]]} />

or a function that makes them, as `highlight`; it receives the code and the
language:

    highlight = fn code, "elixir" ->
      for line <- String.split(code, "
") do
        [{nil, line}]
      end
    end

The component escapes every token's text, and puts the class on a `<span>`
(as an attribute value, escaped too), so a highlighter cannot inject markup.
The line count of the result does not have to match the code.

### Lines

- `line_numbers` numbers them, from `start_line`.
- `highlight_lines` marks some, by the number shown: `[2, 6..10]`.
- `diff` reads the first character of each line: `+` added, `-` removed, a
  space neither. The character becomes a mark beside the line. The copy
  button then copies the new version: no marks and no removed lines.
- `wrap` breaks long lines instead of scrolling sideways.
- `max_lines` caps the height; the rest scrolls. With `expandable` a "Show
  more" button opens it instead. It stays open through server updates.

### Text that streams in

While `streaming` is set the block has a caret at its end and `aria-busy`,
and a block with `max_lines` follows the text down, unless the reader has
scrolled up. Append to `code` as the text comes: only the lines that changed
are sent to the page.

The copy button copies `code`, not the numbers or the title. It then
shows a check mark for two seconds, and a visually hidden `role="status"`
region says "Code copied" (or "Could not copy"), in the language of the
page, so a screen reader announces it.

The code scrolls sideways when it is wider than the block. The scrolling
area takes focus, so a keyboard can reach it.

## API Reference

### `<.code_block>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` | The block's id; the hook needs it. |
| `code` (Required) | `string` | `—` | The code, as plain text. |
| `language` | `string` | `nil` | Shown beside the title and given to `highlight`. |
| `title` | `string` | `nil` | A name for the block, such as a file name. |
| `icon` | `string` | `nil` | A Lucide icon before the title, such as `terminal`. |
| `line_numbers` | `boolean` | `false` | Numbers the lines. They are not copied. |
| `start_line` | `integer` | `1` | The number of the first line. |
| `highlight_lines` | `list` | `[]` | The lines to mark, by the number shown: numbers and ranges, `[2, 6..10]`. |
| `diff` | `boolean` | `false` | Reads `+`, `-` or a space at the start of each line as added, removed or neither. |
| `wrap` | `boolean` | `false` | Breaks long lines instead of scrolling sideways. |
| `max_lines` | `integer` | `nil` | The height, in lines. The rest scrolls, or waits behind `expandable`. |
| `expandable` | `boolean` | `false` | With `max_lines`: a "Show more" button instead of scrolling. |
| `streaming` | `boolean` | `false` | The text is still coming in: a caret, `aria-busy`, and the end stays in view. |
| `size` | `"default" \| "sm"` | `"default"` | `sm` for a side panel. |
| `variant` | `"default" \| "destructive"` | `"default"` | `destructive` for errors and output that failed. |
| `lines` | `list` | `nil` | Lines that are already coloured: `[[{class \| nil, text}]]`. Every token is escaped. |
| `highlight` | `any` | `nil` | `fn code, language -> [[{class \| nil, text}]] end`. Run on the server. Every token is escaped. |
| `copy` | `boolean` | `true` | Show the copy button. |
| `copy_label` | `string` | `nil` | The copy button's name. Defaults to the translated "Copy code". |
| `copied_text` | `string` | `nil` | Announced after a copy. Defaults to the translated "Code copied". |
| `failed_text` | `string` | `nil` | Announced when the copy fails. Defaults to the translated "Could not copy". |
| `more_label` | `string` | `nil` | The button that opens the block. Defaults to the translated "Show more". |
| `less_label` | `string` | `nil` | The button that closes it again. Defaults to the translated "Show less". |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `actions` |  | Buttons before the copy button. |
| `footer` |  | Content below the code. |

## Keyboard

Pattern: none

No keys of its own. `Tab` reaches the copy button, then the code (which
