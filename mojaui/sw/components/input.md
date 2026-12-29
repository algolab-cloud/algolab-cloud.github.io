# Input

Sehemu ya kuandika mstari mmoja katika umbo la shadcn, yenye id, jina, thamani na hali ya kosa kutoka kwa uga wa fomu.

```elixir
defmodule MyAppWeb.InputField do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Input

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.field
        :let={c}
        id={"#{@id}-shop"}
        label="Shop name"
        description="Customers see this on every receipt."
      >
        <.input {c} name="shop" placeholder="For example, Corner Supplies" />
      </.field>
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add input
```

## Matumizi

Leta `input/1`, kisha ipe uga wa fomu, au `name` yake yenyewe. Kila sehemu ya kuandika inahitaji jina ambalo kisoma skrini kinaweza kulitamka: lebo, `field/1` inayoizunguka, au `aria-label`.

```heex
<.label for="email">Barua pepe</.label>
<.input id="email" name="email" type="email" autocomplete="email" />
```

## Input au textarea

Tumia `input/1` kwa mstari mmoja. Kwa mistari mingi tumia `textarea/1`, na kwa orodha ya majibu maalum tumia `select/1` au `native_select/1`.

## Mifano

### Kundi la fomu

Uga kadhaa zikipangwa kwa nafasi sawa zinatengeneza fomu ndogo.

```elixir
defmodule MyAppWeb.InputFieldGroup do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Input

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <.field :let={c} id={"#{@id}-name"} label="Name">
        <.input {c} name="name" autocomplete="name" />
      </.field>
      <.field
        :let={c}
        id={"#{@id}-email"}
        label="Email"
        description="We send the receipt here."
      >
        <.input {c} name="email" type="email" autocomplete="email" />
      </.field>
      <div class="flex gap-2">
        <.button type="button">Save</.button>
        <.button type="button" variant="outline">Cancel</.button>
      </div>
    </div>
    """
  end
end
```

### Sehemu ya kuandika

Urefu wa kawaida na mdogo.

```elixir
defmodule MyAppWeb.InputBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Input
  import MyAppWeb.Components.UI.Label

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <div class="grid gap-2">
        <.label for={"#{@id}-email"}>Email</.label>
        <.input
          id={"#{@id}-email"}
          type="email"
          autocomplete="email"
          placeholder="name@example.com"
        />
      </div>
      <div class="grid gap-2">
        <.label for={"#{@id}-small"}>Small</.label>
        <.input
          id={"#{@id}-small"}
          size="sm"
          placeholder="A shorter input, h-8"
        />
      </div>
    </div>
    """
  end
end
```

### Aina za sehemu ya kuandika

Kijenzi kimoja kinashughulikia aina za maandishi za kivinjari.

```elixir
defmodule MyAppWeb.InputTypes do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Input
  import MyAppWeb.Components.UI.Label

  @impl true
  def render(assigns) do
    assigns =
      assign(assigns, :types, [
        {"text", "Text", "Your name"},
        {"email", "Email", "name@example.com"},
        {"password", "Password",
         "At least 8 characters"},
        {"number", "Number", "0"},
        {"search", "Search", "Search…"},
        {"tel", "Telephone", "+255 700 000 000"},
        {"url", "Website", "https://"},
        {"date", "Date", nil},
        {"time", "Time", nil},
        {"file", "File", nil}
      ])

    ~H"""
    <div id={@id} class="grid w-full max-w-2xl gap-6 sm:grid-cols-2">
      <div :for={{type, label, placeholder} <- @types} class="grid gap-2">
        <.label for={"#{@id}-#{type}"}>{label}</.label>
        <.input id={"#{@id}-#{type}"} type={type} placeholder={placeholder} />
      </div>
    </div>
    """
  end
end
```

### Imezimwa

Sehemu iliyozimwa haiwezi kulengwa wala kubadilishwa.

