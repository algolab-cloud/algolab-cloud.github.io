# Dropdown Menu

Menyu ya vitendo inayofunguliwa kwa kitufe, yenye vichwa, makundi, mistari ya kutenganisha, njia za mkato, viungo na vipengee vya kufuta.

```elixir
defmodule MyAppWeb.DropdownMenuBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Button

  def mount(socket), do: {:ok, assign(socket, tick: 0, chosen: nil, count: 0)}

  def handle_event("choose", %{"value" => value}, socket) do
    {:noreply, assign(socket, chosen: value, count: socket.assigns.count + 1)}
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-4" data-tick={@tick}>
      <.dropdown_menu id="basic-menu">
        <.dropdown_menu_trigger>
          <.button variant="outline" id="basic-menu-button">
            Open
            <.icon name="chevron-down" class="size-4 opacity-50" />
          </.button>
        </.dropdown_menu_trigger>
        <.dropdown_menu_content class="w-56">
          <.dropdown_menu_label>My Account</.dropdown_menu_label>
          <.dropdown_menu_separator />
          <.dropdown_menu_item on_select="choose" value="profile" target={@myself}>
            Profile
          </.dropdown_menu_item>
          <.dropdown_menu_item on_select="choose" value="billing" target={@myself}>
            Billing
          </.dropdown_menu_item>
          <.dropdown_menu_item on_select="choose" value="team" target={@myself}>
            Team
          </.dropdown_menu_item>
          <.dropdown_menu_item on_select="choose" value="subscription" target={@myself}>
            Subscription
          </.dropdown_menu_item>
        </.dropdown_menu_content>
      </.dropdown_menu>
      <p id="basic-menu-chosen" class="text-sm text-muted-foreground" data-count={@count}>
        {if @chosen,
          do: gettext("Chosen: %{value}", value: @chosen),
          else: "Nothing chosen yet"}
      </p>
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add dropdown_menu
```

## Matumizi

```heex
<.dropdown_menu id="actions">
  <.dropdown_menu_trigger>
    <.button variant="outline">Vitendo</.button>
  </.dropdown_menu_trigger>
  <.dropdown_menu_content>
    <.dropdown_menu_item on_select="archive">Hifadhi</.dropdown_menu_item>
  </.dropdown_menu_content>
</.dropdown_menu>
```

Sehemu za visanduku, chaguo moja na menyu ndogo ziko kwenye `dropdown_menu_extras`.

## Muundo

```text
dropdown_menu
├─ dropdown_menu_trigger
└─ dropdown_menu_content
   ├─ dropdown_menu_group
   │  ├─ dropdown_menu_label
   │  └─ dropdown_menu_item
   │     └─ dropdown_menu_shortcut
   └─ dropdown_menu_separator
```

## Ufikikaji

`Enter` inafungua kwenye kipengee cha kwanza, mishale inasogea na `Escape` inarudi kwenye kitufe.

## Dropdown menu au select

Menyu inaendesha vitendo. `select` inashikilia thamani ya fomu.

## Mifano

### Aikoni

Ikoni mwanzoni mwa kila kipengee.

```elixir
defmodule MyAppWeb.DropdownMenuIcons do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex justify-center p-6">
      <.dropdown_menu id="menu-icons">
        <.dropdown_menu_trigger>
          <.button variant="outline">Account</.button>
        </.dropdown_menu_trigger>
        <.dropdown_menu_content align="start" class="w-52">
          <.dropdown_menu_item>
            <.icon name="user" />Profile
          </.dropdown_menu_item>
          <.dropdown_menu_item>
            <.icon name="credit-card" />Billing
          </.dropdown_menu_item>
          <.dropdown_menu_item>
            <.icon name="settings" />Settings
          </.dropdown_menu_item>
          <.dropdown_menu_separator />
          <.dropdown_menu_item>
            <.icon name="log-out" />Sign out
          </.dropdown_menu_item>
        </.dropdown_menu_content>
      </.dropdown_menu>
    </div>
    """
  end
end
```

