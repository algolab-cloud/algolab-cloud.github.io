# Sheet

Paneli inayoteleza juu ya ukurasa kutoka ukingo mmoja wake, ambayo maudhui yake yanaendelea kusasishwa ikiwa wazi.

```elixir
defmodule MyAppWeb.SheetBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Sheet
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Input
  import MyAppWeb.Components.UI.Label

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id}>
      <.sheet id="sheet-basic">
        <.sheet_trigger for="sheet-basic" variant="outline">
          Open
        </.sheet_trigger>
        <.sheet_content for="sheet-basic">
          <.sheet_header>
            <.sheet_title for="sheet-basic">Edit profile</.sheet_title>
            <.sheet_description for="sheet-basic">
              Make changes to your profile here. Click save when you're done.
            </.sheet_description>
          </.sheet_header>
          <div class="grid flex-1 auto-rows-min gap-6 px-4">
            <div class="grid gap-3">
              <.label for="sheet-basic-name">Name</.label>
              <.input
                id="sheet-basic-name"
                name="name"
                placeholder="Your name"
              />
            </div>
            <div class="grid gap-3">
              <.label for="sheet-basic-username">Username</.label>
              <.input
                id="sheet-basic-username"
                name="username"
                placeholder="Your username"
              />
            </div>
          </div>
          <.sheet_footer>
            <.button type="submit">Save changes</.button>
            <.sheet_close for="sheet-basic">
              <.button variant="outline" class="w-full">Close</.button>
            </.sheet_close>
          </.sheet_footer>
        </.sheet_content>
      </.sheet>
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add sheet
```

## Matumizi

Kila sehemu inapokea `for` yenye id ya sheet.

```heex
<.sheet id="details">
  <.sheet_trigger for="details">Maelezo</.sheet_trigger>
  <.sheet_content for="details">
    <.sheet_header>
      <.sheet_title for="details">Oda 1042</.sheet_title>
      <.sheet_description for="details">Imewekwa asubuhi hii.</.sheet_description>
    </.sheet_header>
  </.sheet_content>
</.sheet>
```

## Muundo

```text
sheet
├── sheet_trigger
└── sheet_content
    ├── sheet_header: sheet_title, sheet_description
    ├── sheet_footer
    └── sheet_close
```

## Mifano

### Pande

Inaweza kutoka upande wowote kati ya minne.

```elixir
defmodule MyAppWeb.SheetSides do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Sheet
  import MyAppWeb.Components.UI.Button

  @impl true
  def render(assigns) do
    assigns =
      assign(assigns, :sides, [
        {"start", "Start", "From the start edge"},
        {"end", "End", "From the end edge"},
        {"top", "Top", "From the top edge"},
        {"bottom", "Bottom", "From the bottom edge"}
      ])

    ~H"""
    <div id={@id} class="grid grid-cols-2 gap-2">
      <.sheet :for={{side, label, heading} <- @sides} id={"sheet-side-#{side}"} side={side}>
        <.sheet_trigger for={"sheet-side-#{side}"} variant="outline">{label}</.sheet_trigger>
        <.sheet_content for={"sheet-side-#{side}"}>
          <.sheet_header>
            <.sheet_title for={"sheet-side-#{side}"}>
              {heading}
            </.sheet_title>
            <.sheet_description for={"sheet-side-#{side}"}>
              Close it with Escape, the overlay or the button below.
            </.sheet_description>
          </.sheet_header>
          <.sheet_footer>
            <.sheet_close for={"sheet-side-#{side}"}>
              <.button class="w-full">Done</.button>
            </.sheet_close>
          </.sheet_footer>
        </.sheet_content>
      </.sheet>
    </div>
    """
  end
end
```

### Fomu hai

Fomu ndani ya sheet, inayohifadhiwa na seva.

