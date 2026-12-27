# Dropdown Menu Extras

Vipengee vya tiki, vya chaguo moja na menyu ndogo za menyu kunjuzi, na seva inaweza kuweka kilichochaguliwa.

```elixir
defmodule MyAppWeb.DropdownMenuExtrasCheckboxItems do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.DropdownMenuExtras
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Button

  def mount(socket), do: {:ok, assign(socket, tick: 0, last: nil, changes: 0)}

  def handle_event("toggle", %{"item" => item, "checked" => checked}, socket) do
    {:noreply, assign(socket, last: {item, checked}, changes: socket.assigns.changes + 1)}
  end

  defp state_text(true), do: "on"
  defp state_text(false), do: "off"

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-4" data-tick={@tick}>
      <.dropdown_menu id="view-menu">
        <.dropdown_menu_trigger>
          <.button variant="outline" id="view-menu-button">
            Open
            <.icon name="chevron-down" class="size-4 opacity-50" />
          </.button>
        </.dropdown_menu_trigger>
        <.dropdown_menu_content class="w-56">
          <.dropdown_menu_label>Appearance</.dropdown_menu_label>
          <.dropdown_menu_separator />
          <.dropdown_menu_checkbox_item
            value="status_bar"
            checked
            on_change="toggle"
            target={@myself}
          >
            Status Bar
          </.dropdown_menu_checkbox_item>
          <.dropdown_menu_checkbox_item value="activity_bar" disabled>
            Activity Bar
          </.dropdown_menu_checkbox_item>
          <.dropdown_menu_checkbox_item value="panel" on_change="toggle" target={@myself}>
            Panel
          </.dropdown_menu_checkbox_item>
        </.dropdown_menu_content>
      </.dropdown_menu>
      <p id="view-menu-last" class="text-sm text-muted-foreground" data-count={@changes}>
        {if @last,
          do:
            gettext("%{item} is %{state}",
              item: elem(@last, 0),
              state: state_text(elem(@last, 1))
            ),
          else: "Nothing changed yet"}
      </p>
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add dropdown_menu_extras
```

## Matumizi

```heex
<.dropdown_menu id="view">
  <.dropdown_menu_trigger><.button>Mwonekano</.button></.dropdown_menu_trigger>
  <.dropdown_menu_content>
    <.dropdown_menu_checkbox_item value="status" checked={@status} on_change="toggle">Upau wa hali</.dropdown_menu_checkbox_item>
  </.dropdown_menu_content>
</.dropdown_menu>
```

Sehemu hizi huwekwa ndani ya `dropdown_menu_content`.

## Muundo

```text
dropdown_menu_content
├─ dropdown_menu_checkbox_item
├─ dropdown_menu_radio_group
│  └─ dropdown_menu_radio_item
└─ dropdown_menu_sub
   ├─ dropdown_menu_sub_trigger
   └─ dropdown_menu_sub_content
```

## Ufikikaji

Vipengee vinatangaza kama vimewekwa alama.

## Mifano

### Vipengee vya redio

Chaguo moja kati ya seti, linalohifadhiwa kwenye seva.

```elixir
defmodule MyAppWeb.DropdownMenuExtrasRadioGroup do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.DropdownMenuExtras
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Button

  def mount(socket), do: {:ok, assign(socket, tick: 0, position: "bottom", changes: 0)}

  def handle_event("position", %{"group" => "position", "value" => value}, socket) do
    {:noreply, assign(socket, position: value, changes: socket.assigns.changes + 1)}
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-4">
      <.dropdown_menu id="position-menu">
        <.dropdown_menu_trigger>
          <.button variant="outline" id="position-menu-button">
            Open
            <.icon name="chevron-down" class="size-4 opacity-50" />
          </.button>
        </.dropdown_menu_trigger>
        <.dropdown_menu_content class="w-56">
          <.dropdown_menu_label>Panel Position</.dropdown_menu_label>
          <.dropdown_menu_separator />
          <.dropdown_menu_radio_group
            name="position"
            value="bottom"
            on_change="position"
            target={@myself}
          >
            <.dropdown_menu_radio_item value="top">
              Top
            </.dropdown_menu_radio_item>
            <.dropdown_menu_radio_item value="bottom">
              Bottom
            </.dropdown_menu_radio_item>
            <.dropdown_menu_radio_item value="right">
              Right
            </.dropdown_menu_radio_item>
          </.dropdown_menu_radio_group>
        </.dropdown_menu_content>
      </.dropdown_menu>
      <p id="position-menu-chosen" class="text-sm text-muted-foreground" data-count={@changes}>
        {gettext("Position: %{value}", value: @position)}
      </p>
    </div>
    """
  end
end
```

