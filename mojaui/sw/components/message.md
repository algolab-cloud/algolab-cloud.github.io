# Message

Zamu moja katika mazungumzo: avata, kichwa, bonge na kifutio vya hiari.

```elixir
defmodule MyAppWeb.MessageChat do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Message
  import MyAppWeb.Components.UI.Bubble
  import MyAppWeb.Components.UI.Marker
  import MyAppWeb.Components.UI.Avatar
  import MyAppWeb.Components.UI.Icon

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-lg flex-col gap-8 p-6">
      <.marker variant="separator">
        <.marker_content>Today</.marker_content>
      </.marker>
      <.message>
        <.message_avatar>
          <.avatar>
            <.avatar_fallback>{"AJ"}</.avatar_fallback>
          </.avatar>
        </.message_avatar>
        <.message_content>
          <.message_header>
            {gettext("%{name} · %{time}", name: "Amina Juma", time: "09:41")}
          </.message_header>
          <.bubble variant="muted">
            <.bubble_content>
              Morning! Did the notes from the call go out?
            </.bubble_content>
            <.bubble_reactions side="top" align="end">👍</.bubble_reactions>
          </.bubble>
        </.message_content>
      </.message>
      <.message_group>
        <.message align="end">
          <.message_content>
            <.bubble>
              <.bubble_content>
                Just now — check your inbox.
              </.bubble_content>
            </.bubble>
          </.message_content>
        </.message>
        <.message align="end">
          <.message_content>
            <.bubble>
              <.bubble_content>
                There's a section on the rollout.
              </.bubble_content>
            </.bubble>
            <.message_footer>Delivered · 09:44</.message_footer>
          </.message_content>
        </.message>
      </.message_group>
      <.marker role="status">
        <.marker_icon>
          <.icon name="loader-circle" class="animate-spin motion-reduce:animate-none" />
        </.marker_icon>
        <.marker_content>
          {gettext("%{name} is typing", name: "Amina")}
        </.marker_content>
      </.marker>
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add message
```

## Matumizi

`message/1` ni zamu moja katika mazungumzo. `align="end"` inaiweka upande wako. Maneno kwa kawaida hukaa ndani ya `bubble/1`.

```heex
<.message align="end">
  <.message_content>
    <.bubble><.bubble_content>Oda yako iko tayari.</.bubble_content></.bubble>
    <.message_footer>Imefika</.message_footer>
  </.message_content>
</.message>
```

## Muundo

```text
message_group
└── message
    ├── message_avatar
    └── message_content
        ├── message_header
        ├── bubble au attachment
        └── message_footer
```

## Ufikivu

Vipe vitendo vyenye aikoni tu `label`. Sema hali ya ufikishaji kwa maneno, si kwa rangi peke yake.

## Mifano

### Picha ya mtu

Picha inakaa chini ya ujumbe, upande wake.

```elixir
defmodule MyAppWeb.MessageAvatar do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Avatar
  import MyAppWeb.Components.UI.Bubble
  import MyAppWeb.Components.UI.Message

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-md flex-col gap-6">
      <.message>
        <.message_avatar>
          <.avatar>
            <.avatar_fallback>{"CU"}</.avatar_fallback>
          </.avatar>
        </.message_avatar>
        <.message_content>
          <.bubble variant="muted">
            <.bubble_content>Is the shop open on Sunday?</.bubble_content>
          </.bubble>
        </.message_content>
      </.message>
      <.message align="end">
        <.message_avatar>
          <.avatar>
            <.avatar_fallback>{"FD"}</.avatar_fallback>
          </.avatar>
        </.message_avatar>
        <.message_content>
          <.bubble>
            <.bubble_content>Yes, from 10:00 to 16:00.</.bubble_content>
          </.bubble>
        </.message_content>
      </.message>
    </div>
    """
  end
end
```

### Kikundi

Ujumbe kadhaa kutoka kwa mtumaji mmoja unakaa karibu.

