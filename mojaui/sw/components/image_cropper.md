# Image Cropper

Picha inayokatwa kabla ya kupakiwa: inasogezwa, inakuzwa, inanyooshwa, inazungushwa na kugeuzwa nyuma ya fremu.

```elixir
defmodule MyAppWeb.ImageCropperAvatar do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ImageCropper

  def mount(socket) do
    {:ok,
     allow_upload(socket, :photo,
       accept: ~w(.jpg .jpeg .png),
       max_entries: 1,
       auto_upload: true,
       progress: &stored/3
     )}
  end

  def handle_event("change", _params, socket), do: {:noreply, socket}

  # An app copies the file to its storage here. This page keeps none.
  defp stored(:photo, entry, socket) do
    if entry.done?, do: consume_uploaded_entry(socket, entry, fn _file -> {:ok, nil} end)
    {:noreply, socket}
  end

  def render(assigns) do
    ~H"""
    <form id={@id} phx-change="change" phx-target={@myself} class="w-full max-w-lg">
      <.image_cropper
        id={"#{@id}-photo"}
        label="Your photo"
        upload={@uploads.photo}
        src="/images/photo.webp"
        aspect="1:1"
        shape="circle"
        width={512}
      />
    </form>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add image_cropper
```

## Matumizi

```heex
<form id="profile" phx-change="validate" phx-submit="save">
  <.image_cropper
    id="photo"
    label="Picha yako"
    upload={@uploads.photo}
    aspect="1:1"
    shape="circle"
    width={512}
  />
</form>
```

Kivinjari kinakata picha na kupakia sehemu hiyo tu, kama upakiaji wowote wa LiveView:

```elixir
def mount(_params, _session, socket) do
  {:ok,
   allow_upload(socket, :photo,
     accept: ~w(.jpg .jpeg .png),
     max_entries: 1,
     auto_upload: true
   )}
end

def handle_event("validate", _params, socket), do: {:noreply, socket}

def handle_event("save", _params, socket) do
  consume_uploaded_entries(socket, :photo, fn %{path: path}, _entry ->
    {:ok, File.cp!(path, "priv/static/uploads/photo.jpg")}
  end)

  {:noreply, socket}
end
```

Kuanza na picha uliyonayo, toa pia anwani yake kwa `src`.

## Namba tu

Bila `upload` kinachotumwa ni mahali fremu ilipo tu. Tunza picha yote, na uonyeshe sehemu hiyo au uikate kwenye seva:

```heex
<.image_cropper
  id="cover"
  label="Jalada"
  src={@photo.url}
  name="crop"
  value={@photo.crop}
  aspect="16:9"
/>

<.cropped_image src={@photo.url} crop={@photo.crop} alt="Jalada" />
```

```elixir
def handle_event("save", %{"crop" => crop}, socket) do
  case MojaUI.Components.ImageCropper.read(crop) do
    {:ok, crop} -> {:noreply, assign(socket, :crop, crop)}
    :error -> {:noreply, socket}
  end
end
```

## Mifano

### Umbo lolote

Chagua picha yako mwenyewe. Pande na pembe za fremu zinaburutwa, au chagua umbo. Inabaki kwenye ukurasa huu.

```elixir
defmodule MyAppWeb.ImageCropperFree do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ImageCropper

  def mount(socket),
    do: {:ok, allow_upload(socket, :cover, accept: ~w(.jpg .jpeg .png .webp), max_entries: 1)}

  def handle_event("change", _params, socket), do: {:noreply, socket}

  def render(assigns) do
    ~H"""
    <form id={@id} phx-change="change" phx-target={@myself} class="w-full max-w-lg">
      <.image_cropper
        id={"#{@id}-cover"}
        label="Cover"
        upload={@uploads.cover}
        name="part"
        aspects={~w(free original 1:1 4:5 16:9)}
        min_width={200}
        min_height={200}
        hint="At least 200 by 200 pixels"
      />
    </form>
    """
  end
end
```

### Ndani ya dirisha

