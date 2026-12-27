# Popover

Maudhui kwenye kisanduku kando ya kitufe chake, kinachofunguliwa kwa kubonyeza, na maudhui yanabaki hai kikiwa wazi.

```elixir
defmodule MyAppWeb.PopoverBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Popover
  import MyAppWeb.Components.UI.Input
  import MyAppWeb.Components.UI.Label

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id}>
      <.popover id="popover-basic">
        <.popover_trigger for="popover-basic">
          Open popover
        </.popover_trigger>
        <.popover_content for="popover-basic" class="w-80">
          <div class="grid gap-4">
            <.popover_header>
              <.popover_title for="popover-basic" class="leading-none">
                Dimensions
              </.popover_title>
              <.popover_description for="popover-basic">
                Set the dimensions for the layer.
              </.popover_description>
            </.popover_header>
            <div class="grid gap-2">
              <div :for={{key, label, value} <- fields()} class="grid grid-cols-3 items-center gap-4">
                <.label for={"popover-basic-#{key}"}>{label}</.label>
                <.input
                  id={"popover-basic-#{key}"}
                  name={key}
                  value={value}
                  size="sm"
                  class="col-span-2"
                />
              </div>
            </div>
          </div>
        </.popover_content>
      </.popover>
    </div>
    """
  end

  defp fields do
    [
      {"width", "Width", "100%"},
      {"max-width", "Max. width", "300px"},
      {"height", "Height", "25px"},
      {"max-height", "Max. height", "none"}
    ]
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add popover
```

## Matumizi

Kila sehemu inapokea `for` yenye id ya popover.

```heex
<.popover id="filters">
  <.popover_trigger for="filters">Vichujio</.popover_trigger>
  <.popover_content for="filters">
    <.popover_header>
      <.popover_title for="filters">Vichujio</.popover_title>
      <.popover_description for="filters">Punguza orodha.</.popover_description>
    </.popover_header>
  </.popover_content>
</.popover>
```

## Muundo

```text
popover
├── popover_trigger au popover_anchor
└── popover_content
    ├── popover_header: popover_title, popover_description
    └── popover_close
```

## Popover au dialog

Popover inaacha ukurasa ukitumika na inafungwa ukibonyeza nje. Tumia `dialog/1` mtu anapopaswa kuamua kabla ya kuendelea.

## Mifano

### Pande na mpangilio

Kila upande na mpangilio.

```elixir
defmodule MyAppWeb.PopoverPlacement do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Popover

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid gap-6 py-32">
      <div class="flex flex-wrap items-center justify-center gap-4">
        <.popover :for={{side, label} <- sides()} id={"popover-side-#{side}"}>
          <.popover_trigger for={"popover-side-#{side}"}>{label}</.popover_trigger>
          <.popover_content for={"popover-side-#{side}"} side={side} class="w-48 text-sm">
            <.popover_title for={"popover-side-#{side}"}>{label}</.popover_title>
            <.popover_description for={"popover-side-#{side}"}>
              It opens on this side of the button.
            </.popover_description>
          </.popover_content>
        </.popover>
      </div>
      <div class="flex flex-wrap items-center justify-center gap-4">
        <.popover :for={{align, label} <- aligns()} id={"popover-align-#{align}"}>
          <.popover_trigger for={"popover-align-#{align}"} class="w-40">{label}</.popover_trigger>
          <.popover_content for={"popover-align-#{align}"} align={align} class="text-sm">
            <.popover_title for={"popover-align-#{align}"}>{label}</.popover_title>
            <.popover_description for={"popover-align-#{align}"}>
              It lines up with this edge of the button.
            </.popover_description>
          </.popover_content>
        </.popover>
      </div>
    </div>
    """
  end

  defp sides do
    [
      {"top", "Top"},
      {"right", "Right"},
      {"bottom", "Bottom"},
      {"left", "Left"}
    ]
  end

  defp aligns do
    [
      {"start", "Start"},
      {"center", "Centre"},
      {"end", "End"}
    ]
  end
end
```

