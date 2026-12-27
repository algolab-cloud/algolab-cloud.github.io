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

## Usakinishaji

```bash
mix moja_ui.add tree code_block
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
