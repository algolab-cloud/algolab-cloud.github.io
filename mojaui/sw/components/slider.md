# Slider

Kitelezi cha namba moja, au mbili na zaidi, cha mlalo au wima, juu ya input asilia za range ambazo fomu huzisoma.

```elixir
defmodule MyAppWeb.SliderWithField do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Slider

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :errors, ["Pick at least 20."])

    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-8">
      <.field
        :let={c}
        id={"#{@id}-volume"}
        label="Volume"
        description="How loud the alarm rings."
      >
        <.slider {c} name="volume" value={60} />
      </.field>

      <.field
        :let={c}
        id={"#{@id}-radius"}
        label="Search radius"
        errors={@errors}
      >
        <.slider {c} name="radius" value={10} />
      </.field>
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add slider
```

## Matumizi

```heex
<.slider id="volume" name="volume" value={40} aria-label="Sauti" />
```

Orodha ya namba hutoa kishikio kwa kila moja. Ndani ya fomu, uga hushika orodha hiyo, na seva huipata ikianza na ndogo:

```heex
<.field :let={c} field={@form[:price]} label="Bei">
  <.slider {c} min={0} max={500} step={10} min_distance={50} />
</.field>
```

```elixir
def handle_event("filter", %{"filter" => %{"price" => [low, high]}}, socket) do
```

`phx-change` ya fomu hufanya kazi kishikio kinaposogea. Ongeza `phx-debounce` kwenye kitelezi kila badiliko likihitaji kuuliza hifadhidata.

## Wima

```heex
<.slider id="low" name="low" value={60} orientation="vertical" aria-label="Sauti nene" />
```

## Ufikikaji

Kila kishikio ni input asilia ya range: hufikiwa kwa `Tab`, husogezwa kwa vitufe vya mshale na kina jina lake. Kipe kitelezi lebo, field au `aria-label`; vikiwa vishikio kadhaa, hilo ni jina la kundi. Onyesha namba kama maandishi karibu na kitelezi inapokuwa muhimu.

## Mifano

### Kitelezi

Chagua thamani kwa kuburuta, kwa hatua au bila.

```elixir
defmodule MyAppWeb.SliderBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Slider

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-8">
      <.slider
        id={"#{@id}-volume"}
        name="volume"
        value={50}
        min={0}
        max={100}
        step={1}
        aria-label="Volume"
      />
      <.slider
        id={"#{@id}-steps"}
        name="steps"
        value={25}
        min={0}
        max={100}
        step={25}
        aria-label="Brightness, in steps of 25"
      />
    </div>
    """
  end
end
```

### Vishikio viwili

Orodha ya namba mbili hutoa kiwango. Fomu hutuma zote mbili, ndogo kwanza.

```elixir
defmodule MyAppWeb.SliderTwoHandles do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Slider

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:form, fn -> to_form(%{"price" => ["20", "65"]}, as: "filter") end)}
  end

  @impl true
  def handle_event("change", %{"filter" => params}, socket) do
    {:noreply, assign(socket, :form, to_form(params, as: "filter"))}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.form for={@form} id={"#{@id}-form"} phx-change="change" phx-target={@myself}>
        <.field
          :let={c}
          field={@form[:price]}
          id={"#{@id}-price"}
          label="Price"
          description={
            gettext("From %{low} to %{high} thousand shillings.",
              low: Enum.at(@form[:price].value, 0),
              high: Enum.at(@form[:price].value, 1)
            )
          }
        >
          <.slider {c} step={5} min_distance={10} />
        </.field>
      </.form>
    </div>
    """
  end
end
```

### Vishikio kadhaa

Kishikio kimoja kwa kila namba ya orodha, kila kimoja na jina lake.

```elixir
defmodule MyAppWeb.SliderSeveral do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Slider

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.slider
        id={"#{@id}-levels"}
        name="levels"
        value={[15, 40, 80]}
        aria-label="Stock levels"
        labels={[
          "Order again",
          "Enough",
          "Too much"
        ]}
      />
    </div>
    """
  end
end
```

