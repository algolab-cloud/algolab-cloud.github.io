# mojaui

> Vijenzi vya Phoenix LiveView vyenye mwonekano wa shadcn/ui. Vinakili kwenye programu yako na uvifanye kuwa vyako.

Toleo la awali kabisa. Majina bado yanaweza kubadilika.

## Sehemu

- [Utangulizi](/mojaui/sw/docs/introduction.md): mojaui ni seti ya vijenzi vya Phoenix LiveView, vyenye mwonekano wa shadcn/ui. Unanakili vijenzi unavyotaka kwenye programu yako, na kuanzia hapo ni msimbo wako. Kifurushi kidogo kinabaki nyuma yao kwa sehemu ambazo lazima ziwe rahisi kusasisha.
- [Vijenzi](/mojaui/sw/components.md)
- [Mazungumzo ya AI](/mojaui/sw/docs/ai-chat.md)
- [Usakinishaji](/mojaui/sw/docs/installation.md): Kutoka folda tupu hadi skrini ya kwanza, na vivyo hivyo kwa programu uliyonayo tayari.
- [Mandhari](/mojaui/sw/docs/theming.md): Rangi, pembe, nafasi, vivuli na fonti ni vigeu vya CSS katika faili moja, `assets/css/moja_ui.css`. Badilisha thamani hapo na kila kijenzi kinafuata. Majina ni yale ya shadcn/ui, kwa hiyo seti ya rangi iliyotengenezwa kwa ajili yake inafaa hapa.
- [Amri](/mojaui/sw/docs/cli.md): mojaui ina kazi saba za Mix. Ziendeshe kutoka mzizi wa programu yako, au kutoka programu ya web ya umbrella. `mix help moja_ui.add` inachapisha maelezo kamili ya moja.
- [Sehemu tayari](/mojaui/sw/docs/blocks.md): Sehemu tayari ni kipande cha skrini kilichokamilika, kilichojengwa kwa vijenzi: fomu ya kuingia, upau wa pembeni na ukurasa wake, dashibodi. Unaiongeza kama kijenzi, na ni msimbo wako vilevile.
- [Rejista](/mojaui/sw/docs/registry.md): Rejista ni orodha inayosomwa na `mix moja_ui.add`: folda yenye vijenzi, maandishi yake, na `registry.json` moja inayovieleza. Unaweza kutengeneza yako, ili kushiriki vijenzi kati ya programu za kampuni yako.
- [Zana za AI](/mojaui/sw/docs/ai.md): Wasaidizi wa kuandika msimbo wanafanya vizuri na mojaui kwa sababu rahisi: vijenzi viko kwenye repo yako, ambako zana inaweza kuvisoma. Mistari michache inaboresha zaidi.
- [Mabadiliko](/mojaui/sw/docs/changelog.md): Kilichobadilika, kwa ufupi. Hakuna kilichotolewa bado, kwa hiyo haya yote ni kazi ya kuelekea toleo la kwanza.

## Vijenzi