```elixir
defmodule MyAppWeb.SheetForm do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Sheet
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Input

  @impl true
  def mount(socket) do
    {:ok,
     assign(socket,
       tick: 0,
       open: false,
       saved: nil,
       params: %{"name" => "", "email" => ""},
       errors: %{}
     )}
  end

  @impl true
  def handle_event("open-change", %{"open" => open}, socket) do
    {:noreply, assign(socket, :open, open)}
  end

  def handle_event("validate", %{"profile" => params}, socket) do
    # LiveView marks a field nobody has touched yet with `_unused_`, also when it
    # sends the form back after a lost connection. Its error waits.
    errors = Map.reject(validate(params), fn {field, _} -> params["_unused_" <> field] end)
    {:noreply, assign(socket, params: params, errors: errors)}
  end

  def handle_event("save", %{"profile" => params}, socket) do
    case validate(params) do
      errors when errors == %{} ->
        {:noreply, assign(socket, open: false, saved: params["name"], errors: %{})}

      errors ->
        {:noreply, assign(socket, params: params, errors: errors)}
    end
  end

  defp validate(params) do
    name = String.trim(params["name"] || "")
    email = String.trim(params["email"] || "")

    %{}
    |> then(fn e ->
      if String.length(name) < 2,
        do: Map.put(e, "name", "Name must be at least 2 characters."),
        else: e
    end)
    |> then(fn e ->
      if email != "" and not String.contains?(email, "@"),
        do: Map.put(e, "email", "Enter a valid email address."),
        else: e
    end)
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-3">
      <.sheet id="sheet-form" open={@open} on_open_change="open-change" target={@myself}>
        <.sheet_trigger for="sheet-form" variant="outline">
          Invite a member
        </.sheet_trigger>
        <.sheet_content for="sheet-form">
          <.sheet_header>
            <.sheet_title for="sheet-form">Invite a member</.sheet_title>
            <.sheet_description for="sheet-form">
              The form is checked as you type.
            </.sheet_description>
          </.sheet_header>
          <form
            id="sheet-form-form"
            class="grid gap-4 px-4"
            phx-change="validate"
            phx-submit="save"
            phx-target={@myself}
          >
            <.field
              :let={c}
              id="sheet-form-name"
              name="profile[name]"
              value={@params["name"]}
              label="Name"
              errors={List.wrap(@errors["name"])}
            >
              <.input {c} autocomplete="off" />
            </.field>
            <.field
              :let={c}
              id="sheet-form-email"
              name="profile[email]"
              value={@params["email"]}
              label="Email"
              errors={List.wrap(@errors["email"])}
            >
              <.input {c} type="email" autocomplete="off" />
            </.field>
            <p id="sheet-form-tick" class="text-xs text-muted-foreground">
              {gettext("Server updates: %{count}", count: @tick)}
            </p>
          </form>
          <.sheet_footer>
            <.button type="submit" form="sheet-form-form">Send invite</.button>
            <.sheet_close for="sheet-form">
              <.button variant="outline" class="w-full">Cancel</.button>
            </.sheet_close>
          </.sheet_footer>
        </.sheet_content>
      </.sheet>
      <p id="sheet-form-state" class="text-sm text-muted-foreground">
        {if @open,
          do: "The server sees the sheet open.",
          else: "The server sees the sheet closed."}
      </p>
      <p :if={@saved} id="sheet-form-saved" class="text-sm">
        {gettext("Invited %{name}.", name: @saved)}
      </p>
    </div>
    """
  end
end
```

### Maudhui marefu

Maudhui marefu yanasogea kati ya kichwa na chini vilivyotulia.

```elixir
defmodule MyAppWeb.SheetScroll do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Sheet
  import MyAppWeb.Components.UI.Button

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :sections, 1..12)

    ~H"""
    <div id={@id}>
      <.sheet id="sheet-scroll">
        <.sheet_trigger for="sheet-scroll" variant="outline">
          Read the terms
        </.sheet_trigger>
        <.sheet_content for="sheet-scroll">
          <.sheet_header>
            <.sheet_title for="sheet-scroll">Terms of use</.sheet_title>
            <.sheet_description for="sheet-scroll">
              The text scrolls; the title and the buttons stay.
            </.sheet_description>
          </.sheet_header>
          <div id="sheet-scroll-body" tabindex="0" class="min-h-0 flex-1 overflow-y-auto px-4">
            <section :for={n <- @sections} class="mb-4">
              <h3 class="mb-1 text-sm font-medium">
                {gettext("Section %{number}", number: n)}
              </h3>
              <p class="text-sm leading-relaxed text-muted-foreground">
                Keep your account details correct and up to date. Tell us at once if someone else uses your account. We keep a record of changes so that you can see who did what and when.
              </p>
            </section>
          </div>
          <.sheet_footer>
            <.sheet_close for="sheet-scroll" id="sheet-scroll-accept">
              <.button class="w-full">Accept</.button>
            </.sheet_close>
            <.sheet_close for="sheet-scroll">
              <.button variant="outline" class="w-full">Decline</.button>
            </.sheet_close>
          </.sheet_footer>
        </.sheet_content>
      </.sheet>
    </div>
    """
  end
end
```

### Bila kitufe cha kufunga

Kitufe cha kona kinaweza kuondolewa. Escape na kubonyeza nje bado vinaifunga.

```elixir
defmodule MyAppWeb.SheetNoClose do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Sheet

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id}>
      <.sheet id={"#{@id}-sheet"}>
        <.sheet_trigger for={"#{@id}-sheet"} variant="outline">
          Show opening hours
        </.sheet_trigger>
        <.sheet_content for={"#{@id}-sheet"} show_close={false}>
          <.sheet_header>
            <.sheet_title for={"#{@id}-sheet"}>Opening hours</.sheet_title>
            <.sheet_description for={"#{@id}-sheet"}>
              Monday to Saturday, 08:00 to 18:00.
            </.sheet_description>
          </.sheet_header>
        </.sheet_content>
      </.sheet>
    </div>
    """
  end
end
```

