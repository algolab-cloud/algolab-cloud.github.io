# Emoji Picker

Emoji zote zenye utafutaji, makundi, rangi za ngozi na picha zako mwenyewe, kitufe kinachozifungua, na mitikio yenye idadi zake.

```elixir
defmodule MyAppWeb.EmojiPickerBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.EmojiPicker

  def mount(socket), do: {:ok, assign(socket, :chosen, nil)}

  def handle_event("chosen", %{"emoji" => emoji, "name" => name}, socket),
    do: {:noreply, assign(socket, :chosen, {emoji, name})}

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full flex-col items-center gap-4">
      <.emoji_picker id={"#{@id}-picker"} on_select="chosen" target={@myself} />
      <p class="h-5 text-sm text-muted-foreground">
        <span :if={@chosen}>{elem(@chosen, 0)} {elem(@chosen, 1)}</span>
      </p>
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add emoji_picker
```

## Matumizi

Emoji na majina yake yako kwenye faili lake. Liingize katika `assets/js/app.js`; kwa `--splitting` ya esbuild linapakuliwa kichaguzi cha kwanza kinapoonekana tu:

```js
import "moja_ui/emoji"
```

```heex
<.emoji_picker id="mood" on_select="mood" />
```

```elixir
def handle_event("mood", %{"emoji" => emoji}, socket) do
  {:noreply, assign(socket, :mood, emoji)}
end
```

## Kwenye sehemu ya maandishi

`emoji_button` inafungua kichaguzi katika popover. Kwa `into` emoji inawekwa mahali kasa ilipo:

```heex
<.textarea id="message" name="message" value={@message} />
<.emoji_button id="message-emoji" into="#message" keep_open />
```

## Mitikio

```heex
<.emoji_reactions id={"reactions-#{message.id}"} reactions={message.reactions} on_toggle="react" />
```

```elixir
# message.reactions: [%{emoji: "👍", count: 4, mine: true}]
def handle_event("react", %{"id" => "reactions-" <> id, "emoji" => emoji}, socket) do
  Chat.toggle_reaction(id, socket.assigns.current_user, emoji)
  {:noreply, socket}
end
```

## Mifano

### Ndani ya ujumbe

`into` inaweka emoji kwenye maandishi, mahali kasa ilipo. Seva inaisikia kana kwamba imeandikwa.

```elixir
defmodule MyAppWeb.EmojiPickerMessage do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.EmojiPicker
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Textarea

  def mount(socket), do: {:ok, assign(socket, text: "", sent: [])}

  def handle_event("write", %{"text" => text}, socket),
    do: {:noreply, assign(socket, :text, text)}

  def handle_event("send", %{"text" => text}, socket) do
    case String.trim(text) do
      "" ->
        {:noreply, socket}

      text ->
        {:noreply, assign(socket, text: "", sent: Enum.take([text | socket.assigns.sent], 3))}
    end
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-md gap-3">
      <p
        :for={text <- Enum.reverse(@sent)}
        class="max-w-[80%] justify-self-end rounded-lg bg-primary px-3 py-2 text-sm break-words text-primary-foreground"
      >
        {text}
      </p>
      <form
        id={"#{@id}-form"}
        phx-change="write"
        phx-submit="send"
        phx-target={@myself}
        class="grid gap-2 rounded-lg border p-2"
      >
        <.textarea
          id={"#{@id}-text"}
          name="text"
          value={@text}
          rows="2"
          aria-label="Message"
          placeholder="Write a message"
        />
        <div class="flex justify-between">
          <.emoji_button id={"#{@id}-emoji"} into={"##{@id}-text"} keep_open />
          <.button type="submit" size="icon" label="Send">
            <.icon name="send" />
          </.button>
        </div>
      </form>
    </div>
    """
  end
end
```

### Mitikio

Bonyeza moja kuongeza yako au kuiondoa. Kitufe cha mwisho kina sita za haraka, na nyingine zote.

