# Input Group

Sehemu ya kuandika yenye aikoni, maandishi au vitufe ndani ya mpaka wake, iliyojengwa juu ya input, textarea na button.

```elixir
defmodule MyAppWeb.InputGroupBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.InputGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <.input_group>
        <.input_group_addon>
          <.icon name="search" />
        </.input_group_addon>
        <.input_group_input
          id={"#{@id}-search"}
          aria-label="Search"
          placeholder="Search…"
        />
        <.input_group_addon align="inline-end">
          <.input_group_text>12 results</.input_group_text>
        </.input_group_addon>
      </.input_group>

      <.input_group>
        <.input_group_addon>
          <.input_group_text>{"https://"}</.input_group_text>
        </.input_group_addon>
        <.input_group_input
          id={"#{@id}-site"}
          aria-label="Website"
          placeholder="example.com"
        />
        <.input_group_addon align="inline-end">
          <.input_group_text>{".com"}</.input_group_text>
        </.input_group_addon>
      </.input_group>
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add input_group
```

## Matumizi

Weka kidhibiti kimoja na viambatisho vingi upendavyo ndani ya `input_group/1`. `align` inaweka kiambatisho `inline-start`, `inline-end`, `block-start` au `block-end`.

```heex
<.input_group>
  <.input_group_addon><.input_group_text>TZS</.input_group_text></.input_group_addon>
  <.input_group_input name="price" aria-label="Bei" />
  <.input_group_addon align="inline-end">
    <.input_group_button>Tumia</.input_group_button>
  </.input_group_addon>
</.input_group>
```

## Muundo

```text
input_group
├── input_group_input au input_group_textarea
└── input_group_addon
    ├── input_group_button
    └── input_group_text
```

## Ufikivu

Kidhibiti bado kinahitaji jina lake; maandishi ya kiambatisho si lebo. Kipe `input_group_button/1` chenye aikoni tu `label`.

## Mifano

### Mwanzoni mwa mstari

Kiambatisho kabla ya maandishi, mahali pa kawaida.

```elixir
defmodule MyAppWeb.InputGroupInlineStart do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.InputGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.input_group>
        <.input_group_addon align="inline-start"><.icon name="mail" /></.input_group_addon>
        <.input_group_input
          name="email"
          type="email"
          aria-label="Email"
          placeholder="name@example.com"
        />
      </.input_group>
    </div>
    """
  end
end
```

### Mwishoni mwa mstari

Kiambatisho baada ya maandishi, kwa kipimo au hali.

```elixir
defmodule MyAppWeb.InputGroupInlineEnd do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.InputGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.input_group>
        <.input_group_input
          name="weight"
          inputmode="decimal"
          aria-label="Weight in kilograms"
          placeholder="0.0"
        />
        <.input_group_addon align="inline-end">
          <.input_group_text>{"kg"}</.input_group_text>
        </.input_group_addon>
      </.input_group>
    </div>
    """
  end
end
```

### Juu ya maandishi

Kiambatisho kwenye safu yake juu ya kidhibiti.

```elixir
defmodule MyAppWeb.InputGroupBlockStart do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.InputGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <.input_group>
        <.input_group_addon align="block-start">
          <.input_group_text>Full name</.input_group_text>
        </.input_group_addon>
        <.input_group_input
          name="name"
          aria-label="Full name"
          placeholder="As it is on your ID"
        />
      </.input_group>
      <.input_group>
        <.input_group_addon align="block-start">
          <.input_group_text>Note to the driver</.input_group_text>
        </.input_group_addon>
        <.input_group_textarea
          name="note"
          rows="3"
          aria-label="Note to the driver"
          placeholder="Gate, floor or landmark"
        />
      </.input_group>
    </div>
    """
  end
end
```

### Chini ya maandishi

Safu ya chini ya kidhibiti, kwa hesabu na kitendo kikuu.

```elixir
defmodule MyAppWeb.InputGroupBlockEnd do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.InputGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.input_group>
        <.input_group_textarea
          name="reply"
          rows="3"
          aria-label="Reply"
          placeholder="Write a reply…"
        />
        <.input_group_addon align="block-end">
          <.input_group_text>Up to 160 characters</.input_group_text>
          <.input_group_button variant="default" size="sm" class="ms-auto">Send</.input_group_button>
        </.input_group_addon>
      </.input_group>
    </div>
    """
  end
end
```

