# Drawer

Paneli inayoingia kutoka ukingo wa skrini, inayoweza kuvutwa kuifunga, inayotulia kwenye urefu unaochagua, na inayotunza maudhui yake hai ikiwa wazi.

```elixir
defmodule MyAppWeb.DrawerDemo do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Drawer
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  def mount(socket), do: {:ok, assign(socket, tick: 0, target_count: 60)}

  def handle_event("step", %{"by" => by}, socket),
    do: {:noreply, update(socket, :target_count, &(&1 + String.to_integer(by)))}

  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.drawer id="drawer-demo">
        <.drawer_trigger for="drawer-demo" variant="outline">
          Set a target
        </.drawer_trigger>
        <.drawer_content for="drawer-demo">
          <div class="mx-auto w-full max-w-sm">
            <.drawer_header>
              <.drawer_title for="drawer-demo">Calls a day</.drawer_title>
              <.drawer_description for="drawer-demo">
                How many calls should the team answer?
              </.drawer_description>
            </.drawer_header>
            <div class="flex items-center justify-center gap-6 p-4">
              <.button
                variant="outline"
                size="icon"
                label="Fewer"
                disabled={@target_count <= 10}
                phx-click="step"
                phx-value-by="-10"
                phx-target={@myself}
              ><.icon name="minus" /></.button>
              <p class="w-24 text-center text-5xl font-semibold tabular-nums" role="status">
                {@target_count}
              </p>
              <.button
                variant="outline"
                size="icon"
                label="More"
                disabled={@target_count >= 200}
                phx-click="step"
                phx-value-by="10"
                phx-target={@myself}
              ><.icon name="plus" /></.button>
            </div>
            <.drawer_footer>
              <.drawer_close for="drawer-demo">
                <.button>Save target</.button>
              </.drawer_close>
              <.drawer_close for="drawer-demo" id="drawer-demo-close-2">
                <.button variant="outline">Cancel</.button>
              </.drawer_close>
            </.drawer_footer>
          </div>
        </.drawer_content>
      </.drawer>
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add drawer
```

## Matumizi

```heex
<.drawer id="goal">
  <.drawer_trigger for="goal" variant="outline">Weka lengo</.drawer_trigger>
  <.drawer_content for="goal">
    <.drawer_header>
      <.drawer_title for="goal">Lengo la siku</.drawer_title>
      <.drawer_description for="goal">Simu ngapi kwa siku?</.drawer_description>
    </.drawer_header>
  </.drawer_content>
</.drawer>
```

## Muundo

```text
drawer
├─ drawer_trigger
└─ drawer_content
   ├─ drawer_header
   │  ├─ drawer_title
   │  └─ drawer_description
   └─ drawer_footer
      └─ drawer_close
```

## Urefu wa kupumzika

```heex
<.drawer id="places" snap_points={[0.4, 0.7, 1]} on_snap_change="height">
  <.drawer_trigger for="places">Onyesha mahali</.drawer_trigger>
  <.drawer_content for="places" size="full" handle="button">…</.drawer_content>
</.drawer>
```

## Ufikikaji

Kuvuta si njia pekee: Escape na `drawer_close` pia huifunga, na kwa `handle="button"` urefu hubadilishwa kwa kubonyeza au kwa vitufe vya mishale.

## Drawer au dialog

Drawer inafaa simu na kidole gumba. Dialog inafaa skrini pana. `desktop="dialog"` hukupa zote mbili kwa msimbo mmoja, na hutunza kilichoandikwa upana wa dirisha ukibadilika.

## Mifano

### Lengo la mazoezi

Paneli kutoka chini inayoweza kuburutwa chini ili kufungwa.