### Menyu ndogo

Menyu ndani ya menyu.

```elixir
defmodule MyAppWeb.DropdownMenuExtrasSubMenu do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.DropdownMenuExtras
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Button

  def mount(socket), do: {:ok, assign(socket, tick: 0, chosen: nil, count: 0)}

  def handle_event("choose", %{"value" => value}, socket) do
    {:noreply, assign(socket, chosen: value, count: socket.assigns.count + 1)}
  end

  # Shortcut hints are key symbols, the same in every language, so they are
  # not translated.
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-4" data-tick={@tick}>
      <.dropdown_menu id="tools-menu">
        <.dropdown_menu_trigger>
          <.button variant="outline" id="tools-menu-button">
            Open
            <.icon name="chevron-down" class="size-4 opacity-50" />
          </.button>
        </.dropdown_menu_trigger>
        <.dropdown_menu_content class="w-56">
          <.dropdown_menu_item on_select="choose" value="new_tab" target={@myself}>
            New Tab
            <.dropdown_menu_shortcut>{"⌘T"}</.dropdown_menu_shortcut>
          </.dropdown_menu_item>
          <.dropdown_menu_item on_select="choose" value="new_window" target={@myself}>
            New Window
            <.dropdown_menu_shortcut>{"⌘N"}</.dropdown_menu_shortcut>
          </.dropdown_menu_item>
          <.dropdown_menu_separator />
          <.dropdown_menu_sub>
            <.dropdown_menu_sub_trigger>
              More Tools
            </.dropdown_menu_sub_trigger>
            <.dropdown_menu_sub_content class="w-52">
              <.dropdown_menu_item on_select="choose" value="save_page" target={@myself}>
                Save Page...
                <.dropdown_menu_shortcut>{"⌘S"}</.dropdown_menu_shortcut>
              </.dropdown_menu_item>
              <.dropdown_menu_item on_select="choose" value="shortcut" target={@myself}>
                Create Shortcut...
              </.dropdown_menu_item>
              <.dropdown_menu_separator />
              <.dropdown_menu_sub>
                <.dropdown_menu_sub_trigger>
                  Developer
                </.dropdown_menu_sub_trigger>
                <.dropdown_menu_sub_content>
                  <.dropdown_menu_item on_select="choose" value="inspect" target={@myself}>
                    Inspect
                  </.dropdown_menu_item>
                  <.dropdown_menu_item on_select="choose" value="console" target={@myself}>
                    Console
                  </.dropdown_menu_item>
                </.dropdown_menu_sub_content>
              </.dropdown_menu_sub>
            </.dropdown_menu_sub_content>
          </.dropdown_menu_sub>
          <.dropdown_menu_separator />
          <.dropdown_menu_item on_select="choose" value="settings" target={@myself}>
            Settings
          </.dropdown_menu_item>
        </.dropdown_menu_content>
      </.dropdown_menu>
      <p id="tools-menu-chosen" class="text-sm text-muted-foreground" data-count={@count}>
        {if @chosen,
          do: gettext("Chosen: %{value}", value: @chosen),
          else: "Nothing chosen yet"}
      </p>
    </div>
    """
  end
end
```

### Hali inayowekwa na seva

Seva inabadilisha alama huku menyu ikitumika.