### Aikoni

Aikoni zinaonyesha kazi ya uga, upande wowote.

```elixir
defmodule MyAppWeb.InputGroupIcon do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.InputGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-4">
      <.input_group>
        <.input_group_addon><.icon name="search" /></.input_group_addon>
        <.input_group_input
          name="q"
          aria-label="Search"
          placeholder="Search…"
        />
      </.input_group>
      <.input_group>
        <.input_group_addon><.icon name="phone" /></.input_group_addon>
        <.input_group_input
          name="phone"
          type="tel"
          aria-label="Phone number"
          placeholder="Phone number"
        />
        <.input_group_addon align="inline-end"><.icon name="circle-check" /></.input_group_addon>
      </.input_group>
    </div>
    """
  end
end
```

### Maandishi

Maandishi ya kudumu kama sarafu au kikoa yanabaki ndani ya umbo bila kuandikwa.

```elixir
defmodule MyAppWeb.InputGroupText do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.InputGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-4">
      <.input_group>
        <.input_group_addon>
          <.input_group_text>{"TZS"}</.input_group_text>
        </.input_group_addon>
        <.input_group_input
          name="price"
          inputmode="numeric"
          aria-label="Price in shillings"
          placeholder="0"
        />
      </.input_group>
      <.input_group>
        <.input_group_input
          name="address"
          aria-label="Page address"
          placeholder="your-shop"
        />
        <.input_group_addon align="inline-end">
          <.input_group_text>{".example.com"}</.input_group_text>
        </.input_group_addon>
      </.input_group>
    </div>
    """
  end
end
```

### Kitufe

Kitufe ndani ya umbo kinafanya kazi kwa kilichoandikwa.

```elixir
defmodule MyAppWeb.InputGroupButton do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.InputGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-4">
      <.input_group>
        <.input_group_input
          name="link"
          readonly
          value="https://example.com/r/4821"
          aria-label="Link to share"
        />
        <.input_group_addon align="inline-end">
          <.input_group_button size="icon-xs" label="Copy link"><.icon name="copy" /></.input_group_button>
        </.input_group_addon>
      </.input_group>
      <.input_group>
        <.input_group_input
          name="coupon"
          aria-label="Discount code"
          placeholder="Discount code"
        />
        <.input_group_addon align="inline-end">
          <.input_group_button variant="secondary">Apply</.input_group_button>
        </.input_group_addon>
      </.input_group>
    </div>
    """
  end
end
```

### Kidokezo cha kibodi

Onyesha njia ya mkato inayoleta kitovu hapa.

```elixir
defmodule MyAppWeb.InputGroupKbd do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.InputGroup
  import MyAppWeb.Components.UI.Kbd

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.input_group>
        <.input_group_addon><.icon name="search" /></.input_group_addon>
        <.input_group_input
          name="docs"
          aria-label="Search the help pages"
          placeholder="Search the help pages"
        />
        <.input_group_addon align="inline-end">
          <.kbd>{"Ctrl K"}</.kbd>
        </.input_group_addon>
      </.input_group>
    </div>
    """
  end
end
```

### Menyu

Menyu ndani ya umbo inapunguza kinachotafutwa.

```elixir
defmodule MyAppWeb.InputGroupDropdown do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.InputGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.input_group>
        <.input_group_input
          name="find"
          aria-label="Search"
          placeholder="Search…"
        />
        <.input_group_addon align="inline-end">
          <.dropdown_menu id={"#{@id}-scope"}>
            <.dropdown_menu_trigger>
              <button
                type="button"
                class="inline-flex h-6 items-center gap-1 rounded-xs px-2 text-sm text-muted-foreground hover:bg-accent hover:text-accent-foreground"
              >
                Orders<.icon name="chevron-down" class="size-3.5" />
              </button>
            </.dropdown_menu_trigger>
            <.dropdown_menu_content align="end">
              <.dropdown_menu_item>Orders</.dropdown_menu_item>
              <.dropdown_menu_item>Customers</.dropdown_menu_item>
              <.dropdown_menu_item>Products</.dropdown_menu_item>
            </.dropdown_menu_content>
          </.dropdown_menu>
        </.input_group_addon>
      </.input_group>
    </div>
    """
  end
end
```