- [Accordion](/mojaui/sw/components/accordion.md): Safu ya vichwa vinavyofungua na kufunga sehemu za maudhui, moja baada ya nyingine au kadhaa, juu ya vipengele vya details vya kawaida.
- [Alert](/mojaui/sw/components/alert.md): Ujumbe mfupi unaojitokeza kwenye ukurasa, wenye kichwa, maelezo na aikoni ya hiari, katika aina tano.
- [Alert Dialog](/mojaui/sw/components/alert_dialog.md): Swali juu ya ukurasa linalopaswa kujibiwa kabla mtumiaji hajaendelea, kama kuthibitisha kufuta.
- [Animated Number](/mojaui/sw/components/animated_number.md): Nambari ambayo tarakimu zake zinazunguka hadi thamani mpya seva inapoibadilisha.
- [Aspect Ratio](/mojaui/sw/components/aspect_ratio.md): Kisanduku kinachoshikilia uwiano wa upana na urefu, kama 16/9, kwa picha au video.
- [Attachment](/mojaui/sw/components/attachment.md): Faili, picha au kiungo kilichoambatishwa kwenye ujumbe au fomu, chenye saizi, mwelekeo na hali yake: tupu, inapakiwa, inachakatwa, hitilafu au imekamilika.
- [Audio Player](/mojaui/sw/components/audio_player.md): Kicheza sauti chenye kucheza na kusitisha, kitelezi cha mahali, muda, kasi na kupakua, na safu ndogo kwa orodha. Kimoja tu hucheza kwa wakati mmoja.
- [Avatar](/mojaui/sw/components/avatar.md): Picha ya duara ya mtu, yenye herufi za kwanza zinazoonekana pale ambapo hakuna picha au haikupakia.
- [Badge](/mojaui/sw/components/badge.md): Lebo ndogo katika aina kumi, inayokuwa kiungo ukiweka navigate, patch au href.
- [Bar List](/mojaui/sw/components/bar_list.md): Orodha ya paa za mlalo zilizopangwa kwa cheo, zenye thamani na sehemu ya kila safu, wazi kwa kawaida.
- [Breadcrumb](/mojaui/sw/components/breadcrumb.md): Njia ya kuelekea ukurasa wa sasa: viungo, vitenganishi, nukta tatu kwa ngazi zilizofichwa na ukurasa wa sasa.
- [Bubble](/mojaui/sw/components/bubble.md): Kisanduku cha rangi ambacho ujumbe wa gumzo huandikiwa, chenye aina na mitikio.
- [Button](/mojaui/sw/components/button.md): Kitufe, au kiungo kinachofanana na kitufe, chenye aina sita, ukubwa nane, hali ya kupakia na maneno yanayotoa taarifa.
- [Button Group](/mojaui/sw/components/button_group.md): Vitufe, sehemu za kuandika na maandishi vilivyounganishwa kuwa kidhibiti kimoja, vya mlalo au wima, vyenye mipaka na pembe zilizounganishwa.
- [Calendar](/mojaui/sw/components/calendar.md): Gridi ya mwezi ya kuchagua tarehe moja, tarehe kadhaa au kipindi.
- [Card](/mojaui/sw/components/card.md): Uso wenye mpaka, na kichwa, jina, maelezo, kitendo, maudhui na kijachini.
- [Carousel](/mojaui/sw/components/carousel.md): Slaidi zinazosogea na kusimama mahali pake, zenye vitufe vya iliyotangulia na inayofuata, kwa mlalo au wima, zinazoweza kuzunguka na kusogea zenyewe.
- [Cascader](/mojaui/sw/components/cascader.md): Uchaguzi kupitia ngazi kadhaa, kama mkoa, wilaya na kata, wenye njia ya kurudi na utafutaji katika zote.
- [Cell Chart](/mojaui/sw/components/cell_chart.md): Chati ndogo sana za seli za jedwali: mstari, pau yenye lengo, pete, badiliko, alama na joto.
- [Chart](/mojaui/sw/components/chart.md): Chati shirikishi inayochorwa na Apache ECharts na kupewa mandhari ya tokeni za chati. Ni hiari: mwenyeji huongeza echarts.
- [Checkbox](/mojaui/sw/components/checkbox.md): Kisanduku cha kuteua asilia katika umbo la shadcn, chenye id, jina, hali na hali ya kosa kutoka kwa uga wa fomu.
- [Code Block](/mojaui/sw/components/code_block.md): Kizuizi cha msimbo chenye kichwa na vitufe, namba za mistari, mistari yenye alama na iliyobadilika, kitufe cha kuona iliyobaki, maandishi yanayoingia taratibu, na rangi zinazotengenezwa kwenye seva.
- [Collapsible](/mojaui/sw/components/collapsible.md): Sehemu ambayo kichochezi kimoja huonyesha na kuficha, juu ya kipengele cha details cha kawaida.
- [Color Picker](/mojaui/sw/components/color_picker.md): Sehemu ya rangi: eneo na vitelezi vya kuburuta, sehemu ya maandishi katika miundo minne, rangi zilizopo na kidondoshi cha kivinjari.
- [Combobox](/mojaui/sw/components/combobox.md): Orodha ya chaguo inayotafutika, inayofunguliwa kwa kitufe au kwa kuandika moja kwa moja, inayochujwa kwenye kivinjari au kutafutwa kwenye seva.
- [Command](/mojaui/sw/components/command.md): Sehemu ya kutafuta juu ya orodha ya amri, inayochujwa unapoandika; moja kwa moja au ndani ya dirisha kama palet ya amri.
- [Context Menu](/mojaui/sw/components/context_menu.md): Menyu inayofunguka mahali pa kishale kwa kubofya kulia au kubonyeza kwa muda, au kwa kibodi, yenye vipengee vya tiki, vya chaguo moja, menyu ndogo na mikato ya kibodi.
- [Copy Button](/mojaui/sw/components/copy_button.md): Kitufe kinachonakili maandishi, kinachogeuza aikoni yake kuwa alama ya tiki na kusema kimenakili.
- [Data List](/mojaui/sw/components/data_list.md): Orodha ya rekodi zilizopangwa kwa skrini nyembamba, yenye kichwa, thamani, jozi za ukweli na sehemu ya chini.
- [Data Table](/mojaui/sw/components/data_table.md): Jedwali lenye kupanga, kuchagua, vitendo kwa safu nyingi na kurasa, linalokuwa kadi kwenye skrini nyembamba.
- [Date Input](/mojaui/sw/components/date_input.md): Tarehe inayoandikwa sehemu kwa sehemu, siku kwanza, yenye kalenda pembeni ukitaka.
- [Date Picker](/mojaui/sw/components/date_picker.md): Sehemu inayofungua kalenda ili kuchagua tarehe, kipindi cha tarehe au tarehe pamoja na saa.
- [Date Range Filter](/mojaui/sw/components/date_range_filter.md): Kichagua kipindi chenye tarehe za kuanzia na hadi kwa kipindi maalum, kwenye safu moja ya zana.
- [Dialog](/mojaui/sw/components/dialog.md): Dirisha juu ya ukurasa kwa kazi moja maalum, kama fomu fupi, ambalo maudhui yake yanaendelea kusasishwa likiwa wazi.
- [Drawer](/mojaui/sw/components/drawer.md): Paneli inayoingia kutoka ukingo wa skrini, inayoweza kuvutwa kuifunga, inayotulia kwenye urefu unaochagua, na inayotunza maudhui yake hai ikiwa wazi.
- [Dropdown Menu](/mojaui/sw/components/dropdown_menu.md): Menyu ya vitendo inayofunguliwa kwa kitufe, yenye vichwa, makundi, mistari ya kutenganisha, njia za mkato, viungo na vipengee vya kufuta.
- [Dropdown Menu Extras](/mojaui/sw/components/dropdown_menu_extras.md): Vipengee vya tiki, vya chaguo moja na menyu ndogo za menyu kunjuzi, na seva inaweza kuweka kilichochaguliwa.
- [Emoji Picker](/mojaui/sw/components/emoji_picker.md): Emoji zote zenye utafutaji, makundi, rangi za ngozi na picha zako mwenyewe, kitufe kinachozifungua, na mitikio yenye idadi zake.
- [Empty](/mojaui/sw/components/empty.md): Cha kuonyesha pale orodha au ukurasa hauna kitu bado: aikoni, kichwa, mstari wa maelezo na kitendo.
- [Event Calendar](/mojaui/sw/components/event_calendar.md): Matukio katika mwezi, wiki, siku, orodha au safu, ambayo mtu anaweza kuyachagua, kuyahamisha, kuyarefusha na kuyachora.
- [Field](/mojaui/sw/components/field.md): Kidhibiti cha fomu chenye lebo, maelezo na maandishi ya kosa, vilivyounganishwa kwa for, aria-describedby na aria-invalid.
- [File Type](/mojaui/sw/components/file_type.md): Ikoni ya aina ya faili, inayotambuliwa kwa jina lake au aina yake ya MIME, katika rangi za mandhari.
- [File Upload](/mojaui/sw/components/file_upload.md): Eneo la kuangushia na kitufe cha upakiaji wa LiveView, chenye orodha ya faili, maendeleo, kusitisha, kujaribu tena, saizi, kukataliwa na picha ndogo.
- [Filter Builder](/mojaui/sw/components/filter_builder.md): Vichujio ambavyo mtu anaviunda kwa sehemu, kilinganishi na thamani, vinavyoonyeshwa kama lebo na kutumwa kama data ya kawaida.
- [Filter Chip](/mojaui/sw/components/filter_chip.md): Kitufe kinachoonyesha kichujio kimoja na thamani yake, na orodha ya vichujio vinavyotumika kama vitufe vya kuondoa.
- [Form](/mojaui/sw/components/form.md): Jinsi fomu za Phoenix, field na vidhibiti vya fomu vinavyofanya kazi pamoja, kwa ukaguzi na tafsiri.
- [Funnel Chart](/mojaui/sw/components/funnel_chart.md): Faneli ya hatua zinazopungua kuelekea nyingine, inayochorwa kwenye seva, yenye jedwali lililofichwa kwa visoma-skrini.
- [Gantt](/mojaui/sw/components/gantt.md): Mpango kwenye mstari wa muda: kazi na sehemu zake, maendeleo, hatua muhimu, ipi inasubiri ipi, na tarehe zilizopangwa dhidi ya halisi.
- [Hold Button](/mojaui/sw/components/hold_button.md): Kitufe kinachofanya kazi baada tu ya kushikiliwa, kwa jambo ambalo ni gumu kulirudisha.
- [Hover Card](/mojaui/sw/components/hover_card.md): Muhtasari wa kile ambacho kiungo kinaelekea, unaoonekana kishale au fokasi ya kibodi ikikaa juu yake kwa muda mfupi.
- [Icon](/mojaui/sw/components/icon.md): Aikoni ya Lucide ndani ya ukurasa kwa majina ambayo maktaba yenyewe inatumia, au darasa la aikoni la programu yako kama hero-x-mark.
- [Icon Tile](/mojaui/sw/components/icon_tile.md): Mraba mdogo unaoipa ikoni ukubwa na uso uleule kwenye safu, kadi na hali tupu.
- [Image Cropper](/mojaui/sw/components/image_cropper.md): Picha inayokatwa kabla ya kupakiwa: inasogezwa, inakuzwa, inanyooshwa, inazungushwa na kugeuzwa nyuma ya fremu.
- [Input](/mojaui/sw/components/input.md): Sehemu ya kuandika mstari mmoja katika umbo la shadcn, yenye id, jina, thamani na hali ya kosa kutoka kwa uga wa fomu.
- [Input Group](/mojaui/sw/components/input_group.md): Sehemu ya kuandika yenye aikoni, maandishi au vitufe ndani ya mpaka wake, iliyojengwa juu ya input, textarea na button.
- [Input OTP](/mojaui/sw/components/input_otp.md): Sehemu ya msimbo wa mara moja: sehemu moja halisi ya kuandika inayochorwa kama mstari wa visanduku, yenye makundi, kubandika msimbo mzima na tukio la kukamilika.
- [Item](/mojaui/sw/components/item.md): Safu inayoweza kubadilika yenye picha, kichwa, maelezo na vitendo, ambayo inaweza kuwa kiungo.
- [Kanban](/mojaui/sw/components/kanban.md): Ubao wa safu wima ambazo kadi zake mtu anazihamisha ndani ya safu na kwenda nyingine.
- [Kbd](/mojaui/sw/components/kbd.md): Kitufe cha kibodi, peke yake au katika mchanganyiko, kama kinavyoandikwa kwenye kidokezo au menyu.
- [Label](/mojaui/sw/components/label.md): Maandishi yanayotaja kidhibiti cha fomu, yanafifia kando ya kilichozimwa.
- [List State](/mojaui/sw/components/list_state.md): Hali tatu za orodha isiyo na safu: hakuna cha kuonyesha, imeshindwa kupakia na kitufe cha kujaribu tena, na inapakia.
- [Marker](/mojaui/sw/components/marker.md): Kitenganishi ndani ya gumzo: tarehe, mstari wa hali, safu ya aikoni.
- [Menubar](/mojaui/sw/components/menubar.md): Upau wa menyu, kama kwenye programu ya kompyuta: kituo kimoja cha Tab, vitufe vya mishale kati ya menyu, mikato ya kibodi, vipengee vya tiki na vya chaguo moja, na menyu ndogo.
- [Message](/mojaui/sw/components/message.md): Zamu moja katika mazungumzo: avata, kichwa, bonge na kifutio vya hiari.
- [Message Scroller](/mojaui/sw/components/message_scroller.md): Orodha ya ujumbe inayoweza kusogezwa ambayo hufuata ujumbe mpya zaidi, huhifadhi nafasi yake ujumbe wa zamani unapowekwa juu, na hutoa kitufe cha kuruka mwishoni.
- [Meter](/mojaui/sw/components/meter.md): Kipimo cha kiwango ndani ya wigo unaojulikana, kama laini zinazotumika au hifadhi iliyotumika, chenye hali za tahadhari na kikomo.
- [Native Select](/mojaui/sw/components/native_select.md): Orodha ya kuchagua ya kivinjari chenyewe katika umbo la shadcn, yenye kishale cha Lucide na id, jina, thamani na hali ya kosa kutoka kwa uga wa fomu.
- [Navigation Menu](/mojaui/sw/components/navigation_menu.md): Safu ya viungo vya tovuti iliyopangwa katika paneli zinazofunguka kutoka kwa vitufe, yenye ukurasa wa sasa unaowekwa alama na seva, kisanduku cha pamoja cha hiari, na vitufe vya urambazaji wa kufichua.
- [Number Input](/mojaui/sw/components/number_input.md): Sehemu ya namba yenye kitufe cha kushusha hatua moja na cha kupandisha hatua moja, yenye kikomo cha chini na cha juu, na vitufe vya mshale na vya ukurasa.
- [Pagination](/mojaui/sw/components/pagination.md): Viungo vya kurasa za orodha, vyenye kilichotangulia, kinachofuata, ukurasa wa sasa na nukta tatu.
- [Panel](/mojaui/sw/components/panel.md): Sehemu ya ukurasa yenye kichwa, mwili na chini, yenye fremu au wazi, pamoja na mstari wa jina, orodha ya ukweli na fremu.
- [Password Input](/mojaui/sw/components/password_input.md): Sehemu ya nenosiri yenye kuonyesha na kuficha, tahadhari ya Caps Lock na mstari wa hiari wa nguvu ambao kiwango chake kinatoka kwa seva.
- [Phone Input](/mojaui/sw/components/phone_input.md): Namba ya simu yenye orodha ya nchi inayotafutika, inayoonyeshwa kwa makundi na kutumwa kwa mfumo wa kimataifa wa E.164.
- [Popover](/mojaui/sw/components/popover.md): Maudhui kwenye kisanduku kando ya kitufe chake, kinachofunguliwa kwa kubonyeza, na maudhui yanabaki hai kikiwa wazi.
- [Progress](/mojaui/sw/components/progress.md): Upau unaoonyesha kazi imefika wapi, au kwamba inaendelea pale ambapo urefu wake haujulikani.
- [Questionnaire](/mojaui/sw/components/questionnaire.md): Mfululizo mfupi wa maswali, yanayoulizwa hatua moja kwa wakati, yenye jibu moja, majibu kadhaa au maandishi huru.
- [Radio Group](/mojaui/sw/components/radio_group.md): Kundi la vitufe vya duara asilia katika umbo la shadcn, lenye id, jina, thamani iliyochaguliwa na hali ya kosa kutoka kwa uga wa fomu.
- [Rating](/mojaui/sw/components/rating.md): Safu ya nyota za kutoa alama kwa vitufe vya redio na kitufe cha kufuta, au za kuionyesha kwa nusu nyota.
- [Resizable](/mojaui/sw/components/resizable.md): Paneli ambazo mtu hubadilisha ukubwa wake kwa kuburuta au kwa vitufe vya mshale, kando kwa kando au juu ya nyingine.
- [Rich Text](/mojaui/sw/components/rich_text.md): Kihariri cha maandishi chenye vichwa, orodha, viungo, picha, jedwali, menyu ya / na kutaja watu, na sehemu inayoonyesha kilichoandikwa.
- [Scheduler](/mojaui/sw/components/scheduler.md): Ubao wa kupangia: watu, vyumba au magari kwenye safu na muda kwa upana, wenye nafasi za kuhamisha, kurefusha na kuchora, na kazi zinazosubiri kupangwa.
- [Scroll Area](/mojaui/sw/components/scroll_area.md): Eneo linalosogeza maudhui yake, linaloweza kufikiwa kwa kibodi na lenye jina, na upau mwembamba wa kusogeza wenye rangi za mandhari.
- [Scroll Spy](/mojaui/sw/components/scroll_spy.md): Orodha ya viungo vya sehemu za ukurasa inayoweka alama kwenye inayoonekana, kwa alama inayoteleza.
- [Segmented](/mojaui/sw/components/segmented.md): Chaguo kwenye njia ya kijivu kama viungo au vitufe, kikundi cha vitufe vya kipindi, na nukta ya moja kwa moja.
- [Select](/mojaui/sw/components/select.md): Kitufe kinachofungua orodha ya machaguo ili uchague moja.
- [Separator](/mojaui/sw/components/separator.md): Mstari mwembamba wa mlalo au wima unaotenganisha maudhui; ni pambo tu isipokuwa useme una maana.
- [Sheet](/mojaui/sw/components/sheet.md): Paneli inayoteleza juu ya ukurasa kutoka ukingo mmoja wake, ambayo maudhui yake yanaendelea kusasishwa ikiwa wazi.
- [Sidebar](/mojaui/sw/components/sidebar.md): Menyu ya pembeni ya programu, yenye makundi, idadi na ukurasa wa sasa, inayojikunja kuwa safu ya aikoni au kutoka nje ya ukurasa, inayohifadhi hali yake kwenye kuki, na inayokuwa paneli kwenye simu.
- [Signature Pad](/mojaui/sw/components/signature_pad.md): Sehemu inayosainiwa kwa kidole, kalamu au kipanya, au kwa kuandika jina, na kutumwa kama njia ya SVG au PNG.
- [Skeleton](/mojaui/sw/components/skeleton.md): Kishikilia nafasi kinachodunda kinachoshika mahali pa maudhui yanayoendelea kupakiwa.
- [Slider](/mojaui/sw/components/slider.md): Kitelezi cha namba moja, au mbili na zaidi, cha mlalo au wima, juu ya input asilia za range ambazo fomu huzisoma.
- [Sonner](/mojaui/sw/components/sonner.md): Arifa fupi kwenye kona ya skrini, kutoka kwenye flash au push_event, zinazojificha zenyewe.
- [Sortable](/mojaui/sw/components/sortable.md): Safu, vigae au vitu vilivyopangwa ndani ya vingine ambavyo mtu anavipanga upya, kwa kipanya, kidole au kibodi.
- [Spinner](/mojaui/sw/components/spinner.md): Pete inayozunguka inayoonyesha kuwa kitu kinapakiwa, inasomwa kama hali yenye lebo iliyotafsiriwa.
- [Spreadsheet](/mojaui/sw/components/spreadsheet.md): Gridi ya seli za kuandika, kunakili, kubandika, kujaza na kutendua, kama kwenye lahajedwali.
- [Stat](/mojaui/sw/components/stat.md): Takwimu yenye jina, badiliko, maelezo na grafu ndogo ndani ya mstari, wazi kwa kawaida na yenye fremu ukiomba.
- [Stepper](/mojaui/sw/components/stepper.md): Hatua zenye namba za kazi ndefu, kwa upana au kwa kushuka, zikionyesha kilichokamilika, mtu alipo na kinachohitaji marekebisho.
- [Swap](/mojaui/sw/components/swap.md): Moja kati ya maudhui kadhaa mahali pamoja, yenye mwendo mdogo inapobadilika.
- [Switch](/mojaui/sw/components/switch.md): Swichi asilia (kisanduku cha kuteua chenye role switch) katika umbo la shadcn, yenye id, jina, hali na hali ya kosa kutoka kwa uga wa fomu.
- [Table](/mojaui/sw/components/table.md): Jedwali la kawaida kwa sehemu za shadcn: kichwa, mwili, kijachini, mistari, vichwa vya safu wima, seli na maelezo.
- [Tabs](/mojaui/sw/components/tabs.md): Paneli za maudhui mahali pamoja, zinazoonyeshwa moja baada ya nyingine kwa safu ya vichupo, ambazo seva huendelea kuzisasisha; na viungo vya umbo hilohilo kwa vichupo vinavyobadilisha URL.
- [Tags Input](/mojaui/sw/components/tags_input.md): Sehemu ya orodha ya lebo: ongeza kwa Enter, koma au orodha iliyobandikwa, ondoa kwa kitufe au Backspace, kwa kikomo na mapendekezo ya seva.
- [Textarea](/mojaui/sw/components/textarea.md): Sehemu ya kuandika ya mistari mingi katika umbo la shadcn, yenye id, jina, thamani na hali ya kosa kutoka kwa uga wa fomu.
- [Time Chart](/mojaui/sw/components/time_chart.md): Chati ya safu zilizopangwa juu ya nyingine kwa wakati, inayochorwa kwenye seva, yenye mstari wa kikomo na jedwali lililofichwa kwa visoma-skrini.
- [Time Input](/mojaui/sw/components/time_input.md): Saa inayoandikwa sehemu kwa sehemu, kwa mfumo wa saa 24 au 12, yenye hatua ya dakika na saa ya mapema na ya mwisho kabisa.
- [Timeline](/mojaui/sw/components/timeline.md): Matukio kwa mpangilio wa muda, yaliyopangwa kwa siku, kila moja likiwa na aikoni au picha, saa na maandishi; hufanya kazi na mtiririko.
- [Toggle](/mojaui/sw/components/toggle.md): Kitufe chenye hali mbili chenye aria-pressed, katika aina mbili na ukubwa tatu.
- [Toggle Group](/mojaui/sw/components/toggle_group.md): Safu ya vitufe vya kuwasha na kuzima vinavyoshiriki thamani moja, kimoja au vingi, vyenye aikoni ukipenda.
- [Toolbar](/mojaui/sw/components/toolbar.md): Fomu ya safu moja ya kuchuja, yenye utafutaji, vitufe vya kipindi, vitendo na dirisha la vichujio vingine.
- [Tooltip](/mojaui/sw/components/tooltip.md): Kidokezo kifupi kinachoonekana kikielea juu au kwa kibodi, kinachotaja au kueleza kidhibiti, chenye mshale.
- [Trace](/mojaui/sw/components/trace.md): Orodha ya hatua zilizopangwa ndani ya nyingine, zinazofunguka na kufungika, zenye hali na muda wake, kama vile alichofanya msaidizi.
- [Tree](/mojaui/sw/components/tree.md): Orodha yenye ngazi ambayo matawi yake hufunguka na kufungwa, kwa chaguo moja, kadhaa pamoja na wazazi wake, au viungo, na vitu vinavyotumwa na seva.
- [Typography](/mojaui/sw/components/typography.md): Maandishi yenye mtindo kwa makala: vichwa vinne, aya, nukuu, orodha, msimbo ndani ya mstari na mitindo ya maandishi madogo.