### Mpangilio

Panga paneli mwanzoni, katikati au mwishoni mwa kitufe chake.

```elixir
defmodule MyAppWeb.PopoverAlign do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Popover

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center justify-center gap-4 py-24">
      <.popover
        :for={
          {align, label} <- [
            {"start", "Start"},
            {"center", "Centre"},
            {"end", "End"}
          ]
        }
        id={"#{@id}-#{align}"}
      >
        <.popover_trigger for={"#{@id}-#{align}"}>{label}</.popover_trigger>
        <.popover_content for={"#{@id}-#{align}"} align={align} class="w-48 text-sm">
          Lined up with its button.
        </.popover_content>
      </.popover>
    </div>
    """
  end
end
```

### Fomu hai

Fomu ndani ya popover, inayohifadhiwa na seva.

```elixir
defmodule MyAppWeb.PopoverForm do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Popover
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Input

  @impl true
  def mount(socket) do
    {:ok, assign(socket, tick: 0, open: false, saved: nil, params: %{"name" => ""}, errors: %{})}
  end

  @impl true
  def handle_event("open-change", %{"open" => open}, socket) do
    {:noreply, assign(socket, :open, open)}
  end

  def handle_event("validate", %{"label" => params}, socket) do
    # LiveView marks a field nobody has touched yet with `_unused_`, also when it
    # sends the form back after a lost connection. Its error waits.
    errors = Map.reject(validate(params), fn {field, _} -> params["_unused_" <> field] end)
    {:noreply, assign(socket, params: params, errors: errors)}
  end

  def handle_event("save", %{"label" => params}, socket) do
    case validate(params) do
      errors when errors == %{} ->
        {:noreply, assign(socket, open: false, saved: String.trim(params["name"]), errors: %{})}

      errors ->
        {:noreply, assign(socket, params: params, errors: errors)}
    end
  end

  defp validate(params) do
    if String.length(String.trim(params["name"] || "")) < 2,
      do: %{"name" => "A label needs at least 2 characters."},
      else: %{}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-3">
      <.popover id="popover-form" open={@open} on_open_change="open-change" target={@myself}>
        <.popover_trigger for="popover-form">Add a label</.popover_trigger>
        <.popover_content for="popover-form">
          <form
            id="popover-form-form"
            class="grid gap-4"
            phx-change="validate"
            phx-submit="save"
            phx-target={@myself}
          >
            <.popover_header>
              <.popover_title for="popover-form">New label</.popover_title>
              <.popover_description for="popover-form">
                The name is checked as you type.
              </.popover_description>
            </.popover_header>
            <.field
              :let={c}
              id="popover-form-name"
              name="label[name]"
              value={@params["name"]}
              label="Name"
              errors={List.wrap(@errors["name"])}
            >
              <.input {c} autocomplete="off" />
            </.field>
            <p id="popover-form-tick" class="text-xs text-muted-foreground">
              {gettext("Server updates: %{count}", count: @tick)}
            </p>
            <div class="flex justify-end gap-2">
              <.popover_close for="popover-form">
                <.button variant="outline" size="sm">Cancel</.button>
              </.popover_close>
              <.button type="submit" size="sm">Save</.button>
            </div>
          </form>
        </.popover_content>
      </.popover>
      <p id="popover-form-state" class="text-sm text-muted-foreground">
        {if @open,
          do: "The server sees the popover open.",
          else: "The server sees the popover closed."}
      </p>
      <p :if={@saved} id="popover-form-saved" class="text-sm">
        {gettext("Saved the label %{name}.", name: @saved)}
      </p>
    </div>
    """
  end
end
```

### Kimefunguliwa kutoka kwa seva

Seva inaifungua na kuifunga.