```elixir
defmodule MyAppWeb.DropdownMenuExtrasServerState do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.DropdownMenuExtras
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Button

  def mount(socket),
    do: {:ok, assign(socket, tick: 0, ruler: false, theme: "system", changes: 0)}

  def handle_event("ruler", %{"checked" => checked}, socket) do
    {:noreply, assign(socket, ruler: checked, changes: socket.assigns.changes + 1)}
  end

  def handle_event("theme", %{"value" => value}, socket) do
    {:noreply, assign(socket, theme: value, changes: socket.assigns.changes + 1)}
  end

  # The server changes the state itself: no change event comes back.
  def handle_event("set", %{"ruler" => ruler, "theme" => theme}, socket) do
    {:noreply, assign(socket, ruler: ruler == "true", theme: theme)}
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-4" data-tick={@tick}>
      <.dropdown_menu
        id="server-menu"
        {dropdown_menu_state(checked: %{"ruler" => @ruler}, values: %{"theme" => @theme})}
      >
        <.dropdown_menu_trigger>
          <.button variant="outline" id="server-menu-button">
            View
            <.icon name="chevron-down" class="size-4 opacity-50" />
          </.button>
        </.dropdown_menu_trigger>
        <.dropdown_menu_content class="w-56">
          <.dropdown_menu_checkbox_item
            value="ruler"
            checked={@ruler}
            on_change="ruler"
            target={@myself}
          >
            Show Ruler
          </.dropdown_menu_checkbox_item>
          <.dropdown_menu_separator />
          <.dropdown_menu_label>Theme</.dropdown_menu_label>
          <.dropdown_menu_radio_group
            name="theme"
            value={@theme}
            on_change="theme"
            target={@myself}
          >
            <.dropdown_menu_radio_item value="light">
              Light
            </.dropdown_menu_radio_item>
            <.dropdown_menu_radio_item value="dark">
              Dark
            </.dropdown_menu_radio_item>
            <.dropdown_menu_radio_item value="system">
              System
            </.dropdown_menu_radio_item>
          </.dropdown_menu_radio_group>
        </.dropdown_menu_content>
      </.dropdown_menu>
      <div class="flex flex-wrap gap-2">
        <.button
          id="server-set-on"
          variant="outline"
          size="sm"
          phx-click="set"
          phx-value-ruler="true"
          phx-value-theme="dark"
          phx-target={@myself}
        >
          Ruler on, theme dark
        </.button>
        <.button
          id="server-set-off"
          variant="outline"
          size="sm"
          phx-click="set"
          phx-value-ruler="false"
          phx-value-theme="light"
          phx-target={@myself}
        >
          Ruler off, theme light
        </.button>
      </div>
      <p id="server-state" class="text-sm text-muted-foreground">
        {gettext("Ruler: %{ruler}, theme: %{theme}",
          ruler: to_string(@ruler),
          theme: @theme
        )}
      </p>
      <p id="server-changes" class="text-sm text-muted-foreground" data-count={@changes}>
        {gettext("Changes made in the menu: %{count}", count: @changes)}
      </p>
    </div>
    """
  end
end
```

## Kuhusu

Kimejengwa juu ya menyu ya UI SDK (`import "moja_ui/menu_extras"`, inayopakia moduli ileile ya `menu` kama menyu ya vitendo na kuongeza vipande viwili vidogo). Sehemu hizi ziko ndani ya kifuniko cha `dropdown_menu/1`. Ni vipengele tofauti ili `dropdown_menu.ex` abaki kama ulivyo. `dropdown_menu_shortcut/1` haijarudiwa hapa: tayari iko kwenye `MojaUI.Components.DropdownMenu`.

```heex
<.dropdown_menu id="view" {dropdown_menu_state(checked: %{"ruler" => @ruler})}>
  <.dropdown_menu_trigger>
    <.button variant="outline">Tazama</.button>
  </.dropdown_menu_trigger>
  <.dropdown_menu_content class="w-56">
    <.dropdown_menu_checkbox_item value="ruler" checked={@ruler} on_change="toggle">
      Onyesha rula
    </.dropdown_menu_checkbox_item>
    <.dropdown_menu_separator />
    <.dropdown_menu_radio_group name="theme" value="system" on_change="theme">
      <.dropdown_menu_radio_item value="light">Mwanga</.dropdown_menu_radio_item>
      <.dropdown_menu_radio_item value="dark">Giza</.dropdown_menu_radio_item>
      <.dropdown_menu_radio_item value="system">Mfumo</.dropdown_menu_radio_item>
    </.dropdown_menu_radio_group>
    <.dropdown_menu_sub>
      <.dropdown_menu_sub_trigger>Zaidi</.dropdown_menu_sub_trigger>
      <.dropdown_menu_sub_content>
        <.dropdown_menu_item>Kipengee</.dropdown_menu_item>
      </.dropdown_menu_sub_content>
    </.dropdown_menu_sub>
  </.dropdown_menu_content>
</.dropdown_menu>
```

### Seva inaona nini

`on_change` huchukua jina la tukio au `%JS{}`, kama kila mahali kwenye MojaUI, na `target` ni `phx-target` yake.

