# Avatar

Picha ya duara ya mtu, yenye herufi za kwanza zinazoonekana pale ambapo hakuna picha au haikupakia.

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

```templ
package main

import (
	"fmt"
	"net/url"
	"strings"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ avatarBasic() {
	<div id="example" class="flex items-center gap-4 p-6">
		@ui.Avatar(ui.AvatarProps{}) {
			@ui.AvatarImage(ui.AvatarImageProps{Src: avatarPicture(215), Alt: "Amina Juma"})
			@ui.AvatarFallback(ui.PartProps{}) {
				AJ
			}
		}
		@ui.Avatar(ui.AvatarProps{}) {
			@ui.AvatarFallback(ui.PartProps{}) {
				BM
			}
		}
		<div class="flex items-center gap-3">
			@ui.Avatar(ui.AvatarProps{Size: "lg"}) {
				@ui.AvatarImage(ui.AvatarImageProps{Src: avatarPicture(25), Alt: "Neema Kileo"})
				@ui.AvatarFallback(ui.PartProps{}) {
					NK
				}
			}
			<div class="text-sm leading-tight">
				<p class="font-medium">Neema Kileo</p>
				<p class="text-muted-foreground">Support lead</p>
			</div>
		</div>
	</div>
}

func avatarPicture(hue int) string {
	svg := fmt.Sprintf(
		`<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 64 64">`+
			`<rect width="64" height="64" fill="hsl(%d 25%% 60%%)"/>`+
			`<circle cx="32" cy="25" r="11" fill="hsl(%d 30%% 90%%)"/>`+
			`<path d="M10 64c2-14 12-22 22-22s20 8 22 22z" fill="hsl(%d 30%% 90%%)"/></svg>`,
		hue, hue, hue,
	)
	return drawing(svg)
}

// drawing is the address of an SVG picture that stands in the address itself.
func drawing(svg string) string {
	return "data:image/svg+xml," + strings.ReplaceAll(url.QueryEscape(svg), "+", "%20")
}
```

## Usakinishaji

```bash
mix moja_ui.add avatar
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

```heex
<.avatar>
  <.avatar_image src="/images/person.jpg" alt="Amina Juma" />
  <.avatar_fallback>AJ</.avatar_fallback>
</.avatar>
```

`size` ni `sm`, `default` au `lg`.

## Muundo

```text
avatar_group
├─ avatar
│  ├─ avatar_image
│  └─ avatar_fallback
└─ avatar_group_count
```

Alama si sehemu: weka `span` iliyowekwa nafasi karibu na avatar ndani ya kisanduku cha `relative`.

## Ufikikaji

`alt` inamtaja mtu. Alama ikiwa na maana, itaje pia kwenye jina hilo, kama "Amina Juma, yupo".

## Mifano

### Picha

Picha iliyowekwa juu ya herufi za mwanzo.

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

```templ
package main

import (
	"fmt"
	"net/url"
	"strings"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ avatarImage() {
	{{ pic := avatarPicture(215) }}
	<div id="example" class="flex flex-wrap items-center gap-4 p-6">
		@ui.Avatar(ui.AvatarProps{}) {
			@ui.AvatarImage(ui.AvatarImageProps{Src: pic, Alt: "Amina Juma"})
			@ui.AvatarFallback(ui.PartProps{}) {
				AJ
			}
		}
		@ui.Avatar(ui.AvatarProps{Class: "rounded-lg"}) {
			@ui.AvatarImage(ui.AvatarImageProps{Src: pic, Alt: "Baraka Mushi", Class: "rounded-lg"})
			@ui.AvatarFallback(ui.PartProps{Class: "rounded-lg"}) {
				BM
			}
		}
	</div>
}

func avatarPicture(hue int) string {
	svg := fmt.Sprintf(
		`<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 64 64">`+
			`<rect width="64" height="64" fill="hsl(%d 25%% 60%%)"/>`+
			`<circle cx="32" cy="25" r="11" fill="hsl(%d 30%% 90%%)"/>`+
			`<path d="M10 64c2-14 12-22 22-22s20 8 22 22z" fill="hsl(%d 30%% 90%%)"/></svg>`,
		hue, hue, hue,
	)
	return drawing(svg)
}