```elixir
defmodule MyAppWeb.PopoverServerOpen do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Popover
  import MyAppWeb.Components.UI.Button

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, open: false, user_closes: 0)}

  @impl true
  def handle_event("server-open", _params, socket), do: {:noreply, assign(socket, :open, true)}
  def handle_event("server-close", _params, socket), do: {:noreply, assign(socket, :open, false)}

  def handle_event("open-change", %{"open" => open}, socket) do
    closes = socket.assigns.user_closes + if(open, do: 0, else: 1)
    {:noreply, assign(socket, open: open, user_closes: closes)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-3">
      <div class="flex flex-wrap gap-2">
        <.button
          id="popover-server-open"
          variant="secondary"
          phx-click="server-open"
          phx-target={@myself}
        >
          Open from the server
        </.button>
        <.button
          id="popover-server-open-client"
          variant="ghost"
          phx-click={MojaUI.JS.open("#popover-server")}
        >
          Open in the browser
        </.button>
      </div>
      <.popover id="popover-server" open={@open} on_open_change="open-change" target={@myself}>
        <.popover_trigger for="popover-server">Open</.popover_trigger>
        <.popover_content for="popover-server">
          <div class="grid gap-4">
            <.popover_header>
              <.popover_title for="popover-server">
                Opened from the server
              </.popover_title>
              <.popover_description for="popover-server">
                {gettext("Server updates: %{count}", count: @tick)}
              </.popover_description>
            </.popover_header>
            <div class="flex flex-wrap justify-end gap-2">
              <.button
                id="popover-server-close"
                variant="outline"
                size="sm"
                phx-click="server-close"
                phx-target={@myself}
              >
                Close from the server
              </.button>
              <.button
                id="popover-server-close-client"
                size="sm"
                phx-click={MojaUI.JS.close("#popover-server")}
              >
                Close in the browser
              </.button>
            </div>
          </div>
        </.popover_content>
      </.popover>
      <p id="popover-server-state" class="text-sm text-muted-foreground">
        {if @open,
          do: "The server sees the popover open.",
          else: "The server sees the popover closed."}
      </p>
      <p id="popover-server-closes" class="text-sm text-muted-foreground">
        {gettext("Closed by the person: %{count}", count: @user_closes)}
      </p>
    </div>
    """
  end
end
```

### Maudhui yanayosasishwa na seva

Maudhui yanaendelea kusasishwa ikiwa wazi.

```elixir
defmodule MyAppWeb.PopoverLiveContent do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Popover
  import MyAppWeb.Components.UI.Input
  import MyAppWeb.Components.UI.Label

  @impl true
  def mount(socket), do: {:ok, assign(socket, :tick, 0)}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id}>
      <.popover id="popover-live">
        <.popover_trigger for="popover-live">Queue</.popover_trigger>
        <.popover_content for="popover-live">
          <div class="grid gap-4">
            <.popover_header>
              <.popover_title for="popover-live">
                Calls waiting
              </.popover_title>
              <.popover_description for="popover-live">
                {gettext("%{count} people are waiting.", count: waiting(@tick))}
              </.popover_description>
            </.popover_header>
            <ul id="popover-live-rows" class="grid gap-1 text-sm">
              <li :for={n <- rows(@tick)} id={"popover-live-row-#{n}"} class="flex justify-between">
                <span>{gettext("Caller %{n}", n: n)}</span>
                <span class="text-muted-foreground">
                  {gettext("%{s} s", s: @tick - n + 1)}
                </span>
              </li>
            </ul>
            <div class="grid gap-2">
              <.label for="popover-live-note">Note</.label>
              <.input id="popover-live-note" name="note" autocomplete="off" />
            </div>
          </div>
        </.popover_content>
      </.popover>
    </div>
    """
  end

  defp waiting(tick), do: rem(tick, 5) + 1

  defp rows(tick), do: Enum.to_list(tick..max(tick - 2, 0)//-1)
end
```

### Kulia kwenda kushoto

Mwanzo na mwisho vinafuata mwelekeo wa kusoma.

