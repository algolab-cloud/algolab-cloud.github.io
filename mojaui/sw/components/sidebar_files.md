# Sidebar Files

Ukurasa wa programu wenye mti wa faili kwenye menyu ya pembeni, na orodha ya zilizobadilika.

```elixir
defmodule MyAppWeb.SidebarFilesBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SidebarFiles
  import MyAppWeb.Components.UI.CodeBlock

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :file, assigns[:query]["file"] || "lib/shop/order.ex")

    ~H"""
    <div id={@id} class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_files
        id={"#{@id}-app"}
        files={files()}
        current={@file}
        changes={changes()}
        class="h-full min-h-0 [&>main]:overflow-auto"
        sidebar_class="absolute h-full"
      >
        <.code_block id={"#{@id}-code"} title={@file} code={text(@file)} copy={false} />
      </.sidebar_files>
    </div>
    """
  end

  defp text("lib/shop/order.ex") do
    """
    defmodule Shop.Order do
      defstruct [:number, :customer, lines: []]

      def total(order) do
        order.lines
        |> Enum.map(&(&1.price * &1.count))
        |> Enum.sum()
      end

      def paid?(order, received), do: received >= total(order)
    end
    """
  end

  # An example only: a host reads the file here.
  defp text(file), do: "# " <> file <> "\n"

  defp changes do
    [
      %{
        value: "lib/shop/order.ex",
        label: "order.ex",
        state: "modified",
        patch: "?file=lib/shop/order.ex"
      },
      %{
        value: "lib/shop/price.ex",
        label: "price.ex",
        state: "added",
        patch: "?file=lib/shop/price.ex"
      },
      %{value: "lib/shop/tax.ex", label: "tax.ex", state: "deleted", patch: "?file=lib/shop.ex"}
    ]
  end

  defp files do
    [
      %{
        value: "lib",
        label: "lib",
        children: [
          %{
            value: "lib/shop",
            label: "shop",
            children: [
              file("lib/shop", "cart.ex"),
              file("lib/shop", "order.ex"),
              file("lib/shop", "price.ex")
            ]
          },
          file("lib", "shop.ex")
        ]
      },
      %{
        value: "test",
        label: "test",
        children: [file("test", "order_test.exs"), file("test", "price_test.exs")]
      },
      file(nil, "mix.exs"),
      file(nil, "README.md")
    ]
  end

  defp file(folder, name) do
    path = Enum.join(List.wrap(folder) ++ [name], "/")
    %{value: path, label: name, patch: "?file=" <> path}
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add sidebar_files
```

## Mifano

### Mradi usio na faili

```elixir
defmodule MyAppWeb.SidebarFilesEmpty do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SidebarFiles
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Empty
  import MyAppWeb.Components.UI.Icon

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_files
        id={"#{@id}-app"}
        files={[]}
        breadcrumb={[%{label: "New project"}]}
        shortcut={false}
        cookie={false}
        class="h-full min-h-0 [&>main]:overflow-auto"
        sidebar_class="absolute h-full"
      >
        <.empty class="m-auto">
          <.empty_header>
            <.empty_media variant="icon"><.icon name="folder" /></.empty_media>
            <.empty_title>No files yet</.empty_title>
            <.empty_description>
              Add the first one, or bring a folder from your computer.
            </.empty_description>
          </.empty_header>
          <.empty_content>
            <.button size="sm">Add a file</.button>
          </.empty_content>
        </.empty>
      </.sidebar_files>
    </div>
    """
  end
end
```

### Wakati faili zinapakia

```elixir
defmodule MyAppWeb.SidebarFilesLoading do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SidebarFiles

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_files
        id={"#{@id}-app"}
        files={[]}
        breadcrumb={[%{label: "Opening the project"}]}
        loading
        shortcut={false}
        cookie={false}
        class="h-full min-h-0 [&>main]:overflow-auto"
        sidebar_class="absolute h-full"
      >
        <p role="status" class="text-sm text-muted-foreground">
          One moment, please.
        </p>
      </.sidebar_files>
    </div>
    """
  end
end
```

## Kuhusu