```elixir
defmodule MyAppWeb.EmojiPickerReactions do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.EmojiPicker

  @start [
    %{emoji: "👍", count: 4, mine: true},
    %{emoji: "🎉", count: 2, mine: false},
    %{emoji: "❤️", count: 1, mine: false}
  ]

  def mount(socket), do: {:ok, assign(socket, :reactions, @start)}

  def handle_event("react", %{"emoji" => emoji}, socket) do
    {:noreply, update(socket, :reactions, &toggle(&1, emoji))}
  end

  defp toggle(reactions, emoji) do
    case Enum.find(reactions, &(&1.emoji == emoji)) do
      nil ->
        reactions ++ [%{emoji: emoji, count: 1, mine: true}]

      %{mine: true, count: 1} ->
        Enum.reject(reactions, &(&1.emoji == emoji))

      %{mine: mine} ->
        by = if mine, do: -1, else: 1

        Enum.map(
          reactions,
          &if(&1.emoji == emoji, do: %{&1 | count: &1.count + by, mine: !mine}, else: &1)
        )
    end
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-md gap-2">
      <p class="w-fit rounded-lg bg-muted px-3 py-2 text-sm">
        The new kitchen opens on Monday. Breakfast is on us!
      </p>
      <.emoji_reactions
        id={"#{@id}-reactions"}
        reactions={@reactions}
        on_toggle="react"
        target={@myself}
      />
    </div>
    """
  end
end
```

### Sehemu ya fomu

Kwa `name` emoji inatumwa pamoja na fomu, na kitufe kinaonyesha iliyochaguliwa.

```elixir
defmodule MyAppWeb.EmojiPickerField do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.EmojiPicker
  import MyAppWeb.Components.UI.Input
  import MyAppWeb.Components.UI.Label

  def mount(socket), do: {:ok, assign(socket, icon: "🌱", name: "", saved: nil)}

  def handle_event("change", %{"icon" => icon, "name" => name}, socket),
    do: {:noreply, assign(socket, icon: icon, name: name)}

  def handle_event("save", %{"icon" => icon, "name" => name}, socket),
    do: {:noreply, assign(socket, :saved, "#{icon} #{name}")}

  def render(assigns) do
    ~H"""
    <form
      id={@id}
      phx-change="change"
      phx-submit="save"
      phx-target={@myself}
      class="grid w-full max-w-sm gap-3"
    >
      <.label for={"#{@id}-name"}>Name of the project</.label>
      <div class="flex gap-2">
        <.emoji_button
          id={"#{@id}-icon"}
          label="Icon of the project"
          name="icon"
          value={@icon}
          variant="outline"
        />
        <.input id={"#{@id}-name"} name="name" value={@name} />
        <.button type="submit">Save</.button>
      </div>
      <p :if={@saved} role="status" class="text-sm text-muted-foreground">{@saved}</p>
    </form>
    """
  end
end
```

### Picha zako mwenyewe

`custom` inaongeza picha zako katika kundi la mbele. Zinatafutwa kama nyingine.

```elixir
defmodule MyAppWeb.EmojiPickerCustom do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.EmojiPicker

  def mount(socket), do: {:ok, assign(socket, :chosen, nil)}

  def handle_event("chosen", params, socket),
    do: {:noreply, assign(socket, :chosen, params["custom"] || params["emoji"])}

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full flex-col items-center gap-4">
      <.emoji_picker
        id={"#{@id}-picker"}
        on_select="chosen"
        target={@myself}
        recent={0}
        custom_label="Our team"
        custom={[
          %{
            id: "logo",
            label: "Our logo",
            src: "/images/logo.svg",
            words: ["mark"]
          },
          %{id: "balloon", label: "Day out", src: "/images/photo.webp"}
        ]}
      />
      <p class="h-5 text-sm text-muted-foreground">{@chosen}</p>
    </div>
    """
  end
end
```

### Ndogo, kubwa na fupi

`size`, `columns`, `tabs` na `groups` zinasema inavyoonekana, na `emojis` inabakiza chache tu.

