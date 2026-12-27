# Audio Player

Kicheza sauti chenye kucheza na kusitisha, kitelezi cha mahali, muda, kasi na kupakua, na safu ndogo kwa orodha. Kimoja tu hucheza kwa wakati mmoja.

```elixir
defmodule MyAppWeb.AudioPlayerBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.AudioPlayer

  def mount(socket), do: {:ok, assign(socket, tick: 0, src: tune(12))}

  # A short run of soft notes, made here so the example needs no sound file.
  defp tune(seconds) do
    rate = 8000

    samples =
      for n <- 0..(rate * seconds - 1), into: <<>> do
        note = Enum.at([392, 440, 523, 440], rem(div(n, div(rate, 2)), 4))
        fade = 1 - rem(n, div(rate, 2)) / div(rate, 2)
        <<round(128 + 40 * fade * :math.sin(2 * :math.pi() * note * n / rate))>>
      end

    header =
      <<"RIFF", byte_size(samples) + 36::little-32, "WAVEfmt ", 16::little-32, 1::little-16,
        1::little-16, rate::little-32, rate::little-32, 1::little-16, 8::little-16, "data",
        byte_size(samples)::little-32>>

    "data:audio/wav;base64," <> Base.encode64(header <> samples)
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-xl flex-col gap-4 p-6">
      <.audio_player
        id={"#{@id}-one"}
        src={@src}
        label="Voice note"
        duration={12}
        download="voice-note.wav"
      />
      <span class="sr-only" data-testid="tick">{@tick}</span>
    </div>
    """
  end

end
```

## Usakinishaji

```bash
mix moja_ui.add audio_player
```

## Matumizi

```heex
<.audio_player id="greeting" src={@url} label="Salamu" />
```

`compact` hufanya mstari kwa orodha. Toa `duration` seva ikiijua.

## Ufikikaji

Ipe kila kichezaji `label` inayosema ni rekodi ipi, ili vichezaji kadhaa kwenye orodha vitofautishwe.

## Kichezaji au kiambatisho

Tumia `audio_player` kusikiliza kwenye ukurasa. Tumia `attachment` kwa faili inayopakuliwa au kuondolewa tu.

## Mifano

### Safu ndogo katika orodha

Mistari midogo kwa orodha ya rekodi: kuanzisha moja kunasimamisha nyingine.

```elixir
defmodule MyAppWeb.AudioPlayerList do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.AudioPlayer

  def mount(socket), do: {:ok, assign(socket, :src, tune(6))}

  # A short run of soft notes, made here so the example needs no sound file.
  defp tune(seconds) do
    rate = 8000

    samples =
      for n <- 0..(rate * seconds - 1), into: <<>> do
        note = Enum.at([392, 440, 523, 440], rem(div(n, div(rate, 2)), 4))
        fade = 1 - rem(n, div(rate, 2)) / div(rate, 2)
        <<round(128 + 40 * fade * :math.sin(2 * :math.pi() * note * n / rate))>>
      end

    header =
      <<"RIFF", byte_size(samples) + 36::little-32, "WAVEfmt ", 16::little-32, 1::little-16,
        1::little-16, rate::little-32, rate::little-32, 1::little-16, 8::little-16, "data",
        byte_size(samples)::little-32>>

    "data:audio/wav;base64," <> Base.encode64(header <> samples)
  end

  def render(assigns) do
    ~H"""
    <ul id={@id} class="flex w-full max-w-xl flex-col divide-y p-6">
      <li :for={n <- 1..3} class="py-2">
        <.audio_player
          id={"#{@id}-#{n}"}
          src={@src}
          label={gettext("Message %{n}", n: n)}
          duration={6}
          compact
        />
      </li>
    </ul>
    """
  end
end
```

### Kupakia, hitilafu na bila kupakua

Wakati anwani inachukuliwa, inaposhindikana, na bila upakuaji.

