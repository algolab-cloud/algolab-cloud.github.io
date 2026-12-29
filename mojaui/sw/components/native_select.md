# Native Select

Orodha ya kuchagua ya kivinjari chenyewe katika umbo la shadcn, yenye kishale cha Lucide na id, jina, thamani na hali ya kosa kutoka kwa uga wa fomu.

```elixir
defmodule MyAppWeb.NativeSelectBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.NativeSelect

  @impl true
  def render(assigns) do
    assigns =
      assign(assigns, :fruits, [
        {"Apple", "apple"},
        {"Banana", "banana"},
        {"Mango", "mango"},
        {"Orange", "orange"}
      ])

    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <div class="grid gap-2">
        <.label for={"#{@id}-fruit"}>Fruit</.label>
        <.native_select
          id={"#{@id}-fruit"}
          name="fruit"
          options={@fruits}
          prompt="Choose a fruit"
        />
      </div>
      <div class="grid gap-2">
        <.label for={"#{@id}-small"}>Small</.label>
        <.native_select
          id={"#{@id}-small"}
          name="small"
          size="sm"
          value="banana"
          options={@fruits}
        />
      </div>
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add native_select
```

## Matumizi

```heex
<.native_select name="town" prompt="Chagua mji" options={["Arusha", "Dodoma", "Mbeya"]} aria-label="Mji" />
```

Unaweza pia kuandika chaguo mwenyewe kwa `native_select_option/1` na `native_select_optgroup/1`.

## Muundo

```text
native_select
└── native_select_optgroup
    └── native_select_option
```

## Native select au select

Native select inatumia kichaguzi cha simu chenyewe na inafanya kazi bila hati. Tumia `select/1` chaguo zinapohitaji aikoni, mistari miwili au orodha yenye mtindo.

## Mifano

### Pamoja na makundi

Chaguo chini ya vichwa.

```elixir
defmodule MyAppWeb.NativeSelectGroups do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.NativeSelect

  @impl true
  def render(assigns) do
    assigns =
      assign(assigns, :food, [
        {"Fruit",
         [
           {"Apple", "apple"},
           {"Banana", "banana"},
           {"Mango", "mango"}
         ]},
        {"Vegetables",
         [
           {"Carrot", "carrot"},
           {"Spinach", "spinach"}
         ]}
      ])

    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <div class="grid gap-2">
        <.label for={"#{@id}-options"}>Food, from options</.label>
        <.native_select
          id={"#{@id}-options"}
          name="food"
          options={@food}
          prompt="Choose a food"
        />
      </div>

      <div class="grid gap-2">
        <.label for={"#{@id}-parts"}>Food, from parts</.label>
        <.native_select id={"#{@id}-parts"} name="food_parts">
          <.native_select_optgroup label="Fruit">
            <.native_select_option value="apple">
              Apple
            </.native_select_option>
            <.native_select_option value="banana" disabled>
              Banana, sold out
            </.native_select_option>
          </.native_select_optgroup>
          <.native_select_optgroup label="Vegetables">
            <.native_select_option value="carrot">
              Carrot
            </.native_select_option>
          </.native_select_optgroup>
        </.native_select>
      </div>
    </div>
    """
  end
end
```

### Imezimwa

Orodha iliyozimwa.

```elixir
defmodule MyAppWeb.NativeSelectDisabled do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.NativeSelect

  @impl true
  def render(assigns) do
    assigns =
      assign(assigns, :fruits, [
        {"Apple", "apple"},
        {"Banana", "banana"}
      ])

    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <.native_select
        id={"#{@id}-bare"}
        disabled
        options={@fruits}
        aria-label="Fruit"
      />
      <div class="group grid gap-2" data-disabled="true">
        <.label for={"#{@id}-labelled"}>
          Fruit, dimmed with its select
        </.label>
        <.native_select id={"#{@id}-labelled"} disabled value="banana" options={@fruits} />
      </div>
    </div>
    """
  end
end
```

### Si sahihi

Chaguo lisilofanywa linaonyesha mpaka wa hatari na kusema cha kuchagua.

