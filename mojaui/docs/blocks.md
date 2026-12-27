# Blocks

A block is a finished section of a screen, built from components: a sign-in form, a sidebar with its page, a dashboard. You add it like a component, and it is just as much your code.

## Add one

```sh
mix moja_ui.add sign_in_simple
```

Everything it is built from comes with it, here `alert`, `button`, `checkbox`, `field`, `icon`, `input`, `input_otp` and `label`.

```elixir
defmodule MyAppWeb.SignInSimpleBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SignInSimple

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:form, fn -> to_form(%{}, as: "basic") end)
     |> assign_new(:error, fn -> nil end)
     |> assign_new(:done, fn -> false end)}
  end

  @impl true
  def handle_event("change", %{"basic" => params}, socket) do
    # Keeps what is typed through a patch and a reconnect.
    {:noreply, assign(socket, form: to_form(params, as: "basic"))}
  end

  def handle_event("sign_in", %{"basic" => params}, socket) do
    # An example only: a host checks the email and the password here.
    form = to_form(params, as: "basic")

    if String.length(params["password"] || "") < 8 do
      {:noreply,
       assign(socket,
         form: form,
         done: false,
         error: "Wrong email or password."
       )}
    else
      {:noreply, assign(socket, form: form, done: true, error: nil)}
    end
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.sign_in_simple
        id={"#{@id}-block"}
        form={@form}
        error={@error}
        on_change="change"
        on_submit="sign_in"
        target={@myself}
        forgot_href="#forgot"
        description="A password shorter than 8 characters is refused."
      />
      <p :if={@done} id={"#{@id}-done"} role="status" class="mt-4 text-center text-sm font-medium">
        That is where the host signs the person in.
      </p>
    </div>
    """
  end
end
```

## Connect it

A block draws the screen and sends events. It holds no data and does no work: it does not sign anybody in, and it knows none of your routes. Your LiveView gives it the values and answers.

```elixir
defmodule MyAppWeb.SignInLive do
  use MyAppWeb, :live_view

  def mount(_params, _session, socket),
    do: {:ok, assign(socket, form: to_form(%{}, as: "user"), error: nil)}

  def handle_event("keep", %{"user" => params}, socket),
    do: {:noreply, assign(socket, form: to_form(params, as: "user"), error: nil)}

  def handle_event("sign_in", %{"user" => params}, socket) do
    # Check the password here, with your own accounts context.
    {:noreply,
     assign(socket, form: to_form(params, as: "user"), error: "Wrong email or password")}
  end

  def render(assigns) do
    ~H"""
    <Layouts.app flash={@flash}>
      <.sign_in_simple
        id="sign-in"
        form={@form}
        error={@error}
        on_change="keep"
        on_submit="sign_in"
        forgot_href="/password/forgot"
      >
        <:footer>No account yet? <.link navigate="/sign-up">Create one</.link></:footer>
      </.sign_in_simple>
    </Layouts.app>
    """
  end
end
```

A LiveView cannot set a session cookie. When the password is right, give the block `action` with the path of your session controller and set `trigger_action`. The browser then posts the form there. This is how `mix phx.gen.auth` does it too.

## What there is

| Block | What it is |
|---|---|
| [sign_in_simple](/mojaui/components/sign_in_simple/) | A sign-in form, with a step for a one-time code |
| [sign_in_split](/mojaui/components/sign_in_split/) | The same beside a picture or a message |
| [sign_in_card](/mojaui/components/sign_in_card/) | A form and a picture together in one card |
| [sign_in_muted](/mojaui/components/sign_in_muted/) | A card on a quiet page, the other ways in first |
| [sign_in_email](/mojaui/components/sign_in_email/) | Only an email, then where to look for the link |
| [sign_in_code](/mojaui/components/sign_in_code/) | A page of its own for a one-time code |
| [sign_in_reset](/mojaui/components/sign_in_reset/) | A forgotten password, from the email to the new one |
| [sign_up_simple](/mojaui/components/sign_up_simple/) | A form for a new account |
| [sign_up_split](/mojaui/components/sign_up_split/) | The same beside a picture or a message |
| [sign_up_card](/mojaui/components/sign_up_card/) | A form and a picture together in one card |
| [sign_up_muted](/mojaui/components/sign_up_muted/) | A card on a quiet page |
| [sign_up_email](/mojaui/components/sign_up_email/) | Only an email to begin with |
| [sidebar_simple](/mojaui/components/sidebar_simple/) | A page with a menu at the side |
| [sidebar_grouped](/mojaui/components/sidebar_grouped/) | The menu in groups that open and close |
| [sidebar_icons](/mojaui/components/sidebar_icons/) | A menu that folds into icons |
| [sidebar_floating](/mojaui/components/sidebar_floating/) | A menu in a panel that stands free of the edge |
| [sidebar_columns](/mojaui/components/sidebar_columns/) | A bar of two columns: the sections, and the list of the chosen one |
| [sidebar_end](/mojaui/components/sidebar_end/) | A second bar at the other side, with details of what is open |
| [sidebar_calendar](/mojaui/components/sidebar_calendar/) | A bar with a calendar and lists to tick |
| [sidebar_submenus](/mojaui/components/sidebar_submenus/) | Two levels, open always or on a press, with a search |
| [sidebar_dropdown](/mojaui/components/sidebar_dropdown/) | A short menu whose sections open beside it |
| [sidebar_teams](/mojaui/components/sidebar_teams/) | Several teams, projects and two levels, folding into icons |
| [sidebar_files](/mojaui/components/sidebar_files/) | A tree of files, and what changed |
| [sidebar_raised](/mojaui/components/sidebar_raised/) | The page as a sheet of paper on the ground of the menu |
| [sidebar_topbar](/mojaui/components/sidebar_topbar/) | One bar on top, the menu and the page under it |
| [sidebar_both](/mojaui/components/sidebar_both/) | A menu at one side, a day planner at the other |
| [sidebar_dialog](/mojaui/components/sidebar_dialog/) | Settings in a window, with its sections at the side |
| [dashboard_simple](/mojaui/components/dashboard_simple/) | Figures, a chart, a table and a list |
| [dashboard_full](/mojaui/components/dashboard_full/) | The same with a choice of time, a table to work in and a form for each row |
| [app_settings](/mojaui/components/app_settings/) | A settings page with sections and a bar to save |
| [app_inbox](/mojaui/components/app_inbox/) | Folders, a list of messages and the open one |
| [app_welcome](/mojaui/components/app_welcome/) | The first page of a new account, step by step |

## Make it yours

Open the file and change it. Swap the order, delete a part, write your own headline. For small changes you may not need to: every block takes `class`, and most have slots for a logo, a footer or extra buttons.

One thing to know: some blocks use others. `sign_in_split` is drawn with `sign_in_simple`, and the sidebars with `sidebar_simple`. A change in the simple one shows in all.