```elixir
defmodule MyAppWeb.DrawerBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Drawer
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  @step 10

  def mount(socket), do: {:ok, assign(socket, tick: 0, goal: 350)}

  def handle_event("less", _params, socket),
    do: {:noreply, assign(socket, :goal, max(200, socket.assigns.goal - @step))}

  def handle_event("more", _params, socket),
    do: {:noreply, assign(socket, :goal, min(400, socket.assigns.goal + @step))}

  def render(assigns) do
    ~H"""
    <div id={@id}>
      <.drawer id="drawer-basic">
        <.drawer_trigger for="drawer-basic" variant="outline">
          Open drawer
        </.drawer_trigger>
        <.drawer_content for="drawer-basic">
          <div class="mx-auto w-full max-w-sm">
            <.drawer_header>
              <.drawer_title for="drawer-basic">Move goal</.drawer_title>
              <.drawer_description for="drawer-basic">
                Set your daily activity goal.
              </.drawer_description>
            </.drawer_header>
            <div class="p-4 pb-0">
              <div class="flex items-center justify-center gap-2">
                <.button
                  id="drawer-basic-less"
                  variant="outline"
                  size="icon"
                  class="size-8 shrink-0 rounded-full"
                  label="Decrease"
                  disabled={@goal <= 200}
                  phx-click="less"
                  phx-target={@myself}
                >
                  <.icon name="minus" />
                </.button>
                <div class="flex-1 text-center">
                  <div id="drawer-basic-goal" class="text-7xl font-bold tracking-tighter">
                    {@goal}
                  </div>
                  <div class="text-[0.70rem] text-muted-foreground uppercase">
                    Calories a day
                  </div>
                </div>
                <.button
                  id="drawer-basic-more"
                  variant="outline"
                  size="icon"
                  class="size-8 shrink-0 rounded-full"
                  label="Increase"
                  disabled={@goal >= 400}
                  phx-click="more"
                  phx-target={@myself}
                >
                  <.icon name="plus" />
                </.button>
              </div>
            </div>
            <.drawer_footer>
              <.drawer_close for="drawer-basic" id="drawer-basic-submit">
                <.button class="w-full">Submit</.button>
              </.drawer_close>
              <.drawer_close for="drawer-basic">
                <.button variant="outline" class="w-full">Cancel</.button>
              </.drawer_close>
            </.drawer_footer>
          </div>
        </.drawer_content>
      </.drawer>
    </div>
    """
  end
end
```

### Fomu hai

Fomu ndani ya paneli, inayohifadhiwa kwenye seva.

```elixir
defmodule MyAppWeb.DrawerForm do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Drawer
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Input

  def mount(socket) do
    {:ok,
     assign(socket,
       tick: 0,
       open: false,
       saved: nil,
       params: %{"name" => "", "email" => ""},
       errors: %{}
     )}
  end

  def handle_event("open-change", %{"open" => open}, socket) do
    {:noreply, assign(socket, :open, open)}
  end

  def handle_event("validate", %{"profile" => params}, socket) do
    # LiveView marks a field nobody has touched yet with `_unused_`, also when it
    # sends the form back after a lost connection. Its error waits.
    errors = Map.reject(validate(params), fn {field, _} -> params["_unused_" <> field] end)
    {:noreply, assign(socket, params: params, errors: errors)}
  end

  def handle_event("save", %{"profile" => params}, socket) do
    case validate(params) do
      errors when errors == %{} ->
        {:noreply, assign(socket, open: false, saved: params["name"], errors: %{})}

      errors ->
        {:noreply, assign(socket, params: params, errors: errors)}
    end
  end

  defp validate(params) do
    name = String.trim(params["name"] || "")
    email = String.trim(params["email"] || "")

    %{}
    |> then(fn e ->
      if String.length(name) < 2,
        do: Map.put(e, "name", "Name must be at least 2 characters."),
        else: e
    end)
    |> then(fn e ->
      if email != "" and not String.contains?(email, "@"),
        do: Map.put(e, "email", "Enter a valid email address."),
        else: e
    end)
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-3">
      <.drawer id="drawer-form" open={@open} on_open_change="open-change" target={@myself}>
        <.drawer_trigger for="drawer-form" variant="outline">
          Invite a member
        </.drawer_trigger>
        <.drawer_content for="drawer-form">
          <div class="mx-auto w-full max-w-sm">
            <.drawer_header>
              <.drawer_title for="drawer-form">
                Invite a member
              </.drawer_title>
              <.drawer_description for="drawer-form">
                The form is checked as you type.
              </.drawer_description>
            </.drawer_header>
            <form
              id="drawer-form-form"
              class="grid gap-4 px-4"
              phx-change="validate"
              phx-submit="save"
              phx-target={@myself}
            >
              <.field
                :let={c}
                id="drawer-form-name"
                name="profile[name]"
                value={@params["name"]}
                label="Name"
                errors={List.wrap(@errors["name"])}
              >
                <.input {c} autocomplete="off" />
              </.field>
              <.field
                :let={c}
                id="drawer-form-email"
                name="profile[email]"
                value={@params["email"]}
                label="Email"
                errors={List.wrap(@errors["email"])}
              >
                <.input {c} type="email" autocomplete="off" />
              </.field>
              <p id="drawer-form-tick" class="text-xs text-muted-foreground">
                {gettext("Server updates: %{count}", count: @tick)}
              </p>
            </form>
            <.drawer_footer>
              <.button type="submit" form="drawer-form-form">Send invite</.button>
              <.drawer_close for="drawer-form">
                <.button variant="outline" class="w-full">Cancel</.button>
              </.drawer_close>
            </.drawer_footer>
          </div>
        </.drawer_content>
      </.drawer>
      <p id="drawer-form-state" class="text-sm text-muted-foreground">
        {if @open,
          do: "The server sees the drawer open.",
          else: "The server sees the drawer closed."}
      </p>
      <p :if={@saved} id="drawer-form-saved" class="text-sm">
        {gettext("Invited %{name}.", name: @saved)}
      </p>
    </div>
    """
  end
end
```