### Menyu ndogo

Kipengee kinachofungua menyu ya pili.

```elixir
defmodule MyAppWeb.DropdownMenuSubmenu do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.DropdownMenuExtras

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex justify-center p-6">
      <.dropdown_menu id="menu-submenu">
        <.dropdown_menu_trigger>
          <.button variant="outline">Actions</.button>
        </.dropdown_menu_trigger>
        <.dropdown_menu_content align="start" class="w-52">
          <.dropdown_menu_item>Assign to me</.dropdown_menu_item>
          <.dropdown_menu_sub>
            <.dropdown_menu_sub_trigger>Move to</.dropdown_menu_sub_trigger>
            <.dropdown_menu_sub_content class="w-44">
              <.dropdown_menu_item>Sales</.dropdown_menu_item>
              <.dropdown_menu_item>Support</.dropdown_menu_item>
            </.dropdown_menu_sub_content>
          </.dropdown_menu_sub>
          <.dropdown_menu_separator />
          <.dropdown_menu_item>Archive</.dropdown_menu_item>
        </.dropdown_menu_content>
      </.dropdown_menu>
    </div>
    """
  end
end
```

### Makundi na njia za mkato

Kila kipengee kinaonyesha njia yake ya mkato.

```elixir
defmodule MyAppWeb.DropdownMenuWithShortcuts do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Button

  # Shortcut hints are key symbols, the same in every language, so they are
  # not translated.
  def render(assigns) do
    ~H"""
    <div id={@id}>
      <.dropdown_menu id="shortcuts-menu">
        <.dropdown_menu_trigger>
          <.button variant="outline" id="shortcuts-menu-button">
            Open
            <.icon name="chevron-down" class="size-4 opacity-50" />
          </.button>
        </.dropdown_menu_trigger>
        <.dropdown_menu_content class="w-56">
          <.dropdown_menu_group>
            <.dropdown_menu_label>My Account</.dropdown_menu_label>
            <.dropdown_menu_item>
              Profile
              <.dropdown_menu_shortcut>{"⇧⌘P"}</.dropdown_menu_shortcut>
            </.dropdown_menu_item>
            <.dropdown_menu_item>
              Billing
              <.dropdown_menu_shortcut>{"⌘B"}</.dropdown_menu_shortcut>
            </.dropdown_menu_item>
            <.dropdown_menu_item>
              Settings
              <.dropdown_menu_shortcut>{"⌘S"}</.dropdown_menu_shortcut>
            </.dropdown_menu_item>
            <.dropdown_menu_item>
              Keyboard shortcuts
              <.dropdown_menu_shortcut>{"⌘K"}</.dropdown_menu_shortcut>
            </.dropdown_menu_item>
          </.dropdown_menu_group>
          <.dropdown_menu_separator />
          <.dropdown_menu_group>
            <.dropdown_menu_item>Team</.dropdown_menu_item>
            <.dropdown_menu_item>
              New Team
              <.dropdown_menu_shortcut>{"⌘T"}</.dropdown_menu_shortcut>
            </.dropdown_menu_item>
          </.dropdown_menu_group>
          <.dropdown_menu_separator />
          <.dropdown_menu_item>Support</.dropdown_menu_item>
          <.dropdown_menu_item disabled>API</.dropdown_menu_item>
          <.dropdown_menu_separator />
          <.dropdown_menu_item>
            Log out
            <.dropdown_menu_shortcut>{"⇧⌘Q"}</.dropdown_menu_shortcut>
          </.dropdown_menu_item>
        </.dropdown_menu_content>
      </.dropdown_menu>
    </div>
    """
  end
end
```

### Visanduku

Mambo kadhaa yanayowashwa na kuzimwa, yanayohifadhiwa kwenye seva.

