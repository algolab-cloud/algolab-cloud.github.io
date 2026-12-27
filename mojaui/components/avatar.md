# Avatar

A round picture of a person, with initials that show when there is no picture or it fails to load.

```elixir
defmodule MyAppWeb.AvatarBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Avatar

  # A small drawing made here, so the example needs no network.
  defp picture(hue) do
    svg =
      ~s|<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 64 64">| <>
        ~s|<rect width="64" height="64" fill="hsl(#{hue} 25% 60%)"/>| <>
        ~s|<circle cx="32" cy="25" r="11" fill="hsl(#{hue} 30% 90%)"/>| <>
        ~s|<path d="M10 64c2-14 12-22 22-22s20 8 22 22z" fill="hsl(#{hue} 30% 90%)"/></svg>|

    "data:image/svg+xml," <> URI.encode(svg, &URI.char_unreserved?/1)
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex items-center gap-4 p-6">
      <.avatar>
        <.avatar_image src={picture(215)} alt="Amina Juma" />
        <.avatar_fallback>{"AJ"}</.avatar_fallback>
      </.avatar>
      <.avatar>
        <.avatar_fallback>{"BM"}</.avatar_fallback>
      </.avatar>
      <div class="flex items-center gap-3">
        <.avatar size="lg">
          <.avatar_image src={picture(25)} alt="Neema Kileo" />
          <.avatar_fallback>{"NK"}</.avatar_fallback>
        </.avatar>
        <div class="text-sm leading-tight">
          <p class="font-medium">{"Neema Kileo"}</p>
          <p class="text-muted-foreground">Support lead</p>
        </div>
      </div>
    </div>
    """
  end
end
```

## Installation

```bash
mix moja_ui.add avatar
```

## Usage

```heex
<.avatar>
  <.avatar_image src="/images/person.jpg" alt="Amina Juma" />
  <.avatar_fallback>AJ</.avatar_fallback>
</.avatar>
```

`size` is `sm`, `default` or `lg`.

## Composition

```text
avatar_group
├─ avatar
│  ├─ avatar_image
│  └─ avatar_fallback
└─ avatar_group_count
```

A badge is not a part: put a positioned `span` beside the avatar in a `relative` box.

## Accessibility

`alt` names the person. When a badge carries meaning, say it in that name too, as in "Amina Juma, available".

## Examples

### Image

A picture drawn over its initials.

```elixir
defmodule MyAppWeb.AvatarImage do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Avatar

  # A small picture drawn in the page, so the example needs no network.
  defp picture do
    svg =
      ~s|<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 64 64">| <>
        ~s|<rect width="64" height="64" fill="hsl(215 25% 60%)"/>| <>
        ~s|<circle cx="32" cy="25" r="11" fill="hsl(215 30% 90%)"/>| <>
        ~s|<path d="M10 64c2-14 12-22 22-22s20 8 22 22z" fill="hsl(215 30% 90%)"/></svg>|

    "data:image/svg+xml," <> URI.encode(svg, &URI.char_unreserved?/1)
  end

  def render(assigns) do
    assigns = assign(assigns, :picture, picture())

    ~H"""
    <div id={@id} class="flex flex-wrap items-center gap-4 p-6">
      <.avatar>
        <.avatar_image src={@picture} alt="Amina Juma" />
        <.avatar_fallback>{"AJ"}</.avatar_fallback>
      </.avatar>
      <.avatar class="rounded-lg">
        <.avatar_image src={@picture} alt="Baraka Mushi" class="rounded-lg" />
        <.avatar_fallback class="rounded-lg">{"BM"}</.avatar_fallback>
      </.avatar>
    </div>
    """
  end
end
```

### Fallback

Initials show when there is no picture or it fails to load.