```elixir
defmodule MyAppWeb.InputDisabled do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Input
  import MyAppWeb.Components.UI.Label

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <.input
        id={"#{@id}-bare"}
        disabled
        aria-label="Email"
        placeholder="Email"
      />
      <div class="group grid gap-2" data-disabled="true">
        <.label for={"#{@id}-labelled"}>
          Email, dimmed with its input
        </.label>
        <.input
          id={"#{@id}-labelled"}
          disabled
          value="name@example.com"
        />
      </div>
    </div>
    """
  end
end
```

### Si sahihi

Kosa linabadilisha mpaka kuwa rangi ya hatari na linasomwa pamoja na sehemu ya kuandika.

```elixir
defmodule MyAppWeb.InputInvalid do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Input

  @impl true
  def update(assigns, socket) do
    socket = assign(socket, assigns)

    {:ok,
     socket
     |> assign_new(:errors, fn ->
       ["Enter an address like name@example.com."]
     end)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.field :let={c} id={"#{@id}-email"} label="Email" errors={@errors}>
        <.input {c} name="email" type="email" value="name@" />
      </.field>
    </div>
    """
  end
end
```

### Faili

Sehemu ya faili inabaki na kichaguzi cha kivinjari ndani ya umbo lile lile.

```elixir
defmodule MyAppWeb.InputFile do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Input

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.field
        :let={c}
        id={"#{@id}-logo"}
        label="Logo"
        description="PNG or SVG, up to 1 MB."
      >
        <.input {c} name="logo" type="file" accept="image/png,image/svg+xml" />
      </.field>
    </div>
    """
  end
end
```

### Kwenye mstari mmoja na kitufe

Sehemu ya kuandika na kitufe kwenye mstari mmoja, kwa utafutaji au kujiunga.

```elixir
defmodule MyAppWeb.InputInline do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Input

  @impl true
  def render(assigns) do
    ~H"""
    <form id={@id} class="flex w-full max-w-sm items-center gap-2" onsubmit="return false">
      <.input
        name="email"
        type="email"
        aria-label="Email"
        placeholder="name@example.com"
      />
      <.button type="submit">Subscribe</.button>
    </form>
    """
  end
end
```

### Gridi

Uga fupi zinakaa bega kwa bega, na kupangana wima kwenye simu.

```elixir
defmodule MyAppWeb.InputGrid do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Input

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-md gap-4 sm:grid-cols-2">
      <.field :let={c} id={"#{@id}-first"} label="First name">
        <.input {c} name="first" autocomplete="given-name" />
      </.field>
      <.field :let={c} id={"#{@id}-last"} label="Last name">
        <.input {c} name="last" autocomplete="family-name" />
      </.field>
    </div>
    """
  end
end
```

### Inahitajika

Sifa ya required inapelekwa kwenye sehemu ya kuandika. Iseme kwa maneno pia, si kwa alama peke yake.

```elixir
defmodule MyAppWeb.InputRequired do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Input

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.field :let={c} id={"#{@id}-phone"} label="Phone number (required)">
        <.input {c} name="phone" type="tel" autocomplete="tel" required />
      </.field>
    </div>
    """
  end
end
```

### Na alama

Alama kando ya lebo inaonyesha kuwa uga ni mpya au si wa lazima.

```elixir
defmodule MyAppWeb.InputBadge do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Badge
  import MyAppWeb.Components.UI.Input
  import MyAppWeb.Components.UI.Label

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-2">
      <div class="flex items-center gap-2">
        <.label for={"#{@id}-code"}>Discount code</.label>
        <.badge variant="secondary" class="ms-auto">Optional</.badge>
      </div>
      <.input id={"#{@id}-code"} name="code" />
    </div>
    """
  end
end
```

### Kikundi cha sehemu ya kuandika

Weka aikoni, kipimo au kitufe ndani ya umbo.

```elixir
defmodule MyAppWeb.InputInputGroup do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.InputGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.input_group>
        <.input_group_input
          name="q"
          aria-label="Search orders"
          placeholder="Search orders"
        />
        <.input_group_addon><.icon name="search" /></.input_group_addon>
      </.input_group>
    </div>
    """
  end
end
```

### Kundi la vitufe