```elixir
defmodule MyAppWeb.PopoverRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Popover

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" lang="ar" class="flex justify-center py-20">
      <.popover id={"#{@id}-pop"}>
        <.popover_trigger for={"#{@id}-pop"}>{"الإعدادات"}</.popover_trigger>
        <.popover_content for={"#{@id}-pop"} align="start" class="w-56">
          <.popover_header>
            <.popover_title for={"#{@id}-pop"}>{"المظهر"}</.popover_title>
            <.popover_description for={"#{@id}-pop"}>{"اختر ما يناسبك."}</.popover_description>
          </.popover_header>
        </.popover_content>
      </.popover>
    </div>
    """
  end
end
```

## Kuhusu

Kimejengwa juu ya kidirisha cha UI SDK (`import "moja_ui/popover"`). Maudhui yake yanabaki hai, kwa hiyo fomu na masasisho ya seva ndani yake yanafanya kazi kikiwa wazi.

```heex
<.popover id="dimensions" open={@editing} on_open_change="editing">
  <.popover_trigger for="dimensions" variant="outline">Fungua kidirisha</.popover_trigger>
  <.popover_content for="dimensions">
    <.popover_header>
      <.popover_title for="dimensions">Vipimo</.popover_title>
      <.popover_description for="dimensions">Weka vipimo vya safu hii.</.popover_description>
    </.popover_header>
    …
  </.popover_content>
</.popover>
```

Kila sehemu inapokea `for`, yaani `id` ya `popover` yake. Vijenzi vya kazi havishirikiani muktadha, na UI SDK inahitaji `id` thabiti kutoka kwa seva kwenye kila sehemu, kwa hiyo kila sehemu inatengeneza `id` yake kutoka kwake: `dimensions-trigger`, `dimensions-content`, `dimensions-title` na kadhalika.

`popover_trigger` inatoa kitufe chake chenyewe, chenye `variant` na `size` za kitufe (`button_variants/1`), ili kitufe kiwe na `id` kutoka kwa seva (`dimensions-trigger-button`). Kitufe kisicho na `id`, UI SDK hukipa `id` yake; sasisho linalofuata hukibadilisha kitufe hicho, na kidirisha kikifungwa kitovu hakiwezi kurudi kwake. `popover_close` inafunika kitufe chako, ambacho hakihitaji `id`.

Maudhui hufunguka chini ya kitufe (`side="bottom"`), ukingo wake wa mwanzo ukijipanga na ule wa kitufe (`align="start"`), pikseli 4 mbali (`side_offset`). Hugeukia upande mwingine pasipo nafasi. `popover_anchor` huweka kipengele kingine cha kujipanga nacho: yape maudhui `anchor`.

`popover_title` si lazima. Ikiwepo, UI SDK inaelekeza `aria-labelledby` ya maudhui kwake, na hilo ndilo jina la kidirisha; `popover_description` inakuwa `aria-describedby`.

### Kufungua na kufunga

- Mtumiaji hukifungua kwa kitufe, na hukifunga kwa kitufe, Escape, kubofya nje, kuhamisha kitovu nje yake, au `popover_close`.
- Seva ndiyo inayomiliki `open`. Ikibadilisha, kidirisha hufunguka au hufungwa bila tukio lolote kurudi kwa seva.
- `MojaUI.JS.open("#dimensions")` na `MojaUI.JS.close("#dimensions")` hukifungua na kukifunga kutoka `phx-click` yoyote, kwenye kivinjari tu: kama mabadiliko ya seva, hayatumi `on_open_change`.
- Mtumiaji akikifungua au kukifunga, `on_open_change` inapokea `%{"id" => "dimensions", "open" => false}`, ili hali ya seva ifuate. Bila `on_open_change` seva haiambiwi.

## Marejeo ya API

### `<.popover>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | `id` ya kidirisha. Kila sehemu inaipokea kama `for` na kutengeneza `id` yake kutoka kwake. |
| `open` | `boolean` | `false` | kama kidirisha kiko wazi. Seva ndiyo inayokimiliki; ikibadilisha, hakuna tukio linalorudi. |
| `on_open_change` | `any` | `nil` | jina la tukio au `%JS{}`, linalotumwa mtumiaji akifungua au kufunga: `%{"id" => id, "open" => boolean}`. |
| `target` | `any` | `nil` | `phx-target` ya `on_open_change`. |
| `class` | `any` | `nil` | madarasa ya ziada kwenye kifuniko, ambacho ni `display: contents`. |
| `rest` | `global` | `—` | sifa nyingine kwenye kifuniko. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | sehemu za kidirisha. |