- Kipengee cha kisanduku cha kuteua hutuma `%{"id" => menu_id, "item" => value, "checked" => boolean}`.
- Kikundi cha redio hutuma `%{"id" => menu_id, "group" => name, "value" => value}`.

`id` ni kitambulisho cha `dropdown_menu/1` inayozunguka (au cha menyu ya muktadha au upau wa menyu). Menyu hubaki wazi baada ya chaguo lolote, kama kwenye shadcn/ui.

### Kuweka hali kutoka kwa seva

Ndani ya menyu hakubadiliki baada ya kupachikwa, kwa hiyo hali ya kuteuliwa ambayo seva inabadilisha baadaye husafiri kwenye kifuniko: weka `dropdown_menu_state/1` kwenye `dropdown_menu/1`. Kivinjari huiandika kwenye vipengee kama sifa, ambazo hazitoi tukio, kwa hiyo seva haipati mabadiliko yake yenyewe yakirudi. Bila hiyo, kipengee hubaki na alichochagua mtumiaji mara ya mwisho (`checked` na `value` ni hali ya kuanzia tu).

## Marejeo ya API

### `<.dropdown_menu_checkbox_item>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `value` (Inahitajika) | `string` | `—` | Jina la kipengee; hutumwa kama `"item"` na ndilo ufunguo katika `dropdown_menu_state/1`. |
| `checked` | `boolean` | `false` | Hali ya kuanzia: kama kipengee kimeteuliwa. |
| `on_change` | `any` | `nil` | Jina la tukio au `%JS{}`; hupokea `%{"id" => id, "item" => value, "checked" => boolean}`. |
| `target` | `any` | `nil` | `phx-target` kwa `on_change`. |
| `disabled` | `boolean` | `false` | Kipengee hakiwezi kuchaguliwa, lakini bado kinapatikana kwa kibodi. |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine, huwekwa kwenye kipengee. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  |  |

### `<.dropdown_menu_radio_group>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `name` (Inahitajika) | `string` | `—` | Jina la kikundi; hutumwa kama `"group"` na ndilo ufunguo katika `dropdown_menu_state/1`. |
| `value` | `string` | `nil` | Hali ya kuanzia: thamani ya kipengee kilichochaguliwa. |
| `on_change` | `any` | `nil` | Jina la tukio au `%JS{}`; hupokea `%{"id" => id, "group" => name, "value" => value}`. |
| `target` | `any` | `nil` | `phx-target` kwa `on_change`. |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine, huwekwa kwenye kikundi. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  |  |

### `<.dropdown_menu_radio_item>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `value` (Inahitajika) | `string` | `—` | Thamani ya kipengee; huhitajika. |
| `disabled` | `boolean` | `false` | Kipengee hakiwezi kuchaguliwa, lakini bado kinapatikana kwa kibodi. |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine, huwekwa kwenye kipengee. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  |  |

### `<.dropdown_menu_sub>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  |  |

### `<.dropdown_menu_sub_trigger>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `inset` | `boolean` | `false` | Husogeza maandishi ndani, ili yajipange na vipengee vyenye aikoni. |
| `disabled` | `boolean` | `false` | Menyu ndogo haifunguki, lakini kipengee bado kinapatikana kwa kibodi. |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  |  |

### `<.dropdown_menu_sub_content>`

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
| `ArrowDown`, `ArrowUp` | Huhama kati ya vipengee, na kurudi mwanzo ukifika mwisho |
| `Home`, `End` | Huenda kwenye kipengee cha kwanza au cha mwisho |
| `Enter`, `Space` | Kwenye kipengee cha kisanduku cha kuteua au cha redio: hukiteua au kukichagua na kuiacha menyu wazi |
| `ArrowRight` | Kwenye kipengee cha menyu ndogo: hufungua menyu ndogo na kuweka kitovu kwenye kipengee chake cha kwanza (`ArrowLeft` kwenye maandishi ya kulia-kwenda-kushoto) |
| `ArrowLeft` | Ndani ya menyu ndogo: huifunga na kurudi kwenye kipengee chake (`ArrowRight` kwenye maandishi ya kulia-kwenda-kushoto) |
| `Escape` | Hufunga menyu ndogo, au menyu kutoka ngazi ya juu, na kurudisha kitovu |
| `A`–`Z`, `a`–`z` | Utafutaji kwa kuandika: huenda kwenye kipengee kinachofuata ambacho jina lake linaanza na herufi ulizoandika |