### Pande

Droo ileile kutoka kila ukingo. Ivute kurudi kwenye ukingo wake kuifunga.

```elixir
defmodule MyAppWeb.DrawerSides do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Drawer
  import MyAppWeb.Components.UI.Button

  @impl true
  def render(assigns) do
    assigns =
      assign(assigns, :sides, [
        {"top", "Top"},
        {"end", "End"},
        {"bottom", "Bottom"},
        {"start", "Start"}
      ])

    ~H"""
    <div id={@id} class="flex flex-wrap justify-center gap-2 p-6">
      <.drawer :for={{side, label} <- @sides} id={"drawer-side-#{side}"} side={side}>
        <.drawer_trigger for={"drawer-side-#{side}"} variant="outline">{label}</.drawer_trigger>
        <.drawer_content for={"drawer-side-#{side}"}>
          <.drawer_header>
            <.drawer_title for={"drawer-side-#{side}"}>
              Opening hours
            </.drawer_title>
            <.drawer_description for={"drawer-side-#{side}"}>
              When someone answers the phone.
            </.drawer_description>
          </.drawer_header>
          <dl class="grid gap-3 overflow-y-auto p-4 text-sm">
            <div :for={{days, hours} <- hours()} class="flex justify-between gap-4">
              <dt class="text-muted-foreground">{days}</dt>
              <dd class="tabular-nums">{hours}</dd>
            </div>
          </dl>
          <.drawer_footer>
            <.drawer_close for={"drawer-side-#{side}"}>
              <.button variant="outline" class="w-full">Close</.button>
            </.drawer_close>
          </.drawer_footer>
        </.drawer_content>
      </.drawer>
    </div>
    """
  end

  defp hours do
    [
      {"Monday to Friday", "08:00–18:00"},
      {"Saturday", "09:00–14:00"},
      {"Sunday", "Closed"}
    ]
  end
end
```

### Urefu wa kupumzika

Hutulia kwenye asilimia 40, 70 au urefu wote. Ivute, au bonyeza kishikio.

```elixir
defmodule MyAppWeb.DrawerSnapPoints do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Drawer

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, height: "0.4")}

  @impl true
  def handle_event("height", %{"value" => height}, socket),
    do: {:noreply, assign(socket, :height, height)}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} data-tick={@tick} class="flex flex-col items-center gap-3 p-6">
      <.drawer
        id="drawer-snap"
        snap_points={[0.4, 0.7, 1]}
        snap_point={@height}
        on_snap_change="height"
        target={@myself}
      >
        <.drawer_trigger for="drawer-snap" variant="outline">
          Show branches
        </.drawer_trigger>
        <.drawer_content for="drawer-snap" size="full" handle="button">
          <div class="mx-auto flex min-h-0 w-full max-w-sm flex-1 flex-col">
            <.drawer_header class="pt-0">
              <.drawer_title for="drawer-snap">Branches</.drawer_title>
              <.drawer_description for="drawer-snap">
                Pull up to see more of them.
              </.drawer_description>
            </.drawer_header>
            <ul
              id="drawer-snap-list"
              tabindex="0"
              aria-label="Branches"
              class="min-h-0 flex-1 overflow-y-auto px-4 pb-4 text-sm outline-none focus-visible:ring-[1.5px] focus-visible:ring-inset focus-visible:ring-ring"
            >
              <li
                :for={{name, calls} <- branches()}
                class="flex items-center justify-between border-b py-3 last:border-b-0"
              >
                <span class="font-medium">{name}</span>
                <span class="text-muted-foreground tabular-nums">
                  {gettext("%{count} calls", count: calls)}
                </span>
              </li>
            </ul>
          </div>
        </.drawer_content>
      </.drawer>
      <div class="flex items-center gap-3">
        <p id="drawer-snap-height" class="text-sm text-muted-foreground tabular-nums">
          {gettext("Opens at %{percent}% of the screen",
            percent: round(String.to_float(@height <> dot(@height)) * 100)
          )}
        </p>
      </div>
    </div>
    """
  end

  # "1" is a whole number, which `String.to_float/1` does not take.
  defp dot(height), do: if(String.contains?(height, "."), do: "", else: ".0")

  defp branches do
    Enum.zip(
      ~w(Arusha Bukoba Dodoma Iringa Kigoma Lindi Mbeya Morogoro Moshi Mtwara Musoma Mwanza Njombe
         Singida Songea Tabora Tanga),
      Stream.map(1..17, &(420 - &1 * 21))
    )
  end
end
```