Unganisha sehemu ya kuandika na kitufe chake kuwa kidhibiti kimoja.

```elixir
defmodule MyAppWeb.InputButtonGroup do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.ButtonGroup
  import MyAppWeb.Components.UI.Input

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.button_group label="Track a parcel" class="w-full">
        <.input
          name="parcel"
          aria-label="Parcel number"
          placeholder="Parcel number"
        />
        <.button variant="outline">Track</.button>
      </.button_group>
    </div>
    """
  end
end
```

### Ndani ya fomu

Seva inakagua unapoandika na unapotuma, na kuonyesha makosa chini ya uga.

```elixir
defmodule MyAppWeb.InputForm do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Input

  @impl true
  def update(assigns, socket) do
    socket = assign(socket, assigns)

    {:ok,
     socket
     |> assign_new(:form, fn -> to_form(%{}, as: "contact") end)
     |> assign_new(:saved, fn -> false end)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.form
        for={@form}
        id={"#{@id}-form"}
        phx-change="validate"
        phx-submit="save"
        phx-target={@myself}
        class="grid gap-4"
      >
        <.field :let={c} field={@form[:email]} label="Email">
          <.input {c} type="email" />
        </.field>
        <.button type="submit" class="w-fit">Send link</.button>
        <p :if={@saved} role="status" class="text-sm font-medium">
          Check your inbox.
        </p>
      </.form>
    </div>
    """
  end

  @impl true
  def handle_event("validate", %{"contact" => params}, socket),
    do: {:noreply, assign(socket, saved: false, form: check(params))}

  def handle_event("save", %{"contact" => params}, socket) do
    params = Map.reject(params, fn {key, _} -> String.starts_with?(key, "_unused_") end)
    form = check(params)
    {:noreply, assign(socket, form: form, saved: form.errors == [])}
  end

  defp check(params) do
    errors =
      if String.contains?(params["email"] || "", "@"),
        do: [],
        else: [email: {"has invalid format", [validation: :format]}]

    to_form(params, as: "contact", errors: errors)
  end
end
```

### Mionekano

Mpaka, usuli wa kijivu au mstari mmoja chini, na urefu mwingine wa aina mbili.

```elixir
defmodule MyAppWeb.InputLooks do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Input
  import MyAppWeb.Components.UI.Label

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <div class="grid gap-2">
        <.label for={"#{@id}-outline"}>Outline</.label>
        <.input
          id={"#{@id}-outline"}
          variant="outline"
          placeholder="Your name"
        />
      </div>
      <div class="grid gap-2">
        <.label for={"#{@id}-filled"}>Filled</.label>
        <.input
          id={"#{@id}-filled"}
          variant="filled"
          placeholder="Your name"
        />
      </div>
      <div class="grid gap-2">
        <.label for={"#{@id}-underline"}>Underline</.label>
        <.input
          id={"#{@id}-underline"}
          variant="underline"
          placeholder="Your name"
        />
      </div>
      <div class="grid gap-2">
        <.label for={"#{@id}-small"}>Small</.label>
        <.input id={"#{@id}-small"} size="sm" placeholder="Your name" />
      </div>
      <div class="grid gap-2">
        <.label for={"#{@id}-large"}>Large</.label>
        <.input id={"#{@id}-large"} size="lg" placeholder="Your name" />
      </div>
    </div>
    """
  end
end
```

### Kulia kwenda kushoto

Maandishi yanaanzia kulia na lebo inayafuata.

```elixir
defmodule MyAppWeb.InputRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Input

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" lang="ar" class="w-full max-w-sm">
      <.field
        :let={c}
        id={"#{@id}-name"}
        label="اسم المتجر"
        description="يظهر على كل إيصال."
      >
        <.input {c} name="shop_ar" placeholder="متجر الزاوية" />
      </.field>
    </div>
    """
  end
end
```

## Kuhusu

HTML tu, hakuna JavaScript. Inatoa `<input>` asilia, kwa hiyo uhariri wa maandishi, ujazaji wa kiotomatiki, ukaguzi na vitufe vya kivinjari vyote vinafanya kazi. Haitaji mtindo wa APG.

