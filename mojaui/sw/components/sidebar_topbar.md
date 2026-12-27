# Sidebar Topbar

Ukurasa wa programu wenye upau mmoja juu, na menyu ya pembeni na ukurasa chini yake.

```elixir
defmodule MyAppWeb.SidebarTopbarBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SidebarTopbar
  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.DataList
  import MyAppWeb.Components.UI.Stat
  import MyAppWeb.Components.UI.Button

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, q: "")}

  @impl true
  def handle_event("search", %{"q" => q}, socket), do: {:noreply, assign(socket, q: q)}

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :page, assigns[:query]["page"] || "overview")

    ~H"""
    <div id={@id} class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_topbar
        id={"#{@id}-app"}
        brand="Workspace"
        items={found(@q)}
        secondary={secondary()}
        current={@page}
        user={user()}
        search={@q}
        on_search="search"
        target={@myself}
        class="h-full min-h-0 [&>div]:overflow-hidden [&_[data-slot=sidebar-inset]]:overflow-auto"
        sidebar_class="absolute h-[calc(100%-var(--header-height))]!"
      >
        <:account_menu>
          <.dropdown_menu_item patch="?page=settings">
            <.icon name="settings" />Settings
          </.dropdown_menu_item>
          <.dropdown_menu_item>
            <.icon name="log-out" />Sign out
          </.dropdown_menu_item>
        </:account_menu>
        <h1 class="text-xl font-semibold tracking-tight">Overview</h1>
        <.stat_band cols={3}>
          <.stat label="Orders today" value={48} delta="12%" delta_dir="up" />
          <.stat
            label="Waiting"
            value={7}
            delta="3%"
            delta_dir="down"
            delta_good="down"
          />
          <.stat label="Sales" prefix="TZS" value="1,284,000" />
        </.stat_band>
        <section class="space-y-1">
          <div class="flex items-center justify-between gap-4">
            <h2 class="text-sm font-medium">Recent</h2>
            <.button variant="ghost" size="sm" class="max-sm:h-10" patch="?page=orders">See all</.button>
          </div>
          <.data_list id={"#{@id}-recent"} framed={false}>
            <.data_list_item
              class="px-0"
              title="Asha K."
              value="42,000"
              sub="Paid by phone, 10:42"
            />
            <.data_list_item
              class="px-0"
              title="Neema J."
              value="96,000"
              sub="Paid in cash, 10:05"
            />
            <.data_list_item
              class="px-0"
              title="Juma R."
              value="27,000"
              sub="Waiting for payment"
            />
            <.data_list_item
              class="px-0"
              title="Rehema S."
              value="64,500"
              sub="Paid in cash, 09:20"
            />
          </.data_list>
        </section>
      </.sidebar_topbar>
    </div>
    """
  end

  defp user, do: %{name: "Alex Morgan", email: "alex@example.com"}

  defp secondary do
    [
      %{
        id: "support",
        label: "Help",
        icon: "life-buoy",
        patch: "?page=support"
      },
      %{
        id: "feedback",
        label: "Send feedback",
        icon: "send",
        patch: "?page=feedback"
      }
    ]
  end

  # An example only: a host may search everything it has.
  defp found(q) do
    q = String.downcase(q)

    Enum.filter(items(), fn item ->
      Enum.any?([item | item[:children] || []], &String.contains?(String.downcase(&1.label), q))
    end)
  end

  defp items do
    [
      %{
        id: "work",
        label: "Work",
        icon: "layout-dashboard",
        children: [
          %{id: "overview", label: "Overview", patch: "?page=overview"},
          %{id: "orders", label: "Orders", patch: "?page=orders"},
          %{id: "reports", label: "Reports", patch: "?page=reports"}
        ]
      },
      %{
        id: "stock",
        label: "Store room",
        icon: "package",
        children: [
          %{id: "products", label: "Products", patch: "?page=products"},
          %{id: "suppliers", label: "Suppliers", patch: "?page=suppliers"}
        ]
      },
      %{
        id: "messages",
        label: "Messages",
        icon: "mail",
        patch: "?page=messages",
        count: 5
      },
      %{
        id: "setup",
        label: "Settings",
        icon: "settings",
        children: [
          %{id: "general", label: "General", patch: "?page=general"},
          %{id: "members", label: "Members", patch: "?page=members"},
          %{id: "billing", label: "Billing", patch: "?page=billing"}
        ]
      }
    ]
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add sidebar_topbar
```

## Mifano

### Wakati menyu inapakia

```elixir
defmodule MyAppWeb.SidebarTopbarLoading do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SidebarTopbar
  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Skeleton

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :page, assigns[:query]["page"] || "overview")

    ~H"""
    <div id={@id} class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_topbar
        id={"#{@id}-app"}
        brand="Workspace"
        items={[]}
        secondary={secondary()}
        current={@page}
        user={user()}
        loading
        breadcrumb={[%{label: "Overview"}]}
        shortcut={false}
        cookie={false}
        class="h-full min-h-0 [&>div]:overflow-hidden [&_[data-slot=sidebar-inset]]:overflow-auto"
        sidebar_class="absolute h-[calc(100%-var(--header-height))]!"
      >
        <:account_menu>
          <.dropdown_menu_item patch="?page=settings">
            <.icon name="settings" />Settings
          </.dropdown_menu_item>
          <.dropdown_menu_item>
            <.icon name="log-out" />Sign out
          </.dropdown_menu_item>
        </:account_menu>
        <div aria-hidden="true" class="grid gap-6">
          <.skeleton class="h-7 w-40" />
          <div class="grid gap-6 md:grid-cols-3">
            <.skeleton :for={_ <- 1..3} class="h-16" />
          </div>
          <.skeleton class="h-64" />
        </div>
      </.sidebar_topbar>
    </div>
    """
  end

  defp user, do: %{name: "Alex Morgan", email: "alex@example.com"}

  defp secondary do
    [
      %{
        id: "support",
        label: "Help",
        icon: "life-buoy",
        patch: "?page=support"
      },
      %{
        id: "feedback",
        label: "Send feedback",
        icon: "send",
        patch: "?page=feedback"
      }
    ]
  end
end
```

## Kuhusu

Sehemu tayari. Upau unabaki wakati ukurasa unasogea na una kitufe cha menyu ya pembeni, jina la programu, njia, utafutaji na vitufe vyako. Menyu ni ile ya `sidebar_submenus`, na viungo vya `secondary` chini.

Urefu wa upau ni `--header-height` (3.5rem). Kuweka kitu chako chini yake, tumia `top-(--header-height)`.

## Marejeo ya API

### `<.sidebar_topbar>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | vitambulisho vya sehemu zake vinatokana nayo. Menyu ya pembeni ni `<id>-sidebar`. |
| `items` (Inahitajika) | `list` | `—` | kama kwenye `sidebar_submenus`. |
| `current` | `any` | `nil` | `id` ya kipengele cha ukurasa unaoonyeshwa. |
| `secondary` | `list` | `[]` | viungo vidogo vya chini: `%{id: …, label: …, icon: …}` zenye `navigate`, `patch` au `href`. |
| `search` | `string` | `nil` | kinachoandikwa kwenye utafutaji. `nil` inaacha utafutaji. |
| `on_search` | `any` | `nil` | `phx-change` ya utafutaji. Hutuma `q`. |
| `search_label` | `string` | `nil` | jina la utafutaji. Chaguo-msingi ni "Tafuta". |
| `loading` | `boolean` | `false` | vishika-nafasi mahali pa menyu. |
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