```elixir
defmodule MyAppWeb.DropdownMenuCheckboxes do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.DropdownMenuExtras

  def mount(socket), do: {:ok, assign(socket, tick: 0, shown: ["status"])}

  def handle_event("show", %{"value" => value, "checked" => checked}, socket) do
    shown = List.delete(socket.assigns.shown, value)

    {:noreply,
     assign(socket, :shown, if(checked in [true, "true"], do: [value | shown], else: shown))}
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex justify-center p-6">
      <.dropdown_menu id="menu-checkboxes">
        <.dropdown_menu_trigger>
          <.button variant="outline">View</.button>
        </.dropdown_menu_trigger>
        <.dropdown_menu_content align="start" class="w-52">
          <.dropdown_menu_label>Show</.dropdown_menu_label>
          <.dropdown_menu_separator />
          <.dropdown_menu_checkbox_item
            value="status"
            checked={"status" in @shown}
            on_change="show"
            target={@myself}
          >
            Status bar
          </.dropdown_menu_checkbox_item>
          <.dropdown_menu_checkbox_item
            value="activity"
            checked={"activity" in @shown}
            on_change="show"
            target={@myself}
          >
            Activity
          </.dropdown_menu_checkbox_item>
          <.dropdown_menu_checkbox_item
            value="panel"
            checked={"panel" in @shown}
            on_change="show"
            target={@myself}
          >
            Side panel
          </.dropdown_menu_checkbox_item>
        </.dropdown_menu_content>
      </.dropdown_menu>
    </div>
    """
  end
end
```

### Visanduku vyenye ikoni

Chaguo zilezile kila moja na ikoni.

```elixir
defmodule MyAppWeb.DropdownMenuCheckboxIcons do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.DropdownMenuExtras
  import MyAppWeb.Components.UI.Icon

  def mount(socket), do: {:ok, assign(socket, tick: 0, shown: ["status"])}

  def handle_event("show", %{"value" => value, "checked" => checked}, socket) do
    shown = List.delete(socket.assigns.shown, value)

    {:noreply,
     assign(socket, :shown, if(checked in [true, "true"], do: [value | shown], else: shown))}
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex justify-center p-6">
      <.dropdown_menu id="menu-checkbox-icons">
        <.dropdown_menu_trigger>
          <.button variant="outline">Panels</.button>
        </.dropdown_menu_trigger>
        <.dropdown_menu_content align="start" class="w-52">
          <.dropdown_menu_label>Show</.dropdown_menu_label>
          <.dropdown_menu_separator />
          <.dropdown_menu_checkbox_item
            value="status"
            checked={"status" in @shown}
            on_change="show"
            target={@myself}
          >
            <.icon name="info" />Status bar
          </.dropdown_menu_checkbox_item>
          <.dropdown_menu_checkbox_item
            value="activity"
            checked={"activity" in @shown}
            on_change="show"
            target={@myself}
          >
            <.icon name="phone" />Activity
          </.dropdown_menu_checkbox_item>
          <.dropdown_menu_checkbox_item
            value="panel"
            checked={"panel" in @shown}
            on_change="show"
            target={@myself}
          >
            <.icon name="panel-left" />Side panel
          </.dropdown_menu_checkbox_item>
        </.dropdown_menu_content>
      </.dropdown_menu>
    </div>
    """
  end
end
```

### Kundi la chaguo

Chaguo moja kati ya kadhaa.

```elixir
defmodule MyAppWeb.DropdownMenuRadioGroup do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.DropdownMenuExtras

  def mount(socket), do: {:ok, assign(socket, tick: 0, sort: "newest")}

  def handle_event("sort", %{"value" => value}, socket),
    do: {:noreply, assign(socket, :sort, value)}

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex justify-center p-6">
      <.dropdown_menu id="menu-radio-group">
        <.dropdown_menu_trigger>
          <.button variant="outline">Sort</.button>
        </.dropdown_menu_trigger>
        <.dropdown_menu_content align="start" class="w-52">
          <.dropdown_menu_label>Sort by</.dropdown_menu_label>
          <.dropdown_menu_separator />
          <.dropdown_menu_radio_group name="sort" value={@sort} on_change="sort" target={@myself}>
            <.dropdown_menu_radio_item value="newest">
              Newest first
            </.dropdown_menu_radio_item>
            <.dropdown_menu_radio_item value="oldest">
              Oldest first
            </.dropdown_menu_radio_item>
            <.dropdown_menu_radio_item value="name">
              Name
            </.dropdown_menu_radio_item>
          </.dropdown_menu_radio_group>
        </.dropdown_menu_content>
      </.dropdown_menu>
    </div>
    """
  end
end
```