## AI

- [Chain of Thought](/mojaui/sw/components/chain_of_thought.md): Mstari mmoja unaofupisha alichofanya msaidizi, unaofunguka kuonyesha hatua zake.
- [Chat](/mojaui/sw/components/chat.md): Mazungumzo na msaidizi ambaye majibu yake hutiririka kutoka kwenye seva, pamoja na kitufe cha kusimamisha.
- [Checkpoint](/mojaui/sw/components/checkpoint.md): Mahali kwenye mazungumzo ambapo mtu anaweza kurudi.
- [Confirmation](/mojaui/sw/components/confirmation.md): Humwomba mtu aruhusu au akatae jambo kabla msaidizi hajalifanya.
- [Context](/mojaui/sw/components/context.md): Huonyesha kiasi kilichotumika cha kile ambacho msaidizi anaweza kukumbuka.
- [File Tree](/mojaui/sw/components/file_tree.md): Faili ambazo msaidizi alibadilisha, kama folda, na iliyochaguliwa kando yake.
- [Inline Citation](/mojaui/sw/components/inline_citation.md): Namba ndani ya maandishi inayoonyesha chanzo cha sentensi.
- [Model Selector](/mojaui/sw/components/model_selector.md): Menyu za kuchagua modeli inayojibu na kiasi cha kufikiri kwake.
- [Plan](/mojaui/sw/components/plan.md): Hatua ambazo msaidizi anapanga kuchukua, na alipofikia.
- [Prompt Input](/mojaui/sw/components/prompt_input.md): Sehemu ya kumwandikia msaidizi: Enter hutuma, hukua pamoja na maandishi, na kitufe cha kutuma husimamisha jibu.
- [Queue](/mojaui/sw/components/queue.md): Ambayo msaidizi bado hajafanya na aliyomaliza, kama orodha mbili zinazokunjika.
- [Reasoning](/mojaui/sw/components/reasoning.md): Anachofikiri msaidizi kabla ya kujibu: wazi wakati kinakuja, hukunjwa baadaye.
- [Sources](/mojaui/sw/components/sources.md): Kurasa ambazo msaidizi alizitumia kwa jibu.
- [Stack Trace](/mojaui/sw/components/stack_trace.md): Hitilafu pamoja na sehemu za msimbo zilizoileta.
- [Subagent](/mojaui/sw/components/subagent.md): Kazi ya msaidizi mdogo aliyeitwa na msaidizi, pamoja na hatua zake na alichogundua.
- [Suggestion](/mojaui/sw/components/suggestion.md): Maandishi mafupi ambayo mtu anaweza kumtumia msaidizi kwa bonyezo moja.
- [Task](/mojaui/sw/components/task.md): Anachofanyia kazi msaidizi, hatua kwa hatua, pamoja na faili alizogusa.
- [Terminal](/mojaui/sw/components/terminal.md): Amri inayoendeshwa na msaidizi, pamoja na matokeo yake yanapokuja.
- [Test Results](/mojaui/sw/components/test_results.md): Majaribio yaliyoendeshwa, kwa faili na kwa jaribio, pamoja na ujumbe wa kila lililoshindwa.
- [Tool](/mojaui/sw/components/tool.md): Wito wa zana, tangu inapoanza hadi matokeo yake au kushindwa kwake.