### Kizunguko

Onyesha kuwa seva bado inatafuta.

```elixir
defmodule MyAppWeb.InputGroupSpinner do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.InputGroup
  import MyAppWeb.Components.UI.Spinner

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-4">
      <.input_group>
        <.input_group_input
          name="check"
          value="corner-supplies"
          readonly
          aria-label="Page address"
        />
        <.input_group_addon align="inline-end">
          <.spinner label="Checking" />
        </.input_group_addon>
      </.input_group>
      <.input_group>
        <.input_group_input
          name="save"
          disabled
          aria-label="Note"
          placeholder="Saving your note…"
        />
        <.input_group_addon align="inline-end">
          <.spinner label="Saving" />
        </.input_group_addon>
      </.input_group>
    </div>
    """
  end
end
```

### Eneo la maandishi

Upau wa zana na safu ya chini kuzunguka mistari mingi ya maandishi.

```elixir
defmodule MyAppWeb.InputGroupTextarea do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.InputGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md">
      <.input_group>
        <.input_group_addon align="block-start" class="border-b">
          <.input_group_text>
            <.icon name="file-text" />delivery-note.txt
          </.input_group_text>
          <.input_group_button size="icon-xs" class="ms-auto" label="Copy"><.icon name="copy" /></.input_group_button>
        </.input_group_addon>
        <.input_group_textarea
          name="doc"
          rows="5"
          aria-label="Delivery note"
          value="Two cartons, leave at the front desk."
        />
        <.input_group_addon align="block-end">
          <.input_group_text>Line 1, column 1</.input_group_text>
          <.input_group_button variant="default" size="sm" class="ms-auto">Save</.input_group_button>
        </.input_group_addon>
      </.input_group>
    </div>
    """
  end
end
```

### Maandishi yanayokua

Kisanduku kinakua kadiri unavyoandika kwenye vivinjari vinavyounga mkono field-sizing.

```elixir
defmodule MyAppWeb.InputGroupCustomInput do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.InputGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.input_group>
        <.input_group_textarea
          name="message"
          class="field-sizing-content min-h-16"
          aria-label="Message"
          placeholder="Type and watch it grow…"
        />
        <.input_group_addon align="block-end">
          <.input_group_button variant="default" size="sm" class="ms-auto">Send</.input_group_button>
        </.input_group_addon>
      </.input_group>
    </div>
    """
  end
end
```

### Imezimwa

Kundi lililozimwa linafifisha sehemu ya kuandika na viambatisho vyake pamoja.

```elixir
defmodule MyAppWeb.InputGroupDisabled do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.InputGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <.input_group disabled>
        <.input_group_addon>
          <.icon name="search" />
        </.input_group_addon>
        <.input_group_input
          id={"#{@id}-search"}
          disabled
          aria-label="Search"
          placeholder="Search…"
        />
        <.input_group_addon align="inline-end">
          <.input_group_button disabled>Go</.input_group_button>
        </.input_group_addon>
      </.input_group>
    </div>
    """
  end
end
```

### Ndani ya uga

Ndani ya uga kundi linapata lebo, maelezo na kosa.

```elixir
defmodule MyAppWeb.InputGroupWithField do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Input
  import MyAppWeb.Components.UI.InputGroup

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :errors, ["That address is taken."])

    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-8">
      <.field :let={c} id={"#{@id}-name"} label="Name">
        <.input {c} name="name" />
      </.field>

      <.field
        :let={c}
        id={"#{@id}-site"}
        label="Website"
        description="Without the https://"
      >
        <.input_group>
          <.input_group_addon>
            <.input_group_text>{"https://"}</.input_group_text>
          </.input_group_addon>
          <.input_group_input {c} name="site" />
        </.input_group>
      </.field>

      <.field :let={c} id={"#{@id}-handle"} label="Handle" errors={@errors}>
        <.input_group>
          <.input_group_addon>
            <.input_group_text>@</.input_group_text>
          </.input_group_addon>
          <.input_group_input {c} name="handle" value="amina" />
        </.input_group>
      </.field>
    </div>
    """
  end
end
```