### Wima

Thamani ndogo zaidi iko chini. Kishikio kimoja au kadhaa.

```elixir
defmodule MyAppWeb.SliderVertical do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Slider

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full justify-center gap-10">
      <.slider
        id={"#{@id}-low"}
        name="low"
        value={60}
        orientation="vertical"
        aria-label="Low tones"
      />
      <.slider
        id={"#{@id}-high"}
        name="high"
        value={30}
        orientation="vertical"
        aria-label="High tones"
      />
      <.slider
        id={"#{@id}-heat"}
        name="heat"
        value={[25, 75]}
        orientation="vertical"
        aria-label="Temperature"
      />
    </div>
    """
  end
end
```

### Pamoja na thamani yake

Namba iliyo juu ya kitelezi hutoka kwa seva kila kinaposogea.

```elixir
defmodule MyAppWeb.SliderRange do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.Slider

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:form, fn -> to_form(%{"budget" => "250"}, as: "plan") end)}
  end

  # The browser has nothing to show the number with, so the server does: every
  # move of the thumb is a `phx-change`, and the page renders the value it sent.
  @impl true
  def handle_event("change", %{"plan" => params}, socket) do
    {:noreply, assign(socket, :form, to_form(params, as: "plan"))}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.form
        for={@form}
        id={"#{@id}-form"}
        phx-change="change"
        phx-target={@myself}
        class="grid gap-4"
      >
        <div class="flex items-center justify-between gap-4">
          <.label for={"#{@id}-budget"}>Budget</.label>
          <output
            id={"#{@id}-output"}
            for={"#{@id}-budget"}
            class="text-sm text-muted-foreground tabular-nums"
          >
            {@form[:budget].value}
          </output>
        </div>
        <.slider
          field={@form[:budget]}
          id={"#{@id}-budget"}
          min={0}
          max={500}
          step={10}
        />
      </.form>
    </div>
    """
  end
end
```

### Imezimwa

Kitelezi kisichosogezwa.

```elixir
defmodule MyAppWeb.SliderDisabled do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Slider

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.slider
        id={"#{@id}-volume"}
        name="volume"
        value={40}
        disabled
        aria-label="Volume, locked"
      />
    </div>
    """
  end
end
```

### Alama, kiputo, ukubwa na rangi

Alama zenye maandishi chini yake, namba kwenye mpini, ukubwa tatu na rangi nne.

```elixir
defmodule MyAppWeb.SliderMarks do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.Slider

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-8 px-4">
      <div class="grid gap-3">
        <.label for={"#{@id}-battery"}>Battery limit</.label>
        <.slider
          id={"#{@id}-battery"}
          name="battery"
          value={75}
          step={25}
          size="lg"
          tone="success"
          bubble="always"
          suffix="%"
          marks={[{0, "0%"}, {25, nil}, {50, "50%"}, {75, nil}, {100, "100%"}]}
        />
      </div>
      <div class="grid gap-3">
        <.label for={"#{@id}-volume"}>Volume</.label>
        <.slider id={"#{@id}-volume"} name="volume" value={30} size="sm" bubble="active" />
      </div>
    </div>
    """
  end
end
```

### Kulia kwenda kushoto

Thamani ndogo zaidi iko kulia, na kuburuta hufuata kielekezi.

```elixir
defmodule MyAppWeb.SliderRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Slider

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" lang="ar" class="grid w-full max-w-sm gap-8">
      <.slider
        id={"#{@id}-volume"}
        name="volume"
        value={30}
        aria-label="مستوى الصوت"
      />
      <.slider
        id={"#{@id}-price"}
        name="price"
        value={[10, 40]}
        aria-label="السعر"
        labels={["أدنى سعر", "أعلى سعر"]}
      />
    </div>
    """
  end
end
```