## Sehemu tayari

- [App Inbox](/mojaui/sw/components/app_inbox.md): Kikasha: folda, orodha ya ujumbe, na ulio wazi kando yake wa kusoma na kujibu.
- [App Settings](/mojaui/sw/components/app_settings.md): Ukurasa wa mipangilio: sehemu zake pembeni, mistari yenye kidhibiti kimoja kila mmoja, na upau wa kuhifadhi.
- [App Welcome](/mojaui/sw/components/app_welcome.md): Ukurasa wa kwanza wa akaunti mpya: hatua chache, mtu amefika wapi, na mahali pa kupata msaada.
- [Dashboard Full](/mojaui/sw/components/dashboard_full.md): Dashibodi kamili: takwimu na mabadiliko yake, chati yenye chaguo la muda, na jedwali la kufanyia kazi.
- [Dashboard Simple](/mojaui/sw/components/dashboard_simple.md): Dashibodi yenye takwimu, chati ya muda, jedwali linalotafutika na orodha fupi, kando ya menyu ya pembeni.
- [Sidebar Both](/mojaui/sw/components/sidebar_both.md): Ukurasa wa programu kati ya menyu ya kurasa na mpango wa siku: kalenda na matukio ya siku hiyo.
- [Sidebar Calendar](/mojaui/sw/components/sidebar_calendar.md): Ukurasa wa programu wenye kalenda na orodha za kutia alama kwenye menyu ya pembeni, ukionyesha siku iliyochaguliwa.
- [Sidebar Columns](/mojaui/sw/components/sidebar_columns.md): Ukurasa wa programu wenye menyu ya pembeni ya safu mbili: sehemu, na orodha ya iliyochaguliwa.
- [Sidebar Dialog](/mojaui/sw/components/sidebar_dialog.md): Dirisha la mipangilio lenye menyu ya pembeni ya sehemu ndani yake.
- [Sidebar Dropdown](/mojaui/sw/components/sidebar_dropdown.md): Ukurasa wa programu wenye menyu fupi ya pembeni ambayo sehemu zake zinafunguka kama menyu kando yake.
- [Sidebar End](/mojaui/sw/components/sidebar_end.md): Ukurasa wa programu kati ya menyu kuu na menyu ya pili ya pembeni yenye maelezo ya kilichofunguliwa.
- [Sidebar Files](/mojaui/sw/components/sidebar_files.md): Ukurasa wa programu wenye mti wa faili kwenye menyu ya pembeni, na orodha ya zilizobadilika.
- [Sidebar Floating](/mojaui/sw/components/sidebar_floating.md): Ukurasa wa programu wenye menyu ya pembeni inayoelea kando yake ndani ya fremu.
- [Sidebar Grouped](/mojaui/sw/components/sidebar_grouped.md): Ukurasa wa programu wenye menyu ya pembeni ambayo makundi yake yanafunguka na kufungwa, na idadi.
- [Sidebar Icons](/mojaui/sw/components/sidebar_icons.md): Ukurasa wa programu wenye menyu ya pembeni inayojikunja kuwa safu ya aikoni zenye vidokezo.
- [Sidebar Raised](/mojaui/sw/components/sidebar_raised.md): Ukurasa wa programu ulioinuliwa kama karatasi juu ya eneo la menyu ya pembeni, na msaada chini.
- [Sidebar Simple](/mojaui/sw/components/sidebar_simple.md): Ukurasa wa programu wenye menyu ya pembeni, kichwa chenye njia ya ukurasa na menyu ya akaunti.
- [Sidebar Submenus](/mojaui/sw/components/sidebar_submenus.md): Ukurasa wa programu wenye menyu ya pembeni ya ngazi mbili, na utafutaji juu yake.
- [Sidebar Teams](/mojaui/sw/components/sidebar_teams.md): Ukurasa wa programu wenye menyu ya pembeni ya timu kadhaa: kibadilishi cha timu, ngazi mbili, miradi na menyu ya akaunti.
- [Sidebar Topbar](/mojaui/sw/components/sidebar_topbar.md): Ukurasa wa programu wenye upau mmoja juu, na menyu ya pembeni na ukurasa chini yake.
- [Sign In Card](/mojaui/sw/components/sign_in_card.md): Fomu ya kuingia na picha pamoja katika kadi moja pana, kwenye ukurasa mtulivu.
- [Sign In Code](/mojaui/sw/components/sign_in_code.md): Ukurasa wa msimbo wa mara moja, unaosema umetumwa wapi na njia ya kupata mwingine.
- [Sign In Email](/mojaui/sw/components/sign_in_email.md): Fomu ya kuingia inayouliza barua pepe tu, kisha inasema kiungo kiko wapi.
- [Sign In Muted](/mojaui/sw/components/sign_in_muted.md): Fomu ya kuingia katika kadi kwenye ukurasa mtulivu, njia nyingine za kuingia zikiwa kwanza.
- [Sign In Reset](/mojaui/sw/components/sign_in_reset.md): Nenosiri lililosahaulika mwanzo hadi mwisho: omba kiungo, chagua nenosiri jipya, tayari.
- [Sign In Simple](/mojaui/sw/components/sign_in_simple.md): Fomu ya kuingia kwenye safu moja nyembamba, yenye hatua ya pili ya msimbo wa mara moja, makosa na njia nyingine za kuingia.
- [Sign In Split](/mojaui/sw/components/sign_in_split.md): Fomu ya kuingia kando ya picha au ujumbe, na safu moja pale nafasi ni finyu.
- [Sign Up Card](/mojaui/sw/components/sign_up_card.md): Fomu ya kufungua akaunti na picha pamoja katika kadi moja pana.
- [Sign Up Email](/mojaui/sw/components/sign_up_email.md): Fomu inayoanza akaunti kwa barua pepe tu, kisha inasema kiungo kiko wapi.
- [Sign Up Muted](/mojaui/sw/components/sign_up_muted.md): Fomu ya kufungua akaunti, katika kadi kwenye ukurasa mtulivu.
- [Sign Up Simple](/mojaui/sw/components/sign_up_simple.md): Fomu ya kufungua akaunti: jina, barua pepe, nenosiri na masharti, yenye makosa na njia nyingine.
- [Sign Up Split](/mojaui/sw/components/sign_up_split.md): Fomu ya kufungua akaunti kando ya picha au ujumbe.