```elixir
defmodule MyAppWeb.MessageGroup do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Bubble
  import MyAppWeb.Components.UI.Message

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md">
      <.message_group>
        <.message :for={
          text <- [
            "The parcel left this morning.",
            "The driver will call first.",
            "Keep your receipt ready."
          ]
        }>
          <.message_content>
            <.bubble variant="muted">
              <.bubble_content>{text}</.bubble_content>
            </.bubble>
          </.message_content>
        </.message>
      </.message_group>
    </div>
    """
  end
end
```

### Kichwa na chini

Aliyeandika anakaa juu, yaliyotokea kwa ujumbe yanakaa chini.

```elixir
defmodule MyAppWeb.MessageHeaderFooter do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Bubble
  import MyAppWeb.Components.UI.Message

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md">
      <.message align="end">
        <.message_content>
          <.message_header>Accounts · 14:05</.message_header>
          <.bubble>
            <.bubble_content>Your statement is ready.</.bubble_content>
          </.bubble>
          <.message_footer>Read</.message_footer>
        </.message_content>
      </.message>
    </div>
    """
  end
end
```

### Vitendo

Vitufe chini ya jibu, kila kimoja na jina lake.

```elixir
defmodule MyAppWeb.MessageActions do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Bubble
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Message

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md">
      <.message>
        <.message_content>
          <.bubble variant="ghost">
            <.bubble_content>
              Your order can be changed until 17:00 today.
            </.bubble_content>
          </.bubble>
          <.message_footer>
            <.button variant="ghost" size="icon-sm" label="Copy reply"><.icon name="copy" /></.button>
            <.button variant="ghost" size="icon-sm" label="Write it again"><.icon name="rotate-ccw" /></.button>
          </.message_footer>
        </.message_content>
      </.message>
    </div>
    """
  end
end
```

### Kiambatisho

Faili iliyotumwa pamoja na ujumbe.

```elixir
defmodule MyAppWeb.MessageAttachment do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Attachment
  import MyAppWeb.Components.UI.Bubble
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Message

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md">
      <.message align="end">
        <.message_content>
          <.attachment>
            <.attachment_media><.icon name="file-text" /></.attachment_media>
            <.attachment_content>
              <.attachment_title>receipt-1042.pdf</.attachment_title>
              <.attachment_description>{"PDF · 120 KB"}</.attachment_description>
            </.attachment_content>
          </.attachment>
          <.bubble>
            <.bubble_content>Here is the receipt.</.bubble_content>
          </.bubble>
        </.message_content>
      </.message>
    </div>
    """
  end
end
```

### Nakala ya simu

Kumbukumbu iliyoandikwa ya simu, zamu moja baada ya nyingine.

```elixir
defmodule MyAppWeb.MessageTranscript do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Message
  import MyAppWeb.Components.UI.Bubble
  import MyAppWeb.Components.UI.Marker
  import MyAppWeb.Components.UI.Avatar

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-lg flex-col gap-8 p-6">
      <.marker variant="border">
        <.marker_content>
          Call recording · 12 minutes
        </.marker_content>
      </.marker>
      <.message>
        <.message_avatar>
          <.avatar>
            <.avatar_fallback>{"AJ"}</.avatar_fallback>
          </.avatar>
        </.message_avatar>
        <.message_content>
          <.message_header>
            {gettext("%{name} · %{time}", name: "Amina Juma", time: "00:04")}
          </.message_header>
          <.bubble variant="ghost">
            <.bubble_content>
              Thanks for making the time. I wanted to walk through the rollout plan and check we're still aiming for next Friday.
            </.bubble_content>
          </.bubble>
        </.message_content>
      </.message>
      <.message>
        <.message_avatar>
          <.avatar>
            <.avatar_fallback>{"BM"}</.avatar_fallback>
          </.avatar>
        </.message_avatar>
        <.message_content>
          <.message_header>
            {gettext("%{name} · %{time}", name: "Baraka Mushi", time: "00:31")}
          </.message_header>
          <.bubble variant="ghost">
            <.bubble_content>
              We are. The only open item is the import check — I expect it to land today, then we freeze.
            </.bubble_content>
          </.bubble>
        </.message_content>
      </.message>
      <.marker variant="separator">
        <.marker_content>Highlight</.marker_content>
      </.marker>
      <.message>
        <.message_avatar>
          <.avatar>
            <.avatar_fallback>{"AJ"}</.avatar_fallback>
          </.avatar>
        </.message_avatar>
        <.message_content>
          <.message_header>
            {gettext("%{name} · %{time}", name: "Amina Juma", time: "11:58")}
          </.message_header>
          <.bubble variant="ghost">
            <.bubble_content>
              Great. I'll share the transcript and the action list after the call.
            </.bubble_content>
          </.bubble>
          <.message_footer>End of transcript</.message_footer>
        </.message_content>
      </.message>
    </div>
    """
  end
end
```