### Chaguo moja lenye ikoni

Seti ileile kila moja na ikoni.

```elixir
defmodule MyAppWeb.DropdownMenuRadioIcons do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.DropdownMenuExtras
  import MyAppWeb.Components.UI.Icon

  def mount(socket), do: {:ok, assign(socket, tick: 0, sort: "newest")}

  def handle_event("sort", %{"value" => value}, socket),
    do: {:noreply, assign(socket, :sort, value)}

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex justify-center p-6">
      <.dropdown_menu id="menu-radio-icons">
        <.dropdown_menu_trigger>
          <.button variant="outline">Order</.button>
        </.dropdown_menu_trigger>
        <.dropdown_menu_content align="start" class="w-52">
          <.dropdown_menu_label>Sort by</.dropdown_menu_label>
          <.dropdown_menu_separator />
          <.dropdown_menu_radio_group name="sort" value={@sort} on_change="sort" target={@myself}>
            <.dropdown_menu_radio_item value="newest">
              <.icon name="arrow-down" />Newest first
            </.dropdown_menu_radio_item>
            <.dropdown_menu_radio_item value="oldest">
              <.icon name="arrow-up" />Oldest first
            </.dropdown_menu_radio_item>
            <.dropdown_menu_radio_item value="name">
              <.icon name="arrow-up-down" />Name
            </.dropdown_menu_radio_item>
          </.dropdown_menu_radio_group>
        </.dropdown_menu_content>
      </.dropdown_menu>
    </div>
    """
  end
end
```

### Kitufe cha aikoni na kipengee cha kufuta

Kipengee chekundu kwa kisichoweza kutenduliwa.

```elixir
defmodule MyAppWeb.DropdownMenuDestructive do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon

  def mount(socket), do: {:ok, assign(socket, tick: 0, chosen: nil)}

  def handle_event("row_action", %{"value" => value}, socket) do
    {:noreply, assign(socket, :chosen, value)}
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex items-center gap-4">
      <span class="text-sm">Invoice 0042</span>
      <.dropdown_menu id="row-menu">
        <.dropdown_menu_trigger label="More actions" />
        <.dropdown_menu_content align="end">
          <.dropdown_menu_item on_select="row_action" value="duplicate" target={@myself}>
            <.icon name="copy" />
            Duplicate
          </.dropdown_menu_item>
          <.dropdown_menu_item on_select="row_action" value="share" target={@myself}>
            <.icon name="external-link" />
            Share
          </.dropdown_menu_item>
          <.dropdown_menu_separator />
          <.dropdown_menu_item
            variant="destructive"
            on_select="row_action"
            value="delete"
            target={@myself}
          >
            <.icon name="x" />
            Delete
          </.dropdown_menu_item>
        </.dropdown_menu_content>
      </.dropdown_menu>
      <span id="row-menu-chosen" class="text-sm text-muted-foreground">
        {@chosen && gettext("Chosen: %{value}", value: @chosen)}
      </span>
    </div>
    """
  end
end
```

### Viungo

Vipengee vinavyohama ni viungo halisi.

```elixir
defmodule MyAppWeb.DropdownMenuLinks do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Button

  def render(assigns) do
    ~H"""
    <div id={@id}>
      <.dropdown_menu id="links-menu">
        <.dropdown_menu_trigger>
          <.button variant="outline" id="links-menu-button">
            Go to
            <.icon name="chevron-down" class="size-4 opacity-50" />
          </.button>
        </.dropdown_menu_trigger>
        <.dropdown_menu_content>
          <.dropdown_menu_item navigate="/">Home</.dropdown_menu_item>
          <.dropdown_menu_item navigate="/components/icon">
            Icon docs
          </.dropdown_menu_item>
          <.dropdown_menu_separator />
          <.dropdown_menu_item href="/r/registry.json">
            Registry file
          </.dropdown_menu_item>
        </.dropdown_menu_content>
      </.dropdown_menu>
    </div>
    """
  end
end
```