### Moja ndani ya nyingine

Droo ya kwanza hurudi nyuma ya pili ikiwa wazi. Escape hufunga moja kwa wakati.

```elixir
defmodule MyAppWeb.DrawerNested do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Drawer
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Input

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, name: "Amani")}

  @impl true
  def handle_event("rename", %{"name" => name}, socket),
    do: {:noreply, assign(socket, :name, name)}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} data-tick={@tick} class="p-6">
      <.drawer id="drawer-outer">
        <.drawer_trigger for="drawer-outer" variant="outline">
          Account
        </.drawer_trigger>
        <.drawer_content for="drawer-outer">
          <div class="mx-auto w-full max-w-sm">
            <.drawer_header>
              <.drawer_title for="drawer-outer">Account</.drawer_title>
              <.drawer_description for="drawer-outer">
                How others see you.
              </.drawer_description>
            </.drawer_header>
            <dl class="grid gap-3 p-4 text-sm">
              <div class="flex justify-between gap-4">
                <dt class="text-muted-foreground">Name</dt>
                <dd id="drawer-outer-name">{@name}</dd>
              </div>
              <div class="flex justify-between gap-4">
                <dt class="text-muted-foreground">Email</dt>
                <dd>{"amani@example.com"}</dd>
              </div>
              <div class="flex justify-between gap-4">
                <dt class="text-muted-foreground">Language</dt>
                <dd>{"Kiswahili"}</dd>
              </div>
            </dl>
            <.drawer_footer>
              <.drawer id="drawer-inner">
                <.drawer_trigger for="drawer-inner">
                  Change the name
                </.drawer_trigger>
                <.drawer_content for="drawer-inner">
                  <div class="mx-auto w-full max-w-sm">
                    <.drawer_header>
                      <.drawer_title for="drawer-inner">
                        Change the name
                      </.drawer_title>
                    </.drawer_header>
                    <form
                      id="drawer-inner-form"
                      phx-change="rename"
                      phx-submit="rename"
                      phx-target={@myself}
                      class="p-4"
                    >
                      <.field
                        :let={c}
                        id="drawer-inner-name"
                        name="name"
                        value={@name}
                        label="Name"
                      >
                        <.input {c} autocomplete="off" />
                      </.field>
                    </form>
                    <.drawer_footer>
                      <.drawer_close for="drawer-inner">
                        <.button class="w-full">Close</.button>
                      </.drawer_close>
                    </.drawer_footer>
                  </div>
                </.drawer_content>
              </.drawer>
              <.drawer_close for="drawer-outer">
                <.button variant="outline" class="w-full">Close</.button>
              </.drawer_close>
            </.drawer_footer>
          </div>
        </.drawer_content>
      </.drawer>
    </div>
    """
  end
end
```

### Dirisha kwenye skrini pana

Dirisha la katikati kuanzia px 768, droo kutoka chini kwenye simu.