// drawing is the address of an SVG picture that stands in the address itself.
func drawing(svg string) string {
	return "data:image/svg+xml," + strings.ReplaceAll(url.QueryEscape(svg), "+", "%20")
}
```

### Mbadala

Herufi za mwanzo zinaonekana picha ikikosekana au ikishindwa kupakia.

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

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ avatarFallback() {
	<div id="example" class="flex flex-col gap-6 p-6">
		<div class="flex items-center gap-4">
			@ui.Avatar(ui.AvatarProps{ID: "example-no-src"}) {
				@ui.AvatarImage(ui.AvatarImageProps{Src: "", Alt: "Neema Kileo"})
				@ui.AvatarFallback(ui.PartProps{}) {
					NK
				}
			}
			<p class="text-sm text-muted-foreground">
				No picture: the initials show.
			</p>
		</div>
		<div class="flex items-center gap-4">
			@ui.Avatar(ui.AvatarProps{ID: "example-broken"}) {
				@ui.AvatarImage(ui.AvatarImageProps{Src: "/images/missing-avatar.png", Alt: "Juma Ally"})
				@ui.AvatarFallback(ui.PartProps{}) {
					JA
				}
			}
			<p class="text-sm text-muted-foreground">
				The picture did not load: the initials stay.
			</p>
		</div>
	</div>
}
```

### Ukubwa

sm, default na lg.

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

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ avatarSizes() {
	<div id="example" class="flex items-center gap-4 p-6">
		@ui.Avatar(ui.AvatarProps{Size: "sm"}) {
			@ui.AvatarFallback(ui.PartProps{}) {
				SM
			}
		}
		@ui.Avatar(ui.AvatarProps{}) {
			@ui.AvatarFallback(ui.PartProps{}) {
				MD
			}
		}
		@ui.Avatar(ui.AvatarProps{Size: "lg"}) {
			@ui.AvatarFallback(ui.PartProps{}) {
				LG
			}
		}
	</div>
}
```

### Na alama

Nukta kwenye kona inaonyesha mtu yupo.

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

```templ
package main

