# Sehemu tayari

Sehemu tayari ni kipande cha skrini kilichokamilika, kilichojengwa kwa vijenzi: fomu ya kuingia, upau wa pembeni na ukurasa wake, dashibodi. Unaiongeza kama kijenzi, na ni msimbo wako vilevile.

## Ongeza moja

```sh
mix moja_ui.add sign_in_simple
```

Kila inachojengwa nacho kinakuja nayo, hapa `alert`, `button`, `checkbox`, `field`, `icon`, `input`, `input_otp` na `label`.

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

## Iunganishe

Sehemu tayari inachora skrini na kutuma matukio. Haishiki data na haifanyi kazi yenyewe: haimwingizi mtu, na haijui njia zako. LiveView yako inaipa thamani na kujibu.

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

LiveView haiwezi kuweka cookie ya session. Nenosiri likiwa sahihi, ipe sehemu hiyo `action` yenye njia ya controller yako ya session na uweke `trigger_action`. Hapo kivinjari kinatuma fomu huko. Hivyo ndivyo `mix phx.gen.auth` inavyofanya pia.

## Zilizopo

| Sehemu | Ni nini |
|---|---|
| [sign_in_simple](/mojaui/sw/components/sign_in_simple/) | Fomu ya kuingia, yenye hatua ya msimbo wa mara moja |
| [sign_in_split](/mojaui/sw/components/sign_in_split/) | Hiyo hiyo kando ya picha au ujumbe |
| [sign_in_card](/mojaui/sw/components/sign_in_card/) | Fomu na picha pamoja katika kadi moja |
| [sign_in_muted](/mojaui/sw/components/sign_in_muted/) | Kadi kwenye ukurasa mtulivu, njia nyingine za kuingia zikiwa kwanza |
| [sign_in_email](/mojaui/sw/components/sign_in_email/) | Barua pepe tu, kisha mahali pa kutafuta kiungo |
| [sign_in_code](/mojaui/sw/components/sign_in_code/) | Ukurasa wa msimbo wa mara moja |
| [sign_in_reset](/mojaui/sw/components/sign_in_reset/) | Nenosiri lililosahaulika, kutoka barua pepe hadi jipya |
| [sign_up_simple](/mojaui/sw/components/sign_up_simple/) | Fomu ya akaunti mpya |
| [sign_up_split](/mojaui/sw/components/sign_up_split/) | Hiyo hiyo kando ya picha au ujumbe |
| [sign_up_card](/mojaui/sw/components/sign_up_card/) | Fomu na picha pamoja katika kadi moja |
| [sign_up_muted](/mojaui/sw/components/sign_up_muted/) | Kadi kwenye ukurasa mtulivu |
| [sign_up_email](/mojaui/sw/components/sign_up_email/) | Kuanza kwa barua pepe tu |
| [sidebar_simple](/mojaui/sw/components/sidebar_simple/) | Ukurasa wenye menyu pembeni |
| [sidebar_grouped](/mojaui/sw/components/sidebar_grouped/) | Menyu ya makundi yanayofunguka na kufungwa |
| [sidebar_icons](/mojaui/sw/components/sidebar_icons/) | Menyu inayojikunja na kuwa aikoni |
| [sidebar_floating](/mojaui/sw/components/sidebar_floating/) | Menyu kwenye paneli isiyogusa ukingo |
| [sidebar_columns](/mojaui/sw/components/sidebar_columns/) | Upau wa safu wima mbili: sehemu, na orodha ya iliyochaguliwa |
| [sidebar_end](/mojaui/sw/components/sidebar_end/) | Upau wa pili upande mwingine, wenye maelezo ya kilichofunguliwa |
| [sidebar_calendar](/mojaui/sw/components/sidebar_calendar/) | Upau wenye kalenda na orodha za kuweka alama |
| [sidebar_submenus](/mojaui/sw/components/sidebar_submenus/) | Ngazi mbili, wazi wakati wote au kwa kubonyeza, na utafutaji |
| [sidebar_dropdown](/mojaui/sw/components/sidebar_dropdown/) | Menyu fupi ambayo sehemu zake zinafunguka kando yake |
| [sidebar_teams](/mojaui/sw/components/sidebar_teams/) | Timu kadhaa, miradi na ngazi mbili, inayojikunja kuwa aikoni |
| [sidebar_files](/mojaui/sw/components/sidebar_files/) | Mti wa faili, na zilizobadilika |
| [sidebar_raised](/mojaui/sw/components/sidebar_raised/) | Ukurasa kama karatasi juu ya eneo la menyu |
| [sidebar_topbar](/mojaui/sw/components/sidebar_topbar/) | Upau mmoja juu, menyu na ukurasa chini yake |
| [sidebar_both](/mojaui/sw/components/sidebar_both/) | Menyu upande mmoja, mpango wa siku upande mwingine |
| [sidebar_dialog](/mojaui/sw/components/sidebar_dialog/) | Mipangilio katika dirisha, sehemu zake zikiwa pembeni |
| [dashboard_simple](/mojaui/sw/components/dashboard_simple/) | Takwimu, chati, jedwali na orodha |
| [dashboard_full](/mojaui/sw/components/dashboard_full/) | Hiyo hiyo yenye chaguo la muda, jedwali la kufanyia kazi na fomu ya kila safu |
| [app_settings](/mojaui/sw/components/app_settings/) | Ukurasa wa mipangilio wenye sehemu na upau wa kuhifadhi |
| [app_inbox](/mojaui/sw/components/app_inbox/) | Folda, orodha ya ujumbe na ulio wazi |
| [app_welcome](/mojaui/sw/components/app_welcome/) | Ukurasa wa kwanza wa akaunti mpya, hatua kwa hatua |

## Ifanye yako

Fungua faili na uibadilishe. Badilisha mpangilio, futa sehemu, andika kichwa chako. Kwa mabadiliko madogo huenda usihitaji: kila sehemu inapokea `class`, na nyingi zina nafasi za nembo, sehemu ya chini au vitufe vya ziada.

Jambo moja la kujua: baadhi ya sehemu zinatumia nyingine. `sign_in_split` inachorwa kwa `sign_in_simple`, na pau za pembeni kwa `sidebar_simple`. Badiliko kwenye ile rahisi linaonekana kwenye zote.
