# Sidebar Grouped

Ukurasa wa programu wenye menyu ya pembeni ambayo makundi yake yanafunguka na kufungwa, na idadi.

```elixir
defmodule MyAppWeb.SidebarGroupedBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SidebarGrouped
  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :page, assigns[:query]["page"] || "overview")

    ~H"""
    <div id={@id} class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_grouped
        id={"#{@id}-app"}
        current={@page}
        brand="Workspace"
        brand_note="Main branch"
        user={user()}
        groups={groups()}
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
      </.sidebar_grouped>
    </div>
    """
  end

  defp user, do: %{name: "Alex Morgan", email: "alex@example.com"}

  defp groups do
    [
      %{
        id: "work",
        label: "Work",
        items: [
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
          }
        ]
      },
      %{
        id: "talk",
        label: "Talk",
        items: [
          %{
            id: "calls",
            label: "Calls",
            icon: "phone",
            patch: "?page=calls"
          },
          %{
            id: "messages",
            label: "Messages",
            icon: "mail",
            patch: "?page=messages",
            count: 5
          }
        ]
      },
      %{
        id: "account",
        label: "Account",
        open: false,
        items: [
          %{
            id: "team",
            label: "Team",
            icon: "contact",
            patch: "?page=team"
          },
          %{
            id: "billing",
            label: "Billing",
            icon: "credit-card",
            patch: "?page=billing"
          },
          %{
            id: "settings",
            label: "Settings",
            icon: "settings",
            patch: "?page=settings"
          }
        ]
      }
    ]
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add sidebar_grouped
```

## Mifano

### Idadi kwenye makundi yaliyofungwa

```elixir
defmodule MyAppWeb.SidebarGroupedCounts do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SidebarGrouped
  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :page, assigns[:query]["page"] || "overview")

    ~H"""
    <div id={@id} class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_grouped
        id={"#{@id}-app"}
        current={@page}
        brand="Workspace"
        brand_note="Main branch"
        user={user()}
        groups={groups()}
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
      </.sidebar_grouped>
    </div>
    """
  end

  defp user, do: %{name: "Alex Morgan", email: "alex@example.com"}

  defp groups do
    [
      %{
        id: "work",
        label: "Work",
        items: [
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
          }
        ]
      },
      %{
        id: "talk",
        label: "Talk",
        open: false,
        items: [
          %{
            id: "calls",
            label: "Calls",
            icon: "phone",
            patch: "?page=calls"
          },
          %{
            id: "messages",
            label: "Messages",
            icon: "mail",
            patch: "?page=messages",
            count: 5
          }
        ]
      },
      %{
        id: "account",
        label: "Account",
        open: false,
        items: [
          %{
            id: "team",
            label: "Team",
            icon: "contact",
            patch: "?page=team"
          },
          %{
            id: "billing",
            label: "Billing",
            icon: "credit-card",
            patch: "?page=billing"
          },
          %{
            id: "settings",
            label: "Settings",
            icon: "settings",
            patch: "?page=settings"
          }
        ]
      }
    ]
  end
end
```

### Seva inakumbuka yaliyofunguliwa

```elixir
defmodule MyAppWeb.SidebarGroupedServer do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SidebarGrouped
  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, shut: ["account"])}

  # The id ends in `-group-<group>`, with `-mobile` from the sheet.
  @impl true
  def handle_event("group", %{"id" => id, "open" => open}, socket) do
    [_, group] = String.split(String.replace_suffix(id, "-mobile", ""), "-group-")
    shut = List.delete(socket.assigns.shut, group)
    {:noreply, assign(socket, shut: if(open in [true, "true"], do: shut, else: [group | shut]))}
  end

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :page, assigns[:query]["page"] || "overview")

    ~H"""
    <div id={@id} class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_grouped
        id={"#{@id}-app"}
        current={@page}
        brand="Workspace"
        brand_note="Main branch"
        user={user()}
        groups={groups(@shut)}
        on_group_open_change="group"
        target={@myself}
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
        <p class="text-sm">
          Closed groups:
          <span id={"#{@id}-shut"} class="font-medium tabular-nums">{length(@shut)}</span>
        </p>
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
      </.sidebar_grouped>
    </div>
    """
  end

  defp user, do: %{name: "Alex Morgan", email: "alex@example.com"}

  defp groups(shut) do
    [
      %{
        id: "work",
        open: "work" not in shut,
        label: "Work",
        items: [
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
          }
        ]
      },
      %{
        id: "talk",
        open: "talk" not in shut,
        label: "Talk",
        items: [
          %{
            id: "calls",
            label: "Calls",
            icon: "phone",
            patch: "?page=calls"
          },
          %{
            id: "messages",
            label: "Messages",
            icon: "mail",
            patch: "?page=messages",
            count: 5
          }
        ]
      },
      %{
        id: "account",
        open: "account" not in shut,
        label: "Account",
        items: [
          %{
            id: "team",
            label: "Team",
            icon: "contact",
            patch: "?page=team"
          },
          %{
            id: "billing",
            label: "Billing",
            icon: "credit-card",
            patch: "?page=billing"
          },
          %{
            id: "settings",
            label: "Settings",
            icon: "settings",
            patch: "?page=settings"
          }
        ]
      }
    ]
  end
end
```

## Kuhusu

Sehemu tayari. Ni `sidebar_simple` yenye vipengele katika makundi. Kichwa cha kundi kinalifungua na kulifunga; likiwa limefungwa linaonyesha jumla ya idadi za vipengele vyake. Kundi lenye ukurasa wa sasa linaanza likiwa wazi. Kivinjari kinakumbuka yaliyo wazi; ukitoa `on_group_open_change`, mfumo wako ndio unaokumbuka.

## Marejeo ya API

### `<.sidebar_grouped>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | vitambulisho vya sehemu zake vinatokana nayo. Menyu ya pembeni ni `<id>-sidebar`. |
| `current` | `any` | `nil` | `id` ya kipengele cha ukurasa unaoonyeshwa. |
| `groups` (Inahitajika) | `list` | `—` | ramani `%{id: …, label: …, items: […]}`, na `open` ya hiari. |
| `on_group_open_change` | `any` | `nil` | hutuma `id` na `open` kundi linapobonyezwa. |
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