## Kuhusu

Kikiwa na namba moja ni HTML tu, hakuna JavaScript. Kinatoa `<input type="range">` asilia, kwa hiyo vitufe vya mshale, `Home`, `End` na `PageUp`/`PageDown` vinakisogeza, mguso unakiburuza, fomu inakituma, na kisoma-skrini kinatangaza thamani yake bila msaada wowote. Njia na kitovu vinachorwa kwa pseudo-elements za vitelezi za kivinjari.

Umbo ni la shadcn: njia ya `h-1.5` yenye pembe za duara kwa `bg-muted`, sehemu iliyojazwa ya `bg-primary` hadi kitovuni, na kitovu cha duara cha `size-4` chenye mpaka wa `border-primary`.

```heex
<.slider id="volume" name="volume" value={40} min={0} max={100} step={5} aria-label="Sauti" />
```

Ukiweka `field={@form[:volume]}`, id, jina na thamani vinatoka kwenye uga wa fomu. Ndani ya `<.field>` lebo, maelezo na maandishi ya kosa vinaunganishwa kwa ajili yako:

```heex
<.field :let={c} field={@form[:volume]} label="Sauti">
  <.slider {c} min={0} max={100} />
</.field>
```

### Vishikio viwili au zaidi

Toa orodha, na kila namba ndani yake hupata kishikio chake:

```heex
<.slider id="price" name="price" value={[20, 80]} min_distance={5} aria-label="Bei" />
```

Kila kishikio pia ni input asilia ya range, kwa hiyo vitufe, fomu na kisoma-skrini hufanya kazi vilevile. Fomu hupata orodha: jina hutumwa kama `price[]`, thamani moja kwa kila kishikio, ndogo kwanza. Ukitumia `field`, uga wa fomu uwe na orodha. Kishikio husimama kwa jirani yake, au `min_distance` kabla yake.

Hook ndogo iliyowekwa pamoja (`phx-hook=".Slider"`) husogeza vishikio na sehemu iliyojazwa ndani ya kivinjari, na kubonyeza njia huchukua kishikio kilicho karibu zaidi. Kwa hiyo vitelezi hivi vinahitaji `id`. `id` ni ya input ya kwanza, kwa ajili ya lebo; zinazofuata ni `<id>-2`, `<id>-3`, na kisanduku kinachozizunguka ni `<id>-slider`.

`aria-label` hulipa kundi jina, na kila kishikio kina jina ndani yake: "Thamani ndogo zaidi" na "Thamani kubwa zaidi" vikiwa viwili. `labels` hutoa majina yako mwenyewe.

### Wima

`orientation="vertical"` husimamisha kitelezi, thamani ndogo zaidi ikiwa chini. Hujaza urefu wa kisanduku chake na huwa na angalau 11rem; `class` huweka urefu mwingine (`h-60 min-h-0`).

### Ukubwa, rangi, alama na thamani

`size` ni `sm`, `default` au `lg`, na `tone` ni rangi ya sehemu iliyojazwa. `marks` inachora mstari mdogo kwenye kila namba unayotoa, na maandishi chini yake ukitoa `{namba, maandishi}`; alama hazishiki kishikio, `step` ndiyo inayofanya hivyo. `bubble` inaonyesha namba kwenye kishikio: `active` kishikio kikiwa na kitovu, `always` wakati wote, na `suffix` baada yake (`"%"`), ambayo kisoma-skrini pia kinaisoma.

Ukiweka mojawapo ya hizi kitelezi kinachorwa kama chenye vishikio kadhaa, na hook, kwa hiyo kinahitaji `id`.

### Sehemu iliyojazwa

Hii inahusu kitelezi cha mlalo chenye kishikio kimoja; vingine hurekebisha sehemu iliyojazwa vyenyewe.