`type` ni mojawapo ya aina za maandishi (`text`, `email`, `password`, `number`, `search`, `tel`, `url`, `date`, `time`, `datetime-local`, `file`). Orodha ya kuchagua, kisanduku cha kuteua na uga wa mistari mingi ni vijenzi vyake vyenyewe.

Umbo ni la shadcn: `h-9 w-full rounded-md border border-input bg-transparent px-3 py-1 shadow-xs`, umbo lile lile la kitufe cha orodha ya kuchagua, kwa hiyo vikiwa kwenye safu moja vinalingana. `size="sm"` inatoa `h-8`.

`variant` ni mwonekano wa umbo: `outline` (mpaka, wa kawaida), `filled` (usuli wa kijivu) au `underline` (mstari mmoja chini). `size` ni `sm`, `default` au `lg`. Majina ni yale yale kwenye `input`, `textarea`, `native_select`, `number_input`, `password_input` na `phone_input`, kwa hiyo sehemu za fomu moja zinaweza kufanana.

Ukiweka `field={@form[:email]}`, id, jina na thamani vinatoka kwenye uga wa fomu. Uga ukiwa umetumika na una makosa, kidhibiti kinapata `aria-invalid="true"` na mpaka wa rangi ya hatari. Ndani ya `<.field>` lebo, maelezo na maandishi ya kosa vinaunganishwa kwa ajili yako:

```heex
<.field :let={c} field={@form[:email]} label="Barua pepe">
  <.input {c} type="email" autocomplete="email" />
</.field>
```

Sehemu ya kuandika peke yake inahitaji jina kwa teknolojia saidizi: `<.label for={id}>`, au `aria-label` kwenye sifa.

Kitovu cha kibodi: uga wa maandishi unabaki na `outline-none` na unachora duara la ndani la 1.5 px kwa rangi kamili ya `--ring`, badala ya duara la shadcn la 3 px lenye uwazi wa nusu, ambalo halifikii utofautishaji wa 3:1 ambao WCAG inataka kwa kiashiria cha kitovu.

## Marejeo ya API

### `<.input>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` | `string` | `nil` | id ya kidhibiti. Ukiweka `field`, inachukuliwa kutoka kwenye uga. |
| `name` | `string` | `—` | jina ambalo kivinjari kinatuma. Ukiweka `field`, linatoka kwenye uga. |
| `value` | `any` | `—` | thamani ya sasa. Ukiweka `field`, inatoka kwenye uga. Haitumiki kwa `type="file"`. |
| `field` | `Phoenix.HTML.FormField` | `—` | uga wa fomu, kama `@form[:email]`. Unatoa id, jina, thamani na `aria-invalid`. |
| `type` | `"text" \| "email" \| "password" \| "number" \| "search" \| "tel" \| "url" \| "date" \| "time" \| "datetime-local" \| "file"` | `"text"` | aina ya sehemu ya kuandika: `text` (kawaida), `email`, `password`, `number`, `search`, `tel`, `url`, `date`, `time`, `datetime-local` au `file`. |
| `variant` | `"outline" \| "filled" \| "underline"` | `"outline"` | mwonekano wa umbo: `outline` ina mpaka, `filled` ina usuli wa kijivu na `underline` ina mstari mmoja chini. Majina ni yale yale kwenye kila sehemu ya maandishi. |
| `size` | `"default" \| "sm" \| "lg"` | `"default"` | `default` ni `h-9` (px 36), `sm` ni `h-8` na `lg` ni `h-10`. |
| `disabled` | `boolean` | `false` | inazima sehemu ya kuandika. |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa baada ya madarasa ya msingi, kwa hiyo yako yanashinda. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye `input`: `placeholder`, `autocomplete`, `aria-*` (kama `aria-describedby`), `phx-*`. |

## Kibodi

Mtindo: hakuna

Haina vitufe vyake yenyewe. Vitufe vya kuhariri maandishi vya kivinjari vinatumika.
