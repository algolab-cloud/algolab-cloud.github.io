# Sidebar Both

Ukurasa wa programu kati ya menyu ya kurasa na mpango wa siku: kalenda na matukio ya siku hiyo.

```elixir
defmodule MyAppWeb.SidebarBothBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SidebarBoth
  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, day: "2026-10-16")}

  @impl true
  def handle_event("day", %{"value" => day}, socket), do: {:noreply, assign(socket, day: day)}

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :page, assigns[:query]["page"] || "plan")

    ~H"""
    <div id={@id} class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_both
        id={"#{@id}-app"}
        brand="Notes"
        brand_icon="file"
        items={items()}
        favourites={favourites()}
        folders={folders()}
        current={@page}
        day={@day}
        events={events(@day)}
        user={user()}
        on_day="day"
        target={@myself}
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
        <article class="max-w-prose space-y-4 text-sm leading-relaxed">
          <h1 class="text-xl font-semibold tracking-tight">
            Plan for October
          </h1>
          <p class="text-muted-foreground">
            Written with the whole team on Monday.
          </p>
          <p>
            The rains are near, so we order umbrellas and boots early this year.
          </p>
          <ul class="list-disc space-y-1 ps-5">
            <li>Count the stock before the 10th.</li>
            <li>Ask three suppliers for a price.</li>
            <li>Paint the front of the shop.</li>
          </ul>
        </article>
      </.sidebar_both>
    </div>
    """
  end

  defp user, do: %{name: "Alex Morgan", email: "alex@example.com"}

  # An example only: a host reads the day's events here.
  defp events("2026-10-16") do
    [
      %{
        time: "09:30",
        title: "Stock count",
        note: "Main store"
      },
      %{time: "12:00", title: "Lunch with a supplier"},
      %{
        time: "15:15",
        title: "Delivery",
        note: "Two boxes of boots"
      }
    ]
  end

  defp events(_day), do: []

  defp items do
    [
      %{id: "today", label: "Today", icon: "house", patch: "?page=today"},
      %{
        id: "inbox",
        label: "Inbox",
        icon: "inbox",
        patch: "?page=inbox",
        count: 4
      },
      %{
        id: "assistant",
        label: "Assistant",
        icon: "sparkles",
        patch: "?page=assistant"
      }
    ]
  end

  defp favourites do
    [
      %{
        id: "plan",
        label: "Plan for October",
        icon: "file",
        patch: "?page=plan"
      },
      %{
        id: "prices",
        label: "Price list",
        icon: "file",
        patch: "?page=prices"
      },
      %{
        id: "contacts",
        label: "Suppliers",
        icon: "contact",
        patch: "?page=contacts"
      }
    ]
  end

  defp folders do
    [
      %{
        id: "team",
        label: "Team",
        icon: "folder",
        children: [
          %{id: "rota", label: "Rota", patch: "?page=rota"},
          %{id: "meetings", label: "Meetings", patch: "?page=meetings"}
        ]
      },
      %{
        id: "shop",
        label: "Main shop",
        icon: "folder",
        children: [
          %{id: "repairs", label: "Repairs", patch: "?page=repairs"},
          %{id: "window", label: "The window", patch: "?page=window"}
        ]
      }
    ]
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add sidebar_both
```

## Mifano

### Siku isiyo na tukio

```elixir
defmodule MyAppWeb.SidebarBothEmpty do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SidebarBoth
  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, day: "2026-10-16")}

  @impl true
  def handle_event("day", %{"value" => day}, socket), do: {:noreply, assign(socket, day: day)}

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :page, assigns[:query]["page"] || "plan")

    ~H"""
    <div id={@id} class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_both
        id={"#{@id}-app"}
        brand="Notes"
        brand_icon="file"
        items={items()}
        favourites={favourites()}
        folders={folders()}
        current={@page}
        day={@day}
        events={[]}
        user={user()}
        on_day="day"
        target={@myself}
        shortcut={false}
        cookie={false}
        planner_cookie={false}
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
        <article class="max-w-prose space-y-4 text-sm leading-relaxed">
          <h1 class="text-xl font-semibold tracking-tight">
            Plan for October
          </h1>
          <p class="text-muted-foreground">
            Written with the whole team on Monday.
          </p>
          <p>
            The rains are near, so we order umbrellas and boots early this year.
          </p>
          <ul class="list-disc space-y-1 ps-5">
            <li>Count the stock before the 10th.</li>
            <li>Ask three suppliers for a price.</li>
            <li>Paint the front of the shop.</li>
          </ul>
        </article>
      </.sidebar_both>
    </div>
    """
  end

  defp user, do: %{name: "Alex Morgan", email: "alex@example.com"}

  defp items do
    [
      %{id: "today", label: "Today", icon: "house", patch: "?page=today"},
      %{
        id: "inbox",
        label: "Inbox",
        icon: "inbox",
        patch: "?page=inbox",
        count: 4
      },
      %{
        id: "assistant",
        label: "Assistant",
        icon: "sparkles",
        patch: "?page=assistant"
      }
    ]
  end

  defp favourites do
    [
      %{
        id: "plan",
        label: "Plan for October",
        icon: "file",
        patch: "?page=plan"
      },
      %{
        id: "prices",
        label: "Price list",
        icon: "file",
        patch: "?page=prices"
      },
      %{
        id: "contacts",
        label: "Suppliers",
        icon: "contact",
        patch: "?page=contacts"
      }
    ]
  end

  defp folders do
    [
      %{
        id: "team",
        label: "Team",
        icon: "folder",
        children: [
          %{id: "rota", label: "Rota", patch: "?page=rota"},
          %{id: "meetings", label: "Meetings", patch: "?page=meetings"}
        ]
      },
      %{
        id: "shop",
        label: "Main shop",
        icon: "folder",
        children: [
          %{id: "repairs", label: "Repairs", patch: "?page=repairs"},
          %{id: "window", label: "The window", patch: "?page=window"}
        ]
      }
    ]
  end
end
```