```elixir
defmodule MyAppWeb.AvatarFallback do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Avatar

  def render(assigns) do
    # A user without a photo has no URL.
    assigns = assign(assigns, :photo_url, nil)

    ~H"""
    <div id={@id} class="flex flex-col gap-6 p-6">
      <div class="flex items-center gap-4">
        <.avatar id={"#{@id}-no-src"}>
          <.avatar_image src={@photo_url} alt="Neema Kileo" />
          <.avatar_fallback>{"NK"}</.avatar_fallback>
        </.avatar>
        <p class="text-sm text-muted-foreground">
          No picture: the initials show.
        </p>
      </div>
      <div class="flex items-center gap-4">
        <.avatar id={"#{@id}-broken"}>
          <.avatar_image src="/images/missing-avatar.png" alt="Juma Ally" />
          <.avatar_fallback>{"JA"}</.avatar_fallback>
        </.avatar>
        <p class="text-sm text-muted-foreground">
          The picture did not load: the initials stay.
        </p>
      </div>
    </div>
    """
  end
end
```

### Sizes

sm, default and lg.

```elixir
defmodule MyAppWeb.AvatarSizes do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Avatar

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex items-center gap-4 p-6">
      <.avatar size="sm">
        <.avatar_fallback>{"SM"}</.avatar_fallback>
      </.avatar>
      <.avatar>
        <.avatar_fallback>{"MD"}</.avatar_fallback>
      </.avatar>
      <.avatar size="lg">
        <.avatar_fallback>{"LG"}</.avatar_fallback>
      </.avatar>
    </div>
    """
  end
end
```

### With a badge

A dot over the corner shows that someone is available.

```elixir
defmodule MyAppWeb.AvatarBadge do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Avatar

  # A small drawing made here, so the example needs no network.
  defp picture(hue) do
    svg =
      ~s|<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 64 64">| <>
        ~s|<rect width="64" height="64" fill="hsl(#{hue} 25% 60%)"/>| <>
        ~s|<circle cx="32" cy="25" r="11" fill="hsl(#{hue} 30% 90%)"/>| <>
        ~s|<path d="M10 64c2-14 12-22 22-22s20 8 22 22z" fill="hsl(#{hue} 30% 90%)"/></svg>|

    "data:image/svg+xml," <> URI.encode(svg, &URI.char_unreserved?/1)
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex items-center gap-6 p-6">
      <div
        :for={{size, dot} <- [{"sm", "size-2"}, {"default", "size-2.5"}, {"lg", "size-3"}]}
        class="relative inline-flex"
      >
        <.avatar size={size}>
          <.avatar_image src={picture(215)} alt="Amina Juma, available" />
          <.avatar_fallback>{"AJ"}</.avatar_fallback>
        </.avatar>
        <span
          class={["absolute end-0 bottom-0 rounded-full bg-success ring-2 ring-background", dot]}
          aria-hidden="true"
        ></span>
      </div>
    </div>
    """
  end
end
```

### Badge with an icon

A small icon in the badge says what it means.

```elixir
defmodule MyAppWeb.AvatarBadgeIcon do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Avatar
  import MyAppWeb.Components.UI.Icon

  # A small drawing made here, so the example needs no network.
  defp picture(hue) do
    svg =
      ~s|<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 64 64">| <>
        ~s|<rect width="64" height="64" fill="hsl(#{hue} 25% 60%)"/>| <>
        ~s|<circle cx="32" cy="25" r="11" fill="hsl(#{hue} 30% 90%)"/>| <>
        ~s|<path d="M10 64c2-14 12-22 22-22s20 8 22 22z" fill="hsl(#{hue} 30% 90%)"/></svg>|

    "data:image/svg+xml," <> URI.encode(svg, &URI.char_unreserved?/1)
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex items-center gap-6 p-6">
      <div class="relative inline-flex">
        <.avatar size="lg">
          <.avatar_image src={picture(160)} alt="Baraka Mushi, verified" />
          <.avatar_fallback>{"BM"}</.avatar_fallback>
        </.avatar>
        <span class="absolute end-0 bottom-0 flex size-4 items-center justify-center rounded-full bg-primary text-primary-foreground ring-2 ring-background">
          <.icon name="check" class="size-3" />
        </span>
      </div>
      <div class="relative inline-flex">
        <.avatar size="lg">
          <.avatar_image src={picture(25)} alt="Neema Kileo, add a photo" />
          <.avatar_fallback>{"NK"}</.avatar_fallback>
        </.avatar>
        <span class="absolute end-0 bottom-0 flex size-4 items-center justify-center rounded-full bg-primary text-primary-foreground ring-2 ring-background">
          <.icon name="plus" class="size-3" />
        </span>
      </div>
    </div>
    """
  end
end
```

