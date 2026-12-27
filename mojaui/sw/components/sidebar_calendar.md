# Sidebar Calendar

Ukurasa wa programu wenye kalenda na orodha za kutia alama kwenye menyu ya pembeni, ukionyesha siku iliyochaguliwa.

```elixir
defmodule MyAppWeb.SidebarCalendarBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SidebarCalendar
  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, day: ~D[2026-10-16], off: ["birthdays"])}

  @impl true
  def handle_event("day", %{"value" => value}, socket),
    do: {:noreply, assign(socket, day: Date.from_iso8601!(value))}

  def handle_event("toggle", %{"id" => id}, socket) do
    off = socket.assigns.off
    {:noreply, assign(socket, off: if(id in off, do: off -- [id], else: [id | off]))}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_calendar
        id={"#{@id}-app"}
        brand="Workspace"
        brand_note="Main branch"
        user={user()}
        value={@day}
        on_date_change="day"
        target={@myself}
        groups={groups(@off)}
        on_toggle="toggle"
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
        <ul id={"#{@id}-plan"} class="max-w-md divide-y text-sm">
          <li :for={{time, what} <- plan(@day, @off)} class="flex gap-4 py-2">
            <span class="text-muted-foreground tabular-nums">{time}</span>
            <span class="font-medium">{what}</span>
          </li>
        </ul>
        <p :if={plan(@day, @off) == []} class="text-sm text-muted-foreground">
          Nothing on this day.
        </p>
      </.sidebar_calendar>
    </div>
    """
  end

  defp user, do: %{name: "Alex Morgan", email: "alex@example.com"}

  defp groups(off) do
    for {id, label, items} <- [
          {"mine", "My calendars",
           [{"work", "Work"}, {"home", "Family"}]},
          {"other", "Others",
           [
             {"holidays", "Public holidays"},
             {"birthdays", "Birthdays"}
           ]}
        ] do
      %{
        id: id,
        label: label,
        items: for({key, name} <- items, do: %{id: key, label: name, checked: key not in off})
      }
    end
  end

  defp plan(day, off) do
    for {time, what, list} <- [
          {"09:00", "Stock count", "work"},
          {"11:30", "Supplier visit", "work"},
          {"17:00", "School meeting", "home"}
        ],
        day.day != 25,
        list not in off,
        do: {time, what}
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add sidebar_calendar
```

## Mifano

### Kalenda peke yake

```elixir
defmodule MyAppWeb.SidebarCalendarPlain do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SidebarCalendar
  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, day: ~D[2026-10-25], off: [])}

  @impl true
  def handle_event("day", %{"value" => value}, socket),
    do: {:noreply, assign(socket, day: Date.from_iso8601!(value))}

  def handle_event("toggle", %{"id" => id}, socket) do
    off = socket.assigns.off
    {:noreply, assign(socket, off: if(id in off, do: off -- [id], else: [id | off]))}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_calendar
        id={"#{@id}-app"}
        brand="Workspace"
        brand_note="Main branch"
        user={user()}
        value={@day}
        on_date_change="day"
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
        <ul id={"#{@id}-plan"} class="max-w-md divide-y text-sm">
          <li :for={{time, what} <- plan(@day, @off)} class="flex gap-4 py-2">
            <span class="text-muted-foreground tabular-nums">{time}</span>
            <span class="font-medium">{what}</span>
          </li>
        </ul>
        <p :if={plan(@day, @off) == []} class="text-sm text-muted-foreground">
          Nothing on this day.
        </p>
      </.sidebar_calendar>
    </div>
    """
  end

  defp user, do: %{name: "Alex Morgan", email: "alex@example.com"}

  defp plan(day, off) do
    for {time, what, list} <- [
          {"09:00", "Stock count", "work"},
          {"11:30", "Supplier visit", "work"},
          {"17:00", "School meeting", "home"}
        ],
        day.day != 25,
        list not in off,
        do: {time, what}
  end
end
```

### Kitu kingine kwenye menyu ya pembeni

```elixir
defmodule MyAppWeb.SidebarCalendarPanel do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SidebarCalendar
  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Sidebar

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :page, assigns[:query]["page"] || "invoice-1041.pdf")

    ~H"""
    <div id={@id} class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_calendar
        id={"#{@id}-app"}
        brand="Workspace"
        brand_note="Main branch"
        user={user()}
        breadcrumb={[%{label: @page}]}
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
        <:panel>
          <.sidebar_group>
            <.sidebar_group_label>Files</.sidebar_group_label>
            <.sidebar_menu>
              <.sidebar_menu_item :for={name <- ~w(invoice-1041.pdf price-list.csv shop.jpg)}>
                <.sidebar_menu_button
                  patch={"?page=#{name}"}
                  current={@page == name}
                  class="max-md:h-10"
                >
                  <.icon name="scroll-text" />
                  <span>{name}</span>
                </.sidebar_menu_button>
              </.sidebar_menu_item>
            </.sidebar_menu>
          </.sidebar_group>
        </:panel>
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
      </.sidebar_calendar>
    </div>
    """
  end

  defp user, do: %{name: "Alex Morgan", email: "alex@example.com"}
end
```

## Kuhusu

Sehemu tayari. Menyu ya pembeni ina `calendar` na orodha chini yake; kichwa kinataja siku iliyochaguliwa na ukurasa unaionyesha. `:panel` inachukua nafasi ya kalenda na orodha, kwa kitu kingine kama mti wa faili; toa pia `breadcrumb`.

## Marejeo ya API

### `<.sidebar_calendar>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | vitambulisho vya sehemu zake vinatokana nayo. Menyu ya pembeni ni `<id>-sidebar`. |
| `value` | `any` | `nil` | siku iliyochaguliwa: `Date` au `"2026-10-16"`. |
| `month` | `any` | `nil` | kama kwenye `calendar`. |
| `on_date_change` | `any` | `nil` | kama `on_change` ya `calendar`; hutuma `value`. |
| `groups` | `list` | `[]` | ramani `%{id: …, label: …, items: […]}`, na `open` ya hiari. |
| `on_toggle` | `any` | `nil` | hutuma `group` na `id` kitu kinapotiwa alama. |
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
| `panel` |  | badala ya kalenda na orodha. |

## Kibodi

Mtindo: hakuna

| Kitufe | Kitendo |
| --- | --- |
| `Ctrl + B`, `⌘ + B` | Inakunja au kufungua menyu ya pembeni; kwenye simu, inafungua au kufunga paneli |
| `Tab` | Inapita kitufe cha menyu, njia ya ukurasa, viungo vya menyu na kitufe cha akaunti |
| `Enter`, `Space` | Kwenye kitufe cha akaunti, inafungua menyu yake |
| `Escape` | Inafunga menyu ya akaunti, au paneli kwenye simu |