### Kutoka avatar

Menyu ya akaunti nyuma ya herufi za mwanzo za mtu.

```elixir
defmodule MyAppWeb.DropdownMenuAvatar do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Avatar
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex justify-center p-6">
      <.dropdown_menu id="menu-avatar">
        <.dropdown_menu_trigger>
          <.button
            variant="ghost"
            size="icon"
            class="rounded-full"
            label={"AJ · " <> "Open account menu"}
          ><.avatar>
            <.avatar_fallback>{"AJ"}</.avatar_fallback>
          </.avatar></.button>
        </.dropdown_menu_trigger>
        <.dropdown_menu_content align="start" class="w-52">
          <.dropdown_menu_label>{"Amina Juma"}</.dropdown_menu_label>
          <.dropdown_menu_separator />
          <.dropdown_menu_item>
            <.icon name="user" />Profile
          </.dropdown_menu_item>
          <.dropdown_menu_item>
            <.icon name="bell" />Notifications
          </.dropdown_menu_item>
          <.dropdown_menu_separator />
          <.dropdown_menu_item>
            <.icon name="log-out" />Sign out
          </.dropdown_menu_item>
        </.dropdown_menu_content>
      </.dropdown_menu>
    </div>
    """
  end
end
```

### Menyu kamili

Lebo, makundi, ikoni, njia za mkato, menyu ndogo na kipengee cha hatari pamoja.

```elixir
defmodule MyAppWeb.DropdownMenuComplex do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.DropdownMenuExtras
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex justify-center p-6">
      <.dropdown_menu id="menu-complex">
        <.dropdown_menu_trigger>
          <.button variant="outline">Conversation</.button>
        </.dropdown_menu_trigger>
        <.dropdown_menu_content align="start" class="w-56">
          <.dropdown_menu_group>
            <.dropdown_menu_label>This conversation</.dropdown_menu_label>
            <.dropdown_menu_item>
              <.icon name="user" />Assign to me
              <.dropdown_menu_shortcut>{"⌘A"}</.dropdown_menu_shortcut>
            </.dropdown_menu_item>
            <.dropdown_menu_item>
              <.icon name="mail" />Mark as unread
            </.dropdown_menu_item>
            <.dropdown_menu_sub>
              <.dropdown_menu_sub_trigger>
                <.icon name="users" />Hand to a team
              </.dropdown_menu_sub_trigger>
              <.dropdown_menu_sub_content class="w-40">
                <.dropdown_menu_item>Sales</.dropdown_menu_item>
                <.dropdown_menu_item>Support</.dropdown_menu_item>
              </.dropdown_menu_sub_content>
            </.dropdown_menu_sub>
          </.dropdown_menu_group>
          <.dropdown_menu_separator />
          <.dropdown_menu_item disabled>
            <.icon name="download" />Export
          </.dropdown_menu_item>
          <.dropdown_menu_item variant="destructive">
            <.icon name="circle-x" />Delete
          </.dropdown_menu_item>
        </.dropdown_menu_content>
      </.dropdown_menu>
    </div>
    """
  end
end
```

### Vipengee kutoka kwa seva

Menyu inapachikwa upya seva ikibadilisha vipengee vyake.