### Group

Overlapping avatars in the three sizes.

```elixir
defmodule MyAppWeb.AvatarGroup do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Avatar

  # A small picture drawn in the page, so the example needs no network. In a
  # group the overlap covers part of each circle; a picture stays readable
  # where centred initials would clip, at `sm` most of all. The fallback sits
  # behind it and shows if the picture cannot load.
  defp picture(hue) do
    svg =
      ~s|<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 64 64">| <>
        ~s|<rect width="64" height="64" fill="hsl(#{hue} 25% 60%)"/>| <>
        ~s|<circle cx="32" cy="25" r="11" fill="hsl(#{hue} 30% 90%)"/>| <>
        ~s|<path d="M10 64c2-14 12-22 22-22s20 8 22 22z" fill="hsl(#{hue} 30% 90%)"/></svg>|

    "data:image/svg+xml," <> URI.encode(svg, &URI.char_unreserved?/1)
  end

  def render(assigns) do
    assigns =
      assigns
      |> assign(:picture_a, picture(215))
      |> assign(:picture_b, picture(160))
      |> assign(:picture_c, picture(25))

    ~H"""
    <div id={@id} class="flex flex-col gap-6 p-6">
      <.avatar_group>
        <.avatar>
          <.avatar_image src={@picture_a} alt="Amina Juma" />
          <.avatar_fallback>{"AJ"}</.avatar_fallback>
        </.avatar>
        <.avatar>
          <.avatar_image src={@picture_b} alt="Baraka Mushi" />
          <.avatar_fallback>{"BM"}</.avatar_fallback>
        </.avatar>
        <.avatar>
          <.avatar_image src={@picture_c} alt="Neema Kileo" />
          <.avatar_fallback>{"NK"}</.avatar_fallback>
        </.avatar>
        <.avatar_group_count>{"+3"}</.avatar_group_count>
      </.avatar_group>
      <.avatar_group>
        <.avatar size="lg">
          <.avatar_image src={@picture_a} alt="Amina Juma" />
          <.avatar_fallback>{"AJ"}</.avatar_fallback>
        </.avatar>
        <.avatar size="lg">
          <.avatar_image src={@picture_b} alt="Baraka Mushi" />
          <.avatar_fallback>{"BM"}</.avatar_fallback>
        </.avatar>
        <.avatar_group_count>{"+9"}</.avatar_group_count>
      </.avatar_group>
      <.avatar_group>
        <.avatar size="sm">
          <.avatar_image src={@picture_a} alt="Amina Juma" />
          <.avatar_fallback>{"AJ"}</.avatar_fallback>
        </.avatar>
        <.avatar size="sm">
          <.avatar_image src={@picture_b} alt="Baraka Mushi" />
          <.avatar_fallback>{"BM"}</.avatar_fallback>
        </.avatar>
        <.avatar size="sm">
          <.avatar_image src={@picture_c} alt="Neema Kileo" />
          <.avatar_fallback>{"NK"}</.avatar_fallback>
        </.avatar>
        <.avatar_group_count>{"+5"}</.avatar_group_count>
      </.avatar_group>
    </div>
    """
  end
end
```

### Group with a count

The count at the end says how many more there are.

