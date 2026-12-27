# Context Menu

Menyu inayofunguka mahali pa kishale kwa kubofya kulia au kubonyeza kwa muda, au kwa kibodi, yenye vipengee vya tiki, vya chaguo moja, menyu ndogo na mikato ya kibodi.

```elixir
defmodule MyAppWeb.ContextMenuBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ContextMenu

  def mount(socket), do: {:ok, assign(socket, tick: 0, chosen: nil, count: 0)}

  def handle_event("choose", %{"value" => value}, socket) do
    {:noreply, assign(socket, chosen: value, count: socket.assigns.count + 1)}
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-4" data-tick={@tick}>
      <.context_menu id="page-menu">
        <.context_menu_trigger
          id="page-menu-area"
          class="flex h-[150px] w-[300px] items-center justify-center rounded-md border border-dashed text-sm"
        >
          Right click here
        </.context_menu_trigger>
        <.context_menu_content class="w-52">
          <.context_menu_item on_select="choose" value="back" inset target={@myself}>
            Back
          </.context_menu_item>
          <.context_menu_item disabled inset>
            Forward
          </.context_menu_item>
          <.context_menu_item on_select="choose" value="reload" inset target={@myself}>
            Reload
          </.context_menu_item>
          <.context_menu_separator />
          <.context_menu_item on_select="choose" value="print" target={@myself}>
            Print
          </.context_menu_item>
        </.context_menu_content>
      </.context_menu>
      <p id="page-menu-chosen" class="text-sm text-muted-foreground" data-count={@count}>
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
mix moja_ui.add context_menu
```

## Matumizi

```heex
<.context_menu id="file-menu">
  <.context_menu_trigger>Bofya kulia hapa</.context_menu_trigger>
  <.context_menu_content>
    <.context_menu_item>Fungua</.context_menu_item>
  </.context_menu_content>
</.context_menu>
```

## Muundo

```text
context_menu
├─ context_menu_trigger
└─ context_menu_content
   ├─ context_menu_item | _checkbox_item | _radio_group
   ├─ context_menu_sub
   ├─ context_menu_label
   └─ context_menu_separator
```

## Ufikikaji

Menyu hii imefichwa hadi iitwe, kwa hiyo toa vitendo hivyo mahali pengine pia.

## Context menu au dropdown menu

`dropdown_menu` ina kitufe kinachoonekana. `context_menu` ni njia ya mkato kwenye kitu.

## Mifano

### Menyu ndogo

Kipengee kinachofungua menyu ya pili.

```elixir
defmodule MyAppWeb.ContextMenuSubmenu do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ContextMenu

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xs p-6">
      <.context_menu id="context-submenu">
        <.context_menu_trigger
          id="context-submenu-area"
          class="flex h-36 w-full items-center justify-center rounded-md border border-dashed text-sm"
        >
          Right click here
        </.context_menu_trigger>
        <.context_menu_content class="w-52">
          <.context_menu_item>Open</.context_menu_item>
          <.context_menu_sub>
            <.context_menu_sub_trigger>Move to</.context_menu_sub_trigger>
            <.context_menu_sub_content class="w-44">
              <.context_menu_item>Inbox</.context_menu_item>
              <.context_menu_item>Archive</.context_menu_item>
            </.context_menu_sub_content>
          </.context_menu_sub>
          <.context_menu_item>Rename</.context_menu_item>
        </.context_menu_content>
      </.context_menu>
    </div>
    """
  end
end
```

### Njia za mkato na kipengee cha kufuta

Njia za mkato zinazoonyeshwa mwishoni mwa vipengee.