```elixir
defmodule MyAppWeb.DrawerResponsive do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Drawer
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Input

  @impl true
  def mount(socket),
    do: {:ok, assign(socket, tick: 0, open: false, name: "Neema", email: "neema@example.com")}

  @impl true
  def handle_event("open", %{"open" => open}, socket),
    do: {:noreply, assign(socket, :open, open)}

  def handle_event("change", params, socket),
    do: {:noreply, assign(socket, name: params["name"], email: params["email"])}

  def handle_event("save", params, socket) do
    {:noreply, assign(socket, name: params["name"], email: params["email"], open: false)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} data-tick={@tick} class="p-6">
      <.drawer
        id="drawer-responsive"
        desktop="dialog"
        open={@open}
        on_open_change="open"
        target={@myself}
      >
        <.drawer_trigger for="drawer-responsive" variant="outline">
          Edit profile
        </.drawer_trigger>
        <.drawer_content for="drawer-responsive" size="sm" class="max-h-[80vh]">
          <.drawer_header>
            <.drawer_title for="drawer-responsive">
              Edit profile
            </.drawer_title>
            <.drawer_description for="drawer-responsive">
              Change your details, then save them.
            </.drawer_description>
          </.drawer_header>
          <form
            id="drawer-responsive-form"
            phx-change="change"
            phx-submit="save"
            phx-target={@myself}
            class="grid gap-4 overflow-y-auto p-4"
          >
            <.field
              :let={c}
              id="drawer-responsive-name"
              name="name"
              value={@name}
              label="Name"
            >
              <.input {c} autocomplete="off" />
            </.field>
            <.field
              :let={c}
              id="drawer-responsive-email"
              name="email"
              value={@email}
              label="Email"
            >
              <.input {c} type="email" autocomplete="off" />
            </.field>
          </form>
          <.drawer_footer>
            <.button type="submit" form="drawer-responsive-form">
              Save changes
            </.button>
            <.drawer_close for="drawer-responsive">
              <.button variant="outline" class="w-full md:order-first md:w-auto">Cancel</.button>
            </.drawer_close>
          </.drawer_footer>
        </.drawer_content>
      </.drawer>
    </div>
    """
  end
end
```

### Maudhui yanayosogea

Orodha ndefu inasogea kati ya kichwa na sehemu ya chini visivyosogea.

```elixir
defmodule MyAppWeb.DrawerScrollable do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Drawer
  import MyAppWeb.Components.UI.Button

  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.drawer id="drawer-scrollable">
        <.drawer_trigger for="drawer-scrollable" variant="outline">
          Pick a branch
        </.drawer_trigger>
        <.drawer_content for="drawer-scrollable">
          <div class="mx-auto w-full max-w-sm">
            <.drawer_header>
              <.drawer_title for="drawer-scrollable">
                Branches
              </.drawer_title>
              <.drawer_description for="drawer-scrollable">
                Choose where the call goes.
              </.drawer_description>
            </.drawer_header>
            <ul
              class="max-h-48 overflow-y-auto px-4 text-sm"
              tabindex="0"
              aria-label="Branches"
            >
              <li :for={n <- 1..20} class="border-b py-2 last:border-b-0">
                {gettext("Branch %{n}", n: n)}
              </li>
            </ul>
            <.drawer_footer>
              <.drawer_close for="drawer-scrollable">
                <.button>Choose</.button>
              </.drawer_close>
              <.drawer_close for="drawer-scrollable" id="drawer-scrollable-close-2">
                <.button variant="outline">Cancel</.button>
              </.drawer_close>
            </.drawer_footer>
          </div>
        </.drawer_content>
      </.drawer>
    </div>
    """
  end
end
```

### Ndefu zaidi

Kikomo cha urefu ni darasa kwenye maudhui.

```elixir
defmodule MyAppWeb.DrawerTall do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Drawer
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Textarea

  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.drawer id="drawer-tall">
        <.drawer_trigger for="drawer-tall" variant="outline">
          Open tall drawer
        </.drawer_trigger>
        <.drawer_content for="drawer-tall" class="max-h-[95vh]">
          <div class="mx-auto w-full max-w-sm">
            <.drawer_header>
              <.drawer_title for="drawer-tall">Notes</.drawer_title>
              <.drawer_description for="drawer-tall">
                Room for a long note.
              </.drawer_description>
            </.drawer_header>
            <div class="px-4"><.textarea aria-label="Note" rows="10" /></div>
            <.drawer_footer>
              <.drawer_close for="drawer-tall">
                <.button>Save</.button>
              </.drawer_close>
              <.drawer_close for="drawer-tall" id="drawer-tall-close-2">
                <.button variant="outline">Cancel</.button>
              </.drawer_close>
            </.drawer_footer>
          </div>
        </.drawer_content>
      </.drawer>
    </div>
    """
  end
end
```

### Limefunguliwa na seva

Seva inalifungua na kulifunga kwa open.

