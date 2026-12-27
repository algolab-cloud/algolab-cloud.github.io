# Sidebar Files

An app's page with a tree of files in the sidebar, and a list of what changed.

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

## Installation

```bash
mix moja_ui.add sidebar_files
```

## Examples

### A project with no files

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

### While the files load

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

## About

A block. The frame is `sidebar_simple`'s and the files are a `tree` of links,
so arrows, `Home`, `End` and typing a name move in it. Above it stands a
short list of changed files, each with what happened to it.

    <.sidebar_files id="editor" files={@files} current={@path} changes={@changes}
      breadcrumb={@crumbs}>
      …the file…
    </.sidebar_files>

A file is an item of `tree`: `%{value: "lib/shop.ex", label: "shop.ex", patch: …}`, and
a folder has `children`. `icon` is up to you; without it a folder and a file
get their own. Without `breadcrumb` the header shows the path to `current`,
folder by folder.

A change is `%{value: …, label: …, state: "modified", patch: …}`, with
`state` one of `modified`, `added` or `deleted`.

## API Reference

### `<.sidebar_files>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` | Part ids are derived from it. The sidebar is `<id>-sidebar`. |
| `files` (Required) | `list` | `—` | The files and folders, as `items` of `tree`. |
| `current` | `any` | `nil` | The `value` of the file being shown. |
| `expanded` | `list` | `nil` | The open folders, as `open` of `tree`. Defaults to the folders around `current`. |
| `on_expand` | `any` | `nil` | As `on_open_change` of `tree`. |
| `on_load` | `any` | `nil` | As on `tree`, for folders with `lazy: true`. |
| `files_title` | `string` | `nil` | Defaults to "Files". |
| `changes` | `list` | `[]` | `%{value: …, label: …, state: …}` maps with `navigate`, `patch` or `href`. |
| `changes_title` | `string` | `nil` | Defaults to "Changes". |
| `loading` | `boolean` | `false` | Placeholders in place of the files. |
| `brand` | `string` | `nil` | The name at the top of the sidebar. |
| `brand_note` | `string` | `nil` | A small line under `brand`. |
| `brand_icon` | `string` | `"layout-dashboard"` | The icon beside `brand`. |
| `user` | `map` | `nil` | Who is signed in: `%{name: …, email: …}`. Shows the account button. |
| `breadcrumb` | `list` | `nil` | The path in the header: `%{label: …}` maps with `navigate`, `patch` or `href`. The last one is the current page. Defaults to the current item. |
| `open` | `boolean` | `true` | Expanded or collapsed, as on `sidebar`. |
| `on_open_change` | `any` | `nil` | As on `sidebar`. |
| `target` | `any` | `nil` | `phx-target` for the events. |
| `cookie` | `any` | `"sidebar_state"` | As on `sidebar`; `false` keeps none. |
| `shortcut` | `any` | `"b"` | As on `sidebar`; `false` for none. |
| `label` | `string` | `nil` | The navigation's name. Defaults to "Main menu". |
| `sidebar_class` | `any` | `nil` | Merged onto the sidebar's container. |
| `class` | `any` | `nil` | Merged into the classes of the whole block. |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `account_menu` |  | `dropdown_menu_item`s of the account button. |
| `actions` |  | Buttons at the end of the header. |
| `inner_block` (Required) |  | The page. |

## Keyboard

Pattern: none

| Key | Action |
| --- | --- |
| `Ctrl + B`, `⌘ + B` | Collapses or expands the sidebar; on a phone, opens or closes the sheet |
| `Tab` | Moves through the trigger, the breadcrumb, the sidebar's links and the account button |
| `Enter`, `Space` | On the account button, opens its menu |
| `Escape` | Closes the account menu, or the sheet on a phone |