```elixir
defmodule MyAppWeb.ContextMenuWithShortcuts do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ContextMenu

  # Shortcut hints are key symbols, the same in every language, so they are
  # not translated.
  def render(assigns) do
    ~H"""
    <div id={@id}>
      <.context_menu id="shortcuts-menu">
        <.context_menu_trigger
          id="shortcuts-menu-area"
          class="flex h-[150px] w-[300px] items-center justify-center rounded-md border border-dashed text-sm"
        >
          Right click here
        </.context_menu_trigger>
        <.context_menu_content class="w-56">
          <.context_menu_group>
            <.context_menu_label>Edit</.context_menu_label>
            <.context_menu_item>
              Cut
              <.context_menu_shortcut>{"⌘X"}</.context_menu_shortcut>
            </.context_menu_item>
            <.context_menu_item>
              Copy
              <.context_menu_shortcut>{"⌘C"}</.context_menu_shortcut>
            </.context_menu_item>
            <.context_menu_item>
              Paste
              <.context_menu_shortcut>{"⌘V"}</.context_menu_shortcut>
            </.context_menu_item>
          </.context_menu_group>
          <.context_menu_separator />
          <.context_menu_item variant="destructive">
            Delete
            <.context_menu_shortcut>{"⌫"}</.context_menu_shortcut>
          </.context_menu_item>
        </.context_menu_content>
      </.context_menu>
    </div>
    """
  end
end
```

### Makundi

Lebo na mistari hugawanya menyu ndefu.

```elixir
defmodule MyAppWeb.ContextMenuGroups do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ContextMenu

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xs p-6">
      <.context_menu id="context-groups">
        <.context_menu_trigger
          id="context-groups-area"
          class="flex h-36 w-full items-center justify-center rounded-md border border-dashed text-sm"
        >
          Right click here
        </.context_menu_trigger>
        <.context_menu_content class="w-52">
          <.context_menu_group>
            <.context_menu_label>File</.context_menu_label>
            <.context_menu_item>New</.context_menu_item>
            <.context_menu_item>Open</.context_menu_item>
          </.context_menu_group>
          <.context_menu_separator />
          <.context_menu_group>
            <.context_menu_label>Edit</.context_menu_label>
            <.context_menu_item>Copy</.context_menu_item>
            <.context_menu_item>Paste</.context_menu_item>
          </.context_menu_group>
        </.context_menu_content>
      </.context_menu>
    </div>
    """
  end
end
```

### Aikoni

Ikoni mwanzoni mwa kila kipengee.

```elixir
defmodule MyAppWeb.ContextMenuIcons do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ContextMenu
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xs p-6">
      <.context_menu id="context-icons">
        <.context_menu_trigger
          id="context-icons-area"
          class="flex h-36 w-full items-center justify-center rounded-md border border-dashed text-sm"
        >
          Right click here
        </.context_menu_trigger>
        <.context_menu_content class="w-52">
          <.context_menu_item><.icon name="copy" />Copy</.context_menu_item>
          <.context_menu_item>
            <.icon name="download" />Download
          </.context_menu_item>
          <.context_menu_item>
            <.icon name="upload" />Upload
          </.context_menu_item>
          <.context_menu_item>
            <.icon name="external-link" />Open in a new tab
          </.context_menu_item>
        </.context_menu_content>
      </.context_menu>
    </div>
    """
  end
end
```

### Vipengee vya kisanduku cha kuteua, vya redio na menyu ndogo

Vipengee vya kuchagua ambavyo seva inavihifadhi.