```elixir
defmodule MyAppWeb.AudioPlayerStates do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.AudioPlayer

  def mount(socket), do: {:ok, assign(socket, :asked, 0)}

  def handle_event("retry", _params, socket),
    do: {:noreply, update(socket, :asked, &(&1 + 1))}

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-xl flex-col gap-6 p-6">
      <.audio_player
        id={"#{@id}-loading"}
        label="Greeting"
        loading
        download={false}
      />
      <.audio_player
        id={"#{@id}-server"}
        label="Waiting music"
        error="The recording is not ready yet"
        on_retry="retry"
        target={@myself}
        download={false}
      />
      <p class="sr-only" data-testid="asked">{@asked}</p>
      <.audio_player
        id={"#{@id}-broken"}
        src="/missing-recording.wav"
        label="Old message"
        download={false}
      />
    </div>
    """
  end
end
```

### Kulia kwenda kushoto

Vidhibiti vinafuata mwelekeo wa ukurasa.

```elixir
defmodule MyAppWeb.AudioPlayerRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.AudioPlayer

  def mount(socket), do: {:ok, assign(socket, tick: 0, src: tune())}

  # Four seconds of a soft note, made here so the example needs no sound file.
  defp tune do
    samples = for n <- 0..31_999, into: <<>>, do: <<round(128 + 30 * :math.sin(n / 3))>>

    header =
      <<"RIFF", byte_size(samples) + 36::little-32, "WAVEfmt ", 16::little-32, 1::little-16,
        1::little-16, 8000::little-32, 8000::little-32, 1::little-16, 8::little-16, "data",
        byte_size(samples)::little-32>>

    "data:audio/wav;base64," <> Base.encode64(header <> samples)
  end

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="w-full max-w-xl p-6">
      <.audio_player id="audio-rtl" src={@src} label="Greeting" duration={4} />
    </div>
    """
  end
end
```

## Kuhusu

HTML na hook yetu (`.AudioPlayer`), bila UI SDK. Huchora vidhibiti vyake juu ya `<audio>` ya kawaida.

```heex
<.audio_player id="greeting" src={@url} label="Salamu" />
```

`compact` ni safu kwa orodha: kucheza, jina, mahali na muda. Kicheza kimoja kikianza, vingine vyote kwenye ukurasa husimama. Toa `duration` kwa sekunde pale seva inapoijua. `loading` ni wakati seva bado inatafuta anwani, na `error` ni sauti isiyopatikana, pamoja na `on_retry`. Sauti isiyosomeka inaonyesha hitilafu yake na kitufe cha kujaribu tena. Mabadiliko kutoka seva hayasimamishi sauti inayocheza.

## Marejeo ya API

### `<.audio_player>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | kitambulisho; ni lazima. |
| `src` | `string` | `nil` | anwani ya sauti. |
| `label` (Inahitajika) | `string` | `—` | jina la sauti; ni lazima. |
| `duration` | `any` | `nil` | urefu kwa sekunde. |
| `compact` | `boolean` | `false` | safu kwa orodha. |
| `download` | `any` | `true` | `false` bila kupakua, au jina la faili. |
| `preload` | `"none" \| "metadata" \| "auto"` | `"metadata"` | kama kwenye `<audio>`. |
| `loading` | `boolean` | `false` | bado inapakiwa. |
| `error` | `string` | `nil` | ujumbe kutoka seva. |
| `on_retry` | `any` | `nil` | tukio la kitufe cha kujaribu tena. |
| `target` | `any` | `nil` | `phx-target` ya `on_retry`. |
| `disabled` | `boolean` | `false` | imezimwa. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine za HTML. |

## Kibodi

Mtindo: Slider

| Kitufe | Kitendo |
| --- | --- |
| `Enter`, `Space` | Kwenye kitufe cha kucheza, hucheza au husitisha |
| `ArrowRight`, `ArrowUp` | Kwenye mahali, husogea sekunde tano mbele |
| `ArrowLeft`, `ArrowDown` | Kwenye mahali, husogea sekunde tano nyuma |
| `PageUp`, `PageDown` | Kwenye mahali, husogea sekunde thelathini mbele au nyuma |
| `Home` | Kwenye mahali, huenda mwanzo |
| `End` | Kwenye mahali, huenda mwisho |