```elixir
defmodule MyAppWeb.AvatarGroupCount do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Avatar

  # A small drawing made here, so the example needs no network.
  defp picture(hue) do
    svg =
      ~s|<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 64 64">| <>
        ~s|<rect width="64" height="64" fill="hsl(#{hue} 25% 60%)"/>| <>
        ~s|<circle cx="32" cy="25" r="11" fill="hsl(#{hue} 30% 90%)"/>| <>
        ~s|<path d="M10 64c2-14 12-22 22-22s20 8 22 22z" fill="hsl(#{hue} 30% 90%)"/></svg>|

    "data:image/svg+xml," <> URI.encode(svg, &URI.char_unreserved?/1)
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.avatar_group>
        <.avatar>
          <.avatar_image src={picture(215)} alt="Amina Juma" />
          <.avatar_fallback>{"AJ"}</.avatar_fallback>
        </.avatar>
        <.avatar>
          <.avatar_image src={picture(160)} alt="Baraka Mushi" />
          <.avatar_fallback>{"BM"}</.avatar_fallback>
        </.avatar>
        <.avatar>
          <.avatar_image src={picture(25)} alt="Neema Kileo" />
          <.avatar_fallback>{"NK"}</.avatar_fallback>
        </.avatar>
        <.avatar_group_count>+8</.avatar_group_count>
      </.avatar_group>
    </div>
    """
  end
end
```

### Group with an icon

An icon in place of the count, for adding someone.

```elixir
defmodule MyAppWeb.AvatarGroupIcon do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Avatar
  import MyAppWeb.Components.UI.Icon

  # A small drawing made here, so the example needs no network.
  defp picture(hue) do
    svg =
      ~s|<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 64 64">| <>
        ~s|<rect width="64" height="64" fill="hsl(#{hue} 25% 60%)"/>| <>
        ~s|<circle cx="32" cy="25" r="11" fill="hsl(#{hue} 30% 90%)"/>| <>
        ~s|<path d="M10 64c2-14 12-22 22-22s20 8 22 22z" fill="hsl(#{hue} 30% 90%)"/></svg>|

    "data:image/svg+xml," <> URI.encode(svg, &URI.char_unreserved?/1)
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.avatar_group>
        <.avatar>
          <.avatar_image src={picture(215)} alt="Amina Juma" />
          <.avatar_fallback>{"AJ"}</.avatar_fallback>
        </.avatar>
        <.avatar>
          <.avatar_image src={picture(160)} alt="Baraka Mushi" />
          <.avatar_fallback>{"BM"}</.avatar_fallback>
        </.avatar>
        <.avatar>
          <.avatar_image src={picture(25)} alt="Neema Kileo" />
          <.avatar_fallback>{"NK"}</.avatar_fallback>
        </.avatar>
        <.avatar_group_count>
          <.icon name="plus" />
          <span class="sr-only">Add a teammate</span>
        </.avatar_group_count>
      </.avatar_group>
    </div>
    """
  end
end
```

### As a menu button

The avatar opens the account menu.

```elixir
defmodule MyAppWeb.AvatarDropdown do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Avatar
  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Button

  # A small drawing made here, so the example needs no network.
  defp picture(hue) do
    svg =
      ~s|<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 64 64">| <>
        ~s|<rect width="64" height="64" fill="hsl(#{hue} 25% 60%)"/>| <>
        ~s|<circle cx="32" cy="25" r="11" fill="hsl(#{hue} 30% 90%)"/>| <>
        ~s|<path d="M10 64c2-14 12-22 22-22s20 8 22 22z" fill="hsl(#{hue} 30% 90%)"/></svg>|

    "data:image/svg+xml," <> URI.encode(svg, &URI.char_unreserved?/1)
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.dropdown_menu id="avatar-menu">
        <.dropdown_menu_trigger>
          <.button
            variant="ghost"
            size="icon"
            class="rounded-full"
            label={"AJ · " <> "Open account menu"}
          >
            <.avatar>
              <.avatar_image src={picture(215)} alt="Amina Juma" />
              <.avatar_fallback>{"AJ"}</.avatar_fallback>
            </.avatar>
          </.button>
        </.dropdown_menu_trigger>
        <.dropdown_menu_content align="start" class="w-48">
          <.dropdown_menu_label>{"Amina Juma"}</.dropdown_menu_label>
          <.dropdown_menu_separator />
          <.dropdown_menu_item>Profile</.dropdown_menu_item>
          <.dropdown_menu_item>Settings</.dropdown_menu_item>
          <.dropdown_menu_separator />
          <.dropdown_menu_item>Sign out</.dropdown_menu_item>
        </.dropdown_menu_content>
      </.dropdown_menu>
    </div>
    """
  end
end
```