```elixir
defmodule MyAppWeb.ContextMenuWithOptions do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ContextMenu
  import MyAppWeb.Components.UI.Button

  def mount(socket),
    do: {:ok, assign(socket, tick: 0, bookmarks: true, urls: false, person: "amina", chosen: nil)}

  def handle_event("toggle", %{"item" => "bookmarks", "checked" => checked}, socket),
    do: {:noreply, assign(socket, :bookmarks, checked)}

  def handle_event("toggle", %{"item" => "urls", "checked" => checked}, socket),
    do: {:noreply, assign(socket, :urls, checked)}

  def handle_event("person", %{"value" => value}, socket),
    do: {:noreply, assign(socket, :person, value)}

  def handle_event("choose", %{"value" => value}, socket),
    do: {:noreply, assign(socket, :chosen, value)}

  # The server changes the state itself: no change event comes back.
  def handle_event("reset", _params, socket),
    do: {:noreply, assign(socket, bookmarks: false, urls: true, person: "juma")}

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-4">
      <.context_menu
        id="options-menu"
        {context_menu_state(checked: %{"bookmarks" => @bookmarks, "urls" => @urls}, values: %{"person" => @person})}
      >
        <.context_menu_trigger
          id="options-menu-area"
          class="flex h-[150px] w-[300px] items-center justify-center rounded-md border border-dashed text-sm"
        >
          Right click here
        </.context_menu_trigger>
        <.context_menu_content class="w-64">
          <.context_menu_sub>
            <.context_menu_sub_trigger inset>
              More Tools
            </.context_menu_sub_trigger>
            <.context_menu_sub_content class="w-48">
              <.context_menu_item on_select="choose" value="save_page" target={@myself}>
                Save Page...
              </.context_menu_item>
              <.context_menu_item on_select="choose" value="shortcut" target={@myself}>
                Create Shortcut...
              </.context_menu_item>
              <.context_menu_separator />
              <.context_menu_item
                variant="destructive"
                on_select="choose"
                value="delete"
                target={@myself}
              >
                Delete
              </.context_menu_item>
            </.context_menu_sub_content>
          </.context_menu_sub>
          <.context_menu_separator />
          <.context_menu_checkbox_item
            value="bookmarks"
            checked={@bookmarks}
            on_change="toggle"
            target={@myself}
          >
            Show Bookmarks
          </.context_menu_checkbox_item>
          <.context_menu_checkbox_item
            value="urls"
            checked={@urls}
            on_change="toggle"
            target={@myself}
          >
            Show Full URLs
          </.context_menu_checkbox_item>
          <.context_menu_separator />
          <.context_menu_label inset>People</.context_menu_label>
          <.context_menu_radio_group
            name="person"
            value={@person}
            on_change="person"
            target={@myself}
          >
            <.context_menu_radio_item value="amina">{"Amina Hassan"}</.context_menu_radio_item>
            <.context_menu_radio_item value="juma">{"Juma Mwita"}</.context_menu_radio_item>
          </.context_menu_radio_group>
        </.context_menu_content>
      </.context_menu>
      <.button
        id="options-reset"
        variant="outline"
        size="sm"
        phx-click="reset"
        phx-target={@myself}
      >
        Reset the options
      </.button>
      <p id="options-menu-state" class="text-sm text-muted-foreground">
        {gettext("Bookmarks: %{bookmarks}, full URLs: %{urls}, person: %{person}",
          bookmarks: to_string(@bookmarks),
          urls: to_string(@urls),
          person: @person
        )}
      </p>
      <p id="options-menu-chosen" class="text-sm text-muted-foreground">
        {if @chosen, do: gettext("Chosen: %{value}", value: @chosen)}
      </p>
    </div>
    """
  end
end
```

### Ya hatari

variant="destructive" inaweka alama kwa kisichoweza kutenduliwa.

```elixir
defmodule MyAppWeb.ContextMenuDestructive do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ContextMenu
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xs p-6">
      <.context_menu id="context-destructive">
        <.context_menu_trigger
          id="context-destructive-area"
          class="flex h-36 w-full items-center justify-center rounded-md border border-dashed text-sm"
        >
          Right click here
        </.context_menu_trigger>
        <.context_menu_content class="w-52">
          <.context_menu_item>Archive</.context_menu_item>
          <.context_menu_separator />
          <.context_menu_item variant="destructive">
            <.icon name="circle-x" />Delete
          </.context_menu_item>
        </.context_menu_content>
      </.context_menu>
    </div>
    """
  end
end
```

### Kulia kwenda kushoto

Menyu inasomwa kutoka kulia.

```elixir
defmodule MyAppWeb.ContextMenuRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ContextMenu

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="w-full max-w-xs p-6">
      <.context_menu id="context-rtl">
        <.context_menu_trigger
          id="context-rtl-area"
          class="flex h-36 w-full items-center justify-center rounded-md border border-dashed text-sm"
        >
          Right click here
        </.context_menu_trigger>
        <.context_menu_content class="w-52">
          <.context_menu_item>Back</.context_menu_item>
          <.context_menu_item>Reload</.context_menu_item>
          <.context_menu_item>Print</.context_menu_item>
        </.context_menu_content>
      </.context_menu>
    </div>
    """
  end
end
```

## Kuhusu