### Limefunguliwa na seva

Seva inaifungua na kuifunga.

```elixir
defmodule MyAppWeb.SheetServerOpen do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Sheet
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
          id="sheet-server-open"
          variant="outline"
          phx-click="server-open"
          phx-target={@myself}
        >
          Open from the server
        </.button>
        <.button
          id="sheet-server-open-client"
          variant="ghost"
          phx-click={MojaUI.JS.open("#sheet-server")}
        >
          Open in the browser
        </.button>
      </div>
      <.sheet id="sheet-server" open={@open} on_open_change="open-change" target={@myself}>
        <.sheet_trigger for="sheet-server" variant="outline">
          Open
        </.sheet_trigger>
        <.sheet_content for="sheet-server">
          <.sheet_header>
            <.sheet_title for="sheet-server">
              Opened by the server
            </.sheet_title>
            <.sheet_description for="sheet-server">
              {gettext("Server updates: %{count}", count: @tick)}
            </.sheet_description>
          </.sheet_header>
          <.sheet_footer>
            <.button
              id="sheet-server-close"
              variant="outline"
              phx-click="server-close"
              phx-target={@myself}
            >
              Close from the server
            </.button>
            <.button id="sheet-server-close-client" phx-click={MojaUI.JS.close("#sheet-server")}>
              Close in the browser
            </.button>
          </.sheet_footer>
        </.sheet_content>
      </.sheet>
      <p id="sheet-server-state" class="text-sm text-muted-foreground">
        {if @open,
          do: "The server sees the sheet open.",
          else: "The server sees the sheet closed."}
      </p>
      <p id="sheet-server-closes" class="text-sm text-muted-foreground">
        {gettext("Closed by the person: %{count}", count: @user_closes)}
      </p>
    </div>
    """
  end
end
```

### Kulia kwenda kushoto

Ifungue kutoka kushoto, upande wa mwisho wa ukurasa wa kulia kwenda kushoto.

```elixir
defmodule MyAppWeb.SheetRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Sheet

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" lang="ar">
      <.sheet id={"#{@id}-sheet"} side="end">
        <.sheet_trigger for={"#{@id}-sheet"} variant="outline">{"فتح"}</.sheet_trigger>
        <.sheet_content for={"#{@id}-sheet"} close_label="إغلاق">
          <.sheet_header>
            <.sheet_title for={"#{@id}-sheet"}>{"ساعات العمل"}</.sheet_title>
            <.sheet_description for={"#{@id}-sheet"}>{"من الإثنين إلى السبت."}</.sheet_description>
          </.sheet_header>
        </.sheet_content>
      </.sheet>
    </div>
    """
  end
end
```

## Kuhusu

Kimejengwa juu ya droo ya UI SDK (`import "moja_ui/drawer"`) yenye `side`. Maudhui yake yanabaki hai, kwa hiyo fomu, safu zinazoingia na masasisho ya seva ndani yake yanafanya kazi ikiwa wazi.

```heex
<.sheet id="filters" side="end" open={@filtering} on_open_change="filtering">
  <.sheet_trigger for="filters" variant="outline">Vichujio</.sheet_trigger>
  <.sheet_content for="filters">
    <.sheet_header>
      <.sheet_title for="filters">Vichujio</.sheet_title>
      <.sheet_description for="filters">Punguza orodha.</.sheet_description>
    </.sheet_header>
    …
    <.sheet_footer>
      <.sheet_close for="filters"><.button variant="outline">Tayari</.button></.sheet_close>
    </.sheet_footer>
  </.sheet_content>
</.sheet>
```

`side` ni `start`, `end` (kwa kawaida), `top` au `bottom`. `start` na `end` hufuata mwelekeo wa ukurasa: kwenye ukurasa wa kulia-kwenda-kushoto `end` ni ukingo wa kushoto. Paneli ina pembe za mraba na inagusa ukingo wake, ikiwa na mpaka wa 1 px upande wa ndani tu. Paneli ya pembeni ni `w-3/4`, isiyozidi `sm:max-w-sm`; ya juu au ya chini ina upana wa ukurasa na urefu wa maudhui yake. Kubadilisha upana, tumia `data-[side=right]:sm:max-w-md` na `data-[side=left]:sm:max-w-md`.

Kila sehemu inapokea `for`, yaani `id` ya `sheet` yake, na kutengeneza `id` yake kutoka kwake (`filters-content`, `filters-title`…), kwa sababu UI SDK inahitaji `id` thabiti kutoka kwa seva kwenye kila sehemu. Maudhui yamo ndani ya eneo (`filters-viewport`) linalotolewa na seva; vinginevyo UI SDK ingeweka eneo lake, na sasisho linalofuata lingeyatoa maudhui humo.

