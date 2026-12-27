# Aspect Ratio

Kisanduku kinachoshikilia uwiano wa upana na urefu, kama 16/9, kwa picha au video.

```elixir
defmodule MyAppWeb.AspectRatioImage do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.AspectRatio

  # A picture drawn in the page, so the example needs no network.
  defp picture do
    svg =
      ~s|<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 160 90" preserveAspectRatio="xMidYMid slice">| <>
        ~s|<rect width="160" height="90" fill="hsl(215 25% 62%)"/>| <>
        ~s|<circle cx="120" cy="25" r="10" fill="hsl(45 90% 85%)"/>| <>
        ~s|<path d="M0 90 50 40l30 30 25-20 55 40z" fill="hsl(215 30% 38%)"/></svg>|

    "data:image/svg+xml," <> URI.encode(svg, &URI.char_unreserved?/1)
  end

  def render(assigns) do
    assigns = assign(assigns, :picture, picture())

    ~H"""
    <div id={@id} class="w-full max-w-md p-6">
      <.aspect_ratio ratio="16/9" class="overflow-hidden rounded-lg bg-muted">
        <img
          src={@picture}
          alt="Hills under a pale sun"
          class="size-full object-cover"
        />
      </.aspect_ratio>
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add aspect_ratio
```

## Matumizi

```heex
<.aspect_ratio ratio="16/9" class="overflow-hidden rounded-lg bg-muted">
  <img src="/images/cover.jpg" alt="Picha ya jalada" class="size-full object-cover" />
</.aspect_ratio>
```

`ratio` ni upana kwa urefu, kama `"16/9"`, `"4/3"` au `"1/1"`. Weka upana kwenye kisanduku; urefu unaufuata.

## Ufikikaji

Kisanduku hakiongezi maana yoyote, kwa hiyo ipe picha iliyo ndani yake `alt` yake.

## Mifano

### Mraba na 4/3

Kisanduku kilekile kama mraba na kama 4 kwa 3.

```elixir
defmodule MyAppWeb.AspectRatioSquare do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.AspectRatio

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-start gap-6 p-6">
      <div class="w-40">
        <.aspect_ratio
          ratio="1/1"
          id={"#{@id}-square"}
          class="rounded-lg bg-muted text-sm text-foreground"
        >
          <span class="absolute inset-0 flex items-center justify-center">1/1</span>
        </.aspect_ratio>
      </div>
      <div class="w-56">
        <.aspect_ratio
          ratio="4/3"
          id={"#{@id}-four-three"}
          class="rounded-lg bg-muted text-sm text-foreground"
        >
          <span class="absolute inset-0 flex items-center justify-center">4/3</span>
        </.aspect_ratio>
      </div>
    </div>
    """
  end
end
```

### Wima

Uwiano mrefu kama 9 kwa 16, kwa picha ya simu au hadithi.

```elixir
defmodule MyAppWeb.AspectRatioPortrait do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.AspectRatio
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-48 p-6">
      <.aspect_ratio ratio="9/16" class="overflow-hidden rounded-lg bg-muted">
        <div class="flex size-full items-center justify-center text-muted-foreground">
          <.icon name="image" class="size-8" />
          <span class="sr-only">Portrait placeholder</span>
        </div>
      </.aspect_ratio>
    </div>
    """
  end
end
```

### Kulia kwenda kushoto

Kisanduku kinahifadhi uwiano wake kwa mwelekeo wowote.

```elixir
defmodule MyAppWeb.AspectRatioRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.AspectRatio
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="w-full max-w-sm p-6">
      <.aspect_ratio ratio="16/9" class="overflow-hidden rounded-lg bg-muted">
        <div class="flex size-full items-center justify-center gap-2 text-sm text-muted-foreground">
          <.icon name="image" />
          Cover picture
        </div>
      </.aspect_ratio>
    </div>
    """
  end
end
```

## Kuhusu

Maandishi ya HTML tu, hakuna JavaScript. Kinaweka sifa ya CSS `aspect-ratio` kwenye kizuizi chenye upana wa mzazi wake, kwa hiyo urefu unafuata upana. Hakuna kinachopimwa kwenye kivinjari.

```heex
<.aspect_ratio ratio="16/9" class="overflow-hidden rounded-lg bg-muted">
  <img src={@cover} alt={@title} class="size-full object-cover" />
</.aspect_ratio>
```

`ratio` ni upana na urefu ulioandikwa `"16/9"`, `"4/3"` au `"1/1"`, au nambari moja (`"1.5"`, `1.5`). Kitu kingine chochote kinatoa `ArgumentError`, kwa sababu thamani inaingia kwenye sifa ya `style`. Maudhui hayapimwi kwa ajili yako: mpe picha `size-full` na `object-cover`, au `object-contain` ili ionekane yote.

## Marejeo ya API

### `<.aspect_ratio>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `ratio` | `any` | `"16/9"` | upana na urefu kama `"16/9"`, au nambari moja kama `"1.5"` au `1.5`. |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye kipengele cha nje. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maudhui ya kisanduku. |

## Kibodi

Mtindo: hakuna

Haina vitufe vyake yenyewe. Haipati kitovu cha kibodi.