Kimejengwa juu ya menyu ya UI SDK pamoja na kifyatuo chake cha muktadha (`import "moja_ui/context_menu"`, inayopakia moduli ileile ya `menu` kama menyu ya vitendo). Ndani ya menyu hakubadiliki baada ya kupachikwa: ili kubadilisha vipengee vyake kutoka kwa seva, tumia `remount_on` (tazama `context_menu/1`).

```heex
<.context_menu id="page">
  <.context_menu_trigger class="flex h-36 w-72 items-center justify-center rounded-md border border-dashed text-sm">
    Bofya kulia hapa
  </.context_menu_trigger>
  <.context_menu_content class="w-52">
    <.context_menu_item on_select="back">Rudi nyuma</.context_menu_item>
    <.context_menu_item disabled>Songa mbele</.context_menu_item>
    <.context_menu_separator />
    <.context_menu_checkbox_item value="bookmarks" checked on_change="toggle">
      Onyesha alamisho
    </.context_menu_checkbox_item>
  </.context_menu_content>
</.context_menu>
```

Kifyatuo ni eneo lenye kituo cha Tab (`tabindex="0"`), kwa hiyo mtumiaji wa kibodi anaweza kulifikia na kufungua menyu bila kipanya. Menyu hufunguka mahali kilipo kielekezi, au kwenye eneo lenyewe ikifunguliwa kwa kibodi. Weka `disabled` kwenye kifyatuo ili menyu ya kivinjari ibaki.

Kipengee huendesha `on_select` (jina la tukio au `%JS{}`) kupitia `phx-click`, na `value` hutumwa kama `phx-value-value`. Vipengee vya kisanduku cha kuteua, vikundi vya redio na menyu ndogo hutuma kile `MojaUI.Components.DropdownMenuExtras` inachoeleza, pamoja na `id` ya menyu ya muktadha. Hali ya kuteuliwa ambayo seva inabadilisha baadaye husafiri kwenye kifuniko: weka `context_menu_state/1` kwenye `context_menu/1`.

## Marejeo ya API

### `<.context_menu>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | Kitambulisho cha kifuniko. Kipengele cha UI SDK ni `"#{id}-menu"`. |
| `on_open_change` | `any` | `nil` | Jina la tukio au `%JS{}`; hupokea `%{"id" => id, "open" => boolean}`. |
| `target` | `any` | `nil` | `phx-target` kwa `on_open_change`. |
| `remount_on` | `any` | `nil` | Thamani yoyote inayobadilika vipengee vinapobadilika kwenye seva. Thamani mpya hupa kifuniko kitambulisho kipya (`"#{id}-" <> hash`), kwa hiyo LiveView huipachika menyu upya ikiwa na vipengee vipya. Iache `nil` kwa menyu ambayo vipengee vyake havibadiliki. |
| `class` | `any` | `nil` | Madarasa ya ziada ya kifuniko, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine, huwekwa kwenye kifuniko. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  |  |

### `<.context_menu_trigger>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `disabled` | `boolean` | `false` | Huacha menyu ya kivinjari mahali pake kwa eneo hili. |
| `tabindex` | `any` | `"0"` | Kituo cha Tab cha eneo, kinachomwezesha mtumiaji wa kibodi kufungua menyu. Chaguo-msingi ni `"0"`. |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine, huwekwa kwenye `ui-menu-context-trigger`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  |  |

### `<.context_menu_content>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `side_offset` | `integer` | `0` | Nafasi kati ya kielekezi na menyu, kwa px. Chaguo-msingi ni 0. |
| `side` | `"top" \| "right" \| "bottom" \| "left"` | `"bottom"` | upande wa kielekezi ambapo menyu hufunguka: `top`, `right`, `bottom` (kawaida) au `left`. |
| `align` | `"start" \| "center" \| "end"` | `"start"` | jinsi inavyojipanga na kielekezi: `start` (kawaida), `center` au `end`. |
| `align_offset` | `integer` | `0` | huisogeza kando ya ukingo huo, kwa px. |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine, huwekwa kwenye `ui-menu-content`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  |  |

### `<.context_menu_item>`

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