### Aikoni, maandishi na vitufe

Viambatisho pembeni na kwenye safu zake.

```elixir
defmodule MyAppWeb.InputGroupAddons do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.InputGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <.input_group>
        <.input_group_input
          id={"#{@id}-link"}
          readonly
          value="https://example.com/join"
          aria-label="Invite link"
        />
        <.input_group_addon align="inline-end">
          <.input_group_button size="icon-xs" label="Copy the link">
            <.icon name="copy" />
          </.input_group_button>
        </.input_group_addon>
      </.input_group>

      <.input_group>
        <.input_group_addon>
          <.icon name="info" />
        </.input_group_addon>
        <.input_group_input
          id={"#{@id}-code"}
          aria-label="Code"
          placeholder="Code"
        />
        <.input_group_addon align="inline-end">
          <.input_group_button variant="secondary">
            Apply
          </.input_group_button>
        </.input_group_addon>
      </.input_group>

      <.input_group>
        <.input_group_textarea
          id={"#{@id}-message"}
          rows="3"
          aria-label="Message"
          placeholder="Ask a question"
        />
        <.input_group_addon align="block-end">
          <.input_group_text>0 of 200</.input_group_text>
          <.input_group_button variant="default" size="sm" class="ms-auto">
            Send
          </.input_group_button>
        </.input_group_addon>
      </.input_group>
    </div>
    """
  end
end
```

### Kulia kwenda kushoto

Viambatisho vya mwanzo na mwisho vinabadilishana pande kulingana na mwelekeo wa kusoma.

```elixir
defmodule MyAppWeb.InputGroupRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.InputGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" lang="ar" class="w-full max-w-sm">
      <.input_group>
        <.input_group_addon><.icon name="search" /></.input_group_addon>
        <.input_group_input
          name="q_ar"
          aria-label="بحث"
          placeholder="ابحث في الطلبات"
        />
        <.input_group_addon align="inline-end">
          <.input_group_button variant="secondary">{"بحث"}</.input_group_button>
        </.input_group_addon>
      </.input_group>
    </div>
    """
  end
end
```

## Kuhusu

HTML tu, hakuna JavaScript. Kikundi ni kisanduku chenye `role="group"` kinachochora mpaka, pembe na duara la kitovu, kuzunguka `input` au `textarea` tupu na viongezi vingi. Uga ulio ndani ni kijenzi kile kile cha `input` au `textarea` kama kwingineko, kwa hiyo `field`, `type` na uunganisho wa makosa vinafanya kazi kama huko.

```heex
<.input_group>
  <.input_group_addon>
    <.icon name="search" />
  </.input_group_addon>
  <.input_group_input id="search" placeholder="Tafuta" aria-label="Tafuta" />
  <.input_group_addon align="inline-end">
    <.input_group_button size="sm">Nenda</.input_group_button>
  </.input_group_addon>
</.input_group>
```

Sehemu ni za shadcn: `input_group/1`, `input_group_addon/1`, `input_group_button/1`, `input_group_text/1`, `input_group_input/1` na `input_group_textarea/1`. `align` ya kiongezi ni `inline-start` (kawaida), `inline-end`, `block-start` au `block-end`; mbili za block zinaweka kiongezi kwenye mstari wake juu au chini ya textarea.

Kikundi ni umbo lile lile la `input` (`h-9 w-full rounded-md border border-input shadow-xs`), kwa hiyo kinalingana na kimoja kwenye safu. Kinakua pamoja na textarea au kiongezi cha block.

Ndani ya `<.field>`, sambaza ramani ya uga kwenye input iliyo ndani ya kikundi, na acha kikundi kuizunguka:

```heex
<.field :let={c} field={@form[:website]} label="Tovuti">
  <.input_group>
    <.input_group_addon><.input_group_text>https://</.input_group_text></.input_group_addon>
    <.input_group_input {c} />
  </.input_group>
</.field>
```