## Miongozo

- [Go na htmx](/mojaui/sw/docs/go.md): Vijenzi vyote vya tovuti hii kwa seva ya Go, kwa templ na htmx badala ya LiveView.
- [Hali ya giza](/mojaui/sw/docs/dark-mode.md): Kila kijenzi kina mwonekano wa giza. Wewe unaamua utumike lini.
- [Kulia kwenda kushoto](/mojaui/sw/docs/rtl.md): Kiarabu, Kiebrania, Kiajemi na Kiurdu husomwa kutoka kulia kwenda kushoto, na ukurasa hupangwa hivyo pia. Vijenzi vinafuata sifa ya `dir`. Unaiweka mara moja.
- [Lugha](/mojaui/sw/docs/languages.md): Kila neno ambalo kijenzi kinasema chenyewe linapitia Gettext: "Close", "Loading", "Page 2 of 5", na linalosikika kwa msomaji wa skrini tu. mojaui inakuja na Kiingereza na Kiswahili. Lugha nyingine ni zako kuongeza.
- [Fomu](/mojaui/sw/docs/forms.md): Fomu ndani ya mojaui ni fomu ya Phoenix. Phoenix ina `<.form>`, `to_form/2`, params na ukaguzi. mojaui ina vidhibiti, na inaunganisha kila kimoja na lebo yake, maelezo yake na kosa lake.
- [Jedwali la data](/mojaui/sw/docs/data-table.md): Mwongozo huu unajenga skrini moja kwa hatua: orodha ya kawaida ya oda, kisha kupanga, kurasa, vichujio, uchaguzi wenye kitendo, na anwani inayoweza kushirikiwa. Simama kwenye hatua inayokutosha.
- [Chati](/mojaui/sw/docs/charts.md): Kuna njia mbili. Chati ndogo zinachorwa na seva kwa HTML ya kawaida. Kubwa zaidi, zenye maelezo yanayofuata kipanya, zinachorwa ndani ya kivinjari na Apache ECharts.
- [JavaScript na hooks](/mojaui/sw/docs/javascript.md): Vijenzi vingi havitumi JavaScript kabisa. Ukurasa huu unahusu vilivyobaki: script zinatoka wapi, seva na kivinjari vinazungumzaje, na jinsi ya kujiunga kwa hook yako.
- [Majaribio](/mojaui/sw/docs/testing.md): Pima skrini zenye mojaui kama LiveView yoyote. Mambo mawili ni tofauti: `form/3` haizioni wijeti, na kinachotokea ndani ya kivinjari tu kinahitaji kivinjari. Kifurushi kina visaidizi kwa la kwanza.
- [Ufikivu](/mojaui/sw/docs/accessibility.md): Vijenzi vinafuata mitindo ya ARIA Authoring Practices ya W3C, na ukurasa wa kila kimoja unataja upi na kuorodhesha vitufe. Hiyo ni nusu ya skrini inayofikika. Nusu nyingine ni yako, na ukurasa huu unasema ni ipi.
- [Vivinjari vinavyotumika](/mojaui/sw/docs/browser-support.md)
- [Kusasisha](/mojaui/sw/docs/updating.md): Kuna vitu viwili vya kusasisha: kifurushi, na nakala zako. Vinakwenda kila kimoja peke yake kwa makusudi. Kifurushi kinaweza kuwa kipya huku kijenzi kikibaki unavyokipenda.
- [Maswali na majibu](/mojaui/sw/docs/faq.md)

## Chati

- [Chati za eneo](/mojaui/sw/charts/area.md)
- [Chati za pau](/mojaui/sw/charts/bar.md)
- [Chati za mstari](/mojaui/sw/charts/line.md)
- [Chati mseto](/mojaui/sw/charts/composed.md)
- [Chati za duara](/mojaui/sw/charts/pie.md)
- [Chati za rada](/mojaui/sw/charts/radar.md)
- [Chati za mzunguko](/mojaui/sw/charts/radial.md)
- [Ramani za joto](/mojaui/sw/charts/heatmap.md)
- [Chati za mtiririko](/mojaui/sw/charts/sankey.md)
- [Mionekano ya chati](/mojaui/sw/charts/looks.md)
- [Vidokezo vya chati](/mojaui/sw/charts/tooltip.md)