Picha yote inatunzwa, pamoja na sehemu inayoonekana. Hifadhi inaandika namba.

```elixir
defmodule MyAppWeb.ImageCropperDialog do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Dialog
  import MyAppWeb.Components.UI.ImageCropper

  @photo "/images/photo.webp"
  @crop %{x: 640, y: 240, width: 420, height: 420, source_width: 1600, source_height: 1067}

  def mount(socket), do: {:ok, assign(socket, crop: @crop, photo: @photo, open: false)}

  def handle_event("open", %{"open" => open}, socket),
    do: {:noreply, assign(socket, :open, open)}

  def handle_event("save", %{"crop" => crop}, socket) do
    case read(crop) do
      {:ok, crop} -> {:noreply, assign(socket, crop: crop, open: false)}
      :error -> {:noreply, socket}
    end
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex items-center gap-4">
      <.cropped_image
        src={@photo}
        crop={@crop}
        alt="Your photo"
        class="size-20 rounded-full"
      />
      <.dialog id={"#{@id}-dialog"} open={@open} on_open_change="open" target={@myself}>
        <.dialog_trigger for={"#{@id}-dialog"} variant="outline">
          Edit photo
        </.dialog_trigger>
        <.dialog_content for={"#{@id}-dialog"} class="sm:max-w-lg">
          <form id={"#{@id}-form"} phx-submit="save" phx-target={@myself} class="grid gap-4">
            <.dialog_header>
              <.dialog_title for={"#{@id}-dialog"}>
                Edit photo
              </.dialog_title>
            </.dialog_header>
            <.image_cropper
              id={"#{@id}-crop"}
              label="Your photo"
              src={@photo}
              name="crop"
              value={@crop}
              aspect="1:1"
              shape="circle"
            />
            <.dialog_footer>
              <.button type="submit">Save</.button>
            </.dialog_footer>
          </form>
        </.dialog_content>
      </.dialog>
    </div>
    """
  end
end
```

### Namba tu

Hakuna kinachopakiwa. Fomu inapata mahali fremu ilipo, na seva inaonyesha sehemu hiyo.

```elixir
defmodule MyAppWeb.ImageCropperNumbers do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ImageCropper

  @photo "/images/photo.webp"

  def mount(socket), do: {:ok, assign(socket, crop: nil, photo: @photo)}

  def handle_event("change", %{"cover" => cover}, socket) do
    case read(cover) do
      {:ok, crop} -> {:noreply, assign(socket, :crop, crop)}
      :error -> {:noreply, socket}
    end
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-3xl items-start gap-6 md:grid-cols-[2fr_1fr]">
      <form id={"#{@id}-form"} phx-change="change" phx-target={@myself}>
        <.image_cropper
          id={"#{@id}-cover"}
          label="Cover"
          src={@photo}
          name="cover"
          aspect="16:9"
          aspects={~w(16:9 1:1 free)}
        />
      </form>
      <div class="grid gap-3">
        <.cropped_image
          src={@photo}
          crop={@crop}
          alt="The part you chose"
          class="rounded-lg border"
        />
        <dl
          :if={@crop}
          class="grid grid-cols-[auto_1fr] gap-x-4 gap-y-1 text-sm text-muted-foreground tabular-nums"
        >
          <dt>{"x, y"}</dt>
          <dd>{@crop.x}, {@crop.y}</dd>
          <dt>Size</dt>
          <dd>{@crop.width} × {@crop.height}</dd>
          <dt>Turned</dt>
          <dd>{@crop.rotate}°</dd>
        </dl>
      </div>
    </div>
    """
  end
end
```

### Zana, mistari na urefu

`tools` inasema zana zipi zipo, `guides` mistari inaonekana lini, na `stage_class` ina urefu gani.

