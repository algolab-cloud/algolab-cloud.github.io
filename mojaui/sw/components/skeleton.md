# Skeleton

Kishikilia nafasi kinachodunda kinachoshika mahali pa maudhui yanayoendelea kupakiwa.

```elixir
defmodule MyAppWeb.SkeletonCard do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Skeleton

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} aria-busy="true" class="flex items-center gap-4 p-6">
      <.skeleton class="size-12 shrink-0 rounded-full" />
      <div class="min-w-0 flex-1 space-y-2">
        <.skeleton class="h-4 w-full max-w-[250px]" />
        <.skeleton class="h-4 w-4/5 max-w-[200px]" />
      </div>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ skeletonCard() {
	<div id="example" aria-busy="true" class="flex items-center gap-4 p-6">
		@ui.Skeleton(ui.SkeletonProps{Class: "size-12 shrink-0 rounded-full"})
		<div class="min-w-0 flex-1 space-y-2">
			@ui.Skeleton(ui.SkeletonProps{Class: "h-4 w-full max-w-[250px]"})
			@ui.Skeleton(ui.SkeletonProps{Class: "h-4 w-4/5 max-w-[200px]"})
		</div>
	</div>
}
```

## Usakinishaji

```bash
mix moja_ui.add skeleton
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

Ipe skeleton ukubwa wa kitu kinachokuja.

```heex
<.skeleton class="h-4 w-48" />
<.skeleton class="size-10 rounded-full" />
```

## Ufikivu

Maumbo hayamwambii chochote kisoma skrini. Weka `role="status"` na lebo kama "Inapakia" kwenye eneo linaloyazunguka.

## Mifano

### Picha ya mtu

Duara na mistari miwili kwa mtu anayepakiwa.

```elixir
defmodule MyAppWeb.SkeletonAvatar do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Skeleton

  @impl true
  def render(assigns) do
    ~H"""
    <div
      id={@id}
      class="flex items-center gap-4"
      role="status"
      aria-label="Loading"
    >
      <.skeleton class="size-10 rounded-full" />
      <div class="grid gap-2">
        <.skeleton class="h-4 w-48" />
        <.skeleton class="h-4 w-32" />
      </div>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ skeletonAvatar() {
	<div
		id="example"
		class="flex items-center gap-4"
		role="status"
		aria-label="Loading"
	>
		@ui.Skeleton(ui.SkeletonProps{Class: "size-10 rounded-full"})
		<div class="grid gap-2">
			@ui.Skeleton(ui.SkeletonProps{Class: "h-4 w-48"})
			@ui.Skeleton(ui.SkeletonProps{Class: "h-4 w-32"})
		</div>
	</div>
}
```

### Maandishi

Mistari yenye urefu tofauti inaonekana kama aya.

```elixir
defmodule MyAppWeb.SkeletonText do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Skeleton

  @impl true
  def render(assigns) do
    ~H"""
    <div
      id={@id}
      class="grid w-full max-w-sm gap-2"
      role="status"
      aria-label="Loading"
    >
      <.skeleton class="h-5 w-1/2" />
      <.skeleton class="h-4 w-full" />
      <.skeleton class="h-4 w-full" />
      <.skeleton class="h-4 w-3/4" />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ skeletonText() {
	<div
		id="example"
		class="grid w-full max-w-sm gap-2"
		role="status"
		aria-label="Loading"
	>
		@ui.Skeleton(ui.SkeletonProps{Class: "h-5 w-1/2"})
		@ui.Skeleton(ui.SkeletonProps{Class: "h-4 w-full"})
		@ui.Skeleton(ui.SkeletonProps{Class: "h-4 w-full"})
		@ui.Skeleton(ui.SkeletonProps{Class: "h-4 w-3/4"})
	</div>
}
```

### Fomu

Lebo, sehemu za kuandika na kitufe kabla ya fomu kufika.

```elixir
defmodule MyAppWeb.SkeletonForm do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Skeleton

  @impl true
  def render(assigns) do
    ~H"""
    <div
      id={@id}
      class="grid w-full max-w-sm gap-6"
      role="status"
      aria-label="Loading"
    >
      <div :for={_ <- 1..2} class="grid gap-2">
        <.skeleton class="h-4 w-24" />
        <.skeleton class="h-9 w-full" />
      </div>
      <.skeleton class="h-9 w-24" />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ skeletonForm() {
	<div
		id="example"
		class="grid w-full max-w-sm gap-6"
		role="status"
		aria-label="Loading"
	>
		for range 2 {
			<div class="grid gap-2">
				@ui.Skeleton(ui.SkeletonProps{Class: "h-4 w-24"})
				@ui.Skeleton(ui.SkeletonProps{Class: "h-9 w-full"})
			</div>
		}
		@ui.Skeleton(ui.SkeletonProps{Class: "h-9 w-24"})
	</div>
}
```

### Jedwali

Safu na nguzo kwa ukubwa wa jedwali halisi, ili kitu kisiruke.

```elixir
defmodule MyAppWeb.SkeletonTable do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Skeleton

  @impl true
  def render(assigns) do
    ~H"""
    <div
      id={@id}
      class="grid w-full max-w-md gap-3"
      role="status"
      aria-label="Loading"
    >
      <div :for={_ <- 1..5} class="grid grid-cols-[1fr_6rem_4rem] gap-4">
        <.skeleton class="h-4" />
        <.skeleton class="h-4" />
        <.skeleton class="h-4" />
      </div>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ skeletonTable() {
	<div
		id="example"
		class="grid w-full max-w-md gap-3"
		role="status"
		aria-label="Loading"
	>
		for range 5 {
			<div class="grid grid-cols-[1fr_6rem_4rem] gap-4">
				@ui.Skeleton(ui.SkeletonProps{Class: "h-4"})
				@ui.Skeleton(ui.SkeletonProps{Class: "h-4"})
				@ui.Skeleton(ui.SkeletonProps{Class: "h-4"})
			</div>
		}
	</div>
}
```

### Ndani ya kadi

Safu zenye picha ya duara na mistari miwili.

```elixir
defmodule MyAppWeb.SkeletonList do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Skeleton

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex p-6">
      <.card class="w-full max-w-sm" aria-busy="true">
        <.card_header>
          <.skeleton class="h-4 w-1/2" />
          <.skeleton class="h-4 w-3/4" />
        </.card_header>
        <.card_content class="grid gap-3">
          <.skeleton class="h-10 w-full" />
          <.skeleton class="h-10 w-full" />
          <.skeleton class="h-10 w-full" />
        </.card_content>
      </.card>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ skeletonList() {
	<div id="example" class="flex p-6">
		@ui.Card(ui.CardProps{Class: "w-full max-w-sm", Attrs: templ.Attributes{"aria-busy": "true"}}) {
			@ui.CardHeader(ui.PartProps{}) {
				@ui.Skeleton(ui.SkeletonProps{Class: "h-4 w-1/2"})
				@ui.Skeleton(ui.SkeletonProps{Class: "h-4 w-3/4"})
			}
			@ui.CardContent(ui.PartProps{Class: "grid gap-3"}) {
				@ui.Skeleton(ui.SkeletonProps{Class: "h-10 w-full"})
				@ui.Skeleton(ui.SkeletonProps{Class: "h-10 w-full"})
				@ui.Skeleton(ui.SkeletonProps{Class: "h-10 w-full"})
			}
		}
	</div>
}
```

### Mwanga unaopita

Wimbi na kizuizi tuli, kando ya mpigo wa kawaida.

```elixir
defmodule MyAppWeb.SkeletonWave do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Skeleton

  @impl true
  def render(assigns) do
    ~H"""
    <div
      id={@id}
      class="grid w-full max-w-sm gap-6"
      role="status"
      aria-label="Loading"
    >
      <div :for={kind <- ~w(pulse wave none)} class="flex items-center gap-4">
        <.skeleton animation={kind} class="size-12 shrink-0 rounded-full" />
        <div class="grid flex-1 gap-2">
          <.skeleton animation={kind} class="h-4 w-full" />
          <.skeleton animation={kind} class="h-4 w-3/4" />
        </div>
      </div>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ skeletonWave() {
	<div
		id="example"
		class="grid w-full max-w-sm gap-6"
		role="status"
		aria-label="Loading"
	>
		for _, kind := range []string{"pulse", "wave", "none"} {
			<div class="flex items-center gap-4">
				@ui.Skeleton(ui.SkeletonProps{Animation: kind, Class: "size-12 shrink-0 rounded-full"})
				<div class="grid flex-1 gap-2">
					@ui.Skeleton(ui.SkeletonProps{Animation: kind, Class: "h-4 w-full"})
					@ui.Skeleton(ui.SkeletonProps{Animation: kind, Class: "h-4 w-3/4"})
				</div>
			</div>
		}
	</div>
}
```

### Kulia kwenda kushoto

Maumbo yanaakisi maudhui yanayoyawakilisha.

```elixir
defmodule MyAppWeb.SkeletonRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Skeleton

  @impl true
  def render(assigns) do
    ~H"""
    <div
      id={@id}
      dir="rtl"
      lang="ar"
      class="flex items-center gap-4"
      role="status"
      aria-label="جارٍ التحميل"
    >
      <.skeleton class="size-10 rounded-full" />
      <div class="grid gap-2"><.skeleton class="h-4 w-48" /><.skeleton class="h-4 w-32" /></div>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ skeletonRTL() {
	<div
		id="example"
		dir="rtl"
		lang="ar"
		class="flex items-center gap-4"
		role="status"
		aria-label="جارٍ التحميل"
	>
		@ui.Skeleton(ui.SkeletonProps{Class: "size-10 rounded-full"})
		<div class="grid gap-2">
			@ui.Skeleton(ui.SkeletonProps{Class: "h-4 w-48"})
			@ui.Skeleton(ui.SkeletonProps{Class: "h-4 w-32"})
		</div>
	</div>
}
```

## Kuhusu

HTML tu, hakuna JavaScript. Ni `div` tupu yenye ukubwa unaoipa, kwa hiyo inaweza kuwakilisha mstari wa maandishi, picha ya wasifu au kadi nzima.

```heex
<.skeleton class="h-4 w-48" />
<.skeleton class="size-12 rounded-full" />
<div aria-busy="true" class="space-y-2">
  <.skeleton class="h-4 w-full" />
  <.skeleton class="h-4 w-4/5" />