```elixir
defmodule MyAppWeb.DrawerServerOpen do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Drawer
  import MyAppWeb.Components.UI.Button

  def mount(socket), do: {:ok, assign(socket, tick: 0, open: false, user_closes: 0)}

  def handle_event("server-open", _params, socket), do: {:noreply, assign(socket, :open, true)}
  def handle_event("server-close", _params, socket), do: {:noreply, assign(socket, :open, false)}

  def handle_event("open-change", %{"open" => open}, socket) do
    closes = socket.assigns.user_closes + if(open, do: 0, else: 1)
    {:noreply, assign(socket, open: open, user_closes: closes)}
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-3">
      <div class="flex flex-wrap gap-2">
        <.button
          id="drawer-server-open"
          variant="outline"
          phx-click="server-open"
          phx-target={@myself}
        >
          Open from the server
        </.button>
        <.button
          id="drawer-server-open-client"
          variant="ghost"
          phx-click={MojaUI.JS.open("#drawer-server")}
        >
          Open in the browser
        </.button>
      </div>
      <.drawer id="drawer-server" open={@open} on_open_change="open-change" target={@myself}>
        <.drawer_trigger for="drawer-server" variant="outline">
          Open
        </.drawer_trigger>
        <.drawer_content for="drawer-server">
          <div class="mx-auto w-full max-w-sm">
            <.drawer_header>
              <.drawer_title for="drawer-server">
                Opened by the server
              </.drawer_title>
              <.drawer_description for="drawer-server">
                {gettext("Server updates: %{count}", count: @tick)}
              </.drawer_description>
            </.drawer_header>
            <.drawer_footer>
              <.button
                id="drawer-server-close"
                variant="outline"
                phx-click="server-close"
                phx-target={@myself}
              >
                Close from the server
              </.button>
              <.button id="drawer-server-close-client" phx-click={MojaUI.JS.close("#drawer-server")}>
                Close in the browser
              </.button>
            </.drawer_footer>
          </div>
        </.drawer_content>
      </.drawer>
      <p id="drawer-server-state" class="text-sm text-muted-foreground">
        {if @open,
          do: "The server sees the drawer open.",
          else: "The server sees the drawer closed."}
      </p>
      <p id="drawer-server-closes" class="text-sm text-muted-foreground">
        {gettext("Closed by the person: %{count}", count: @user_closes)}
      </p>
    </div>
    """
  end
end
```

### Kulia kwenda kushoto

Maandishi yanaanzia kulia.

```elixir
defmodule MyAppWeb.DrawerRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Drawer
  import MyAppWeb.Components.UI.Button

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="p-6">
      <.drawer id="drawer-rtl">
        <.drawer_trigger for="drawer-rtl" variant="outline">
          Order summary
        </.drawer_trigger>
        <.drawer_content for="drawer-rtl" dir="rtl">
          <div class="mx-auto w-full max-w-sm">
            <.drawer_header>
              <.drawer_title for="drawer-rtl">Order summary</.drawer_title>
              <.drawer_description for="drawer-rtl">
                Two items, delivered on Friday.
              </.drawer_description>
            </.drawer_header>
            <.drawer_footer>
              <.drawer_close for="drawer-rtl">
                <.button>Confirm</.button>
              </.drawer_close>
              <.drawer_close for="drawer-rtl" id="drawer-rtl-close-2">
                <.button variant="outline">Cancel</.button>
              </.drawer_close>
            </.drawer_footer>
          </div>
        </.drawer_content>
      </.drawer>
    </div>
    """
  end
end
```

## Kuhusu

Kimejengwa juu ya droo ya UI SDK (`import "moja_ui/drawer"`). Maudhui yake yanabaki hai, kwa hiyo fomu, safu zinazoingia na masasisho ya seva ndani yake yanafanya kazi ikiwa wazi.

```heex
<.drawer id="goal" open={@editing} on_open_change="editing">
  <.drawer_trigger for="goal" variant="outline">Weka lengo</.drawer_trigger>
  <.drawer_content for="goal">
    <.drawer_header>
      <.drawer_title for="goal">Lengo la mazoezi</.drawer_title>
      <.drawer_description for="goal">Weka lengo lako la kila siku.</.drawer_description>
    </.drawer_header>
    …
    <.drawer_footer>
      <.button phx-click="save">Wasilisha</.button>
      <.drawer_close for="goal"><.button variant="outline">Ghairi</.button></.drawer_close>
    </.drawer_footer>
  </.drawer_content>
</.drawer>
```

Kutoka chini, ambako ndiyo kawaida, ina upana wa ukurasa, pembe za juu zilizopinda (`rounded-t-lg`), urefu usiozidi asilimia 80 ya skrini, na kishikio juu yake. Kishikio kinaonyesha tu kwamba paneli inaweza kuvutwa; si kidhibiti.

### Pande na ukubwa

