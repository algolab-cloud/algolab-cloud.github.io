# Sidebar Simple

Ukurasa wa programu wenye menyu ya pembeni, kichwa chenye njia ya ukurasa na menyu ya akaunti.

```elixir
defmodule MyAppWeb.SidebarSimpleBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SidebarSimple
  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :page, assigns[:query]["page"] || "overview")

    ~H"""
    <div id={@id} class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_simple
        id={"#{@id}-app"}
        current={@page}
        brand="Workspace"
        brand_note="Main branch"
        user={user()}
        items={items()}
        class="h-full min-h-0 [&>main]:overflow-auto"
        sidebar_class="absolute h-full"
      >
        <:account_menu>
          <.dropdown_menu_item patch="?page=settings">
            <.icon name="settings" />Settings
          </.dropdown_menu_item>
          <.dropdown_menu_item>
            <.icon name="log-out" />Sign out
          </.dropdown_menu_item>
        </:account_menu>
        <p class="text-sm text-muted-foreground">The page goes here.</p>
        <dl class="max-w-md divide-y text-sm">
          <div class="flex justify-between gap-4 py-2">
            <dt class="text-muted-foreground">Open orders</dt>
            <dd class="font-medium tabular-nums">12</dd>
          </div>
          <div class="flex justify-between gap-4 py-2">
            <dt class="text-muted-foreground">Unread messages</dt>
            <dd class="font-medium tabular-nums">5</dd>
          </div>
        </dl>
        <div aria-hidden="true" class="grid gap-4 md:grid-cols-3">
          <div :for={_ <- 1..3} class="aspect-video rounded-xl bg-muted/60"></div>
        </div>
        <div aria-hidden="true" class="h-80 rounded-xl bg-muted/60"></div>
      </.sidebar_simple>
    </div>
    """
  end

  defp user, do: %{name: "Alex Morgan", email: "alex@example.com"}

  defp items do
    [
      %{
        id: "overview",
        label: "Overview",
        icon: "layout-dashboard",
        patch: "?page=overview"
      },
      %{
        id: "orders",
        label: "Orders",
        icon: "list-checks",
        patch: "?page=orders",
        count: 3
      },
      %{
        id: "customers",
        label: "Customers",
        icon: "users",
        patch: "?page=customers"
      },
      %{
        id: "messages",
        label: "Messages",
        icon: "mail",
        patch: "?page=messages",
        count: 5
      },
      %{
        id: "reports",
        label: "Reports",
        icon: "scroll-text",
        patch: "?page=reports"
      }
    ]
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add sidebar_simple
```

## Mifano

### Njia na vitufe kwenye kichwa

```elixir
defmodule MyAppWeb.SidebarSimpleHeader do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SidebarSimple
  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Button

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :page, assigns[:query]["page"] || "orders")

    ~H"""
    <div id={@id} class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_simple
        id={"#{@id}-app"}
        current={@page}
        brand="Workspace"
        brand_note="Main branch"
        user={user()}
        items={items()}
        breadcrumb={[
          %{label: "Workspace", patch: "?page=overview"},
          %{label: "Orders", patch: "?page=orders"},
          %{label: "Order 1042"}
        ]}
        shortcut={false}
        cookie={false}
        class="h-full min-h-0 [&>main]:overflow-auto"
        sidebar_class="absolute h-full"
      >
        <:account_menu>
          <.dropdown_menu_item patch="?page=settings">
            <.icon name="settings" />Settings
          </.dropdown_menu_item>
          <.dropdown_menu_item>
            <.icon name="log-out" />Sign out
          </.dropdown_menu_item>
        </:account_menu>
        <:actions>
          <.button size="sm"><.icon name="plus" />New order</.button>
        </:actions>
        <p class="text-sm text-muted-foreground">The page goes here.</p>
        <dl class="max-w-md divide-y text-sm">
          <div class="flex justify-between gap-4 py-2">
            <dt class="text-muted-foreground">Open orders</dt>
            <dd class="font-medium tabular-nums">12</dd>
          </div>
          <div class="flex justify-between gap-4 py-2">
            <dt class="text-muted-foreground">Unread messages</dt>
            <dd class="font-medium tabular-nums">5</dd>
          </div>
        </dl>
      </.sidebar_simple>
    </div>
    """
  end

  defp user, do: %{name: "Alex Morgan", email: "alex@example.com"}

  defp items do
    [
      %{
        id: "orders",
        label: "Orders",
        icon: "list-checks",
        patch: "?page=orders",
        count: 3
      },
      %{
        id: "overview",
        label: "Overview",
        icon: "layout-dashboard",
        patch: "?page=overview"
      },
      %{
        id: "customers",
        label: "Customers",
        icon: "users",
        patch: "?page=customers"
      }
    ]
  end
end
```

### Viungo tu

```elixir
defmodule MyAppWeb.SidebarSimplePlain do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SidebarSimple

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :page, assigns[:query]["page"] || "overview")

    ~H"""
    <div id={@id} class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_simple
        id={"#{@id}-app"}
        current={@page}
        items={items()}
        shortcut={false}
        cookie={false}
        class="h-full min-h-0 [&>main]:overflow-auto"
        sidebar_class="absolute h-full"
      >
        <p class="text-sm text-muted-foreground">The page goes here.</p>
        <dl class="max-w-md divide-y text-sm">
          <div class="flex justify-between gap-4 py-2">
            <dt class="text-muted-foreground">Open orders</dt>
            <dd class="font-medium tabular-nums">12</dd>
          </div>
          <div class="flex justify-between gap-4 py-2">
            <dt class="text-muted-foreground">Unread messages</dt>
            <dd class="font-medium tabular-nums">5</dd>
          </div>
        </dl>
      </.sidebar_simple>
    </div>
    """
  end

  defp items do
    [
      %{
        id: "overview",
        label: "Overview",
        icon: "layout-dashboard",
        patch: "?page=overview"
      },
      %{id: "calls", label: "Calls", icon: "phone", patch: "?page=calls"},
      %{id: "team", label: "Team", icon: "contact", patch: "?page=team"},
      %{
        id: "settings",
        label: "Settings",
        icon: "settings",
        patch: "?page=settings"
      }
    ]
  end
end
```