```elixir
defmodule MyAppWeb.EmojiPickerLooks do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.EmojiPicker

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-start justify-center gap-6">
      <.emoji_picker
        id={"#{@id}-small"}
        label="Small"
        size="sm"
        columns={7}
        tabs="bottom"
        groups={~w(nature food travel)}
        recent={0}
        tones={false}
        preview={false}
        grid_class="h-48"
      />
      <.emoji_picker
        id={"#{@id}-large"}
        label="Large"
        size="lg"
        columns={6}
        tabs="none"
        recent={0}
        grid_class="h-56"
      />
      <.emoji_picker
        id={"#{@id}-few"}
        label="How was it?"
        emojis={~w(😍 🙂 😐 🙁 😡)}
        columns={5}
        size="lg"
        search={false}
        tones={false}
        preview={false}
        grid_class="h-auto"
      />
    </div>
    """
  end
end
```

## Kuhusu

Hakuna picha inayoletwa kutoka tovuti nyingine: emoji ni maandishi, na kila kifaa kinachora zake. Ambazo kifaa hakiwezi kuzichora zinaachwa. Orodha na majina viko kwenye faili lake, ambalo kichaguzi cha kwanza kinachoonekana kinaliomba. Liongeze kwenye `app.js`:

```js
import "moja_ui/emoji"
```

```heex
<.emoji_picker id="mood" on_select="mood" />
```

`emoji_button/1` ni kitufe kinachokifungua, na `emoji_reactions/1` inaonyesha mitikio ya ujumbe pamoja na idadi zake.

### Kinachotumwa

`on_select` inapata `%{"id" => id, "emoji" => "👋🏽", "name" => "waving hand"}`. Moja ya zako ina `id` yake pia chini ya `"custom"`, na lebo yake kama `"emoji"`. Maandishi yanatoka kwenye kivinjari, kwa hiyo yakague kabla ya kuyahifadhi, kama sehemu nyingine yoyote.

- `into` inaweka emoji kwenye sehemu ya maandishi, mahali kasa ilipo: `into="#message"`. Sehemu hiyo inapata tukio la `input`, kana kwamba imeandikwa.
- `field`, au `name` na `value`, inakifanya kuwa sehemu ya fomu.

### Zako mwenyewe

`custom` inaongeza picha zako, katika kundi la mbele:

```heex
<.emoji_picker id="mood" on_select="mood"
  custom={[%{id: "ship", label: "Ship it", src: ~p"/images/ship.svg", words: ~w(boat go)}]} />
```

### Lugha

Majina na utafutaji viko kwa Kiingereza na Kiswahili, kufuata lugha ya ukurasa au `locale`; lugha nyingine inapata ya Kiingereza. Yanatoka kwenye CLDR ya Unicode.

## Marejeo ya API

### `<.emoji_picker>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` | `string` | `nil` | inahitajika isipokuwa `field` imetolewa. `label`: jina kwa kisoma skrini. |
| `label` | `string` | `nil` | The name for a screen reader; "Emoji" without it. |
| `on_select` | `any` | `nil` | Event name or `%JS{}` when one is taken: `%{"id" => id, "emoji" => "👋", "name" => name}`. |
| `target` | `any` | `nil` | `phx-target` for `on_select`. |
| `into` | `string` | `nil` | A selector of a text field that the emoji is put in, at the cursor. |
| `field` | `Phoenix.HTML.FormField` | `—` | A form field. Gives id, name and value. |
| `name` | `string` | `nil` | The name the emoji is sent under in a form. |
| `value` | `string` | `nil` | The emoji that is chosen now. |
| `groups` | `list` | `["smileys", "people", "nature", "food", "travel", "activities", "objects", "symbols", "flags"]` | makundi na mpangilio wake. `emojis`: hizi tu, bila makundi. |
| `emojis` | `list` | `nil` | Only these, in this order, without groups. |
| `custom` | `list` | `[]` | Your own: maps with `id`, `label` and `src`, and `words` that find them too. |
| `custom_label` | `string` | `nil` | The name of their group. |
| `quick` | `list` | `[]` | chache za kuanza nazo, katika safu moja yenye kitufe cha kuonyesha zote. |
| `recent` | `integer` | `16` | zilizotumika mwisho ngapi zinaonyeshwa; 0 kwa hakuna. Kivinjari hiki kinazitunza. |
| `columns` | `integer` | `8` |  |
| `size` | `"sm" \| "default" \| "lg"` | `"default"` |  |
| `search` | `boolean` | `true` |  |
| `tabs` | `"top" \| "bottom" \| "none"` | `"top"` | Where the groups are. |
| `tones` | `boolean` | `true` | Whether a skin tone can be chosen. |
| `preview` | `boolean` | `true` | The name of the emoji under the pointer. |
| `locale` | `string` | `nil` | lugha ya majina. |
| `grid_class` | `any` | `nil` | On the part that scrolls. `h-96` makes it higher. |
| `class` | `any` | `nil` | `w-full` makes it as wide as there is room. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye elementi kuu. |