</div>
```

Ni `bg-accent` yenye `animate-pulse` na `rounded-md`. Mdundo unasimama chini ya `prefers-reduced-motion`, na kisanduku kinabaki tuli. Skeleton haina maudhui, kwa hiyo kisoma-skrini hakisomi kitu kwa ajili yake: weka `aria-busy="true"` kwenye eneo linalopakiwa, na useme kwa maneno pale ambapo kusubiri kuna umuhimu (tazama `spinner`).

## Marejeo ya API

### `<.skeleton>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada, yanayoipa ukubwa: `h-4 w-48`, `size-12 rounded-full`. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `animation` | `"pulse" \| "wave" \| "none"` | `"pulse"` | `pulse`, `wave` (mwanga unapita) au `none`. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye kipengele. |

## Marejeo ya API (Go)

### `ui.Skeleton`

`Skeleton(p SkeletonProps)`

Skeleton is a placeholder that holds the place of content still loading.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Animation` | `string` | `pulse`, `wave` (mwanga unapita) au `none`. |
| `Class` | `string` | madarasa ya ziada, yanayoipa ukubwa: `h-4 w-48`, `size-12 rounded-full`. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

## Kibodi

Mtindo: hakuna

Haina vitufe vyake yenyewe. Haipati kitovu cha kibodi.
