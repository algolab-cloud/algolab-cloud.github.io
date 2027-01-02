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

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"net/url"

	"github.com/algolab-cloud/mojaui/go/ui"
)

func openSidebarFilesBasic() Example { return &sidebarFilesBasic{file: "lib/shop/order.ex"} }

type sidebarFilesBasic struct{ file string }

func (s *sidebarFilesBasic) params(query url.Values) {
	if f := query.Get("file"); f != "" {
		s.file = f
	} else {
		s.file = "lib/shop/order.ex"
	}
}

templ (s *sidebarFilesBasic) view() {
	<div id="example" class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
		@ui.SidebarFiles(ui.SidebarFilesProps{
			ID:           "example-app",
			Files:        sidebarFilesTree(),
			Current:      s.file,
			Changes:      sidebarFilesChanges(),
			Class:        "h-full min-h-0 [&>main]:overflow-auto",
			SidebarClass: "absolute h-full",
		}) {
			@ui.CodeBlock(ui.CodeBlockProps{
				ID:       "example-code",
				Title:    s.file,
				Code:     sidebarFilesText(s.file),
				HideCopy: true,
			})
		}
	</div>
}

func sidebarFilesFile(folder, name string) ui.TreeItem {
	path := name
	if folder != "" {
		path = folder + "/" + name
	}
	return ui.TreeItem{Value: path, Label: name, Patch: "?file=" + path}
}

func sidebarFilesTree() []ui.TreeItem {
	return []ui.TreeItem{
		{
			Value: "lib",
			Label: "lib",
			Children: []ui.TreeItem{
				{
					Value: "lib/shop",
					Label: "shop",
					Children: []ui.TreeItem{
						sidebarFilesFile("lib/shop", "cart.ex"),
						sidebarFilesFile("lib/shop", "order.ex"),
						sidebarFilesFile("lib/shop", "price.ex"),
					},
				},
				sidebarFilesFile("lib", "shop.ex"),
			},
		},
		{
			Value: "test",
			Label: "test",
			Children: []ui.TreeItem{
				sidebarFilesFile("test", "order_test.exs"),
				sidebarFilesFile("test", "price_test.exs"),
			},
		},
		sidebarFilesFile("", "mix.exs"),
		sidebarFilesFile("", "README.md"),
	}
}

func sidebarFilesChanges() []ui.SidebarFileChange {
	return []ui.SidebarFileChange{
		{Value: "lib/shop/order.ex", Label: "order.ex", State: "modified", Patch: "?file=lib/shop/order.ex"},
		{Value: "lib/shop/price.ex", Label: "price.ex", State: "added", Patch: "?file=lib/shop/price.ex"},
		{Value: "lib/shop/tax.ex", Label: "tax.ex", State: "deleted", Patch: "?file=lib/shop.ex"},
	}
}

func sidebarFilesText(file string) string {
	if file == "lib/shop/order.ex" {
		return "defmodule Shop.Order do\n  defstruct [:number, :customer, lines: []]\n\n  def total(order) do\n    order.lines\n    |> Enum.map(&(&1.price * &1.count))\n    |> Enum.sum()\n  end\n\n  def paid?(order, received), do: received >= total(order)\nend\n"
	}
	return "# " + file + "\n"
}
```

## Installation

```bash
mix moja_ui.add sidebar_files
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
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

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ sidebarFilesEmpty() {
	<div id="example" class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
		@ui.SidebarFiles(ui.SidebarFilesProps{
			ID:           "example-app",
			Breadcrumb:   []ui.PagePathItem{{Label: "New project"}},
			NoShortcut:   true,
			NoCookie:     true,
			Class:        "h-full min-h-0 [&>main]:overflow-auto",
			SidebarClass: "absolute h-full",
		}) {
			@ui.Empty(ui.EmptyProps{Class: "m-auto"}) {
				@ui.EmptyHeader(ui.PartProps{}) {
					@ui.EmptyMedia(ui.EmptyMediaProps{Variant: "icon"}) {
						@ui.Icon(ui.IconProps{Name: "folder"})
					}
					@ui.EmptyTitle(ui.PartProps{}) {
						No files yet
					}
					@ui.EmptyDescription(ui.PartProps{}) {
						Add the first one, or bring a folder from your computer.
					}
				}
				@ui.EmptyContent(ui.PartProps{}) {
					@ui.Button(ui.ButtonProps{Size: "sm"}) {
						Add a file
					}
				}
			}
		}
	</div>
}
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

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ sidebarFilesLoading() {
	<div id="example" class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
		@ui.SidebarFiles(ui.SidebarFilesProps{
			ID:           "example-app",
			Breadcrumb:   []ui.PagePathItem{{Label: "Opening the project"}},
			Loading:      true,
			NoShortcut:   true,
			NoCookie:     true,
			Class:        "h-full min-h-0 [&>main]:overflow-auto",
			SidebarClass: "absolute h-full",
		}) {
			<p role="status" class="text-sm text-muted-foreground">
				One moment, please.
			</p>
		}
	</div>
}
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