### `<.popover_trigger>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `for` (Inahitajika) | `string` | `—` | `id` ya `popover` ambayo sehemu hii ni yake. |
| `variant` | `string` | `"outline"` | mwonekano wa kitufe, kama kwenye `button`: `default`, `outline`, `secondary`, `ghost`… |
| `size` | `string` | `"default"` | ukubwa wa kitufe, kama kwenye `button`. |
| `label` | `string` | `nil` | jina la kitufe kwa teknolojia saidizi. Linahitajika kitufe kikionyesha aikoni tu. |
| `class` | `any` | `nil` | madarasa ya ziada kwenye kitufe. |
| `rest` | `global` | `—` | sifa nyingine kwenye kitufe. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maudhui ya kitufe. |

### `<.popover_anchor>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `for` (Inahitajika) | `string` | `—` | `id` ya `popover` ambayo sehemu hii ni yake. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | kipengele ambacho maudhui hujipanga nacho badala ya kitufe. |

### `<.popover_close>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `for` (Inahitajika) | `string` | `—` | `id` ya `popover` ambayo sehemu hii ni yake. |
| `id` | `string` | `nil` | kwa kawaida ni `"<for>-close"`. Kila `popover_close` nyingine ndani ya kidirisha kimoja ipewe `id` yake. |
| `class` | `any` | `nil` | madarasa ya ziada kwenye sehemu. |
| `rest` | `global` | `—` | sifa nyingine kwenye sehemu. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | kitufe kimoja (`<.button>` au `<button>`), kinachofunga kidirisha. |

### `<.popover_content>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `for` (Inahitajika) | `string` | `—` | `id` ya `popover` ambayo sehemu hii ni yake. |
| `side` | `"top" \| "right" \| "bottom" \| "left"` | `"bottom"` | ukingo wa kitufe ambapo hufunguka. Hugeukia upande mwingine pasipo nafasi. |
| `align` | `"start" \| "center" \| "end"` | `"start"` | jinsi inavyojipanga na kitufe kwenye ukingo huo. `start` na `end` hufuata `dir`. |
| `side_offset` | `integer` | `4` | pikseli kati ya kitufe na maudhui. |
| `align_offset` | `integer` | `0` | pikseli inazosogea kando ya ukingo wa kitufe. |
| `anchor` | `boolean` | `false` | huyaweka maudhui kando ya `popover_anchor` ya kidirisha hicho badala ya kitufe. |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda (`w-80`). |
| `rest` | `global` | `—` | sifa nyingine kwenye maudhui. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maudhui ya kidirisha. |

### `<.popover_header>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | kichwa na maelezo. |

### `<.popover_title>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `for` (Inahitajika) | `string` | `—` | `id` ya `popover` ambayo sehemu hii ni yake. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | kichwa cha kidirisha. |

### `<.popover_description>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `for` (Inahitajika) | `string` | `—` | `id` ya `popover` ambayo sehemu hii ni yake. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maelezo ya kidirisha. |

## Kibodi

Mtindo: Dialog (non-modal)

| Kitufe | Kitendo |
| --- | --- |
| `Enter` | Kwenye kitufe: hufungua au hufunga kidirisha. Kitovu huhamia kwenye kipengele cha kwanza kinachoweza kulengwa ndani yake |
| `Space` | Kwenye kitufe: hufungua au hufunga kidirisha |
| `Tab` | Hupita ndani ya kidirisha kwa mpangilio; kutoka cha mwisho, huenda kwenye kipengele kilicho baada ya kitufe, na kidirisha hufungwa |
| `Shift + Tab` | Kutoka cha kwanza, hurudi kwenye kitufe |
| `Escape` | Hufunga kidirisha na kurudisha kitovu kwenye kitufe |