```elixir
defmodule MyAppWeb.NativeSelectInvalid do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.NativeSelect

  @impl true
  def update(assigns, socket) do
    socket = assign(socket, assigns)

    {:ok,
     socket
     |> assign_new(:errors, fn -> ["Choose a town."] end)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xs">
      <.field :let={c} id={"#{@id}-town"} label="Town" errors={@errors}>
        <.native_select
          {c}
          name="town"
          prompt="Choose a town"
          options={["Arusha", "Dodoma", "Mbeya", "Mwanza"]}
        />
      </.field>
    </div>
    """
  end
end
```

### Ndani ya uga

Ndani ya uga, pamoja na kosa lake.

```elixir
defmodule MyAppWeb.NativeSelectWithField do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Input
  import MyAppWeb.Components.UI.NativeSelect

  @impl true
  def render(assigns) do
    assigns =
      assigns
      |> assign(:errors, ["Choose a country."])
      |> assign(:countries, [
        {"Kenya", "ke"},
        {"Tanzania", "tz"},
        {"Uganda", "ug"}
      ])

    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-8">
      <.field :let={c} id={"#{@id}-name"} label="Name">
        <.input {c} name="name" />
      </.field>

      <.field
        :let={c}
        id={"#{@id}-home"}
        label="Home country"
        description="Where you live now."
      >
        <.native_select {c} name="home" value="tz" options={@countries} />
      </.field>

      <.field
        :let={c}
        id={"#{@id}-work"}
        label="Work country"
        errors={@errors}
      >
        <.native_select
          {c}
          name="work"
          options={@countries}
          prompt="Choose a country"
        />
      </.field>
    </div>
    """
  end
end
```

### Mionekano

Mionekano ya sehemu ya kuandika.

```elixir
defmodule MyAppWeb.NativeSelectLooks do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.NativeSelect

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <div class="grid gap-2">
        <.label for={"#{@id}-outline"}>Outline</.label>
        <.native_select
          id={"#{@id}-outline"}
          name="outline"
          variant="outline"
          options={[
            {"Cash", "cash"},
            {"Card", "card"}
          ]}
        />
      </div>
      <div class="grid gap-2">
        <.label for={"#{@id}-filled"}>Filled</.label>
        <.native_select
          id={"#{@id}-filled"}
          name="filled"
          variant="filled"
          options={[
            {"Cash", "cash"},
            {"Card", "card"}
          ]}
        />
      </div>
      <div class="grid gap-2">
        <.label for={"#{@id}-underline"}>Underline</.label>
        <.native_select
          id={"#{@id}-underline"}
          name="underline"
          variant="underline"
          options={[
            {"Cash", "cash"},
            {"Card", "card"}
          ]}
        />
      </div>
    </div>
    """
  end
end
```

### Kulia kwenda kushoto

Mshale unahamia upande wa kushoto.

```elixir
defmodule MyAppWeb.NativeSelectRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.NativeSelect

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" lang="ar" class="w-full max-w-xs">
      <.native_select
        id={"#{@id}-city"}
        name="city_ar"
        aria-label="المدينة"
        options={[{"دار السلام", "dar"}, {"أروشا", "arusha"}]}
      />
    </div>
    """
  end
end
```

## Kuhusu

HTML tu, hakuna JavaScript, na njia nyepesi zaidi ya kuchagua chaguo moja kutoka kwenye orodha. Inatoa `<select>` asilia yenye `appearance-none` na `chevron-down` ya Lucide juu ya ukingo wake wa mwisho, kamwe si kishale cha kivinjari. Orodha ya kivinjari chenyewe inafunguka kwa kubofya, na kwenye simu ni kichaguzi cha mfumo. Tumia `select` orodha ikihitaji utafutaji, aikoni au vipengele maalum; tumia hiki orodha asilia ikitosha, fomu ikihitaji kufanya kazi bila skripti, au ukurasa ukihitaji kubaki mdogo.

Umbo ni lile lile la `input` na la kitufe cha `select`: `h-9 w-full rounded-md border border-input bg-transparent px-3 py-2 text-sm shadow-xs`, kwa hiyo vitatu vinalingana kwenye safu moja. `size="sm"` inatoa `h-8`.