Sehemu tayari. Fremu ni ya `sidebar_simple` na faili ni `tree` ya viungo, kwa hiyo mishale, `Home`, `End` na kuandika jina vinafanya kazi ndani yake. Juu yake kuna orodha fupi ya faili zilizobadilika, kila moja na kilichoipata.

Faili ni kipengele cha `tree`: `%{value: "lib/shop.ex", label: "shop.ex", patch: …}`, na folda ina `children`. Usipotoa `breadcrumb`, kichwa kinaonyesha njia ya `current`, folda kwa folda.

Badiliko ni `%{value: …, label: …, state: "modified", patch: …}`, na `state` ni `modified`, `added` au `deleted`.

## Marejeo ya API

### `<.sidebar_files>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | vitambulisho vya sehemu zake vinatokana nayo. Menyu ya pembeni ni `<id>-sidebar`. |
| `files` (Inahitajika) | `list` | `—` | faili na folda, kama `items` za `tree`. |
| `current` | `any` | `nil` | `value` ya faili inayoonyeshwa. |
| `expanded` | `list` | `nil` | folda zilizo wazi, kama `open` ya `tree`. Chaguo-msingi ni folda zinazozunguka `current`. |
| `on_expand` | `any` | `nil` | kama `on_open_change` ya `tree`. |
| `on_load` | `any` | `nil` | kama kwenye `tree`, kwa folda zenye `lazy: true`. |
| `files_title` | `string` | `nil` | chaguo-msingi ni "Faili". |
| `changes` | `list` | `[]` | ramani `%{value: …, label: …, state: …}` zenye `navigate`, `patch` au `href`. |
| `changes_title` | `string` | `nil` | chaguo-msingi ni "Mabadiliko". |
| `loading` | `boolean` | `false` | vishika-nafasi mahali pa faili. |
| `brand` | `string` | `nil` | jina juu ya menyu ya pembeni. |
| `brand_note` | `string` | `nil` | mstari mdogo chini ya `brand`. |
| `brand_icon` | `string` | `"layout-dashboard"` | aikoni kando ya `brand`. |
| `user` | `map` | `nil` | aliyeingia: `%{name: …, email: …}`. Inaonyesha kitufe cha akaunti. |
| `breadcrumb` | `list` | `nil` | njia kwenye kichwa: ramani `%{label: …}`; ya mwisho ni ukurasa wa sasa. Chaguo-msingi ni kipengele cha sasa. |
| `open` | `boolean` | `true` | imefunguliwa au imekunjwa, kama kwenye `sidebar`. |
| `on_open_change` | `any` | `nil` | kama kwenye `sidebar`. |
| `target` | `any` | `nil` | `phx-target` ya matukio. |
| `cookie` | `any` | `"sidebar_state"` | kama kwenye `sidebar`; `false` haihifadhi. |
| `shortcut` | `any` | `"b"` | kama kwenye `sidebar`; `false` kwa kutokuwa nayo. |
| `label` | `string` | `nil` | jina la urambazaji. Chaguo-msingi ni "Menyu kuu". |
| `sidebar_class` | `any` | `nil` | madarasa ya ziada ya chombo cha menyu ya pembeni. |
| `class` | `any` | `nil` | madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | sifa nyingine, huwekwa kwenye kipengele cha juu. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `account_menu` |  | `dropdown_menu_item` za kitufe cha akaunti. |
| `actions` |  | vitufe mwishoni mwa kichwa. |
| `inner_block` (Inahitajika) |  | ukurasa. |

## Kibodi

Mtindo: hakuna

| Kitufe | Kitendo |
| --- | --- |
| `Ctrl + B`, `⌘ + B` | Inakunja au kufungua menyu ya pembeni; kwenye simu, inafungua au kufunga paneli |
| `Tab` | Inapita kitufe cha menyu, njia ya ukurasa, viungo vya menyu na kitufe cha akaunti |
| `Enter`, `Space` | Kwenye kitufe cha akaunti, inafungua menyu yake |
| `Escape` | Inafunga menyu ya akaunti, au paneli kwenye simu |