`side` ni `bottom`, `top`, `start`, `end`, `left` au `right`; `start` na `end` hufuata mwelekeo wa ukurasa. Droo ya juu au ya chini ina urefu wa maudhui yake; ya pembeni ina urefu wa ukurasa na upana wa `w-3/4`, usiozidi `sm:max-w-sm`. Huvutwa kurudi kwenye ukingo wake. `size` kwenye `drawer_content` huifanya ndogo au kubwa: `sm`, `default`, `lg`, `full`.

### Urefu wa kupumzika

`snap_points` ni mahali ambapo droo inaweza kutulia, ndogo kwanza: sehemu ya skrini hadi `1`, pikseli zaidi ya hapo, au `"20rem"`, `"50%"`, `"content"`. Hufunguka kwenye `snap_point`, au kwenye ya kwanza. Yape maudhui `size="full"`, kwa kuwa haiwezi kutulia juu zaidi ya urefu wake, na `handle="button"`: kishikio kinakuwa kitufe, ili urefu ubadilishwe bila kuvuta.

`on_snap_change` hupokea `%{"id" => "places", "value" => "0.7"}` mtu akiisogeza. Seva huisogeza kwa kubadili `snap_point`, na hakuna tukio linalorudi.

### Dirisha kwenye skrini pana

Kwa `desktop="dialog"` droo ileile ni dirisha la katikati kuanzia px 768, na paneli ya chini kwenye simu. Ni kipengele kimoja chenye fomu moja, kwa hiyo hakuna kilichoandikwa kinachopotea upana wa dirisha ukibadilika. Dirisha halivutwi wala halina kishikio.

### Moja ndani ya nyingine

Droo iliyo ndani ya maudhui ya nyingine hufunguka juu yake; ya chini hurudi nyuma. `Escape` na kubofya nje hufunga ya juu tu; kufunga ya chini hufunga zote mbili.

Kila sehemu inapokea `for`, yaani `id` ya `drawer` yake, na kutengeneza `id` yake kutoka kwake (`goal-content`, `goal-title`…), kwa sababu UI SDK inahitaji `id` thabiti kutoka kwa seva kwenye kila sehemu. Maudhui yamo ndani ya eneo (`goal-viewport`) linalotolewa na seva; vinginevyo UI SDK ingeweka eneo lake, na sasisho linalofuata lingeyatoa maudhui humo.

`drawer_title` inahitajika ndani ya `drawer_content`: UI SDK inaelekeza `aria-labelledby` ya maudhui kwake. `drawer_description` inakuwa `aria-describedby`.

### Kufungua na kufunga

- Mtumiaji huifungua kwa kitufe cha kufungua, na huifunga kwa Escape, kubofya nje, kuivuta chini au `drawer_close`.
- Seva ndiyo inayomiliki `open`. Ikibadilisha, paneli hufunguka au hufungwa bila tukio lolote kurudi. `MojaUI.JS.open("#goal")` na `MojaUI.JS.close("#goal")` hufanya hivyo hivyo kwenye kivinjari tu.
- Mtumiaji akiifungua au kuifunga, `on_open_change` inapokea `%{"id" => "goal", "open" => false}`.

## Marejeo ya API

### `<.drawer>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | `id` ya paneli. Kila sehemu inaipokea kama `for` na kutengeneza `id` yake kutoka kwake. |
| `open` | `boolean` | `false` | kama paneli iko wazi. Seva ndiyo inayoimiliki; ikibadilisha, hakuna tukio linalorudi. |
| `on_open_change` | `any` | `nil` | jina la tukio au `%JS{}`, linalotumwa mtumiaji akifungua au kufunga: `%{"id" => id, "open" => boolean}`. |
| `side` | `"bottom" \| "top" \| "start" \| "end" \| "left" \| "right"` | `"bottom"` | ukingo inakotoka. `start` na `end` hufuata mwelekeo wa ukurasa. |
| `desktop` | `"drawer" \| "dialog"` | `"drawer"` | `dialog` huifanya dirisha la katikati kuanzia px 768. Kwa `side="bottom"` tu. |
| `snap_points` | `list` | `[]` | mahali inapoweza kutulia, ndogo kwanza: `0.5` (sehemu ya skrini), `320` (pikseli), `"20rem"`, `"50%"`, `"content"`. |
| `snap_point` | `any` | `nil` | mojawapo ya `snap_points`, ambapo hufunguka. Ikibadilishwa, droo iliyo wazi husogea. |
| `on_snap_change` | `any` | `nil` | jina la tukio au `%JS{}`, linalotumwa mtu akiisogeza: `%{"id" => id, "value" => "0.5"}`. |
| `dismissible` | `boolean` | `true` | kama Escape, kubofya nje na kuvuta huifunga. |
| `target` | `any` | `nil` | `phx-target` ya `on_open_change` na `on_snap_change`. |
| `class` | `any` | `nil` | madarasa ya ziada kwenye kifuniko, ambacho ni `display: contents`. |
| `rest` | `global` | `—` | sifa nyingine kwenye kifuniko. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | sehemu za paneli. |