## Kuhusu

Sehemu tayari. Imeundwa na `sidebar`, `breadcrumb`, `dropdown_menu` na `avatar`. Kuanzia 768 px menyu inakaa kando ya ukurasa; chini ya hapo ni paneli. Mfumo wako unatoa vipengele, cha sasa na aliyeingia, na unajibu viungo.

## Marejeo ya API

### `<.sidebar_simple>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | vitambulisho vya sehemu zake vinatokana nayo. Menyu ya pembeni ni `<id>-sidebar`. |
| `current` | `any` | `nil` | `id` ya kipengele cha ukurasa unaoonyeshwa. |
| `items` (Inahitajika) | `list` | `—` | ramani `%{id: …, label: …, icon: …}` zenye `navigate`, `patch` au `href`, na `count` ya hiari. |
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
| `page_tag` | `"main" \| "div"` | `"main"` | `div` inside a layout that has a `<main>` already: a page may hold only one. |
| `class` | `any` | `nil` | madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | sifa nyingine, huwekwa kwenye kipengele cha juu. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `account_menu` |  | `dropdown_menu_item` za kitufe cha akaunti. |
| `actions` |  | vitufe mwishoni mwa kichwa. |
| `inner_block` (Inahitajika) |  | ukurasa. |

### `<.sidebar_layout>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `collapsible` | `"offcanvas" \| "icon"` | `"offcanvas"` | jinsi inavyojikunja: nje ya ukurasa, au kuwa safu ya aikoni. |
| `variant` | `"sidebar" \| "floating" \| "inset"` | `"sidebar"` | umbo la menyu ya pembeni. |
| `rail` | `boolean` | `false` | ukanda kwenye ukingo wa menyu unaoifungua na kuifunga. |
| `landmark` | `boolean` | `true` | `false` pale menyu inataja `<nav>` yake. |
| `width` | `string` | `nil` | upana wa menyu ya pembeni, kama si 16rem. |
| `id` (Inahitajika) | `string` | `—` | vitambulisho vya sehemu zake vinatokana nayo. Menyu ya pembeni ni `<id>-sidebar`. |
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
| `page_tag` | `"main" \| "div"` | `"main"` | `div` inside a layout that has a `<main>` already: a page may hold only one. |
| `class` | `any` | `nil` | madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | sifa nyingine, huwekwa kwenye kipengele cha juu. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `account_menu` |  | `dropdown_menu_item` za kitufe cha akaunti. |
| `actions` |  | vitufe mwishoni mwa kichwa. |
| `inner_block` (Inahitajika) |  | ukurasa. |
| `beside` |  | kinachokaa baada ya ukurasa, kama menyu ya pili. |
| `head` |  | juu ya menyu ya pembeni, badala ya `brand`. `:let` inatoa `%{mobile, suffix}` ya `sidebar`. |
| `foot` |  | juu ya kitufe cha akaunti, chini. `:let` inatoa `%{mobile, suffix}` ya `sidebar`. |
| `nav` (Inahitajika) |  | menyu. `:let` inatoa `%{mobile, suffix}` ya `sidebar`. |

### `<.sidebar_brand>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `name` (Inahitajika) | `string` | `—` | jina la programu. |
| `note` | `string` | `nil` | mstari mdogo chini ya jina. |
| `icon` | `string` | `"layout-dashboard"` | aikoni kando ya jina. |

### `<.page_path>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `items` (Inahitajika) | `list` | `—` | kama `breadcrumb` ya sehemu. |

### `<.account_menu>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | id ya menyu. |
| `user` (Inahitajika) | `map` | `—` | aliyeingia: `%{name: …, email: …}`. Inaonyesha kitufe cha akaunti. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` |  | `dropdown_menu_item` za menyu. |

### `<.sidebar_nav>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | id ya menyu. |
| `items` (Inahitajika) | `list` | `—` | ramani `%{id: …, label: …, icon: …}` zenye `navigate`, `patch` au `href`, na `count` ya hiari. |
| `current` | `any` | `nil` | `id` ya kipengele cha ukurasa unaoonyeshwa. |
| `sb` (Inahitajika) | `map` | `—` | kile `:let` ya `sidebar` inachotoa. |
| `tooltips` | `boolean` | `false` | jina la kila kipengele kando yake kwenye safu ya aikoni. |
| `grouped` | `boolean` | `false` | iko tayari ndani ya kundi lake. |

## Kibodi

Mtindo: hakuna

| Kitufe | Kitendo |
| --- | --- |
| `Ctrl + B`, `⌘ + B` | Inakunja au kufungua menyu ya pembeni; kwenye simu, inafungua au kufunga paneli |
| `Tab` | Inapita kitufe cha menyu, njia ya ukurasa, viungo vya menyu na kitufe cha akaunti |
| `Enter`, `Space` | Kwenye kitufe cha akaunti, inafungua menyu yake |
| `Escape` | Inafunga menyu ya akaunti, au paneli kwenye simu |