### `<.context_menu_checkbox_item>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `value` (Inahitajika) | `string` | `—` | Jina la kipengee; hutumwa kama `"item"` na ndilo ufunguo katika `context_menu_state/1`. |
| `checked` | `boolean` | `false` | Hali ya kuanzia: kama kipengee kimeteuliwa. |
| `on_change` | `any` | `nil` | Jina la tukio au `%JS{}`; hupokea `%{"id" => id, "item" => value, "checked" => boolean}`. |
| `target` | `any` | `nil` | `phx-target` kwa `on_change`. |
| `disabled` | `boolean` | `false` | Kipengee hakiwezi kuchaguliwa, lakini bado kinapatikana kwa kibodi. |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine, huwekwa kwenye kipengee. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  |  |

### `<.context_menu_radio_group>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `name` (Inahitajika) | `string` | `—` | Jina la kikundi; hutumwa kama `"group"` na ndilo ufunguo katika `context_menu_state/1`. |
| `value` | `string` | `nil` | Hali ya kuanzia: thamani ya kipengee kilichochaguliwa. |
| `on_change` | `any` | `nil` | Jina la tukio au `%JS{}`; hupokea `%{"id" => id, "group" => name, "value" => value}`. |
| `target` | `any` | `nil` | `phx-target` kwa `on_change`. |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine, huwekwa kwenye kikundi. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  |  |

### `<.context_menu_radio_item>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `value` (Inahitajika) | `string` | `—` | Thamani ya kipengee; huhitajika. |
| `disabled` | `boolean` | `false` | Kipengee hakiwezi kuchaguliwa, lakini bado kinapatikana kwa kibodi. |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine, huwekwa kwenye kipengee. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  |  |

### `<.context_menu_label>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `inset` | `boolean` | `false` | Husogeza maandishi ndani, ili yajipange na vipengee vyenye aikoni. |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  |  |

### `<.context_menu_separator>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine. |

### `<.context_menu_shortcut>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  |  |

### `<.context_menu_group>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  |  |

### `<.context_menu_sub>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  |  |

### `<.context_menu_sub_trigger>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `inset` | `boolean` | `false` | Husogeza maandishi ndani, ili yajipange na vipengee vyenye aikoni. |
| `disabled` | `boolean` | `false` | Menyu ndogo haifunguki, lakini kipengee bado kinapatikana kwa kibodi. |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  |  |

### `<.context_menu_sub_content>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `side_offset` | `integer` | `0` | Nafasi kati ya kipengee na menyu ndogo, kwa px. Chaguo-msingi ni 0. |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  |  |

## Kibodi

Mtindo: Menu Button

| Kitufe | Kitendo |
| --- | --- |
| `Shift`+`F10`, `ContextMenu` | Kwenye eneo la kifyatuo lenye kitovu: hufungua menyu na kuweka kitovu kwenye kipengee cha kwanza |
| `ArrowDown`, `ArrowUp` | Huhama kati ya vipengee, na kurudi mwanzo ukifika mwisho |
| `Home`, `End` | Huenda kwenye kipengee cha kwanza au cha mwisho |
| `A`–`Z`, `a`–`z` | Utafutaji kwa kuandika: huenda kwenye kipengee kinachofuata ambacho jina lake linaanza na herufi ulizoandika |
| `Enter`, `Space` | Huendesha kipengee chenye kitovu (kipengee cha kisanduku cha kuteua au cha redio huiacha menyu wazi) |
| `ArrowRight` | Kwenye kipengee cha menyu ndogo: huifungua (`ArrowLeft` kwenye maandishi ya kulia-kwenda-kushoto) |
| `ArrowLeft` | Ndani ya menyu ndogo: huifunga na kurudi kwenye kipengee chake (`ArrowRight` kwenye maandishi ya kulia-kwenda-kushoto) |
| `Escape` | Hufunga menyu ndogo, au menyu, na kurudisha kitovu kwenye eneo la kifyatuo |
| `Tab` | Hufunga menyu na kupeleka kitovu mbele |

Kwa kipanya, kubofya kulia hufungua menyu (kubofya kulia mara ya pili huihamisha). Kwenye skrini ya kugusa, kubonyeza kwa muda mrefu hufanya vivyo hivyo.