### Kulia kwenda kushoto

Ujumbe wa mwingine unaanzia kulia, wako unaishia kushoto.

```elixir
defmodule MyAppWeb.MessageRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Bubble
  import MyAppWeb.Components.UI.Message

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" lang="ar" class="flex w-full max-w-md flex-col gap-4">
      <.message>
        <.message_content>
          <.bubble variant="muted">
            <.bubble_content>{"هل المتجر مفتوح يوم الأحد؟"}</.bubble_content>
          </.bubble>
        </.message_content>
      </.message>
      <.message align="end">
        <.message_content>
          <.bubble>
            <.bubble_content>{"نعم، من العاشرة."}</.bubble_content>
          </.bubble>
        </.message_content>
      </.message>
    </div>
    """
  end
end
```

## Kuhusu

HTML tu, hakuna JavaScript. `align="end"` hugeuza safu hivyo avata
hukaa mwishoni na bonge hufika ukingo wa mwisho — kama ujumbe uliotumwa.
`message_group` hupakia ujumbe mfululizo kutoka upande mmoja karibu zaidi
(`gap-2`). `message_avatar` ni tile ya duara yenye rangi hafifu wakati picha
ya avata inapakia; ujumbe wenye kifutio huiinua (`-translate-y-8`) ili
iendane na bonge, si msingi wa kifutio.

```heex
<.message>
  <.message_avatar><.avatar><.avatar_fallback>AJ</.avatar_fallback></.avatar></.message_avatar>
  <.message_content>
    <.message_header>Amina Juma · 09:41</.message_header>
    <.bubble><.bubble_content>Nipo njiani.</.bubble_content></.bubble>
    <.message_footer>Imepokelewa</.message_footer>
  </.message_content>
</.message>
```

`message_header` na `message_footer` hubeba mzungumzaji, muda na hali kwa
maandiko madogo hafifu; hupoteza pedi zao juu ya bonge ya `variant="ghost"`
na kifutio hujionyesha mwishoni katika ujumbe wa `align="end"`.

## Marejeo ya API

### `<.message_group>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` | `string` | `nil` |  |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | `message` parts. |

### `<.message>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` | `string` | `nil` |  |
| `align` | `"start" \| "end"` | `"start"` | `end` flips the row: avatar last, bubble at the end edge. Sent messages. |
| `animate` | `boolean` | `false` | Rises into place when it is put in the page, for a message that has just come. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | `message_avatar` and `message_content`. |

### `<.message_avatar>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | An `avatar`. |

### `<.message_content>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | `message_header`, `bubble` parts and `message_footer`. |

### `<.message_header>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | Speaker, time, context — small muted text. |

### `<.message_footer>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | Time, status — small muted text under the bubble. |

## Kibodi

Mtindo: hakuna

Haina vitufe vyake yenyewe. Ujumbe haupati kitovu; maudhui ya kuingiliana ndani ya bonge (kiungo, bonge-kitufe) huhifadhi mpangilio wake wa tab.