import (
	"fmt"
	"net/url"
	"strings"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ avatarBadge() {
	<div id="example" class="flex items-center gap-6 p-6">
		for _, item := range []struct{ size, dot string }{
			{"sm", "size-2"},
			{"default", "size-2.5"},
			{"lg", "size-3"},
		} {
			<div class="relative inline-flex">
				@ui.Avatar(ui.AvatarProps{Size: item.size}) {
					@ui.AvatarImage(ui.AvatarImageProps{Src: avatarPicture(215), Alt: "Amina Juma, available"})
					@ui.AvatarFallback(ui.PartProps{}) {
						AJ
					}
				}
				<span
					class={ "absolute end-0 bottom-0 rounded-full bg-success ring-2 ring-background " + item.dot }
					aria-hidden="true"
				></span>
			</div>
		}
	</div>
}

func avatarPicture(hue int) string {
	svg := fmt.Sprintf(
		`<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 64 64">`+
			`<rect width="64" height="64" fill="hsl(%d 25%% 60%%)"/>`+
			`<circle cx="32" cy="25" r="11" fill="hsl(%d 30%% 90%%)"/>`+
			`<path d="M10 64c2-14 12-22 22-22s20 8 22 22z" fill="hsl(%d 30%% 90%%)"/></svg>`,
		hue, hue, hue,
	)
	return drawing(svg)
}

// drawing is the address of an SVG picture that stands in the address itself.
func drawing(svg string) string {
	return "data:image/svg+xml," + strings.ReplaceAll(url.QueryEscape(svg), "+", "%20")
}
```

### Alama yenye ikoni

Ikoni ndogo kwenye alama inaeleza maana yake.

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

```templ
package main

import (
	"fmt"
	"net/url"
	"strings"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ avatarBadgeIcon() {
	<div id="example" class="flex items-center gap-6 p-6">
		<div class="relative inline-flex">
			@ui.Avatar(ui.AvatarProps{Size: "lg"}) {
				@ui.AvatarImage(ui.AvatarImageProps{Src: avatarPicture(160), Alt: "Baraka Mushi, verified"})
				@ui.AvatarFallback(ui.PartProps{}) {
					BM
				}
			}
			<span class="absolute end-0 bottom-0 flex size-4 items-center justify-center rounded-full bg-primary text-primary-foreground ring-2 ring-background">
				@ui.Icon(ui.IconProps{Name: "check", Class: "size-3"})
			</span>
		</div>
		<div class="relative inline-flex">
			@ui.Avatar(ui.AvatarProps{Size: "lg"}) {
				@ui.AvatarImage(ui.AvatarImageProps{Src: avatarPicture(25), Alt: "Neema Kileo, add a photo"})
				@ui.AvatarFallback(ui.PartProps{}) {
					NK
				}
			}
			<span class="absolute end-0 bottom-0 flex size-4 items-center justify-center rounded-full bg-primary text-primary-foreground ring-2 ring-background">
				@ui.Icon(ui.IconProps{Name: "plus", Class: "size-3"})
			</span>
		</div>
	</div>
}

func avatarPicture(hue int) string {
	svg := fmt.Sprintf(
		`<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 64 64">`+
			`<rect width="64" height="64" fill="hsl(%d 25%% 60%%)"/>`+
			`<circle cx="32" cy="25" r="11" fill="hsl(%d 30%% 90%%)"/>`+
			`<path d="M10 64c2-14 12-22 22-22s20 8 22 22z" fill="hsl(%d 30%% 90%%)"/></svg>`,
		hue, hue, hue,
	)
	return drawing(svg)
}

// drawing is the address of an SVG picture that stands in the address itself.
func drawing(svg string) string {
	return "data:image/svg+xml," + strings.ReplaceAll(url.QueryEscape(svg), "+", "%20")
}
```

### Kikundi

Avatar zinazopishana katika ukubwa mitatu.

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

```templ
package main

import (
	"fmt"
	"net/url"
	"strings"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ avatarGroup() {
	{{
		picA := avatarPicture(215)
		picB := avatarPicture(160)
		picC := avatarPicture(25)
	}}
	<div id="example" class="flex flex-col gap-6 p-6">
		@ui.AvatarGroup(ui.AvatarGroupProps{}) {
			@ui.Avatar(ui.AvatarProps{}) {
				@ui.AvatarImage(ui.AvatarImageProps{Src: picA, Alt: "Amina Juma"})
				@ui.AvatarFallback(ui.PartProps{}) {
					AJ
				}
			}
			@ui.Avatar(ui.AvatarProps{}) {
				@ui.AvatarImage(ui.AvatarImageProps{Src: picB, Alt: "Baraka Mushi"})
				@ui.AvatarFallback(ui.PartProps{}) {
					BM
				}
			}
			@ui.Avatar(ui.AvatarProps{}) {
				@ui.AvatarImage(ui.AvatarImageProps{Src: picC, Alt: "Neema Kileo"})
				@ui.AvatarFallback(ui.PartProps{}) {
					NK
				}
			}
			@ui.AvatarGroupCount(ui.PartProps{}) {
				+3
			}
		}
		@ui.AvatarGroup(ui.AvatarGroupProps{}) {
			@ui.Avatar(ui.AvatarProps{Size: "lg"}) {
				@ui.AvatarImage(ui.AvatarImageProps{Src: picA, Alt: "Amina Juma"})
				@ui.AvatarFallback(ui.PartProps{}) {
					AJ
				}
			}
			@ui.Avatar(ui.AvatarProps{Size: "lg"}) {
				@ui.AvatarImage(ui.AvatarImageProps{Src: picB, Alt: "Baraka Mushi"})
				@ui.AvatarFallback(ui.PartProps{}) {
					BM
				}
			}
			@ui.AvatarGroupCount(ui.PartProps{}) {
				+9
			}
		}
		@ui.AvatarGroup(ui.AvatarGroupProps{}) {
			@ui.Avatar(ui.AvatarProps{Size: "sm"}) {
				@ui.AvatarImage(ui.AvatarImageProps{Src: picA, Alt: "Amina Juma"})
				@ui.AvatarFallback(ui.PartProps{}) {
					AJ
				}
			}
			@ui.Avatar(ui.AvatarProps{Size: "sm"}) {
				@ui.AvatarImage(ui.AvatarImageProps{Src: picB, Alt: "Baraka Mushi"})
				@ui.AvatarFallback(ui.PartProps{}) {
					BM
				}
			}
			@ui.Avatar(ui.AvatarProps{Size: "sm"}) {
				@ui.AvatarImage(ui.AvatarImageProps{Src: picC, Alt: "Neema Kileo"})
				@ui.AvatarFallback(ui.PartProps{}) {
					NK
				}
			}
			@ui.AvatarGroupCount(ui.PartProps{}) {
				+5
			}
		}
	</div>
}

func avatarPicture(hue int) string {
	svg := fmt.Sprintf(
		`<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 64 64">`+
			`<rect width="64" height="64" fill="hsl(%d 25%% 60%%)"/>`+
			`<circle cx="32" cy="25" r="11" fill="hsl(%d 30%% 90%%)"/>`+
			`<path d="M10 64c2-14 12-22 22-22s20 8 22 22z" fill="hsl(%d 30%% 90%%)"/></svg>`,
		hue, hue, hue,
	)
	return drawing(svg)
}

// drawing is the address of an SVG picture that stands in the address itself.
func drawing(svg string) string {
	return "data:image/svg+xml," + strings.ReplaceAll(url.QueryEscape(svg), "+", "%20")
}
```

### Kundi lenye idadi

Idadi mwishoni inasema wangapi zaidi wapo.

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

```templ
package main

import (
	"fmt"
	"net/url"
	"strings"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ avatarGroupCount() {
	<div id="example" class="p-6">
		@ui.AvatarGroup(ui.AvatarGroupProps{}) {
			@ui.Avatar(ui.AvatarProps{}) {
				@ui.AvatarImage(ui.AvatarImageProps{Src: avatarPicture(215), Alt: "Amina Juma"})
				@ui.AvatarFallback(ui.PartProps{}) {
					AJ
				}
			}
			@ui.Avatar(ui.AvatarProps{}) {
				@ui.AvatarImage(ui.AvatarImageProps{Src: avatarPicture(160), Alt: "Baraka Mushi"})
				@ui.AvatarFallback(ui.PartProps{}) {
					BM
				}
			}
			@ui.Avatar(ui.AvatarProps{}) {
				@ui.AvatarImage(ui.AvatarImageProps{Src: avatarPicture(25), Alt: "Neema Kileo"})
				@ui.AvatarFallback(ui.PartProps{}) {
					NK
				}
			}
			@ui.AvatarGroupCount(ui.PartProps{}) {
				+8
			}
		}
	</div>
}

func avatarPicture(hue int) string {
	svg := fmt.Sprintf(
		`<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 64 64">`+
			`<rect width="64" height="64" fill="hsl(%d 25%% 60%%)"/>`+
			`<circle cx="32" cy="25" r="11" fill="hsl(%d 30%% 90%%)"/>`+
			`<path d="M10 64c2-14 12-22 22-22s20 8 22 22z" fill="hsl(%d 30%% 90%%)"/></svg>`,
		hue, hue, hue,
	)
	return drawing(svg)
}

// drawing is the address of an SVG picture that stands in the address itself.
func drawing(svg string) string {
	return "data:image/svg+xml," + strings.ReplaceAll(url.QueryEscape(svg), "+", "%20")
}
```

### Kundi lenye ikoni

Ikoni badala ya idadi, kwa kuongeza mtu.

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

```templ
package main

import (
	"fmt"
	"net/url"
	"strings"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ avatarGroupIcon() {
	<div id="example" class="p-6">
		@ui.AvatarGroup(ui.AvatarGroupProps{}) {
			@ui.Avatar(ui.AvatarProps{}) {
				@ui.AvatarImage(ui.AvatarImageProps{Src: avatarPicture(215), Alt: "Amina Juma"})
				@ui.AvatarFallback(ui.PartProps{}) {
					AJ
				}
			}
			@ui.Avatar(ui.AvatarProps{}) {
				@ui.AvatarImage(ui.AvatarImageProps{Src: avatarPicture(160), Alt: "Baraka Mushi"})
				@ui.AvatarFallback(ui.PartProps{}) {
					BM
				}
			}
			@ui.Avatar(ui.AvatarProps{}) {
				@ui.AvatarImage(ui.AvatarImageProps{Src: avatarPicture(25), Alt: "Neema Kileo"})
				@ui.AvatarFallback(ui.PartProps{}) {
					NK
				}
			}
			@ui.AvatarGroupCount(ui.PartProps{}) {
				@ui.Icon(ui.IconProps{Name: "plus"})
				<span class="sr-only">Add a teammate</span>
			}
		}
	</div>
}

func avatarPicture(hue int) string {
	svg := fmt.Sprintf(
		`<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 64 64">`+
			`<rect width="64" height="64" fill="hsl(%d 25%% 60%%)"/>`+
			`<circle cx="32" cy="25" r="11" fill="hsl(%d 30%% 90%%)"/>`+
			`<path d="M10 64c2-14 12-22 22-22s20 8 22 22z" fill="hsl(%d 30%% 90%%)"/></svg>`,
		hue, hue, hue,
	)
	return drawing(svg)
}

// drawing is the address of an SVG picture that stands in the address itself.
func drawing(svg string) string {
	return "data:image/svg+xml," + strings.ReplaceAll(url.QueryEscape(svg), "+", "%20")
}
```

### Kama kitufe cha menyu

Avatar inafungua menyu ya akaunti.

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

```templ
package main

import (
	"fmt"
	"net/url"
	"strings"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ avatarDropdown() {
	<div id="example" class="p-6">
		@ui.DropdownMenu(ui.DropdownMenuProps{ID: "avatar-menu"}) {
			@ui.DropdownMenuTrigger(ui.DropdownMenuTriggerProps{}) {
				@ui.Button(ui.ButtonProps{
					Variant: "ghost",
					Size:    "icon",
					Class:   "rounded-full",
					Label:   "AJ · " + "Open account menu",
				}) {
					@ui.Avatar(ui.AvatarProps{}) {
						@ui.AvatarImage(ui.AvatarImageProps{Src: avatarPicture(215), Alt: "Amina Juma"})
						@ui.AvatarFallback(ui.PartProps{}) {
							AJ
						}
					}
				}
			}
			@ui.DropdownMenuContent(ui.DropdownMenuContentProps{Align: "start", Class: "w-48"}) {
				@ui.DropdownMenuLabel(ui.DropdownMenuLabelProps{}) {
					Amina Juma
				}
				@ui.DropdownMenuSeparator(ui.PartProps{})
				@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
					Profile
				}
				@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
					Settings
				}
				@ui.DropdownMenuSeparator(ui.PartProps{})
				@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
					Sign out
				}
			}
		}
	</div>
}

func avatarPicture(hue int) string {
	svg := fmt.Sprintf(
		`<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 64 64">`+
			`<rect width="64" height="64" fill="hsl(%d 25%% 60%%)"/>`+
			`<circle cx="32" cy="25" r="11" fill="hsl(%d 30%% 90%%)"/>`+
			`<path d="M10 64c2-14 12-22 22-22s20 8 22 22z" fill="hsl(%d 30%% 90%%)"/></svg>`,
		hue, hue, hue,
	)
	return drawing(svg)
}

// drawing is the address of an SVG picture that stands in the address itself.
func drawing(svg string) string {
	return "data:image/svg+xml," + strings.ReplaceAll(url.QueryEscape(svg), "+", "%20")
}
```

### Hali

Nukta yenye neno kwa kisoma-skrini. Mwanga unasema kuwa ni ya moja kwa moja.

```elixir
defmodule MyAppWeb.AvatarStatus do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Avatar

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex items-center gap-6 p-2">
      <.avatar size="lg" status="online" pulse>
        <.avatar_fallback>{"AJ"}</.avatar_fallback>
      </.avatar>
      <.avatar size="lg" status="away">
        <.avatar_fallback>{"BM"}</.avatar_fallback>
      </.avatar>
      <.avatar status="busy">
        <.avatar_fallback>{"NK"}</.avatar_fallback>
      </.avatar>
      <.avatar size="sm" status="offline">
        <.avatar_fallback>{"P"}</.avatar_fallback>
      </.avatar>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ avatarStatus() {
	<div id="example" class="flex items-center gap-6 p-2">
		@ui.Avatar(ui.AvatarProps{Size: "lg", Status: "online", Pulse: true}) {
			@ui.AvatarFallback(ui.PartProps{}) {
				AJ
			}
		}
		@ui.Avatar(ui.AvatarProps{Size: "lg", Status: "away"}) {
			@ui.AvatarFallback(ui.PartProps{}) {
				BM
			}
		}
		@ui.Avatar(ui.AvatarProps{Status: "busy"}) {
			@ui.AvatarFallback(ui.PartProps{}) {
				NK
			}
		}
		@ui.Avatar(ui.AvatarProps{Size: "sm", Status: "offline"}) {
			@ui.AvatarFallback(ui.PartProps{}) {
				P
			}
		}
	</div>
}
```

### Maumbo, pete na kupishana

Mraba kwa timu, pete kwa mtu ambaye ni zamu yake, na njia nne za kupishana.

```elixir
defmodule MyAppWeb.AvatarLooks do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Avatar

  defp people do
    [
      {"Amina Juma", 215},
      {"Baraka Mushi", 160},
      {"Neema Kileo", 25}
    ]
  end

  # A small drawing made here, so the example needs no network.
  defp picture(hue) do
    svg =
      ~s|<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 64 64">| <>
        ~s|<rect width="64" height="64" fill="hsl(#{hue} 25% 60%)"/>| <>
        ~s|<circle cx="32" cy="25" r="11" fill="hsl(#{hue} 30% 90%)"/>| <>
        ~s|<path d="M10 64c2-14 12-22 22-22s20 8 22 22z" fill="hsl(#{hue} 30% 90%)"/></svg>|

    "data:image/svg+xml," <> URI.encode(svg, &URI.char_unreserved?/1)
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid justify-items-center gap-6 p-2">
      <div class="flex items-center gap-6">
        <.avatar size="lg" shape="square">
          <.avatar_fallback>{"T1"}</.avatar_fallback>
        </.avatar>
        <.avatar size="lg" shape="square" status="online">
          <.avatar_fallback>{"T2"}</.avatar_fallback>
        </.avatar>
        <.avatar size="lg" ring="primary">
          <.avatar_fallback>{"AJ"}</.avatar_fallback>
        </.avatar>
        <.avatar size="lg" ring="success">
          <.avatar_fallback>{"BM"}</.avatar_fallback>
        </.avatar>
      </div>
      <div class="flex flex-wrap items-center justify-center gap-6">
        <.avatar_group :for={spacing <- ["tight", "default", "loose", "none"]} spacing={spacing}>
          <.avatar :for={{name, hue} <- people()}>
            <.avatar_image src={picture(hue)} alt={name} />
          </.avatar>
        </.avatar_group>
      </div>
    </div>
    """
  end
end
```

```templ
package main

import (
	"fmt"
	"net/url"
	"strings"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ avatarLooks() {
	{{
		people := []struct {
			name string
			hue  int
		}{
			{"Amina Juma", 215},
			{"Baraka Mushi", 160},
			{"Neema Kileo", 25},
		}
	}}
	<div id="example" class="grid justify-items-center gap-6 p-2">
		<div class="flex items-center gap-6">
			@ui.Avatar(ui.AvatarProps{Size: "lg", Shape: "square"}) {
				@ui.AvatarFallback(ui.PartProps{}) {
					T1
				}
			}
			@ui.Avatar(ui.AvatarProps{Size: "lg", Shape: "square", Status: "online"}) {
				@ui.AvatarFallback(ui.PartProps{}) {
					T2
				}
			}
			@ui.Avatar(ui.AvatarProps{Size: "lg", Ring: "primary"}) {
				@ui.AvatarFallback(ui.PartProps{}) {
					AJ
				}
			}
			@ui.Avatar(ui.AvatarProps{Size: "lg", Ring: "success"}) {
				@ui.AvatarFallback(ui.PartProps{}) {
					BM
				}
			}
		</div>
		<div class="flex flex-wrap items-center justify-center gap-6">
			for _, spacing := range []string{"tight", "default", "loose", "none"} {
				@ui.AvatarGroup(ui.AvatarGroupProps{Spacing: spacing}) {
					for _, person := range people {
						@ui.Avatar(ui.AvatarProps{}) {
							@ui.AvatarImage(ui.AvatarImageProps{Src: avatarPicture(person.hue), Alt: person.name})
						}
					}
				}
			}
		</div>
	</div>
}

func avatarPicture(hue int) string {
	svg := fmt.Sprintf(
		`<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 64 64">`+
			`<rect width="64" height="64" fill="hsl(%d 25%% 60%%)"/>`+
			`<circle cx="32" cy="25" r="11" fill="hsl(%d 30%% 90%%)"/>`+
			`<path d="M10 64c2-14 12-22 22-22s20 8 22 22z" fill="hsl(%d 30%% 90%%)"/></svg>`,
		hue, hue, hue,
	)
	return drawing(svg)
}

// drawing is the address of an SVG picture that stands in the address itself.
func drawing(svg string) string {
	return "data:image/svg+xml," + strings.ReplaceAll(url.QueryEscape(svg), "+", "%20")
}
```

### Mwendo chini ya kielekezi

Kundi linafunguka, kila mtu aonekane mzima. Picha ya mwisho inakua.

```elixir
defmodule MyAppWeb.AvatarHover do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Avatar

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center justify-center gap-6 p-6">
      <.avatar_group hover="spread" class="me-8">
        <.avatar :for={initials <- ["AJ", "BM", "CK", "DS"]}>
          <.avatar_fallback>{initials}</.avatar_fallback>
        </.avatar>
        <.avatar_group_count>+3</.avatar_group_count>
      </.avatar_group>
      <.avatar size="lg" hover="grow">
        <.avatar_fallback>{"AJ"}</.avatar_fallback>
      </.avatar>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ avatarHover() {
	<div id="example" class="flex flex-wrap items-center justify-center gap-6 p-6">
		@ui.AvatarGroup(ui.AvatarGroupProps{Hover: "spread", Class: "me-8"}) {
			for _, initials := range []string{"AJ", "BM", "CK", "DS"} {
				@ui.Avatar(ui.AvatarProps{}) {
					@ui.AvatarFallback(ui.PartProps{}) {
						{ initials }
					}
				}
			}
			@ui.AvatarGroupCount(ui.PartProps{}) {
				+3
			}
		}
		@ui.Avatar(ui.AvatarProps{Size: "lg", Hover: "grow"}) {
			@ui.AvatarFallback(ui.PartProps{}) {
				AJ
			}
		}
	</div>
}
```

### Kulia kwenda kushoto

Kundi linapishana kuanzia kulia.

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

```templ
package main

import (
	"fmt"
	"net/url"
	"strings"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ avatarRTL() {
	<div id="example" dir="rtl" class="flex p-6">
		@ui.AvatarGroup(ui.AvatarGroupProps{}) {
			@ui.Avatar(ui.AvatarProps{}) {
				@ui.AvatarImage(ui.AvatarImageProps{Src: avatarPicture(215), Alt: "Amina Juma"})
				@ui.AvatarFallback(ui.PartProps{}) {
					AJ
				}
			}
			@ui.Avatar(ui.AvatarProps{}) {
				@ui.AvatarImage(ui.AvatarImageProps{Src: avatarPicture(160), Alt: "Baraka Mushi"})
				@ui.AvatarFallback(ui.PartProps{}) {
					BM
				}
			}
			@ui.Avatar(ui.AvatarProps{}) {
				@ui.AvatarImage(ui.AvatarImageProps{Src: avatarPicture(25), Alt: "Neema Kileo"})
				@ui.AvatarFallback(ui.PartProps{}) {
					NK
				}
			}
			@ui.AvatarGroupCount(ui.PartProps{}) {
				+3
			}
		}
	</div>
}

func avatarPicture(hue int) string {
	svg := fmt.Sprintf(
		`<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 64 64">`+
			`<rect width="64" height="64" fill="hsl(%d 25%% 60%%)"/>`+
			`<circle cx="32" cy="25" r="11" fill="hsl(%d 30%% 90%%)"/>`+
			`<path d="M10 64c2-14 12-22 22-22s20 8 22 22z" fill="hsl(%d 30%% 90%%)"/></svg>`,
		hue, hue, hue,
	)
	return drawing(svg)
}

// drawing is the address of an SVG picture that stands in the address itself.
func drawing(svg string) string {
	return "data:image/svg+xml," + strings.ReplaceAll(url.QueryEscape(svg), "+", "%20")
}
```

## Kuhusu

Maandishi ya HTML tu, hakuna JavaScript. Ukubwa na madarasa ni vya shadcn/ui new-york v4 (`size-8` kwa kawaida, `sm` ni `size-6`, `lg` ni `size-10`).

```heex
<.avatar>
  <.avatar_image src={@user.photo_url} alt={@user.name} />
  <.avatar_fallback>AJ</.avatar_fallback>
</.avatar>

<.avatar_group>
  <.avatar><.avatar_fallback>AJ</.avatar_fallback></.avatar>
  <.avatar><.avatar_fallback>BK</.avatar_fallback></.avatar>
  <.avatar_group_count>+3</.avatar_group_count>
</.avatar_group>
```

### Mbadala

Mbadala (herufi za kwanza) uko chini ya picha, na picha inachorwa juu yake. Bila `src` (sehemu imeachwa, au `src` ni `nil`) mbadala pekee unaonekana, bila JavaScript yoyote. `src` ikishindwa kupakia (kiungo kibovu, kifaa kisicho mtandaoni, 404), picha haichori kitu na mbadala unabaki.

Radix, na shadcn baada yake, hufuatilia hali ya kupakia kwa JavaScript. Kijenzi hiki hakina script: `avatar_image` inachora picha kama `background-image` ya CSS kwenye kipengele chenye `role="img"` kinachopewa jina na `alt`, kwa sababu `<img>` iliyoshindwa kupakia huchora aikoni ya picha iliyovunjika na maandishi ya alt juu ya mbadala katika kila kivinjari, na hakuna sifa wala kiteuzi kinachoficha hilo kote. Picha yenye pikseli zinazopitisha nuru huacha mbadala uonekane nyuma yake. Gharama ya usuli ni kwamba picha haiwezi kuchaguliwa, haina `loading="lazy"` na haichapishwi kwa kawaida; tumia `<img>` ya kawaida pale unapohitaji hayo.

`alt` inahitajika kwenye `avatar_image`: ndilo jina la avatar kwa teknolojia saidizi. Herufi za mbadala zinasomwa baada yake, kwa hiyo ziwe fupi.

### Umbo, pete na hali

`shape="square"` ina pembe za kidhibiti, kwa timu au taasisi. `ring` huchora pete ya rangi yenye nafasi kuizunguka, kwa mtu ambaye ni zamu yake. `status` huweka nukta kwenye kona, pamoja na neno lake kwa kisoma-skrini ("Mtandaoni", au `status_label` yako), na `pulse` hufanya mwanga utoke kwenye nukta, kwa kitu cha moja kwa moja:

```heex
<.avatar status="online" pulse ring="primary">…</.avatar>
```

Rangi peke yake husema kidogo: hali ikiwa muhimu, andika neno kando ya avatar pia. Pete hufika 4 px nje ya avatar: iachie nafasi hiyo ndani ya kipengele kinachokata. Kwenye kikundi, `spacing` huamua avatar zinapishana kiasi gani. `tight` ni ya picha: hufunika sehemu ya herufi, ambazo husomeka vizuri kwa `loose` au `none`.

### Mwendo chini ya kielekezi

`hover="grow"` huacha avatar ikue kidogo. `<.avatar_group hover="spread">` hutenganisha avatar, kila moja ionekane nzima. Avatar au kundi lililo ndani ya kiungo au kitufe hufuata hicho, pia kwa kibodi. Hakuna kingine kinachosogea, kwa hiyo kundi linalotanuka hupita juu ya kilicho baada yake: kiachie nafasi, kwa mfano `class="me-8"`.

## Marejeo ya API

### `<.avatar>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `size` | `"default" \| "sm" \| "lg"` | `"default"` | ukubwa: `default` (`size-8`), `sm` (`size-6`) au `lg` (`size-10`). |
| `shape` | `"circle" \| "square"` | `"circle"` | `circle` (kawaida), au `square` yenye pembe za kidhibiti, kwa timu au taasisi. |
| `ring` | `"none" \| "neutral" \| "primary" \| "success" \| "destructive"` | `"none"` | pete ya rangi kuzunguka avatar: `none`, `neutral`, `primary`, `success` au `destructive`. |
| `status` | `nil \| "online" \| "away" \| "busy" \| "offline"` | `nil` | nukta kwenye kona: `online`, `away`, `busy` au `offline`, pamoja na neno lake kwa kisoma-skrini. |
| `status_label` | `string` | `nil` | neno lililofichwa la `status`. Kawaida ni "Mtandaoni", "Hayupo kwa sasa" na kadhalika. |
| `pulse` | `boolean` | `false` | nukta ya `status` hutoa mwanga, kwa kitu cha moja kwa moja. |
| `hover` | `"none" \| "grow"` | `"none"` | `none` au `grow`: avatar inakua kidogo chini ya kielekezi. |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye kipengele cha nje. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | `avatar_image` na `avatar_fallback`. |

### `<.avatar_image>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `src` (Inahitajika) | `string` | `—` | anwani ya picha. `nil` au `""` haichori kitu, kwa hiyo mbadala unaonekana. |
| `alt` (Inahitajika) | `string` | `—` | jina la picha kwa teknolojia saidizi, kwa kawaida jina la mtu. Linahitajika. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

### `<.avatar_fallback>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | herufi za kwanza, au aikoni. |

### `<.avatar_group>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `spacing` | `"tight" \| "default" \| "loose" \| "none"` | `"default"` | avatar zinapishana kiasi gani: `tight`, `default`, `loose`, au `none` kwa zilizo kando kwa kando. |
| `hover` | `"none" \| "spread"` | `"none"` | `none` au `spread`: avatar zinatengana chini ya kielekezi. Acha nafasi baada ya kundi. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | `avatar` zinazopishana, kisha idadi ukipenda. |

### `<.avatar_group_count>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | idadi, kama `+3`. |

## Marejeo ya API (Go)

### `ui.Avatar`

`Avatar(p AvatarProps)`

Avatar renders a round (or square) picture with initials behind it.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | Id ya elementi. |
| `Size` | `string` | ukubwa: `default` (`size-8`), `sm` (`size-6`) au `lg` (`size-10`). |
| `Shape` | `string` | `circle` (kawaida), au `square` yenye pembe za kidhibiti, kwa timu au taasisi. |
| `Ring` | `string` | pete ya rangi kuzunguka avatar: `none`, `neutral`, `primary`, `success` au `destructive`. |
| `Status` | `string` | nukta kwenye kona: `online`, `away`, `busy` au `offline`, pamoja na neno lake kwa kisoma-skrini. |
| `StatusLabel` | `string` | neno lililofichwa la `status`. Kawaida ni "Mtandaoni", "Hayupo kwa sasa" na kadhalika. |
| `Pulse` | `bool` | nukta ya `status` hutoa mwanga, kwa kitu cha moja kwa moja. |
| `Hover` | `string` | none (default) or grow. |
| `Class` | `string` | madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.AvatarImage`

`AvatarImage(p AvatarImageProps)`

AvatarImage draws the avatar picture over the fallback.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Src` | `string` | Src is the picture URL. Empty renders nothing so the fallback shows. |
| `Alt` | `string` | jina la picha kwa teknolojia saidizi, kwa kawaida jina la mtu. Linahitajika. |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.AvatarFallback`

`AvatarFallback(p PartProps)`

AvatarFallback renders the initials or icon behind the picture.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.AvatarGroup`

`AvatarGroup(p AvatarGroupProps)`

AvatarGroup overlaps a row of avatars.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Spacing` | `string` | avatar zinapishana kiasi gani: `tight`, `default`, `loose`, au `none` kwa zilizo kando kwa kando. |
| `Hover` | `string` | none (default) or spread. |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.AvatarGroupCount`

`AvatarGroupCount(p PartProps)`

AvatarGroupCount renders the trailing count (such as "+3") in an AvatarGroup.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

## Kibodi

Mtindo: hakuna

Haina vitufe vyake yenyewe. Haipati kitovu cha kibodi.
