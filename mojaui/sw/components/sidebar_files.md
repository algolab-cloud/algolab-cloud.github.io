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

## Usakinishaji

```bash
mix moja_ui.add sidebar_files
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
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

## Marejeo ya API (Go)

### `ui.SidebarFiles`

`SidebarFiles(p SidebarFilesProps)`

SidebarFiles renders a page with a file tree and changed-files list in its sidebar.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | vitambulisho vya sehemu zake vinatokana nayo. Menyu ya pembeni ni `<id>-sidebar`. |
| `Files` | `[]TreeItem` | faili na folda, kama `items` za `tree`. |
| `Current` | `string` | `value` ya faili inayoonyeshwa. |
| `Expanded` | `[]string` | folda zilizo wazi, kama `open` ya `tree`. Chaguo-msingi ni folda zinazozunguka `current`. |
| `OnExpand` | `moja.JS` | Kinachofanyika hapo, kama `moja.Post("/save")`. |
| `OnLoad` | `moja.JS` | kama kwenye `tree`, kwa folda zenye `lazy: true`. |
| `FilesTitle` | `string` | chaguo-msingi ni "Faili". |
| `Changes` | `[]SidebarFileChange` |  |
| `ChangesTitle` | `string` | chaguo-msingi ni "Mabadiliko". |
| `Loading` | `bool` | vishika-nafasi mahali pa faili. |
| `Brand` | `string` | jina juu ya menyu ya pembeni. |
| `BrandNote` | `string` | mstari mdogo chini ya `brand`. |
| `BrandIcon` | `string` | aikoni kando ya `brand`. |
| `User` | `*SidebarUser` |  |
| `Breadcrumb` | `[]PagePathItem` |  |
| `Collapsed` | `bool` |  |
| `OnOpenChange` | `moja.JS` | kama kwenye `sidebar`. |
| `Cookie` | `string` |  |
| `NoCookie` | `bool` |  |
| `Shortcut` | `string` |  |
| `NoShortcut` | `bool` |  |
| `Label` | `string` | jina la urambazaji. Chaguo-msingi ni "Menyu kuu". |
| `SidebarClass` | `string` | madarasa ya ziada ya chombo cha menyu ya pembeni. |
| `AccountMenu` | `templ.Component` |  |
| `Actions` | `templ.Component` | vitufe mwishoni mwa kichwa. |
| `Class` | `string` | madarasa ya ziada, yanaunganishwa mwisho. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.TreeItem`

TreeItem is one node in a Tree.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Value` | `string` |  |
| `Label` | `string` |  |
| `Children` | `[]TreeItem` | Children makes this item a branch when non-nil (even if empty). |
| `Lazy` | `bool` | Lazy marks a branch whose children are loaded from the server on first open. |
| `Failed` | `string` | Failed marks a lazy branch whose load failed (e.g. "true" or an attempt number). |
| `Disabled` | `bool` | Kama kimezimwa. |
| `Icon` | `string` | Icon is an optional Lucide icon name. |
| `Href` | `string` | Href or Patch makes the row a link when Choice is "none". |
| `Patch` | `string` |  |

### `ui.SidebarFileChange`

SidebarFileChange is one changed file entry shown above the file tree.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Value` | `string` |  |
| `Label` | `string` |  |
| `State` | `string` | "modified", "added", or "deleted". |
| `Href` | `string` | Kinakoelekeza. |
| `Patch` | `string` |  |

### `ui.SidebarUser`

SidebarUser is the signed-in person shown in the account menu.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Name` | `string` |  |
| `Email` | `string` |  |

### `ui.PagePathItem`

PagePathItem is one level in the header breadcrumb path.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Label` | `string` |  |
| `Href` | `string` | Kinakoelekeza. |
| `Patch` | `string` |  |

## Kibodi

Mtindo: hakuna

| Kitufe | Kitendo |
| --- | --- |
| `Ctrl + B`, `⌘ + B` | Inakunja au kufungua menyu ya pembeni; kwenye simu, inafungua au kufunga paneli |
| `Tab` | Inapita kitufe cha menyu, njia ya ukurasa, viungo vya menyu na kitufe cha akaunti |
| `Enter`, `Space` | Kwenye kitufe cha akaunti, inafungua menyu yake |
| `Escape` | Inafunga menyu ya akaunti, au paneli kwenye simu |