### Right to left

The group overlaps from the right.

```elixir
defmodule MyAppWeb.AvatarRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Avatar

  # A small drawing made here, so the example needs no network.
  defp picture(hue) do
    svg =
      ~s|<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 64 64">| <>
        ~s|<rect width="64" height="64" fill="hsl(#{hue} 25% 60%)"/>| <>
        ~s|<circle cx="32" cy="25" r="11" fill="hsl(#{hue} 30% 90%)"/>| <>
        ~s|<path d="M10 64c2-14 12-22 22-22s20 8 22 22z" fill="hsl(#{hue} 30% 90%)"/></svg>|

    "data:image/svg+xml," <> URI.encode(svg, &URI.char_unreserved?/1)
  end

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="flex p-6">
      <.avatar_group>
        <.avatar>
          <.avatar_image src={picture(215)} alt="Amina Juma" />
          <.avatar_fallback>{"AJ"}</.avatar_fallback>
        </.avatar>
        <.avatar>
          <.avatar_image src={picture(160)} alt="Baraka Mushi" />
          <.avatar_fallback>{"BM"}</.avatar_fallback>
        </.avatar>
        <.avatar>
          <.avatar_image src={picture(25)} alt="Neema Kileo" />
          <.avatar_fallback>{"NK"}</.avatar_fallback>
        </.avatar>
        <.avatar_group_count>+3</.avatar_group_count>
      </.avatar_group>
    </div>
    """
  end
end
```

## About

Markup only, no JavaScript. Sizes and class strings are shadcn/ui new-york
v4's (`size-8` by default, `sm` is `size-6`, `lg` is `size-10`).

    <.avatar>
      <.avatar_image src={@user.photo_url} alt={@user.name} />
      <.avatar_fallback>AJ</.avatar_fallback>
    </.avatar>

    <.avatar_group>
      <.avatar><.avatar_fallback>AJ</.avatar_fallback></.avatar>
      <.avatar><.avatar_fallback>BK</.avatar_fallback></.avatar>
      <.avatar_group_count>+3</.avatar_group_count>
    </.avatar_group>

### The fallback

The fallback sits under the image, and the image is drawn over it. With no
`src` (the part is left out, or `src` is `nil`) only the fallback shows, with
no JavaScript at all. When a `src` fails to load (a broken link, an offline
device, a 404), the image paints nothing and the fallback stays visible.

Radix, and shadcn after it, track the load state in JavaScript. This component
has no script: `avatar_image` draws the picture as a CSS `background-image` on
a `role="img"` element named by `alt`, because a failed `<img>` paints a broken
image icon and its alt text over the fallback in every browser, and no
attribute or selector hides that in all of them. A picture with transparent
pixels lets the fallback show through. The trade-off of a background is that
the picture is not selectable, has no `loading="lazy"` and is not printed by
default; use a plain `<img>` where you need those.

`alt` is required on `avatar_image`: it is the avatar's accessible name. The
fallback's initials are read after it, so keep the initials short.

## API Reference

### `<.avatar>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `size` | `"default" \| "sm" \| "lg"` | `"default"` | `sm` is `size-6`, `default` is `size-8` and `lg` is `size-10`. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | An `avatar_image` and an `avatar_fallback`. |

### `<.avatar_image>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `src` (Required) | `string` | `—` | The picture's URL. `nil` or `""` renders nothing, so the fallback shows (a missing photo in your data is `nil`). |
| `alt` (Required) | `string` | `—` | The accessible name of the picture: usually the person's name. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

### `<.avatar_fallback>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | The initials, or an icon. |

### `<.avatar_group>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | Overlapping `avatar`s, then an optional count. |

### `<.avatar_group_count>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | The count, such as `+3`. |

## Keyboard

Pattern: none

No keys of its own. It is not focusable.