### Wakati pande zote mbili zinapakia

```elixir
defmodule MyAppWeb.SidebarBothLoading do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SidebarBoth
  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Skeleton

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, day: "2026-10-16")}

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :page, assigns[:query]["page"] || "plan")

    ~H"""
    <div id={@id} class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_both
        id={"#{@id}-app"}
        brand="Notes"
        brand_icon="file"
        items={[]}
        current={@page}
        day={@day}
        events={[]}
        user={user()}
        loading
        breadcrumb={[%{label: "Notes"}]}
        shortcut={false}
        cookie={false}
        planner_cookie={false}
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
        <div aria-hidden="true" class="grid gap-6">
          <.skeleton class="h-7 w-40" />
          <div class="grid gap-6 md:grid-cols-3">
            <.skeleton :for={_ <- 1..3} class="h-16" />
          </div>
          <.skeleton class="h-64" />
        </div>
      </.sidebar_both>
    </div>
    """
  end

  defp user, do: %{name: "Alex Morgan", email: "alex@example.com"}
end
```

## Kuhusu

Sehemu tayari. Fremu ni ya `sidebar_simple`. Upande wa mwanzo kuna viungo vikuu, vipendwa na folda za kurasa; upande wa mwisho menyu ya pili ina `calendar` ndogo na matukio ya siku iliyochaguliwa. Kila moja ina kitufe chake na hali yake, na kwenye simu kila moja ni paneli yake.

Tukio ni `%{time: "09:30", title: "Kuhesabu bidhaa", note: "Duka kuu"}`. `on_day` hutuma siku kama `value`; mfumo wako unabadilisha `day` na `events`.

## Marejeo ya API

### `<.sidebar_both>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | vitambulisho vya sehemu zake vinatokana nayo. Menyu ya pembeni ni `<id>-sidebar`. |
| `items` (Inahitajika) | `list` | `—` | ramani `%{id: …, label: …, icon: …}` zenye `navigate`, `patch` au `href`, na `count` ya hiari. |
| `current` | `any` | `nil` | `id` ya kipengele cha ukurasa unaoonyeshwa. |
| `favourites` | `list` | `[]` | vipengele chini ya kichwa chao. |
| `favourites_title` | `string` | `nil` | chaguo-msingi ni "Vipendwa". |
| `folders` | `list` | `[]` | vipengele vyenye `children`, kama kwenye `sidebar_submenus`. |
| `folders_title` | `string` | `nil` | chaguo-msingi ni "Folda". |
| `day` (Inahitajika) | `any` | `—` | siku iliyochaguliwa: `Date` au `"2026-10-16"`. |
| `on_day` | `any` | `nil` | kama `on_change` ya `calendar`; hutuma `value`. |
| `events` | `list` | `[]` | ramani `%{time: …, title: …}`, na `note` ya hiari. |
| `planner_title` | `string` | `nil` | jina la menyu ya pili. Chaguo-msingi ni "Mpango wa siku". |
| `planner_open` | `boolean` | `true` | menyu ya pili, imefunguliwa au la. |
| `on_planner_open_change` | `any` | `nil` | kama `on_open_change`, kwa menyu ya pili. |
| `planner_cookie` | `any` | `"sidebar_planner_state"` | kuki yake; `false` haihifadhi. |
| `loading` | `boolean` | `false` | vishika-nafasi katika menyu zote mbili. |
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
| `planner_foot` |  | chini ya matukio ya siku, kama kitufe cha kuongeza. `:let` inatoa `%{mobile, suffix}`. |

## Kibodi

Mtindo: hakuna

| Kitufe | Kitendo |
| --- | --- |
| `Ctrl + B`, `⌘ + B` | Inakunja au kufungua menyu ya pembeni; kwenye simu, inafungua au kufunga paneli |
| `Tab` | Inapita kitufe cha menyu, njia ya ukurasa, viungo vya menyu na kitufe cha akaunti |
| `Enter`, `Space` | Kwenye kitufe cha akaunti, inafungua menyu yake |
| `Escape` | Inafunga menyu ya akaunti, au paneli kwenye simu |