```elixir
defmodule MyAppWeb.ImageCropperLooks do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ImageCropper

  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-3xl gap-8 md:grid-cols-2">
      <.image_cropper
        id={"#{@id}-lines"}
        label="With lines"
        src="/images/photo.webp"
        aspect="4:5"
        guides="always"
        tools={~w(zoom)}
      />
      <.image_cropper
        id={"#{@id}-bare"}
        label="Without tools"
        src="/images/photo.webp"
        aspect="21:9"
        tools={[]}
        stage_class="h-48 rounded-none"
      />
    </div>
    """
  end
end
```

### Inaonyeshwa tena

`cropped_image` inaonyesha sehemu ya picha moja, kwa namba zake. Hakuna faili la pili.

```elixir
defmodule MyAppWeb.ImageCropperShow do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ImageCropper

  defp parts do
    size = %{source_width: 1600, source_height: 1067}

    [
      {"A round part", %{x: 640, y: 240, width: 420, height: 420},
       "rounded-full"},
      {"A wide part", %{x: 0, y: 560, width: 1200, height: 500},
       "rounded-lg"},
      {"Flipped and tilted",
       %{x: 520, y: 420, width: 700, height: 560, rotate: 8, flip: true}, "rounded-lg"}
    ]
    |> Enum.map(fn {label, crop, class} -> {label, Map.merge(crop, size), class} end)
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-2xl items-center gap-6 sm:grid-cols-3">
      <.cropped_image
        :for={{label, crop, class} <- parts()}
        src="/images/photo.webp"
        crop={crop}
        alt={label}
        class={class}
      />
    </div>
    """
  end
end
```

## Kuhusu

Fremu inabaki katikati, na picha inasogezwa, inakuzwa, inanyooshwa, inazungushwa na kugeuzwa nyuma yake.

```heex
<form id="profile" phx-change="validate" phx-submit="save">
  <.image_cropper id="photo" label="Picha yako" upload={@uploads.photo} aspect="1:1"
    shape="circle" width={512} />
</form>
```

Kivinjari kinakata picha, na sehemu hiyo tu inapakiwa kwa `allow_upload` ya LiveView yako. Upakiaji unachukua faili moja, na fomu yake inahitaji `phx-change`:

```elixir
allow_upload(socket, :photo, accept: ~w(.jpg .jpeg .png), max_entries: 1, auto_upload: true)
```

### Kinachopakiwa

`format` ni `jpeg`, `png` (inatunza sehemu zinazopitisha mwanga) au `webp`; kivinjari kisichoweza kuandika WebP kinatuma JPEG, kwa hiyo kubali zote mbili. `width` ni upana mkubwa kabisa wa matokeo, kwa pikseli. Picha ndogo haikuzwi. `min_width` na `min_height` zinasema ni kiasi gani cha picha lazima kibaki, na picha iliyo ndogo zaidi inakataliwa.

Kwa `shape="circle"` fremu ni ya duara, na matokeo ni mraba unaoizunguka.

### Namba tu

Kutunza picha yote na kuikata kwenye seva, au inapoonyeshwa tu, acha `upload` na toa `src` pamoja na `field` (au `name` na `value`). Thamani ni maandishi mafupi ya JSON, ambayo `read/1` inayakagua na kuyasoma:

```elixir
{:ok, crop} = MojaUI.Components.ImageCropper.read(params["crop"])
#=> %{x: 120, y: 80, width: 1600, height: 900, rotate: 0.0, flip: false,
#     source_width: 2400, source_height: 1600}
```

Zote ni pikseli za picha. Fanya kwa mpangilio huu: igeuze kushoto kwenda kulia, izungushe kwa digrii za `rotate` kwa mwelekeo wa saa (eneo lake linakua), kisha kata `width` kwa `height` kwenye `x` na `y`. `cropped_image/1` inaonyesha picha iliyokatwa hivyo, bila kutengeneza faili.

Ukiwa na `upload` na `name` vyote vinatumwa.

## Marejeo ya API