Kikundi kinachora mpaka wa kosa wakati uga wake una `aria-invalid="true"`.

Kubofya aikoni au kiongezi cha maandishi hakuhamishi kitovu hadi kwenye uga, kwa sababu hilo linahitaji skripti. Weka lebo ya uga mbele yake (`<.label for>`) au mpe kiongezi `<label>` yake ikiwa hilo ni muhimu.

Kitovu: kikundi kinachora duara la uga wa maandishi (duara la ndani la 1.5 px kwa rangi kamili ya `--ring`) uga ulio ndani unapokuwa na kitovu cha kibodi, na uga wenyewe hauchori chochote.

## Marejeo ya API

### `<.input_group>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `disabled` | `boolean` | `false` | inafifisha viongezi (`data-disabled="true"`). Zima uga wenyewe pia. |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa baada ya madarasa ya msingi, kwa hiyo yako yanashinda. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye kikundi. `role="group"` imewekwa; ongeza `aria-label`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | viongezi na uga. |

### `<.input_group_addon>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `align` | `"inline-start" \| "inline-end" \| "block-start" \| "block-end"` | `"inline-start"` | mahali kiongezi kinapokaa: kabla au baada ya uga, au juu au chini yake (`inline-start`, `inline-end`, `block-start`, `block-end`). |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye kiongezi. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maudhui ya kiongezi. |

### `<.input_group_button>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `type` | `"button" \| "submit" \| "reset"` | `"button"` | aina ya `<button>`: `button` (kawaida), `submit` au `reset`. |
| `variant` | `"default" \| "destructive" \| "outline" \| "secondary" \| "ghost" \| "link"` | `"ghost"` | mwonekano wa kitufe: `ghost` (kawaida), `default`, `destructive`, `outline`, `secondary` au `link`. |
| `size` | `"xs" \| "sm" \| "icon-xs" \| "icon-sm"` | `"xs"` | `xs` (kawaida), `sm`, `icon-xs` au `icon-sm`. |
| `disabled` | `boolean` | `false` | inazima kitufe. |
| `label` | `string` | `nil` | jina la kitufe kwa teknolojia saidizi. Linahitajika kwa ukubwa wa aikoni, ambao hauna maandishi. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye kitufe: `phx-click`, `aria-*`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maudhui ya kitufe. |

### `<.input_group_text>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye `span`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maandishi. |

### `<.input_group_input>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` | `string` | `nil` | id ya uga. Ukiweka `field`, inachukuliwa kutoka kwenye uga. |
| `name` | `string` | `—` | jina ambalo kivinjari kinatuma. Ukiweka `field`, linatoka kwenye uga. |
| `value` | `any` | `—` | thamani ya sasa. Ukiweka `field`, inatoka kwenye uga. |
| `field` | `Phoenix.HTML.FormField` | `—` | uga wa fomu, kama kwenye `input`. |
| `type` | `string` | `"text"` | aina ya sehemu ya kuandika, kama kwenye `input`. |
| `disabled` | `boolean` | `false` | inazima uga. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye `input`: `placeholder`, `autocomplete`, `aria-*`, `phx-*`. |

### `<.input_group_textarea>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` | `string` | `nil` | id ya uga. Ukiweka `field`, inachukuliwa kutoka kwenye uga. |
| `name` | `string` | `—` | jina ambalo kivinjari kinatuma. Ukiweka `field`, linatoka kwenye uga. |
| `value` | `any` | `—` | maandishi ya sasa. Ukiweka `field`, inatoka kwenye uga. |
| `field` | `Phoenix.HTML.FormField` | `—` | uga wa fomu, kama kwenye `textarea`. |
| `disabled` | `boolean` | `false` | inazima uga. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye `textarea`: `rows`, `maxlength`, `placeholder`, `aria-*`, `phx-*`. |

## Kibodi

Mtindo: hakuna

Haina vitufe vyake yenyewe. Vitufe vya kuhariri maandishi vya uga vinatumika, na kitufe kilicho ndani kinafikiwa kwa `Tab`.