Toa chaguo kama `options`, kwa namna ambazo `Phoenix.HTML.Form.options_for_select/2` inakubali: `["Tufaha", "Ndizi"]`, `[{"Tufaha", "apple"}]`, `[Tufaha: "apple"]`, au makundi `[{"Matunda", [{"Tufaha", "apple"}]}]`. `prompt` inaongeza chaguo tupu la kwanza. Au andika `<.native_select_option>` na `<.native_select_optgroup>` kwenye kizuizi cha ndani.

```heex
<.native_select id="fruit" name="fruit" value="banana" options={["Tufaha", "Ndizi"]} />
```

`variant` ni mwonekano wa umbo: `outline` (mpaka, wa kawaida), `filled` (usuli wa kijivu) au `underline` (mstari mmoja chini). `size` ni `sm`, `default` au `lg`. Majina ni yale yale kwenye `input`, `textarea`, `native_select`, `number_input`, `password_input` na `phone_input`, kwa hiyo sehemu za fomu moja zinaweza kufanana.

Ukiweka `field={@form[:fruit]}`, id, jina na thamani iliyochaguliwa vinatoka kwenye uga wa fomu. Uga ukiwa umetumika na una makosa, orodha inapata `aria-invalid="true"` na mpaka wa rangi ya hatari. Ndani ya `<.field>` lebo, maelezo na maandishi ya kosa vinaunganishwa kwa ajili yako:

```heex
<.field :let={c} field={@form[:fruit]} label="Tunda">
  <.native_select {c} options={["Tufaha", "Ndizi"]} />
</.field>
```

`form/3` ya `LiveViewTest` inaweza kuendesha orodha asilia kama inavyoendesha kidhibiti chochote cha fomu.

## Marejeo ya API

### `<.native_select>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` | `string` | `nil` | id ya orodha. Ukiweka `field`, inachukuliwa kutoka kwenye uga. |
| `name` | `string` | `—` | jina ambalo kivinjari kinatuma. Ukiweka `field`, linatoka kwenye uga. |
| `value` | `any` | `—` | thamani iliyochaguliwa, au orodha yake ukiweka `multiple`. Ukiweka `field`, inatoka kwenye uga. |
| `field` | `Phoenix.HTML.FormField` | `—` | uga wa fomu, kama `@form[:fruit]`. Unatoa id, jina, thamani na `aria-invalid`. |
| `options` | `list` | `[]` | kama `Phoenix.HTML.Form.options_for_select/2`: maandishi, `{lebo, thamani}`, orodha ya keyword, au `{kundi, chaguo}`. |
| `prompt` | `string` | `nil` | inaongeza chaguo tupu la kwanza lenye maandishi haya, kama "Chagua tunda". |
| `variant` | `"outline" \| "filled" \| "underline"` | `"outline"` | mwonekano wa umbo: `outline` ina mpaka, `filled` ina usuli wa kijivu na `underline` ina mstari mmoja chini. Majina ni yale yale kwenye kila sehemu ya maandishi. |
| `size` | `"default" \| "sm" \| "lg"` | `"default"` | `default` ni `h-9` (px 36), `sm` ni `h-8` na `lg` ni `h-10`. |
| `multiple` | `boolean` | `false` | inaruhusu kuchagua zaidi ya moja. |
| `disabled` | `boolean` | `false` | inazima orodha. |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa baada ya madarasa ya msingi, kwenye `select`. |
| `wrapper_class` | `any` | `nil` | madarasa ya ziada ya kifuniko. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye `select`: `aria-*` (kama `aria-label`), `phx-*`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` |  | `native_select_option/1` na `native_select_optgroup/1`, baada ya `options` zozote. |

### `<.native_select_option>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye `option`: `value`, `disabled`, `selected`, `label`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maandishi ya chaguo. |

### `<.native_select_optgroup>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye `optgroup`: `label`, `disabled`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | chaguo za kundi. |

## Kibodi

Mtindo: hakuna

Vitufe vya orodha ya kivinjari chenyewe vinatumika: vitufe vya mshale vinabadilisha chaguo lililochaguliwa, `Space` au `Alt+ArrowDown` inafungua orodha, na kuandika herufi kunaruka hadi chaguo linalolingana.