### `<.image_cropper>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` | `string` | `nil` | kitambulisho. Kinahitajika bila `field`. |
| `label` (Inahitajika) | `string` | `—` | picha ni ya nini, kama "Picha yako". Jina kwa kisoma skrini. |
| `upload` | `Phoenix.LiveView.UploadConfig` | `nil` | upakiaji kutoka `allow_upload`, wenye `max_entries: 1`. Bila hiyo namba tu zinatumwa. |
| `src` | `string` | `nil` | picha ya kuanza nayo. Ili sehemu yake ipakiwe, lazima itoke kwenye tovuti yako. |
| `field` | `Phoenix.HTML.FormField` | `—` | sehemu ya fomu kwa namba. Inatoa kitambulisho, jina na thamani. |
| `name` | `string` | `nil` | jina ambalo namba zinatumwa nalo. |
| `value` | `any` | `nil` | namba za kuanza nazo, kama maandishi au kama kutoka `read/1`. |
| `aspect` | `string` | `"free"` | upana kwa urefu: `free`, `original`, au namba mbili, kama `16:9`. |
| `aspects` | `list` | `[]` | maumbo ya kuchagua, kama `~w(free 1:1 16:9)`, au ramani zenye `value` na `label`. |
| `shape` | `"rectangle" \| "circle"` | `"rectangle"` | `rectangle` au `circle`. |
| `width` | `integer` | `2048` | upana mkubwa kabisa wa matokeo, kwa pikseli. |
| `format` | `"jpeg" \| "png" \| "webp"` | `"jpeg"` | `jpeg`, `png` au `webp`. |
| `quality` | `integer` | `85` | ubora wa JPEG au WebP, kutoka 1 hadi 100. |
| `min_width` | `integer` | `1` | How many pixels of the picture must be left. |
| `min_height` | `integer` | `1` |  |
| `max_zoom` | `integer` | `8` | picha inaweza kuja karibu kiasi gani. |
| `tools` | `list` | `["zoom", "straighten", "turn", "flip", "reset"]` | zana zilizopo: `zoom`, `straighten`, `turn`, `flip` na `reset`. |
| `guides` | `"active" \| "always" \| "none"` | `"active"` | mistari ya theluthi: kitu kinaposogea (`active`), wakati wote (`always`), au kamwe (`none`). |
| `stage_class` | `any` | `nil` | kwenye uwanja wa picha. `h-96` inauongeza urefu; kawaida ni `h-72`. |
| `hint` | `string` | `nil` | chini ya kitufe cha kuchagua picha. |
| `apply_label` | `string` | `nil` | kitufe kinachochukua sehemu iliyo kwenye fremu. |
| `on_done` | `any` | `nil` | jina la tukio au `%JS{}` sehemu ikichukuliwa, kama kufunga dirisha. |
| `target` | `any` | `nil` | `phx-target` ya `on_done`. |
| `disabled` | `boolean` | `false` | inazima yote. |
| `class` | `any` | `nil` | kwenye elementi kuu. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye elementi kuu. |

### `<.cropped_image>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `src` (Inahitajika) | `string` | `—` | picha ya kuanza nayo. Ili sehemu yake ipakiwe, lazima itoke kwenye tovuti yako. |
| `crop` (Inahitajika) | `any` | `—` | The value of the field, or the map from `read/1`. |
| `alt` (Inahitajika) | `string` | `—` | Empty for a picture that says nothing new. |
| `class` | `any` | `nil` | kwenye elementi kuu. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye elementi kuu. |

## Kibodi

Mtindo: hakuna

| Kitufe | Kitendo |
| --- | --- |
| `Tab` | Inakwenda kwenye picha, kisha kwenye zana |
| `ArrowLeft`, `ArrowRight`, `ArrowUp`, `ArrowDown` | Inasogeza picha nyuma ya fremu |
| `+`, `-` | Inaleta picha karibu au mbali |
| `Shift + ArrowLeft`, `Shift + ArrowRight` | Inafanya fremu kuwa nyembamba au pana, ukubwa wake ukiwa huru |
| `Shift + ArrowUp`, `Shift + ArrowDown` | Inafanya fremu kuwa fupi au ndefu, ukubwa wake ukiwa huru |
| `0` | Inaanza tena na picha yote |