## API Reference (Go)

### `ui.SidebarFiles`

`SidebarFiles(p SidebarFilesProps)`

SidebarFiles renders a page with a file tree and changed-files list in its sidebar.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | Part ids are derived from it. The sidebar is `<id>-sidebar`. |
| `Files` | `[]TreeItem` |  |
| `Current` | `string` | The `value` of the file being shown. |
| `Expanded` | `[]string` |  |
| `OnExpand` | `moja.JS` | What is done then, such as `moja.Post("/save")`. |
| `OnLoad` | `moja.JS` | What is done then, such as `moja.Post("/save")`. |
| `FilesTitle` | `string` | Defaults to "Files". |
| `Changes` | `[]SidebarFileChange` |  |
| `ChangesTitle` | `string` | Defaults to "Changes". |
| `Loading` | `bool` | Placeholders in place of the files. |
| `Brand` | `string` | The name at the top of the sidebar. |
| `BrandNote` | `string` | A small line under `brand`. |
| `BrandIcon` | `string` | The icon beside `brand`. |
| `User` | `*SidebarUser` |  |
| `Breadcrumb` | `[]PagePathItem` |  |
| `Collapsed` | `bool` |  |
| `OnOpenChange` | `moja.JS` | What is done then, such as `moja.Post("/save")`. |
| `Cookie` | `string` |  |
| `NoCookie` | `bool` |  |
| `Shortcut` | `string` |  |
| `NoShortcut` | `bool` |  |
| `Label` | `string` | The navigation's name. Defaults to "Main menu". |
| `SidebarClass` | `string` | Merged onto the sidebar's container. |
| `AccountMenu` | `templ.Component` |  |
| `Actions` | `templ.Component` | Buttons at the end of the header. |
| `Class` | `string` | Merged into the classes of the whole block. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.TreeItem`

TreeItem is one node in a Tree.

| Field | Type | Description |
| --- | --- | --- |
| `Value` | `string` |  |
| `Label` | `string` |  |
| `Children` | `[]TreeItem` | Children makes this item a branch when non-nil (even if empty). |
| `Lazy` | `bool` | Lazy marks a branch whose children are loaded from the server on first open. |
| `Failed` | `string` | Failed marks a lazy branch whose load failed (e.g. "true" or an attempt number). |
| `Disabled` | `bool` | Whether it is switched off. |
| `Icon` | `string` | Icon is an optional Lucide icon name. |
| `Href` | `string` | Href or Patch makes the row a link when Choice is "none". |
| `Patch` | `string` |  |

### `ui.SidebarFileChange`

SidebarFileChange is one changed file entry shown above the file tree.

| Field | Type | Description |
| --- | --- | --- |
| `Value` | `string` |  |
| `Label` | `string` |  |
| `State` | `string` | "modified", "added", or "deleted". |
| `Href` | `string` | Where it leads. |
| `Patch` | `string` |  |

### `ui.SidebarUser`

SidebarUser is the signed-in person shown in the account menu.

| Field | Type | Description |
| --- | --- | --- |
| `Name` | `string` |  |
| `Email` | `string` |  |

### `ui.PagePathItem`

PagePathItem is one level in the header breadcrumb path.

| Field | Type | Description |
| --- | --- | --- |
| `Label` | `string` |  |
| `Href` | `string` | Where it leads. |
| `Patch` | `string` |  |

## Keyboard

Pattern: none

| Key | Action |
| --- | --- |
| `Ctrl + B`, `⌘ + B` | Collapses or expands the sidebar; on a phone, opens or closes the sheet |
| `Tab` | Moves through the trigger, the breadcrumb, the sidebar's links and the account button |
| `Enter`, `Space` | On the account button, opens its menu |
| `Escape` | Closes the account menu, or the sheet on a phone |