Firefox inachora sehemu iliyojazwa ya njia yenyewe, na inaiweka chini ya kitovu kinaposogea. Chrome na Safari hazina pseudo-element kama hiyo, kwa hiyo sehemu iliyojazwa inafuata thamani ambayo seva ilichora mwisho. Kwenye fomu ya LiveView yenye `phx-change` hiyo ni kila mwendo wa kitovu, kwa hiyo vyote viwili vinakubaliana daima; kwenye fomu ya kawaida isiyo na `phx-change`, sehemu iliyojazwa inabaki mahali thamani ilipoanzia hadi ukurasa uchorwe tena. Ili kuonyesha namba kando ya kitelezi, ichore kutoka tukio lile lile la `phx-change`: kivinjari hakina cha kuonyesha namba nacho.

Kitelezi kinahitaji jina: `<.label for={id}>`, `<.field>`, au `aria-label` kwenye sifa.

## Marejeo ya API

### `<.slider>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` | `string` | `nil` | id ya kitelezi. Inahitajika kwa vishikio kadhaa na kwa wima. Ukiweka `field`, inachukuliwa kutoka kwenye uga. |
| `name` | `string` | `—` | jina ambalo kivinjari kinatuma. Ukiweka `field`, linatoka kwenye uga. |
| `value` | `any` | `—` | namba ya sasa, au orodha ya namba, kishikio kimoja kwa kila moja. Bila hiyo kitovu kinaanzia katikati, kama cha kivinjari. Ukiweka `field`, inatoka kwenye uga. |
| `field` | `Phoenix.HTML.FormField` | `—` | uga wa fomu, kama `@form[:volume]`. Unatoa id, jina, thamani na `aria-invalid`. |
| `min` | `any` | `0` | thamani ya chini (kawaida 0). |
| `max` | `any` | `100` | thamani ya juu (kawaida 100). |
| `step` | `any` | `1` | hatua ya kila mwendo (kawaida 1). |
| `orientation` | `"horizontal" \| "vertical"` | `"horizontal"` | `horizontal` (kawaida) au `vertical`. |
| `min_distance` | `any` | `0` | umbali mdogo zaidi kati ya vishikio viwili jirani (kawaida 0). Tumia kizidishio cha `step`. |
| `labels` | `list` | `nil` | majina ya vishikio, kidogo kwanza. |
| `size` | `"sm" \| "default" \| "lg"` | `"default"` | kishikio cha px 12 (`sm`), px 16 (`default`) au px 24 (`lg`), na njia inayolingana. |
| `tone` | `"primary" \| "neutral" \| "success" \| "destructive"` | `"primary"` | rangi ya sehemu iliyojazwa: `primary`, `neutral`, `success` au `destructive`. |
| `marks` | `list` | `[]` | namba za kuwekewa alama kwenye njia, au `{namba, maandishi}`. |
| `bubble` | `"none" \| "active" \| "always"` | `"none"` | inaonyesha namba kwenye kishikio: `none`, `active` (kikiwa na kitovu) au `always`. |
| `suffix` | `string` | `nil` | inaandikwa baada ya namba, kama `%`. |
| `disabled` | `boolean` | `false` | inazima kitelezi. |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa baada ya madarasa ya msingi, kwa hiyo yako yanashinda. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye `input`: `aria-label`, `aria-valuetext`, `aria-*` nyingine, `phx-*`. |

## Kibodi

Mtindo: Slider

| Kitufe | Kitendo |
| --- | --- |
| `ArrowRight`, `ArrowUp` | Huongeza thamani kwa `step` moja |
| `ArrowLeft`, `ArrowDown` | Hupunguza thamani kwa `step` moja |
| `Home` | Huweka thamani ya chini |
| `End` | Huweka thamani ya juu |
| `PageUp`, `PageDown` | Huongeza au kupunguza thamani kwa hatua kubwa zaidi |
| `Tab` | Huenda kwenye kishikio kinachofuata, vikiwa kadhaa |