`sheet_title` inahitajika ndani ya `sheet_content`: UI SDK inaelekeza `aria-labelledby` ya maudhui kwake. `sheet_description` inakuwa `aria-describedby`.

### Kufungua na kufunga

- Mtumiaji huifungua kwa kitufe cha kufungua, na huifunga kwa Escape, kubofya nje, kuivuta kuelekea ukingo wake, kitufe cha kufunga pembeni au `sheet_close`.
- Seva ndiyo inayomiliki `open`. Ikibadilisha, paneli hufunguka au hufungwa bila tukio lolote kurudi. `MojaUI.JS.open("#filters")` na `MojaUI.JS.close("#filters")` hufanya hivyo hivyo kwenye kivinjari tu.
- Mtumiaji akiifungua au kuifunga, `on_open_change` inapokea `%{"id" => "filters", "open" => false}`.

## Marejeo ya API

### `<.sheet>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | `id` ya paneli. Kila sehemu inaipokea kama `for` na kutengeneza `id` yake kutoka kwake. |
| `side` | `"start" \| "end" \| "top" \| "bottom"` | `"end"` | ukingo inakotokea. `start` na `end` hufuata mwelekeo wa ukurasa. |
| `open` | `boolean` | `false` | kama paneli iko wazi. Seva ndiyo inayoimiliki; ikibadilisha, hakuna tukio linalorudi. |
| `on_open_change` | `any` | `nil` | jina la tukio au `%JS{}`, linalotumwa mtumiaji akifungua au kufunga: `%{"id" => id, "open" => boolean}`. |
| `target` | `any` | `nil` | `phx-target` ya `on_open_change`. |
| `class` | `any` | `nil` | madarasa ya ziada kwenye kifuniko, ambacho ni `display: contents`. |
| `rest` | `global` | `—` | sifa nyingine kwenye kifuniko. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | sehemu za paneli. |

### `<.sheet_trigger>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `for` (Inahitajika) | `string` | `—` | `id` ya `sheet` ambayo sehemu hii ni yake. |
| `variant` | `string` | `"default"` | mwonekano wa kitufe, kama kwenye `button`: `default`, `outline`, `secondary`, `ghost`… |
| `size` | `string` | `"default"` | ukubwa wa kitufe, kama kwenye `button`. |
| `label` | `string` | `nil` | jina la kitufe kwa teknolojia saidizi. Linahitajika kitufe kikionyesha aikoni tu. |
| `class` | `any` | `nil` | madarasa ya ziada kwenye kitufe. |
| `rest` | `global` | `—` | sifa nyingine kwenye kitufe. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maudhui ya kitufe. |

### `<.sheet_close>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `for` (Inahitajika) | `string` | `—` | `id` ya `sheet` ambayo sehemu hii ni yake. |
| `id` | `string` | `nil` | kwa kawaida ni `"<for>-close"`. Kila `sheet_close` nyingine ndani ya paneli moja ipewe `id` yake. |
| `class` | `any` | `nil` | madarasa ya ziada kwenye sehemu. |
| `rest` | `global` | `—` | sifa nyingine kwenye sehemu. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | kitufe kimoja (`<.button>` au `<button>`), kinachofunga paneli. |

### `<.sheet_content>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `for` (Inahitajika) | `string` | `—` | `id` ya `sheet` ambayo sehemu hii ni yake. |
| `show_close` | `boolean` | `true` | huonyesha kitufe cha kufunga pembeni. |
| `close_label` | `string` | `nil` | jina la kitufe cha kufunga kwa teknolojia saidizi. Kwa kawaida ni neno "Funga" lililotafsiriwa. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine kwenye maudhui. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maudhui ya paneli. |

### `<.sheet_header>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | kichwa na maelezo. |

### `<.sheet_footer>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | vitufe vya mwisho. |

### `<.sheet_title>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `for` (Inahitajika) | `string` | `—` | `id` ya `sheet` ambayo sehemu hii ni yake. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | kichwa cha paneli. |

### `<.sheet_description>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `for` (Inahitajika) | `string` | `—` | `id` ya `sheet` ambayo sehemu hii ni yake. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maelezo ya paneli. |

## Kibodi

Mtindo: Dialog (Modal)

| Kitufe | Kitendo |
| --- | --- |
| `Tab` | Huhamishia kitovu kwenye kipengele kinachofuata ndani ya paneli; kutoka cha mwisho, hurudi cha kwanza |
| `Shift + Tab` | Huhamishia kitovu kwenye kipengele kilichotangulia ndani ya paneli; kutoka cha kwanza, huenda cha mwisho |
| `Escape` | Hufunga paneli na kurudisha kitovu kwenye kitufe cha kufungua |