### `<.drawer_trigger>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `for` (Inahitajika) | `string` | `—` | `id` ya `drawer` ambayo sehemu hii ni yake. |
| `variant` | `string` | `"default"` | mwonekano wa kitufe, kama kwenye `button`: `default`, `outline`, `secondary`, `ghost`… |
| `size` | `string` | `"default"` | ukubwa wa kitufe, kama kwenye `button`. |
| `label` | `string` | `nil` | jina la kitufe kwa teknolojia saidizi. Linahitajika kitufe kikionyesha aikoni tu. |
| `class` | `any` | `nil` | madarasa ya ziada kwenye kitufe. |
| `rest` | `global` | `—` | sifa nyingine kwenye kitufe. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maudhui ya kitufe. |

### `<.drawer_close>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `for` (Inahitajika) | `string` | `—` | `id` ya `drawer` ambayo sehemu hii ni yake. |
| `id` | `string` | `nil` | kwa kawaida ni `"<for>-close"`. Kila `drawer_close` nyingine ndani ya paneli moja ipewe `id` yake. |
| `class` | `any` | `nil` | madarasa ya ziada kwenye sehemu. |
| `rest` | `global` | `—` | sifa nyingine kwenye sehemu. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | kitufe kimoja (`<.button>` au `<button>`), kinachofunga paneli. |

### `<.drawer_content>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `for` (Inahitajika) | `string` | `—` | `id` ya `drawer` ambayo sehemu hii ni yake. |
| `size` | `"sm" \| "default" \| "lg" \| "full"` | `"default"` | urefu wake kutoka juu au chini, upana wake kutoka pembeni: `sm`, `default`, `lg` au `full`. |
| `handle` | `"bar" \| "button" \| "none"` | `"bar"` | `bar` huonyesha tu kwamba inaweza kuvutwa. `button` pia hubadili urefu; itumie na `snap_points`. `none` huondoa kishikio. |
| `handle_label` | `string` | `nil` | jina la kitufe cha kishikio. Kwa kawaida ni "Badili urefu". |
| `show_close` | `boolean` | `false` | huonyesha kitufe cha kufunga pembeni. Droo ya shadcn haina; `drawer_close` hufanya kazi hiyo. |
| `close_label` | `string` | `nil` | jina la kitufe cha kufunga kwa teknolojia saidizi. Kwa kawaida ni neno "Funga" lililotafsiriwa. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine kwenye maudhui. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maudhui ya paneli. |

### `<.drawer_header>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | kichwa na maelezo. |

### `<.drawer_footer>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | vitufe vya mwisho. |

### `<.drawer_title>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `for` (Inahitajika) | `string` | `—` | `id` ya `drawer` ambayo sehemu hii ni yake. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | kichwa cha paneli. |

### `<.drawer_description>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `for` (Inahitajika) | `string` | `—` | `id` ya `drawer` ambayo sehemu hii ni yake. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maelezo ya paneli. |

## Kibodi

Mtindo: Dialog (Modal)

| Kitufe | Kitendo |
| --- | --- |
| `Tab` | Huhamishia kitovu kwenye kipengele kinachofuata ndani ya paneli; kutoka cha mwisho, hurudi cha kwanza |
| `Shift + Tab` | Huhamishia kitovu kwenye kipengele kilichotangulia ndani ya paneli; kutoka cha kwanza, huenda cha mwisho |
| `Escape` | Hufunga paneli na kurudisha kitovu kwenye kitufe cha kufungua |
| `Enter`, `Space` | Kwenye kitufe cha kishikio, hupeleka droo kwenye urefu unaofuata; kutoka mkubwa zaidi, kwenye mdogo zaidi |
| `Arrow Up`, `Arrow Down` | Kwenye kishikio cha droo ya juu au chini, huisogeza urefu mmoja juu au chini |
| `Arrow Left`, `Arrow Right` | Kwenye kishikio cha droo ya pembeni, huisogeza upana mmoja |
| `Home`, `End` | Kwenye kishikio, huipeleka kwenye urefu mdogo zaidi au mkubwa zaidi |