```elixir
defmodule MyAppWeb.DropdownMenuRemount do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Button

  def mount(socket), do: {:ok, assign(socket, tick: 0, projects: [project(1), project(2)])}

  defp project(n), do: gettext("Project %{n}", n: n)

  def handle_event("add", _params, socket) do
    projects = socket.assigns.projects
    {:noreply, assign(socket, :projects, projects ++ [project(length(projects) + 1)])}
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex items-center gap-4">
      <.dropdown_menu id="projects-menu" remount_on={@projects}>
        <.dropdown_menu_trigger>
          <.button variant="outline">
            Projects
            <.icon name="chevron-down" class="size-4 opacity-50" />
          </.button>
        </.dropdown_menu_trigger>
        <.dropdown_menu_content>
          <.dropdown_menu_item :for={project <- @projects} value={project}>
            {project}
          </.dropdown_menu_item>
        </.dropdown_menu_content>
      </.dropdown_menu>
      <.button variant="ghost" id="projects-add" phx-click="add" phx-target={@myself}>
        <.icon name="plus" />
        Add a project
      </.button>
    </div>
    """
  end
end
```

### Kulia kwenda kushoto

Menyu inasomwa kutoka kulia.

```elixir
defmodule MyAppWeb.DropdownMenuRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="flex justify-center p-6">
      <.dropdown_menu id="menu-rtl">
        <.dropdown_menu_trigger>
          <.button variant="outline">Actions</.button>
        </.dropdown_menu_trigger>
        <.dropdown_menu_content align="start" class="w-52">
          <.dropdown_menu_item>
            <.icon name="user" />Profile
          </.dropdown_menu_item>
          <.dropdown_menu_item>
            <.icon name="settings" />Settings
          </.dropdown_menu_item>
        </.dropdown_menu_content>
      </.dropdown_menu>
    </div>
    """
  end
end
```

## Kuhusu

Kimejengwa juu ya menyu ya UI SDK (`import "moja_ui/menu"`). Ndani ya menyu hakubadiliki baada ya kupachikwa: ili kubadilisha vipengee vyake kutoka kwa seva, tumia `remount_on` (tazama `dropdown_menu/1`).

Unganisha sehemu kama katika shadcn/ui:

```heex
<.dropdown_menu id="account">
  <.dropdown_menu_trigger>
    <.button variant="outline">
      Fungua <.icon name="chevron-down" class="size-4 opacity-50" />
    </.button>
  </.dropdown_menu_trigger>
  <.dropdown_menu_content>
    <.dropdown_menu_label>Akaunti yangu</.dropdown_menu_label>
    <.dropdown_menu_item on_select="open" value="profile">Wasifu</.dropdown_menu_item>
    <.dropdown_menu_separator />
    <.dropdown_menu_item variant="destructive" on_select="sign_out">Ondoka</.dropdown_menu_item>
  </.dropdown_menu_content>
</.dropdown_menu>
```

Kifyatuo kinazunguka kitufe chako mwenyewe, kama `asChild` ya shadcn. Kifyatuo kinachofungua orodha huonyesha `chevron-down` ya Lucide (`size-4 opacity-50`) ndani ya kitufe chake. Kisipokuwa na maudhui ndani, kifyatuo huchora kitufe cha aikoni chenye `ellipsis`, na hapo `label` inahitajika.

Kipengee huendesha `on_select` (jina la tukio au `%JS{}`) kupitia `phx-click`, na `value` hutumwa kama `phx-value-value`. Kipengee chenye `navigate`, `patch` au `href` ni kiungo. Vipengee vya kisanduku cha kuteua, vipengee vya redio na menyu ndogo vitakuja baadaye.

## Marejeo ya API

### `<.dropdown_menu>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | Kitambulisho cha kifuniko. Kipengele cha UI SDK ni `"#{id}-menu"`. |
| `open` | `boolean` | `false` | Kama menyu iko wazi. Seva inaweza kuifungua au kuifunga. |
| `on_open_change` | `any` | `nil` | Jina la tukio au `%JS{}`; hupokea `%{"id" => id, "open" => boolean}`. |
| `target` | `any` | `nil` | `phx-target` kwa `on_open_change`. |
| `remount_on` | `any` | `nil` | Thamani yoyote inayobadilika vipengee vinapobadilika kwenye seva. Thamani mpya hupa kifuniko kitambulisho kipya (`"#{id}-" <> hash`), kwa hiyo LiveView huipachika menyu upya ikiwa na vipengee vipya. Iache `nil` kwa menyu ambayo vipengee vyake havibadiliki. |
| `class` | `any` | `nil` | Madarasa ya ziada ya kifuniko, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine, huwekwa kwenye kifuniko. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  |  |