### `<.emoji_button>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | inahitajika isipokuwa `field` imetolewa. `label`: jina kwa kisoma skrini. |
| `label` | `string` | `nil` | The name of the button; "Choose an emoji" without it. |
| `on_select` | `any` | `nil` | As on `emoji_picker`; `id` is the one of the button. |
| `target` | `any` | `nil` |  |
| `into` | `string` | `nil` | A selector of a text field that the emoji is put in. |
| `name` | `string` | `nil` |  |
| `value` | `string` | `nil` | The emoji that is chosen now. The button shows it. |
| `custom` | `list` | `[]` |  |
| `quick` | `list` | `[]` | chache za kuanza nazo, katika safu moja yenye kitufe cha kuonyesha zote. |
| `keep_open` | `boolean` | `false` | Stays open after one is taken, for more than one. |
| `picker` | `list` | `[]` | Other attributes of `emoji_picker`, such as `[columns: 9]`. |
| `variant` | `string` | `"ghost"` | As on `button`. |
| `size` | `string` | `"icon"` | As on `button`. |
| `side` | `"top" \| "right" \| "bottom" \| "left"` | `"bottom"` |  |
| `align` | `"start" \| "center" \| "end"` | `"start"` |  |
| `class` | `any` | `nil` | On the button. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye elementi kuu. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` |  | What is on the button, in the place of a smile. |

### `<.emoji_reactions>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | inahitajika isipokuwa `field` imetolewa. `label`: jina kwa kisoma skrini. |
| `label` | `string` | `nil` | "Reactions" without it. |
| `reactions` (Inahitajika) | `list` | `—` | Maps with `emoji` and `count`, `mine` when the person is one of them, `names` of who they are, and `src` for a picture of yours. |
| `on_toggle` | `any` | `nil` | Event name or `%JS{}` for a press on one, and for a new one: `%{"id" => id, "emoji" => "👍"}`. Without it they only show. |
| `target` | `any` | `nil` |  |
| `quick` | `list` | `["👍", "❤️", "😂", "😮", "😢", "🙏"]` | chache za kuanza nazo, katika safu moja yenye kitufe cha kuonyesha zote. |
| `add` | `boolean` | `true` | Whether another one can be added. |
| `custom` | `list` | `[]` |  |
| `picker` | `list` | `[]` | Other attributes of `emoji_picker`. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye elementi kuu. |

## Kibodi

Mtindo: gridi

| Kitufe | Kitendo |
| --- | --- |
| `ArrowDown` | Kwenye utafutaji: unaenda kwenye emoji ya kwanza |
| `Enter` | Kwenye utafutaji: inachukua ya kwanza iliyopatikana |
| `Escape` | Kwenye utafutaji: inaufuta; ukiwa mtupu, inafunga popover inayokizunguka |
| `ArrowLeft`, `ArrowRight`, `ArrowUp`, `ArrowDown` | Inasogea kati ya emoji; juu kutoka safu ya kwanza, kwenye utafutaji |
| `Home`, `End` | Ya kwanza au ya mwisho ya safu |
| `PageUp`, `PageDown` | Safu tano juu au chini |
| `Enter`, `Space` | Inachukua emoji |
| Herufi | Inaendelea na utafutaji |