### `<.dropdown_menu_trigger>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `label` | `string` | `nil` | Jina linalosomwa na visoma skrini kwa kitufe cha aikoni kinachochorwa pale ambapo hakuna maudhui ndani. |
| `disabled` | `boolean` | `false` | Huzima kitufe cha aikoni. |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine, huwekwa kwenye `ui-menu-trigger`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` |  |  |

### `<.dropdown_menu_content>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `align` | `"start" \| "center" \| "end"` | `"start"` | Jinsi menyu inavyojipanga na kifyatuo: `start` (ukingo wa mwanzo, chaguo-msingi), `center` au `end`. |
| `side` | `"top" \| "right" \| "bottom" \| "left"` | `"bottom"` | Upande wa kifyatuo ambapo menyu hufunguka: `bottom` (chaguo-msingi), `top`, `right` au `left`. |
| `side_offset` | `integer` | `4` | Nafasi kati ya kifyatuo na menyu, kwa px. Chaguo-msingi ni 4. |
| `align_offset` | `integer` | `0` | huisogeza kando ya ukingo huo, kwa px. |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine, huwekwa kwenye `ui-menu-content`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  |  |

### `<.dropdown_menu_item>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `on_select` | `any` | `nil` | Jina la tukio au `%JS{}`, hutumwa kupitia `phx-click`; hupokea `%{"value" => value}`. |
| `value` | `any` | `nil` | Hutumwa pamoja na `on_select` kama `phx-value-value`. |
| `target` | `any` | `nil` | `phx-target` kwa `on_select`. |
| `variant` | `"default" \| "destructive"` | `"default"` | `default`, au `destructive` kwa kitendo cha kufuta. |
| `disabled` | `boolean` | `false` | Kipengee hakiwezi kuchaguliwa, lakini bado kinapatikana kwa kibodi. |
| `inset` | `boolean` | `false` | Husogeza maandishi ndani, ili yajipange na vipengee vyenye aikoni. |
| `navigate` | `string` | `nil` | Kiungo cha LiveView, kama kwenye `Phoenix.Component.link/1`. |
| `patch` | `string` | `nil` | Kiungo cha LiveView kinachobaki kwenye LiveView ileile. |
| `href` | `any` | `nil` | Kiungo cha kawaida. |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine, huwekwa kwenye kipengee au kiungo. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  |  |

### `<.dropdown_menu_label>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `inset` | `boolean` | `false` | Husogeza maandishi ndani, ili yajipange na vipengee vyenye aikoni. |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  |  |

### `<.dropdown_menu_separator>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine. |

### `<.dropdown_menu_shortcut>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  |  |

### `<.dropdown_menu_group>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  |  |

## Kibodi

Mtindo: Menu Button

| Kitufe | Kitendo |
| --- | --- |
| `Enter`, `Space`, `ArrowDown` | Hufungua menyu na kuweka kitovu kwenye kipengee cha kwanza |
| `ArrowUp` | Hufungua menyu na kuweka kitovu kwenye kipengee cha mwisho |
| `ArrowDown`, `ArrowUp` | Huhama kati ya vipengee, na kurudi mwanzo ukifika mwisho |
| `Home`, `End` | Huenda kwenye kipengee cha kwanza au cha mwisho |
| `A`–`Z`, `a`–`z` | Utafutaji kwa kuandika: huenda kwenye kipengee kinachofuata ambacho jina lake linaanza na herufi ulizoandika |
| `Enter`, `Space` | Huendesha kipengee chenye kitovu na kufunga menyu |
| `Escape` | Hufunga menyu na kurudisha kitovu kwenye kitufe |
| `Tab` | Hufunga menyu na kupeleka kitovu mbele |
