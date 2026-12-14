# Surf & bhop map zones for World of Surf and Shavit timers

[Search by map, tier or timer](https://proto.bar/worldofsurf/zones.html) · **[Download all zones (.7z)](https://github.com/ProtoAus/world-of-surf-zones/releases/download/2026-12-14.2/world-of-surf-zones.7z)** · [Latest pack](https://github.com/ProtoAus/world-of-surf-zones/releases/latest/download/world-of-surf-zones.7z)

**1,804 native files** · [1,561 Shavit-Surf-Timer](https://github.com/ProtoAus/world-of-surf-zones/releases/download/2026-12-14.2/shavit-surf-timer.7z) · [1,721 stock bhoptimer](https://github.com/ProtoAus/world-of-surf-zones/releases/download/2026-12-14.2/bhoptimer.7z) · [957 wrldspawn additions](https://github.com/ProtoAus/world-of-surf-zones/releases/download/2026-12-14.2/wrldspawn-additions.7z). Snapshot `2026-12-14.2`.

**[Timer audit, local installation, pinned HTTP URLs and Healthy Zones setup](TIMERS.md)** · [Archive checksums](https://github.com/ProtoAus/world-of-surf-zones/releases/download/2026-12-14.2/SHA256SUMS)

**Review before use.** No CS:S timing certification. Box = rectangular geometry; **Reshaped** = enclosing box or increased height, which changes touches. Even a box can time differently with a player hull. Check starts, ends, checkpoints, stages, bonus routes, speed limits and restart positions on the exact map build. Do not carry records across changed boundaries without review.

## Which timer?

- **[World of Surf](https://github.com/ProtoAus/WorldofSurf)** — each map name links to its original Momentum-format JSON in `native/`. Match the exact filename and map revision. Other public zones have no current surf/bhop catalogue entry.
- **[Shavit-Surf-Timer](https://github.com/bhopppp/Shavit-Surf-Timer)** — `z/` for the CS:S fork. Separate stages or linear checkpoints. No mixed routes or bonus checkpoints.
- **[bhoptimer](https://github.com/shavitush/bhoptimer)** — `bhoptimer/z/` only. Stage boundaries and checkpoints become numbered time splits, **not** enforced gates or independent stage runs. Review stage teleports. Never mix the two folders.
- **[wrldspawn/surf-zones](https://github.com/wrldspawn/surf-zones)** — the additions pack contains only Surf files marked **+**, absent from their pinned list. Keep your existing files and fixes.
- **[Healthy Zones](https://github.com/ManifestManah/Shavit-Timer-Healthy-Zones)** — optional start-zone health plugin. Use your underlying timer’s column. No extra JSON.

For a local CS:S test, back up your zones, enable the timer's JSON plugin, set `shavit_zones_usesql 0` and `shavit_zones_json_folder 1`, then put **one reviewed file** under `addons/sourcemod/data/zones-cstrike/z/<map>.json`. Do not install the whole pack blindly. See [conversion details and per-map warnings](https://raw.githubusercontent.com/ProtoAus/world-of-surf-zones/refs/tags/2026-12-14.2/report.json), [source terms](LICENSE-DATA.md) and the [exporter](https://github.com/ProtoAus/WorldofSurf/blob/main/tools/shavit_zones.md).

Independent collection, not an official timer release. Please [report corrections](https://github.com/ProtoAus/world-of-surf-zones/issues) with map version, timer and affected route.

## Maps by tier and timer

World of Surf catalogue display tier by exact map name. Unrated means no published tier. A dash means the entire route could not be exported. Map names link to native files. For direct Shavit JSON links choose the **download table** beside each mode or [search all maps](https://proto.bar/worldofsurf/zones.html).


### Surf (1187)

[Download table: Surf JSON by timer](SURF.md)


#### Surf · Tier 1 (147)

Map · Native JSON | Shavit-Surf-Timer | bhoptimer
---|---|---
[`surf_1998`](native/surf_1998.json) | Box | Box
[`surf_4am`](native/surf_4am.json) | Reshaped | Reshaped
[`surf_4am_css`](native/surf_4am_css.json) | Reshaped + | Reshaped
[`surf_ace`](native/surf_ace.json) | Reshaped | Reshaped
[`surf_ace_css`](native/surf_ace_css.json) | Reshaped + | Reshaped
[`surf_aesthetic`](native/surf_aesthetic.json) | Reshaped + | Reshaped
[`surf_aircontrol`](native/surf_aircontrol.json) | Box + | Box
[`surf_aircontrol_ksf`](native/surf_aircontrol_ksf.json) | Box | Box
[`surf_akai_final`](native/surf_akai_final.json) | Box | Box
[`surf_andromeda`](native/surf_andromeda.json) | Box | Box
[`surf_andromeda_css`](native/surf_andromeda_css.json) | Box + | Box
[`surf_anzchamps`](native/surf_anzchamps.json) | Reshaped + | Reshaped
[`surf_apollo_css`](native/surf_apollo_css.json) | Reshaped + | Reshaped
[`surf_artois`](native/surf_artois.json) | Box | Box
[`surf_artois_css`](native/surf_artois_css.json) | Box + | Box
[`surf_aser`](native/surf_aser.json) | Reshaped | Reshaped
[`surf_aser_css`](native/surf_aser_css.json) | Reshaped + | Reshaped
[`surf_aura`](native/surf_aura.json) | Reshaped | Reshaped
[`surf_aura_css`](native/surf_aura_css.json) | Reshaped + | Reshaped
[`surf_aweles`](native/surf_aweles.json) | Reshaped + | Reshaped
[`surf_beginner_css`](native/surf_beginner_css.json) | Box + | Box
[`surf_benevolent_refix`](native/surf_benevolent_refix.json) | Reshaped | Reshaped
[`surf_beyond`](native/surf_beyond.json) | Box | Box
[`surf_beyond2`](native/surf_beyond2.json) | Reshaped | Reshaped
[`surf_borderlands_css`](native/surf_borderlands_css.json) | Box + | Box
[`surf_boreas`](native/surf_boreas.json) | Reshaped | Reshaped
[`surf_boreas_css`](native/surf_boreas_css.json) | Reshaped + | Reshaped
[`surf_botanica`](native/surf_botanica.json) | Reshaped | Reshaped
[`surf_calycate`](native/surf_calycate.json) | Reshaped + | Reshaped
[`surf_calycate2`](native/surf_calycate2.json) | Box | Box
[`surf_calycate2_css`](native/surf_calycate2_css.json) | Box + | Box
[`surf_calycate_ksf`](native/surf_calycate_ksf.json) | Reshaped | Reshaped
[`surf_castle`](native/surf_castle.json) | Reshaped + | Box
[`surf_chaos`](native/surf_chaos.json) | Box + | Box
[`surf_chaos_fix`](native/surf_chaos_fix.json) | Box | Box
[`surf_citypop`](native/surf_citypop.json) | Reshaped | Reshaped
[`surf_citypop_css`](native/surf_citypop_css.json) | Reshaped + | Reshaped
[`surf_colin_blaster_69000`](native/surf_colin_blaster_69000.json) | — | Box
[`surf_colum_up`](native/surf_colum_up.json) | Reshaped + | Reshaped
[`surf_deathstar`](native/surf_deathstar.json) | Box | Box
[`surf_deathstar_css`](native/surf_deathstar_css.json) | Box + | Box
[`surf_demise`](native/surf_demise.json) | Reshaped | Reshaped
[`surf_demise_css`](native/surf_demise_css.json) | Reshaped + | Reshaped
[`surf_deoa`](native/surf_deoa.json) | Box + | Box
[`surf_derpis`](native/surf_derpis.json) | — | Box
[`surf_derpis_ksf`](native/surf_derpis_ksf.json) | Box | Box
[`surf_egypt2`](native/surf_egypt2.json) | Reshaped | Box
[`surf_enlightened_ksf`](native/surf_enlightened_ksf.json) | Reshaped | Reshaped
[`surf_eternity`](native/surf_eternity.json) | Reshaped + | Reshaped
[`surf_ferros`](native/surf_ferros.json) | Reshaped + | Reshaped
[`surf_ferros_css`](native/surf_ferros_css.json) | Reshaped + | Reshaped
[`surf_flow_ksf`](native/surf_flow_ksf.json) | — | Reshaped
[`surf_forgotten`](native/surf_forgotten.json) | Reshaped | Reshaped
[`surf_forgotten_css`](native/surf_forgotten_css.json) | Reshaped + | Reshaped
[`surf_fornax`](native/surf_fornax.json) | Reshaped | Reshaped
[`surf_fornax_css`](native/surf_fornax_css.json) | Reshaped + | Reshaped
[`surf_frost_css`](native/surf_frost_css.json) | — | Reshaped
[`surf_funhouse_v1`](native/surf_funhouse_v1.json) | Box | Box
[`surf_garden`](native/surf_garden.json) | Box | Box
[`surf_garden_css`](native/surf_garden_css.json) | Box + | Box
[`surf_gradient`](native/surf_gradient.json) | Reshaped | Reshaped
[`surf_gradient_css`](native/surf_gradient_css.json) | Reshaped + | Reshaped
[`surf_het`](native/surf_het.json) | Reshaped + | Reshaped
[`surf_hourglass`](native/surf_hourglass.json) | Reshaped | Reshaped
[`surf_hourglass_css`](native/surf_hourglass_css.json) | Reshaped + | Reshaped
[`surf_how2surf`](native/surf_how2surf.json) | — | Box
[`surf_kepler`](native/surf_kepler.json) | Reshaped | Reshaped
[`surf_kepler_css`](native/surf_kepler_css.json) | Reshaped + | Reshaped
[`surf_kitsune`](native/surf_kitsune.json) | — | Reshaped
[`surf_kitsune_css`](native/surf_kitsune_css.json) | — | Reshaped
[`surf_lament`](native/surf_lament.json) | Reshaped + | Reshaped
[`surf_lament_ksf`](native/surf_lament_ksf.json) | Reshaped | Reshaped
[`surf_leet_xl_beta7z`](native/surf_leet_xl_beta7z.json) | Box | Box
[`surf_leet_xl_beta7z_css`](native/surf_leet_xl_beta7z_css.json) | Box + | Box
[`surf_legends`](native/surf_legends.json) | Reshaped | Reshaped
[`surf_legends_css`](native/surf_legends_css.json) | Reshaped + | Reshaped
[`surf_lessons`](native/surf_lessons.json) | Reshaped | Reshaped
[`surf_lessons_css`](native/surf_lessons_css.json) | Reshaped + | Reshaped
[`surf_listless`](native/surf_listless.json) | Reshaped + | Reshaped
[`surf_listless_ksf`](native/surf_listless_ksf.json) | Reshaped | Reshaped
[`surf_lovetunnel`](native/surf_lovetunnel.json) | Box | Box
[`surf_lovetunnel_css`](native/surf_lovetunnel_css.json) | Box + | Box
[`surf_lux`](native/surf_lux.json) | Box | Box
[`surf_lux_css`](native/surf_lux_css.json) | Box + | Box
[`surf_me_css`](native/surf_me_css.json) | Reshaped + | Reshaped
[`surf_mesa`](native/surf_mesa.json) | Reshaped + | Reshaped
[`surf_mesa_fixed`](native/surf_mesa_fixed.json) | Reshaped | Reshaped
[`surf_mesa_revo`](native/surf_mesa_revo.json) | Reshaped + | Reshaped
[`surf_minuet`](native/surf_minuet.json) | Reshaped + | Reshaped
[`surf_minuet_ksf`](native/surf_minuet_ksf.json) | Reshaped | Reshaped
[`surf_mom`](native/surf_mom.json) | — | Box
[`surf_mom_fix`](native/surf_mom_fix.json) | — | Box
[`surf_n_turf`](native/surf_n_turf.json) | Reshaped | —
[`surf_n_turf_css`](native/surf_n_turf_css.json) | Reshaped + | —
[`surf_network2008_final`](native/surf_network2008_final.json) | Box | Box
[`surf_nuclear`](native/surf_nuclear.json) | Reshaped | Reshaped
[`surf_nuclear_css`](native/surf_nuclear_css.json) | Reshaped + | Reshaped
[`surf_nyx`](native/surf_nyx.json) | Box | Box
[`surf_nyx_css`](native/surf_nyx_css.json) | Box + | Box
[`surf_pantheon`](native/surf_pantheon.json) | Reshaped | Reshaped
[`surf_pantheon_css`](native/surf_pantheon_css.json) | Reshaped + | Reshaped
[`surf_pools`](native/surf_pools.json) | Reshaped + | Reshaped
[`surf_pools_css`](native/surf_pools_css.json) | Reshaped + | Reshaped
[`surf_pox`](native/surf_pox.json) | Box | Box
[`surf_pox_css`](native/surf_pox_css.json) | Box + | Box
[`surf_prelude`](native/surf_prelude.json) | Reshaped + | Reshaped
[`surf_prelude_fix`](native/surf_prelude_fix.json) | Reshaped | Reshaped
[`surf_prime_time_r3vamp`](native/surf_prime_time_r3vamp.json) | Box | Box
[`surf_r-ne`](native/surf_r-ne.json) | Reshaped + | Reshaped
[`surf_r-ne_css`](native/surf_r-ne_css.json) | Reshaped + | Reshaped
[`surf_race`](native/surf_race.json) | Reshaped + | Reshaped
[`surf_rebel_resistance_final3`](native/surf_rebel_resistance_final3.json) | Box | Box
[`surf_rebel_scaz`](native/surf_rebel_scaz.json) | Reshaped + | Reshaped
[`surf_rebel_scaz_ksf`](native/surf_rebel_scaz_ksf.json) | Reshaped | Reshaped
[`surf_reytx`](native/surf_reytx.json) | Box + | Box
[`surf_santorini`](native/surf_santorini.json) | Reshaped + | Reshaped
[`surf_santorini_ksf`](native/surf_santorini_ksf.json) | Reshaped | Reshaped
[`surf_satellite`](native/surf_satellite.json) | Reshaped + | Reshaped
[`surf_satellite_fix`](native/surf_satellite_fix.json) | Reshaped | Reshaped
[`surf_school`](native/surf_school.json) | Reshaped + | Reshaped
[`surf_school_fix`](native/surf_school_fix.json) | Reshaped | Reshaped
[`surf_skyhaven`](native/surf_skyhaven.json) | Reshaped + | Reshaped
[`surf_sodacity`](native/surf_sodacity.json) | Reshaped | Reshaped
[`surf_sodacity_css`](native/surf_sodacity_css.json) | Reshaped + | Reshaped
[`surf_sofia`](native/surf_sofia.json) | — | Reshaped
[`surf_sofia_fix`](native/surf_sofia_fix.json) | — | Reshaped
[`surf_spaceracer`](native/surf_spaceracer.json) | Reshaped + | Reshaped
[`surf_summit`](native/surf_summit.json) | Reshaped | Reshaped
[`surf_summit_css`](native/surf_summit_css.json) | Reshaped + | Reshaped
[`surf_sundown`](native/surf_sundown.json) | Reshaped | Box
[`surf_surreal`](native/surf_surreal.json) | Reshaped + | Reshaped
[`surf_surreal_css`](native/surf_surreal_css.json) | Reshaped + | Reshaped
[`surf_tendies`](native/surf_tendies.json) | Box | Box
[`surf_themeless`](native/surf_themeless.json) | Reshaped + | Reshaped
[`surf_trance`](native/surf_trance.json) | Reshaped | Reshaped
[`surf_trance_css`](native/surf_trance_css.json) | Reshaped + | Reshaped
[`surf_utopia`](native/surf_utopia.json) | Reshaped + | Reshaped
[`surf_utopia_njv`](native/surf_utopia_njv.json) | Reshaped | Reshaped
[`surf_void`](native/surf_void.json) | Reshaped | Box
[`surf_void_css`](native/surf_void_css.json) | Reshaped + | Box
[`surf_voyager`](native/surf_voyager.json) | Reshaped + | Reshaped
[`surf_whiteout_css`](native/surf_whiteout_css.json) | Reshaped + | Reshaped
[`surf_year3000`](native/surf_year3000.json) | Reshaped | Reshaped
[`surf_year3000_css`](native/surf_year3000_css.json) | Reshaped + | Reshaped
[`surf_zae_css`](native/surf_zae_css.json) | Box + | Box
[`surf_zoomathon`](native/surf_zoomathon.json) | Reshaped | Reshaped
[`surf_zoomathon_css`](native/surf_zoomathon_css.json) | Reshaped + | Reshaped

#### Surf · Tier 2 (268)

Map · Native JSON | Shavit-Surf-Timer | bhoptimer
---|---|---
[`surf_004_fix`](native/surf_004_fix.json) | Box | Box
[`surf_2pacisalive`](native/surf_2pacisalive.json) | — | Reshaped
[`surf_2pacisalive_css`](native/surf_2pacisalive_css.json) | — | Reshaped
[`surf_3`](native/surf_3.json) | Reshaped + | Reshaped
[`surf_4head`](native/surf_4head.json) | Reshaped | Reshaped
[`surf_4head_css`](native/surf_4head_css.json) | Reshaped + | Reshaped
[`surf_6`](native/surf_6.json) | Reshaped | Reshaped
[`surf_6_css`](native/surf_6_css.json) | Reshaped + | Reshaped
[`surf_8bit`](native/surf_8bit.json) | Box | Box
[`surf_8bit_css`](native/surf_8bit_css.json) | Box + | Box
[`surf_abandoned`](native/surf_abandoned.json) | Box | Box
[`surf_activation`](native/surf_activation.json) | Reshaped | Reshaped
[`surf_aether`](native/surf_aether.json) | Box + | Box
[`surf_aether_css`](native/surf_aether_css.json) | Box + | Box
[`surf_affliction`](native/surf_affliction.json) | Reshaped + | —
[`surf_affliction_css`](native/surf_affliction_css.json) | Reshaped + | —
[`surf_agony`](native/surf_agony.json) | Reshaped + | Reshaped
[`surf_agony_css`](native/surf_agony_css.json) | Reshaped + | Reshaped
[`surf_annoyance`](native/surf_annoyance.json) | Box + | Box
[`surf_annoyance_njv`](native/surf_annoyance_njv.json) | Box + | Box
[`surf_anoobis`](native/surf_anoobis.json) | Reshaped + | —
[`surf_anoobis_css`](native/surf_anoobis_css.json) | Reshaped + | —
[`surf_anzchamps_css`](native/surf_anzchamps_css.json) | Reshaped + | Reshaped
[`surf_apollo`](native/surf_apollo.json) | Reshaped | Reshaped
[`surf_aqua`](native/surf_aqua.json) | Box + | Box
[`surf_aqua_fix`](native/surf_aqua_fix.json) | Box + | Box
[`surf_aquaflow`](native/surf_aquaflow.json) | — | Reshaped
[`surf_arcade`](native/surf_arcade.json) | Reshaped + | Reshaped
[`surf_arcade_css`](native/surf_arcade_css.json) | Reshaped + | Reshaped
[`surf_ardon`](native/surf_ardon.json) | Reshaped + | Reshaped
[`surf_ardon_fix`](native/surf_ardon_fix.json) | Reshaped + | Reshaped
[`surf_autumn_fix`](native/surf_autumn_fix.json) | Box + | Box
[`surf_beginner`](native/surf_beginner.json) | Box | Box
[`surf_beginner2`](native/surf_beginner2.json) | — | Box
[`surf_beginner2_css`](native/surf_beginner2_css.json) | — | Box
[`surf_believe`](native/surf_believe.json) | Reshaped + | Reshaped
[`surf_believe_css`](native/surf_believe_css.json) | Reshaped + | Reshaped
[`surf_benevolent`](native/surf_benevolent.json) | Reshaped + | Reshaped
[`surf_beverages_remix`](native/surf_beverages_remix.json) | Reshaped + | Reshaped
[`surf_bewatermyfriend`](native/surf_bewatermyfriend.json) | — | Reshaped
[`surf_bluewall_v2`](native/surf_bluewall_v2.json) | Box + | Box
[`surf_boogie_woogie_css`](native/surf_boogie_woogie_css.json) | Reshaped + | Reshaped
[`surf_borderlands`](native/surf_borderlands.json) | Box | Box
[`surf_caged`](native/surf_caged.json) | Reshaped + | Reshaped
[`surf_calzone`](native/surf_calzone.json) | Reshaped + | Reshaped
[`surf_calzone_css`](native/surf_calzone_css.json) | Reshaped + | Reshaped
[`surf_classics`](native/surf_classics.json) | — | Reshaped
[`surf_classics2`](native/surf_classics2.json) | — | Reshaped
[`surf_classics_css`](native/surf_classics_css.json) | — | Reshaped
[`surf_colors`](native/surf_colors.json) | Reshaped + | Reshaped
[`surf_concreteideas`](native/surf_concreteideas.json) | Box + | Box
[`surf_crzyfrog_reloaded`](native/surf_crzyfrog_reloaded.json) | Reshaped + | Reshaped
[`surf_cyberwave`](native/surf_cyberwave.json) | Box + | Box
[`surf_cyberwave_ksf`](native/surf_cyberwave_ksf.json) | Box + | Box
[`surf_deadline`](native/surf_deadline.json) | Reshaped + | Reshaped
[`surf_deadline_css`](native/surf_deadline_css.json) | Reshaped + | Reshaped
[`surf_delight`](native/surf_delight.json) | Box + | Box
[`surf_delight_css`](native/surf_delight_css.json) | Box + | Box
[`surf_destruction`](native/surf_destruction.json) | Box + | Box
[`surf_dojo`](native/surf_dojo.json) | Reshaped + | Reshaped
[`surf_doodles`](native/surf_doodles.json) | — | Reshaped
[`surf_doodles_njv`](native/surf_doodles_njv.json) | — | Reshaped
[`surf_dragon`](native/surf_dragon.json) | Reshaped + | Reshaped
[`surf_dragon_css`](native/surf_dragon_css.json) | Reshaped + | Reshaped
[`surf_driftless`](native/surf_driftless.json) | Reshaped | Box
[`surf_driftless_css`](native/surf_driftless_css.json) | Reshaped + | Box
[`surf_duggywuggy`](native/surf_duggywuggy.json) | — | Reshaped
[`surf_duggywuggy_css`](native/surf_duggywuggy_css.json) | — | Reshaped
[`surf_ebony`](native/surf_ebony.json) | Reshaped + | Reshaped
[`surf_ebony_css`](native/surf_ebony_css.json) | Reshaped + | Reshaped
[`surf_echo`](native/surf_echo.json) | Reshaped + | Reshaped
[`surf_eclipse`](native/surf_eclipse.json) | Reshaped + | Reshaped
[`surf_epicube`](native/surf_epicube.json) | Box + | Box
[`surf_epicube_css`](native/surf_epicube_css.json) | Box + | Box
[`surf_ethereal`](native/surf_ethereal.json) | Box + | Box
[`surf_ethereal_css`](native/surf_ethereal_css.json) | Box + | Box
[`surf_everdark`](native/surf_everdark.json) | Reshaped + | Reshaped
[`surf_everdark_css`](native/surf_everdark_css.json) | Reshaped + | Reshaped
[`surf_exurbia_v2`](native/surf_exurbia_v2.json) | Box + | Box
[`surf_faint_fix`](native/surf_faint_fix.json) | Box + | Box
[`surf_fairy`](native/surf_fairy.json) | Reshaped + | Reshaped
[`surf_flow`](native/surf_flow.json) | — | Reshaped
[`surf_flyin_fortress`](native/surf_flyin_fortress.json) | Box + | Box
[`surf_flyin_fortress_fix`](native/surf_flyin_fortress_fix.json) | Box + | Box
[`surf_for_shareholder_value`](native/surf_for_shareholder_value.json) | Reshaped + | Reshaped
[`surf_forbidden_ways`](native/surf_forbidden_ways.json) | Reshaped + | Reshaped
[`surf_forbidden_ways_ksf`](native/surf_forbidden_ways_ksf.json) | Reshaped + | Reshaped
[`surf_fortum`](native/surf_fortum.json) | — | Reshaped
[`surf_fortum_fix`](native/surf_fortum_fix.json) | — | Reshaped
[`surf_frey_remake`](native/surf_frey_remake.json) | Box + | Box
[`surf_frost`](native/surf_frost.json) | — | Reshaped
[`surf_fruits`](native/surf_fruits.json) | Reshaped + | Reshaped
[`surf_fuchnut`](native/surf_fuchnut.json) | Box + | Box
[`surf_giza`](native/surf_giza.json) | Reshaped + | Reshaped
[`surf_glass7`](native/surf_glass7.json) | Reshaped + | Reshaped
[`surf_glass7_ksf`](native/surf_glass7_ksf.json) | Reshaped + | Reshaped
[`surf_glass9`](native/surf_glass9.json) | Reshaped + | Box
[`surf_glass9_css`](native/surf_glass9_css.json) | Reshaped + | Box
[`surf_gleam`](native/surf_gleam.json) | Reshaped + | Reshaped
[`surf_gleam2`](native/surf_gleam2.json) | Box + | Box
[`surf_gleam2_css`](native/surf_gleam2_css.json) | Box + | Box
[`surf_gleam_css`](native/surf_gleam_css.json) | Reshaped + | Reshaped
[`surf_graphia`](native/surf_graphia.json) | Reshaped + | Reshaped
[`surf_graphia_css`](native/surf_graphia_css.json) | Reshaped + | Reshaped
[`surf_grassland`](native/surf_grassland.json) | Reshaped + | Box
[`surf_grassland_css`](native/surf_grassland_css.json) | Reshaped + | Box
[`surf_greek_ksf`](native/surf_greek_ksf.json) | Reshaped + | Reshaped
[`surf_greensway`](native/surf_greensway.json) | Box + | Box
[`surf_greensway_css`](native/surf_greensway_css.json) | Box + | Box
[`surf_guitar_hi`](native/surf_guitar_hi.json) | Box + | Box
[`surf_guitar_hi_css`](native/surf_guitar_hi_css.json) | Box + | Box
[`surf_happyhands`](native/surf_happyhands.json) | Reshaped + | Reshaped
[`surf_happyhands_css`](native/surf_happyhands_css.json) | Reshaped + | Reshaped
[`surf_harmony`](native/surf_harmony.json) | Reshaped + | Reshaped
[`surf_harmony_fix`](native/surf_harmony_fix.json) | Reshaped + | Reshaped
[`surf_heaven`](native/surf_heaven.json) | Reshaped + | Reshaped
[`surf_heaven_njv`](native/surf_heaven_njv.json) | Reshaped + | Reshaped
[`surf_holiday`](native/surf_holiday.json) | Box + | Box
[`surf_holiday_css`](native/surf_holiday_css.json) | Box + | Box
[`surf_hotwheels`](native/surf_hotwheels.json) | Box + | Box
[`surf_hotwheels_fix`](native/surf_hotwheels_fix.json) | Box + | Box
[`surf_imex`](native/surf_imex.json) | Reshaped + | Reshaped
[`surf_in_space`](native/surf_in_space.json) | Box + | Box
[`surf_in_space_css`](native/surf_in_space_css.json) | Box + | Box
[`surf_indecisive`](native/surf_indecisive.json) | Reshaped + | Reshaped
[`surf_indecisive_css`](native/surf_indecisive_css.json) | Reshaped + | Reshaped
[`surf_ing`](native/surf_ing.json) | Reshaped + | Reshaped
[`surf_ing_css`](native/surf_ing_css.json) | Reshaped + | Reshaped
[`surf_inspire_css`](native/surf_inspire_css.json) | Reshaped + | Reshaped
[`surf_interference`](native/surf_interference.json) | Reshaped + | Reshaped
[`surf_interference_css`](native/surf_interference_css.json) | Reshaped + | Reshaped
[`surf_island`](native/surf_island.json) | Box + | Box
[`surf_island_css`](native/surf_island_css.json) | Box + | Box
[`surf_ivory`](native/surf_ivory.json) | Reshaped + | Reshaped
[`surf_ivory_css`](native/surf_ivory_css.json) | Reshaped + | Reshaped
[`surf_journeys`](native/surf_journeys.json) | Reshaped + | Reshaped
[`surf_kloakk`](native/surf_kloakk.json) | Reshaped + | Reshaped
[`surf_kloakk_css`](native/surf_kloakk_css.json) | Reshaped + | Reshaped
[`surf_klue`](native/surf_klue.json) | Reshaped + | Reshaped
[`surf_kvas_css`](native/surf_kvas_css.json) | Reshaped + | Reshaped
[`surf_kz_mix_journeys`](native/surf_kz_mix_journeys.json) | — | Reshaped
[`surf_kz_mix_journeys_css`](native/surf_kz_mix_journeys_css.json) | — | Reshaped
[`surf_kz_protraining`](native/surf_kz_protraining.json) | — | Box
[`surf_kz_protraining_css`](native/surf_kz_protraining_css.json) | — | Box
[`surf_leidenfrost`](native/surf_leidenfrost.json) | Reshaped + | Reshaped
[`surf_leidenfrost_css`](native/surf_leidenfrost_css.json) | Reshaped + | Reshaped
[`surf_lockdown`](native/surf_lockdown.json) | Reshaped + | Reshaped
[`surf_lore_css`](native/surf_lore_css.json) | Reshaped + | Reshaped
[`surf_lullaby`](native/surf_lullaby.json) | Reshaped + | Reshaped
[`surf_marbleblast_beginner`](native/surf_marbleblast_beginner.json) | Box + | Box
[`surf_mate`](native/surf_mate.json) | — | Reshaped
[`surf_mate_css`](native/surf_mate_css.json) | — | Reshaped
[`surf_me`](native/surf_me.json) | Reshaped | Reshaped
[`surf_mellow`](native/surf_mellow.json) | Reshaped + | Box
[`surf_mellow_css`](native/surf_mellow_css.json) | Reshaped + | Box
[`surf_meridional`](native/surf_meridional.json) | Box + | Box
[`surf_mesa_mine`](native/surf_mesa_mine.json) | Reshaped + | Reshaped
[`surf_mesa_mine_css`](native/surf_mesa_mine_css.json) | Reshaped + | Reshaped
[`surf_mjk`](native/surf_mjk.json) | Reshaped + | Reshaped
[`surf_moonkingdom`](native/surf_moonkingdom.json) | Reshaped + | Reshaped
[`surf_nebula`](native/surf_nebula.json) | Reshaped + | Reshaped
[`surf_nebula_css`](native/surf_nebula_css.json) | Reshaped + | Reshaped
[`surf_noble`](native/surf_noble.json) | Reshaped + | Reshaped
[`surf_not_so_disaster`](native/surf_not_so_disaster.json) | Reshaped + | Reshaped
[`surf_not_so_disaster_css`](native/surf_not_so_disaster_css.json) | Reshaped + | Reshaped
[`surf_not_so_sinister`](native/surf_not_so_sinister.json) | Reshaped + | Reshaped
[`surf_not_so_sinister_ksf`](native/surf_not_so_sinister_ksf.json) | Box + | Box
[`surf_nova`](native/surf_nova.json) | — | Box
[`surf_nova_css`](native/surf_nova_css.json) | Reshaped + | Box
[`surf_orthodox`](native/surf_orthodox.json) | Reshaped + | Reshaped
[`surf_orthodox_css`](native/surf_orthodox_css.json) | Reshaped + | Reshaped
[`surf_palais`](native/surf_palais.json) | Box + | Box
[`surf_palais_css`](native/surf_palais_css.json) | Box + | Box
[`surf_palm`](native/surf_palm.json) | — | Reshaped
[`surf_palm_css`](native/surf_palm_css.json) | — | Reshaped
[`surf_pandora`](native/surf_pandora.json) | Reshaped + | Box
[`surf_papertown`](native/surf_papertown.json) | — | Reshaped
[`surf_papertown_css`](native/surf_papertown_css.json) | — | Reshaped
[`surf_pathfinder`](native/surf_pathfinder.json) | Box + | Box
[`surf_perennial`](native/surf_perennial.json) | Box + | Box
[`surf_pinkcubes`](native/surf_pinkcubes.json) | Box + | Box
[`surf_pipeline`](native/surf_pipeline.json) | Reshaped + | Reshaped
[`surf_pipeline_css`](native/surf_pipeline_css.json) | Reshaped + | Reshaped
[`surf_premium`](native/surf_premium.json) | Reshaped + | Reshaped
[`surf_premium_css`](native/surf_premium_css.json) | Reshaped + | Reshaped
[`surf_progress`](native/surf_progress.json) | Reshaped + | Reshaped
[`surf_progress_fix`](native/surf_progress_fix.json) | Reshaped + | Reshaped
[`surf_quirky`](native/surf_quirky.json) | — | —
[`surf_quirky_css`](native/surf_quirky_css.json) | — | —
[`surf_ravine`](native/surf_ravine.json) | Reshaped + | Reshaped
[`surf_reprise`](native/surf_reprise.json) | Reshaped + | Reshaped
[`surf_reprise_css`](native/surf_reprise_css.json) | Reshaped + | Reshaped
[`surf_reverie`](native/surf_reverie.json) | Reshaped + | Reshaped
[`surf_reverie_css`](native/surf_reverie_css.json) | Reshaped + | Reshaped
[`surf_rez`](native/surf_rez.json) | Reshaped + | Reshaped
[`surf_rez_css`](native/surf_rez_css.json) | Reshaped + | Reshaped
[`surf_road_to_hell`](native/surf_road_to_hell.json) | Reshaped + | Reshaped
[`surf_rocco`](native/surf_rocco.json) | Reshaped + | Reshaped
[`surf_rocco_v2`](native/surf_rocco_v2.json) | Reshaped + | Reshaped
[`surf_rookie`](native/surf_rookie.json) | Box + | Box
[`surf_rookie_css`](native/surf_rookie_css.json) | Box + | Box
[`surf_salvador`](native/surf_salvador.json) | Reshaped + | Reshaped
[`surf_salvador_ksf`](native/surf_salvador_ksf.json) | Reshaped + | Reshaped
[`surf_sanctuary`](native/surf_sanctuary.json) | Reshaped + | Reshaped
[`surf_sanctuary_css`](native/surf_sanctuary_css.json) | Reshaped + | Reshaped
[`surf_sandtrap`](native/surf_sandtrap.json) | Reshaped + | Reshaped
[`surf_sandtrap2`](native/surf_sandtrap2.json) | Box + | Box
[`surf_sandtrap2_css`](native/surf_sandtrap2_css.json) | Box + | Box
[`surf_sandtrap_css`](native/surf_sandtrap_css.json) | Reshaped + | Reshaped
[`surf_saturday`](native/surf_saturday.json) | Box + | Box
[`surf_saturday_css`](native/surf_saturday_css.json) | Box + | Box
[`surf_seaworld`](native/surf_seaworld.json) | Reshaped + | Reshaped
[`surf_seaworld_fix`](native/surf_seaworld_fix.json) | Reshaped + | Reshaped
[`surf_sedona`](native/surf_sedona.json) | Reshaped + | —
[`surf_sedona_css`](native/surf_sedona_css.json) | Reshaped + | —
[`surf_semesterbreak`](native/surf_semesterbreak.json) | Reshaped + | Reshaped
[`surf_semesterbreak_css`](native/surf_semesterbreak_css.json) | Reshaped + | Reshaped
[`surf_shape`](native/surf_shape.json) | Box + | Box
[`surf_shy`](native/surf_shy.json) | Box + | Box
[`surf_shy_css`](native/surf_shy_css.json) | Box + | Box
[`surf_simpsons_source`](native/surf_simpsons_source.json) | Reshaped + | Reshaped
[`surf_simpsons_source_css`](native/surf_simpsons_source_css.json) | Reshaped + | Reshaped
[`surf_skipalot`](native/surf_skipalot.json) | — | Reshaped
[`surf_skipalot_css`](native/surf_skipalot_css.json) | — | Reshaped
[`surf_smart`](native/surf_smart.json) | Box + | Box
[`surf_solitude`](native/surf_solitude.json) | — | Reshaped
[`surf_solitude_css`](native/surf_solitude_css.json) | — | Reshaped
[`surf_spacejam`](native/surf_spacejam.json) | Box + | Box
[`surf_spacejam_css`](native/surf_spacejam_css.json) | Box + | Box
[`surf_spooky`](native/surf_spooky.json) | Box + | Box
[`surf_spooky_css`](native/surf_spooky_css.json) | Box + | Box
[`surf_squirrelsonvacation_css`](native/surf_squirrelsonvacation_css.json) | — | Reshaped
[`surf_stonks`](native/surf_stonks.json) | Reshaped + | Reshaped
[`surf_stonks_css`](native/surf_stonks_css.json) | Reshaped + | Reshaped
[`surf_suburbia`](native/surf_suburbia.json) | Reshaped + | Reshaped
[`surf_suburbia_css`](native/surf_suburbia_css.json) | Reshaped + | Reshaped
[`surf_summer`](native/surf_summer.json) | Reshaped + | Reshaped
[`surf_summer_ksf`](native/surf_summer_ksf.json) | Reshaped + | Reshaped
[`surf_sunnyhappylove`](native/surf_sunnyhappylove.json) | Box + | Box
[`surf_sunnyhappylove_css`](native/surf_sunnyhappylove_css.json) | Box + | Box
[`surf_sup`](native/surf_sup.json) | Reshaped + | Reshaped
[`surf_syria`](native/surf_syria.json) | Reshaped + | Reshaped
[`surf_syria_css`](native/surf_syria_css.json) | Reshaped + | Reshaped
[`surf_tensile`](native/surf_tensile.json) | Reshaped + | Reshaped
[`surf_tensile_njv`](native/surf_tensile_njv.json) | Reshaped + | Reshaped
[`surf_the_gloaming`](native/surf_the_gloaming.json) | Box + | Box
[`surf_tiltberg`](native/surf_tiltberg.json) | Reshaped + | Reshaped
[`surf_tranquil`](native/surf_tranquil.json) | Reshaped + | Reshaped
[`surf_tuscany`](native/surf_tuscany.json) | Reshaped + | Reshaped
[`surf_tuscany_css`](native/surf_tuscany_css.json) | Reshaped + | Reshaped
[`surf_twilight`](native/surf_twilight.json) | Reshaped + | Reshaped
[`surf_twilight_njv`](native/surf_twilight_njv.json) | Reshaped + | Reshaped
[`surf_verge`](native/surf_verge.json) | Reshaped + | Reshaped
[`surf_verge_css`](native/surf_verge_css.json) | Reshaped + | Reshaped
[`surf_wank`](native/surf_wank.json) | Box + | Box
[`surf_waterworks`](native/surf_waterworks.json) | Reshaped + | Reshaped
[`surf_waterworks_css`](native/surf_waterworks_css.json) | Reshaped + | Reshaped
[`surf_whatever`](native/surf_whatever.json) | Reshaped + | Reshaped
[`surf_whatever_css`](native/surf_whatever_css.json) | Reshaped + | Reshaped
[`surf_whiteout`](native/surf_whiteout.json) | Reshaped | Reshaped
[`surf_windrunner`](native/surf_windrunner.json) | Box + | Box
[`surf_zae`](native/surf_zae.json) | Box + | Box
[`surf_zealand`](native/surf_zealand.json) | Reshaped + | Box
[`surf_zealand_css`](native/surf_zealand_css.json) | Reshaped + | Box
[`surf_zenith`](native/surf_zenith.json) | Reshaped + | Reshaped
[`surf_zenith_css`](native/surf_zenith_css.json) | Reshaped + | Reshaped
[`surf_zor`](native/surf_zor.json) | — | Reshaped
[`surf_zor_css`](native/surf_zor_css.json) | — | Reshaped

#### Surf · Tier 3 (223)

Map · Native JSON | Shavit-Surf-Timer | bhoptimer
---|---|---
[`surf_1day`](native/surf_1day.json) | Reshaped + | Reshaped
[`surf_abstinens`](native/surf_abstinens.json) | Reshaped + | Reshaped
[`surf_abstinens_css`](native/surf_abstinens_css.json) | Reshaped + | Reshaped
[`surf_aeron`](native/surf_aeron.json) | Reshaped + | Reshaped
[`surf_aeron_css`](native/surf_aeron_css.json) | Reshaped + | Reshaped
[`surf_amnytas`](native/surf_amnytas.json) | — | Reshaped
[`surf_anomaly`](native/surf_anomaly.json) | Reshaped + | Reshaped
[`surf_aspect`](native/surf_aspect.json) | Box + | Box
[`surf_be_gentle`](native/surf_be_gentle.json) | Box + | Box
[`surf_ben10`](native/surf_ben10.json) | Reshaped + | —
[`surf_ben10_css`](native/surf_ben10_css.json) | Reshaped + | —
[`surf_beverages`](native/surf_beverages.json) | Reshaped + | Reshaped
[`surf_bikini_bottom`](native/surf_bikini_bottom.json) | Reshaped + | Reshaped
[`surf_bikini_bottom_css`](native/surf_bikini_bottom_css.json) | Reshaped + | Reshaped
[`surf_boogie_woogie`](native/surf_boogie_woogie.json) | Reshaped + | Reshaped
[`surf_boomer`](native/surf_boomer.json) | Reshaped + | Reshaped
[`surf_borderlands_h`](native/surf_borderlands_h.json) | Box + | Box
[`surf_bossfight`](native/surf_bossfight.json) | Reshaped + | Reshaped
[`surf_bossfight_css`](native/surf_bossfight_css.json) | Reshaped + | Reshaped
[`surf_bumpybusride`](native/surf_bumpybusride.json) | Box + | Box
[`surf_calamity`](native/surf_calamity.json) | Box + | Box
[`surf_calamity_njv`](native/surf_calamity_njv.json) | Box + | Box
[`surf_carbon`](native/surf_carbon.json) | Reshaped + | Reshaped
[`surf_carbon_css`](native/surf_carbon_css.json) | Reshaped + | Reshaped
[`surf_cartoon`](native/surf_cartoon.json) | Reshaped + | Reshaped
[`surf_cartoon_css`](native/surf_cartoon_css.json) | Reshaped + | Reshaped
[`surf_cavemissile`](native/surf_cavemissile.json) | Reshaped + | Reshaped
[`surf_cavemissile_fix`](native/surf_cavemissile_fix.json) | Reshaped + | Reshaped
[`surf_centipedes`](native/surf_centipedes.json) | Reshaped + | Reshaped
[`surf_christmas`](native/surf_christmas.json) | Reshaped + | Reshaped
[`surf_christmas2_css`](native/surf_christmas2_css.json) | Reshaped + | Reshaped
[`surf_christmas3_css`](native/surf_christmas3_css.json) | Box + | Box
[`surf_christmas_css`](native/surf_christmas_css.json) | Reshaped + | Reshaped
[`surf_colony`](native/surf_colony.json) | Box + | Box
[`surf_compulsive`](native/surf_compulsive.json) | Reshaped + | Reshaped
[`surf_compulsive_njv`](native/surf_compulsive_njv.json) | Reshaped + | Reshaped
[`surf_cosmo`](native/surf_cosmo.json) | Reshaped + | Box
[`surf_cosmo_css`](native/surf_cosmo_css.json) | Reshaped + | Box
[`surf_cubic`](native/surf_cubic.json) | Box + | Box
[`surf_cubic_ksf`](native/surf_cubic_ksf.json) | Box + | Box
[`surf_cyanide`](native/surf_cyanide.json) | — | Box
[`surf_cyka`](native/surf_cyka.json) | Reshaped + | Reshaped
[`surf_cyka_ksf`](native/surf_cyka_ksf.json) | Reshaped + | Reshaped
[`surf_depths`](native/surf_depths.json) | Reshaped + | Reshaped
[`surf_depths_css`](native/surf_depths_css.json) | Reshaped + | Reshaped
[`surf_deteriorate_css`](native/surf_deteriorate_css.json) | Reshaped + | Reshaped
[`surf_dhyana`](native/surf_dhyana.json) | Box + | Box
[`surf_dhyana_css`](native/surf_dhyana_css.json) | Box + | Box
[`surf_diverge`](native/surf_diverge.json) | — | Reshaped
[`surf_diverge_css`](native/surf_diverge_css.json) | — | Reshaped
[`surf_dynasty`](native/surf_dynasty.json) | Reshaped + | Reshaped
[`surf_dynasty_css`](native/surf_dynasty_css.json) | Reshaped + | Reshaped
[`surf_ecosystem`](native/surf_ecosystem.json) | Reshaped + | Reshaped
[`surf_ecosystem_css`](native/surf_ecosystem_css.json) | Reshaped + | Reshaped
[`surf_ember`](native/surf_ember.json) | Reshaped + | Reshaped
[`surf_ember_css`](native/surf_ember_css.json) | Reshaped + | Reshaped
[`surf_eunoia_css`](native/surf_eunoia_css.json) | Reshaped + | Reshaped
[`surf_executioner`](native/surf_executioner.json) | — | Reshaped
[`surf_executioner_css`](native/surf_executioner_css.json) | — | Reshaped
[`surf_exxak`](native/surf_exxak.json) | Box + | Box
[`surf_exxak_css`](native/surf_exxak_css.json) | Box + | Box
[`surf_ezclap`](native/surf_ezclap.json) | — | Reshaped
[`surf_ezclap_css`](native/surf_ezclap_css.json) | — | Reshaped
[`surf_fantasy`](native/surf_fantasy.json) | Reshaped + | Reshaped
[`surf_fantasy_css`](native/surf_fantasy_css.json) | Reshaped + | Reshaped
[`surf_fast`](native/surf_fast.json) | — | Box
[`surf_fast_css`](native/surf_fast_css.json) | Box + | Box
[`surf_fiellu`](native/surf_fiellu.json) | Reshaped + | Reshaped
[`surf_fiellu_ksf`](native/surf_fiellu_ksf.json) | Reshaped + | Reshaped
[`surf_frequency`](native/surf_frequency.json) | Reshaped + | Reshaped
[`surf_frequency_njv`](native/surf_frequency_njv.json) | Reshaped + | Reshaped
[`surf_frey2_ksf`](native/surf_frey2_ksf.json) | Box + | Box
[`surf_friday`](native/surf_friday.json) | Box + | Box
[`surf_friday_css`](native/surf_friday_css.json) | Box + | Box
[`surf_fruits_css`](native/surf_fruits_css.json) | Reshaped + | Reshaped
[`surf_frus`](native/surf_frus.json) | Reshaped + | Reshaped
[`surf_frus_njv`](native/surf_frus_njv.json) | Reshaped + | Reshaped
[`surf_greek`](native/surf_greek.json) | Reshaped + | Reshaped
[`surf_happyhands2`](native/surf_happyhands2.json) | Reshaped + | Reshaped
[`surf_happyhands2_css`](native/surf_happyhands2_css.json) | Reshaped + | Reshaped
[`surf_happyhands3`](native/surf_happyhands3.json) | Reshaped + | Reshaped
[`surf_happyhands3_css`](native/surf_happyhands3_css.json) | Reshaped + | Reshaped
[`surf_happyhands4_css`](native/surf_happyhands4_css.json) | Reshaped + | Reshaped
[`surf_happyhands5`](native/surf_happyhands5.json) | — | Reshaped
[`surf_happyhands5_css`](native/surf_happyhands5_css.json) | — | Reshaped
[`surf_healthy`](native/surf_healthy.json) | Reshaped + | Reshaped
[`surf_healthy_css`](native/surf_healthy_css.json) | Reshaped + | Reshaped
[`surf_hellenic`](native/surf_hellenic.json) | Box + | Box
[`surf_hellenic_css`](native/surf_hellenic_css.json) | Box + | Box
[`surf_hob`](native/surf_hob.json) | Reshaped + | Reshaped
[`surf_hob_css`](native/surf_hob_css.json) | Reshaped + | Reshaped
[`surf_honour`](native/surf_honour.json) | Reshaped + | Reshaped
[`surf_honour_css`](native/surf_honour_css.json) | Reshaped + | Reshaped
[`surf_industries`](native/surf_industries.json) | Box + | Box
[`surf_inspire`](native/surf_inspire.json) | Reshaped + | Reshaped
[`surf_kaaba_css`](native/surf_kaaba_css.json) | Box + | Box
[`surf_kitsune2`](native/surf_kitsune2.json) | Reshaped + | Reshaped
[`surf_kitsune2_css`](native/surf_kitsune2_css.json) | Reshaped + | Reshaped
[`surf_krow10`](native/surf_krow10.json) | Reshaped + | Reshaped
[`surf_krow10_css`](native/surf_krow10_css.json) | Reshaped + | Reshaped
[`surf_kvas`](native/surf_kvas.json) | Reshaped + | Reshaped
[`surf_leesriize`](native/surf_leesriize.json) | Reshaped + | Reshaped
[`surf_leesriize_ksf`](native/surf_leesriize_ksf.json) | Reshaped + | Reshaped
[`surf_life_of_cow_css`](native/surf_life_of_cow_css.json) | Reshaped + | Reshaped
[`surf_lore`](native/surf_lore.json) | Reshaped + | Reshaped
[`surf_lost`](native/surf_lost.json) | — | Reshaped
[`surf_lost2`](native/surf_lost2.json) | — | Reshaped
[`surf_lost2_css`](native/surf_lost2_css.json) | — | Reshaped
[`surf_lost_css`](native/surf_lost_css.json) | — | Reshaped
[`surf_low_production`](native/surf_low_production.json) | Box + | Box
[`surf_low_production_css`](native/surf_low_production_css.json) | Box + | Box
[`surf_meme`](native/surf_meme.json) | Reshaped + | Reshaped
[`surf_mesa_aether`](native/surf_mesa_aether.json) | Box + | Box
[`surf_mesa_aether_css`](native/surf_mesa_aether_css.json) | Box + | Box
[`surf_methadone`](native/surf_methadone.json) | Reshaped + | Reshaped
[`surf_midsommar`](native/surf_midsommar.json) | Box + | Box
[`surf_milkyway`](native/surf_milkyway.json) | Reshaped + | Reshaped
[`surf_milkyway_css`](native/surf_milkyway_css.json) | Reshaped + | Reshaped
[`surf_minigolf`](native/surf_minigolf.json) | Reshaped + | Reshaped
[`surf_minigolf_ksf`](native/surf_minigolf_ksf.json) | Reshaped + | Reshaped
[`surf_monolith`](native/surf_monolith.json) | Reshaped + | —
[`surf_monolith_css`](native/surf_monolith_css.json) | Reshaped + | —
[`surf_mushroom_ksf`](native/surf_mushroom_ksf.json) | Reshaped + | Reshaped
[`surf_not_quite_goliath`](native/surf_not_quite_goliath.json) | Reshaped + | Reshaped
[`surf_not_quite_goliath_css`](native/surf_not_quite_goliath_css.json) | Reshaped + | Reshaped
[`surf_not_so_generated`](native/surf_not_so_generated.json) | — | Reshaped
[`surf_not_so_generated_css`](native/surf_not_so_generated_css.json) | — | Reshaped
[`surf_ny_advance`](native/surf_ny_advance.json) | Reshaped + | Reshaped
[`surf_ny_advance_css`](native/surf_ny_advance_css.json) | Reshaped + | Reshaped
[`surf_oasis`](native/surf_oasis.json) | Box + | Box
[`surf_oasis_css`](native/surf_oasis_css.json) | Box + | Box
[`surf_ofrenda`](native/surf_ofrenda.json) | — | Box
[`surf_ofrenda_css`](native/surf_ofrenda_css.json) | — | Box
[`surf_ofsfice`](native/surf_ofsfice.json) | Reshaped + | Reshaped
[`surf_olympics`](native/surf_olympics.json) | Reshaped + | Reshaped
[`surf_olympics_css`](native/surf_olympics_css.json) | Reshaped + | Reshaped
[`surf_omnibus`](native/surf_omnibus.json) | Reshaped + | Reshaped
[`surf_oompa_loompa`](native/surf_oompa_loompa.json) | Reshaped + | Box
[`surf_oompa_loompa_css`](native/surf_oompa_loompa_css.json) | Reshaped + | Box
[`surf_outside`](native/surf_outside.json) | Reshaped + | Reshaped
[`surf_pagoda`](native/surf_pagoda.json) | — | Box
[`surf_pagoda_css`](native/surf_pagoda_css.json) | — | Box
[`surf_pandora_css`](native/surf_pandora_css.json) | Reshaped + | Box
[`surf_parc_colore`](native/surf_parc_colore.json) | Reshaped + | Reshaped
[`surf_parc_colore_css`](native/surf_parc_colore_css.json) | Reshaped + | Reshaped
[`surf_phantasia`](native/surf_phantasia.json) | Reshaped + | Reshaped
[`surf_phantasia_css`](native/surf_phantasia_css.json) | Reshaped + | Reshaped
[`surf_prevail`](native/surf_prevail.json) | Box + | Box
[`surf_prevail_css`](native/surf_prevail_css.json) | Box + | Box
[`surf_psychedelia`](native/surf_psychedelia.json) | — | Reshaped
[`surf_psychedelia_css`](native/surf_psychedelia_css.json) | — | Reshaped
[`surf_queen_of_the_ween`](native/surf_queen_of_the_ween.json) | Reshaped + | Reshaped
[`surf_rise_css`](native/surf_rise_css.json) | — | Reshaped
[`surf_roman`](native/surf_roman.json) | Box + | Box
[`surf_roman_v2`](native/surf_roman_v2.json) | Box + | Box
[`surf_sandbrick`](native/surf_sandbrick.json) | Reshaped + | Reshaped
[`surf_sandbrick_css`](native/surf_sandbrick_css.json) | Reshaped + | Reshaped
[`surf_sandstorm2`](native/surf_sandstorm2.json) | Reshaped + | Reshaped
[`surf_sandstorm2_css`](native/surf_sandstorm2_css.json) | Reshaped + | Reshaped
[`surf_sanguine`](native/surf_sanguine.json) | Reshaped + | Reshaped
[`surf_sanguine_css`](native/surf_sanguine_css.json) | Reshaped + | Reshaped
[`surf_scarlet_ksf`](native/surf_scarlet_ksf.json) | Box + | Box
[`surf_sci_fi`](native/surf_sci_fi.json) | Reshaped + | Reshaped
[`surf_sci_fi_css`](native/surf_sci_fi_css.json) | Reshaped + | Reshaped
[`surf_scientist`](native/surf_scientist.json) | — | Reshaped
[`surf_seaside`](native/surf_seaside.json) | Reshaped + | Reshaped
[`surf_sequoia`](native/surf_sequoia.json) | Reshaped + | Reshaped
[`surf_serenity_css`](native/surf_serenity_css.json) | Reshaped + | Reshaped
[`surf_shady`](native/surf_shady.json) | Box + | Box
[`surf_simpsons2`](native/surf_simpsons2.json) | — | Reshaped
[`surf_simpsons2_css`](native/surf_simpsons2_css.json) | — | Reshaped
[`surf_sinner_ksf`](native/surf_sinner_ksf.json) | Reshaped + | Reshaped
[`surf_sinsane_ez`](native/surf_sinsane_ez.json) | Reshaped + | Reshaped
[`surf_sirius`](native/surf_sirius.json) | Reshaped + | Reshaped
[`surf_sketchy`](native/surf_sketchy.json) | Reshaped + | Reshaped
[`surf_sky_ages`](native/surf_sky_ages.json) | Reshaped + | Reshaped
[`surf_sky_ages_css`](native/surf_sky_ages_css.json) | Reshaped + | Reshaped
[`surf_slobs`](native/surf_slobs.json) | Box + | Box
[`surf_slobs_css`](native/surf_slobs_css.json) | Box + | Box
[`surf_smaragd`](native/surf_smaragd.json) | Reshaped + | Reshaped
[`surf_smaragd_fix`](native/surf_smaragd_fix.json) | Reshaped + | Reshaped
[`surf_squirrelsonvacation`](native/surf_squirrelsonvacation.json) | — | Reshaped
[`surf_stonework2`](native/surf_stonework2.json) | Box + | Box
[`surf_stonework2_css`](native/surf_stonework2_css.json) | Box + | Box
[`surf_subway`](native/surf_subway.json) | Reshaped + | Box
[`surf_subway_css`](native/surf_subway_css.json) | Reshaped + | Box
[`surf_swagtoast`](native/surf_swagtoast.json) | Reshaped + | Reshaped
[`surf_swagtoast_css`](native/surf_swagtoast_css.json) | Reshaped + | Reshaped
[`surf_tempest`](native/surf_tempest.json) | Box + | Box
[`surf_the_internet`](native/surf_the_internet.json) | Reshaped + | Reshaped
[`surf_threnody`](native/surf_threnody.json) | Box + | Box
[`surf_threnody_css`](native/surf_threnody_css.json) | Box + | Box
[`surf_tron`](native/surf_tron.json) | Reshaped + | Reshaped
[`surf_tron_njv`](native/surf_tron_njv.json) | Reshaped + | Reshaped
[`surf_tropic`](native/surf_tropic.json) | Reshaped + | Reshaped
[`surf_tropic_ksf`](native/surf_tropic_ksf.json) | Reshaped + | Reshaped
[`surf_undergrowth`](native/surf_undergrowth.json) | Reshaped + | Reshaped
[`surf_unraveled`](native/surf_unraveled.json) | Box + | Box
[`surf_vale2`](native/surf_vale2.json) | Reshaped + | Reshaped
[`surf_vale2_css`](native/surf_vale2_css.json) | Reshaped + | Reshaped
[`surf_vantica`](native/surf_vantica.json) | Reshaped + | Reshaped
[`surf_vantica_css`](native/surf_vantica_css.json) | Reshaped + | Reshaped
[`surf_vegetables`](native/surf_vegetables.json) | Reshaped + | Reshaped
[`surf_vegetables_css`](native/surf_vegetables_css.json) | Reshaped + | Reshaped
[`surf_vgaport`](native/surf_vgaport.json) | Reshaped + | Reshaped
[`surf_voteforthisone`](native/surf_voteforthisone.json) | — | Reshaped
[`surf_voteforthisone_css`](native/surf_voteforthisone_css.json) | — | Reshaped
[`surf_wasteland`](native/surf_wasteland.json) | Reshaped + | Reshaped
[`surf_wasteland2`](native/surf_wasteland2.json) | Reshaped + | Reshaped
[`surf_wasteland2_css`](native/surf_wasteland2_css.json) | Reshaped + | Reshaped
[`surf_wasteland_css`](native/surf_wasteland_css.json) | Reshaped + | Reshaped
[`surf_whoknows`](native/surf_whoknows.json) | Reshaped + | Reshaped
[`surf_whoknows_ksf`](native/surf_whoknows_ksf.json) | Reshaped + | Reshaped
[`surf_wizard`](native/surf_wizard.json) | Box + | Box
[`surf_wizard_css`](native/surf_wizard_css.json) | Box + | Box
[`surf_yellow_css`](native/surf_yellow_css.json) | Reshaped + | Box
[`surf_zeitgeist`](native/surf_zeitgeist.json) | Reshaped + | Reshaped
[`surf_zeitgeist_css`](native/surf_zeitgeist_css.json) | Reshaped + | Reshaped
[`surf_zen_ez`](native/surf_zen_ez.json) | Reshaped + | Reshaped
[`surf_zion`](native/surf_zion.json) | Box + | Box
[`surf_zion_css`](native/surf_zion_css.json) | Box + | Box
[`surf_zoomboys`](native/surf_zoomboys.json) | Reshaped + | Reshaped
[`surf_zoomboys_css`](native/surf_zoomboys_css.json) | Reshaped + | Reshaped

#### Surf · Tier 4 (201)

Map · Native JSON | Shavit-Surf-Timer | bhoptimer
---|---|---
[`surf_25_lighters`](native/surf_25_lighters.json) | — | Reshaped
[`surf_25_lighters_css`](native/surf_25_lighters_css.json) | — | Reshaped
[`surf_4dimensional`](native/surf_4dimensional.json) | Reshaped + | Box
[`surf_4dimensional_css`](native/surf_4dimensional_css.json) | Reshaped + | Box
[`surf_adrift`](native/surf_adrift.json) | Reshaped + | Reshaped
[`surf_adrift_fix`](native/surf_adrift_fix.json) | Reshaped + | Reshaped
[`surf_alend`](native/surf_alend.json) | Reshaped + | Reshaped
[`surf_alend_css`](native/surf_alend_css.json) | Reshaped + | Reshaped
[`surf_ambient`](native/surf_ambient.json) | Reshaped + | Reshaped
[`surf_ambient_njv`](native/surf_ambient_njv.json) | Reshaped + | Reshaped
[`surf_angst_css`](native/surf_angst_css.json) | Reshaped + | Reshaped
[`surf_apollonian_css`](native/surf_apollonian_css.json) | Box + | Box
[`surf_artifex`](native/surf_artifex.json) | Reshaped + | Reshaped
[`surf_auroria2`](native/surf_auroria2.json) | Reshaped + | Reshaped
[`surf_auroria2_css`](native/surf_auroria2_css.json) | Reshaped + | Reshaped
[`surf_aux`](native/surf_aux.json) | Box + | Box
[`surf_axil`](native/surf_axil.json) | Box + | Box
[`surf_axiom`](native/surf_axiom.json) | Reshaped + | Reshaped
[`surf_axiom_css`](native/surf_axiom_css.json) | Reshaped + | Reshaped
[`surf_barbies_malibu_adventure_css`](native/surf_barbies_malibu_adventure_css.json) | Reshaped + | —
[`surf_beginner_hell_css`](native/surf_beginner_hell_css.json) | Box + | Box
[`surf_beyer2`](native/surf_beyer2.json) | Reshaped + | Reshaped
[`surf_blackside`](native/surf_blackside.json) | Reshaped + | Reshaped
[`surf_blackside_css`](native/surf_blackside_css.json) | Reshaped + | Reshaped
[`surf_brodderlands`](native/surf_brodderlands.json) | Box + | Box
[`surf_brodderlands_css`](native/surf_brodderlands_css.json) | Box + | Box
[`surf_bubblegum`](native/surf_bubblegum.json) | Reshaped + | Reshaped
[`surf_calibration`](native/surf_calibration.json) | Reshaped + | Reshaped
[`surf_calibration_css`](native/surf_calibration_css.json) | Reshaped + | Reshaped
[`surf_cannonball`](native/surf_cannonball.json) | Reshaped + | Reshaped
[`surf_cannonball_css`](native/surf_cannonball_css.json) | Reshaped + | Reshaped
[`surf_catalyst2`](native/surf_catalyst2.json) | Reshaped + | Reshaped
[`surf_catalyst2_css`](native/surf_catalyst2_css.json) | Reshaped + | Reshaped
[`surf_cement`](native/surf_cement.json) | Reshaped + | Reshaped
[`surf_cement_css`](native/surf_cement_css.json) | Reshaped + | Reshaped
[`surf_chasm`](native/surf_chasm.json) | Reshaped + | Reshaped
[`surf_chasm_css`](native/surf_chasm_css.json) | Reshaped + | Reshaped
[`surf_chateau`](native/surf_chateau.json) | Box + | Box
[`surf_chateau_fix`](native/surf_chateau_fix.json) | Box + | Box
[`surf_christmas2`](native/surf_christmas2.json) | Reshaped + | Reshaped
[`surf_christmas3`](native/surf_christmas3.json) | Box + | Box
[`surf_commune_too_beta5`](native/surf_commune_too_beta5.json) | Reshaped + | Reshaped
[`surf_commune_too_beta5_css`](native/surf_commune_too_beta5_css.json) | Reshaped + | Reshaped
[`surf_concretejungle`](native/surf_concretejungle.json) | Reshaped + | Reshaped
[`surf_concretejungle_fix`](native/surf_concretejungle_fix.json) | Reshaped + | Reshaped
[`surf_cozy`](native/surf_cozy.json) | Reshaped + | Reshaped
[`surf_cozy_css`](native/surf_cozy_css.json) | Reshaped + | Reshaped
[`surf_curious`](native/surf_curious.json) | Reshaped + | Reshaped
[`surf_curious_css`](native/surf_curious_css.json) | Reshaped + | Reshaped
[`surf_desolate`](native/surf_desolate.json) | Reshaped + | Reshaped
[`surf_desolate_css`](native/surf_desolate_css.json) | Reshaped + | Reshaped
[`surf_despair`](native/surf_despair.json) | Box + | Box
[`surf_deteriorate`](native/surf_deteriorate.json) | Reshaped + | Reshaped
[`surf_dragonfall`](native/surf_dragonfall.json) | Reshaped + | Reshaped
[`surf_efficacy`](native/surf_efficacy.json) | — | Reshaped
[`surf_efficacy_css`](native/surf_efficacy_css.json) | — | Reshaped
[`surf_ember2`](native/surf_ember2.json) | Box + | Box
[`surf_ember2_css`](native/surf_ember2_css.json) | Box + | Box
[`surf_emerald`](native/surf_emerald.json) | Reshaped + | Reshaped
[`surf_epithet`](native/surf_epithet.json) | Reshaped + | Reshaped
[`surf_epithet_css`](native/surf_epithet_css.json) | Reshaped + | Reshaped
[`surf_eryr`](native/surf_eryr.json) | — | Reshaped
[`surf_eryr_css`](native/surf_eryr_css.json) | — | Reshaped
[`surf_eunoia`](native/surf_eunoia.json) | Reshaped + | Reshaped
[`surf_excess`](native/surf_excess.json) | Reshaped + | —
[`surf_excess_css`](native/surf_excess_css.json) | Reshaped + | —
[`surf_fabas`](native/surf_fabas.json) | Box + | Box
[`surf_facility`](native/surf_facility.json) | Reshaped + | Reshaped
[`surf_facility_css`](native/surf_facility_css.json) | Reshaped + | Reshaped
[`surf_firedancer`](native/surf_firedancer.json) | Reshaped + | Reshaped
[`surf_fortress`](native/surf_fortress.json) | — | Reshaped
[`surf_fortress_ksf`](native/surf_fortress_ksf.json) | — | Reshaped
[`surf_fuckyall`](native/surf_fuckyall.json) | Reshaped + | Reshaped
[`surf_fuckyall_css`](native/surf_fuckyall_css.json) | Reshaped + | Reshaped
[`surf_gekar`](native/surf_gekar.json) | Reshaped + | Reshaped
[`surf_gekar_css`](native/surf_gekar_css.json) | Reshaped + | Reshaped
[`surf_happyhands4`](native/surf_happyhands4.json) | Reshaped + | Reshaped
[`surf_hektik_css`](native/surf_hektik_css.json) | Reshaped + | Reshaped
[`surf_heliosphere`](native/surf_heliosphere.json) | Box + | Box
[`surf_hope`](native/surf_hope.json) | — | Reshaped
[`surf_hope_css`](native/surf_hope_css.json) | — | Reshaped
[`surf_hydroponics`](native/surf_hydroponics.json) | Reshaped + | Reshaped
[`surf_illumination`](native/surf_illumination.json) | Reshaped + | Reshaped
[`surf_illumination2`](native/surf_illumination2.json) | Reshaped + | Reshaped
[`surf_illumination2_css`](native/surf_illumination2_css.json) | Reshaped + | Reshaped
[`surf_illumination_css`](native/surf_illumination_css.json) | Reshaped + | Reshaped
[`surf_imaginarium`](native/surf_imaginarium.json) | Reshaped + | Reshaped
[`surf_imaginarium_css`](native/surf_imaginarium_css.json) | Reshaped + | Reshaped
[`surf_kaaba`](native/surf_kaaba.json) | Box + | Box
[`surf_koa`](native/surf_koa.json) | Reshaped + | Reshaped
[`surf_koa_css`](native/surf_koa_css.json) | Reshaped + | Reshaped
[`surf_lab`](native/surf_lab.json) | Box + | Box
[`surf_lax`](native/surf_lax.json) | Reshaped + | Reshaped
[`surf_lax_css`](native/surf_lax_css.json) | Reshaped + | Reshaped
[`surf_life_of_cow`](native/surf_life_of_cow.json) | Reshaped + | Reshaped
[`surf_limbo`](native/surf_limbo.json) | Reshaped + | Reshaped
[`surf_limbo_css`](native/surf_limbo_css.json) | Reshaped + | Reshaped
[`surf_loweffort`](native/surf_loweffort.json) | Reshaped + | Reshaped
[`surf_loweffort_css`](native/surf_loweffort_css.json) | Reshaped + | Reshaped
[`surf_lt_unicorn`](native/surf_lt_unicorn.json) | Reshaped + | Reshaped
[`surf_lt_unicorn_css`](native/surf_lt_unicorn_css.json) | Reshaped + | Reshaped
[`surf_masonry`](native/surf_masonry.json) | Reshaped + | Reshaped
[`surf_medley`](native/surf_medley.json) | — | Reshaped
[`surf_medley_fix`](native/surf_medley_fix.json) | — | Reshaped
[`surf_memories`](native/surf_memories.json) | Box + | Box
[`surf_memories_css`](native/surf_memories_css.json) | Box + | Box
[`surf_metalpipes`](native/surf_metalpipes.json) | Reshaped + | Reshaped
[`surf_metalpipes_css`](native/surf_metalpipes_css.json) | Reshaped + | Reshaped
[`surf_midnight`](native/surf_midnight.json) | Box + | Box
[`surf_midnight_css`](native/surf_midnight_css.json) | Reshaped + | Reshaped
[`surf_misc`](native/surf_misc.json) | Reshaped + | Reshaped
[`surf_monotony`](native/surf_monotony.json) | Reshaped + | Reshaped
[`surf_monotony_ksf`](native/surf_monotony_ksf.json) | Reshaped + | Reshaped
[`surf_mudkip`](native/surf_mudkip.json) | — | Reshaped
[`surf_mudkip_css`](native/surf_mudkip_css.json) | — | Reshaped
[`surf_muerto`](native/surf_muerto.json) | — | Reshaped
[`surf_neoplasma`](native/surf_neoplasma.json) | Reshaped + | Reshaped
[`surf_neoplasma_ksf`](native/surf_neoplasma_ksf.json) | Reshaped + | Reshaped
[`surf_neoteric_retexture`](native/surf_neoteric_retexture.json) | Reshaped + | Reshaped
[`surf_nightingale`](native/surf_nightingale.json) | Box + | Box
[`surf_not_so_quick`](native/surf_not_so_quick.json) | Reshaped + | Reshaped
[`surf_not_so_quick_css`](native/surf_not_so_quick_css.json) | Reshaped + | Reshaped
[`surf_outra`](native/surf_outra.json) | Reshaped + | Reshaped
[`surf_overgrowth`](native/surf_overgrowth.json) | Reshaped + | Reshaped
[`surf_overgrowth2`](native/surf_overgrowth2.json) | Reshaped + | Reshaped
[`surf_overgrowth2_css`](native/surf_overgrowth2_css.json) | Reshaped + | Reshaped
[`surf_overgrowth_css`](native/surf_overgrowth_css.json) | Reshaped + | Reshaped
[`surf_pancake`](native/surf_pancake.json) | Box + | Box
[`surf_paradigm`](native/surf_paradigm.json) | Reshaped + | Reshaped
[`surf_paradigm_css`](native/surf_paradigm_css.json) | Reshaped + | Reshaped
[`surf_polygon`](native/surf_polygon.json) | Reshaped + | Reshaped
[`surf_polygon_css`](native/surf_polygon_css.json) | Reshaped + | Reshaped
[`surf_pride`](native/surf_pride.json) | Reshaped + | Reshaped
[`surf_pride_css`](native/surf_pride_css.json) | Reshaped + | Reshaped
[`surf_proliferation`](native/surf_proliferation.json) | Box + | Box
[`surf_proliferation_css`](native/surf_proliferation_css.json) | Box + | Box
[`surf_pyzire`](native/surf_pyzire.json) | Reshaped + | Box
[`surf_pyzire_retexture`](native/surf_pyzire_retexture.json) | Reshaped + | Box
[`surf_quartus`](native/surf_quartus.json) | Reshaped + | Reshaped
[`surf_quartus_ksf`](native/surf_quartus_ksf.json) | Reshaped + | Reshaped
[`surf_quickie`](native/surf_quickie.json) | Reshaped + | Reshaped
[`surf_quickie_fix`](native/surf_quickie_fix.json) | Reshaped + | Reshaped
[`surf_radiant`](native/surf_radiant.json) | Reshaped + | Reshaped
[`surf_radiant_css`](native/surf_radiant_css.json) | Reshaped + | Reshaped
[`surf_resource`](native/surf_resource.json) | Reshaped + | Reshaped
[`surf_resource_css`](native/surf_resource_css.json) | Reshaped + | Reshaped
[`surf_rez2`](native/surf_rez2.json) | Reshaped + | Reshaped
[`surf_rez2_css`](native/surf_rez2_css.json) | Reshaped + | Reshaped
[`surf_rise`](native/surf_rise.json) | — | Reshaped
[`surf_rst`](native/surf_rst.json) | Reshaped + | Reshaped
[`surf_rst_css`](native/surf_rst_css.json) | Reshaped + | Reshaped
[`surf_rubiks_cube`](native/surf_rubiks_cube.json) | Reshaped + | Reshaped
[`surf_rubiks_cube_css`](native/surf_rubiks_cube_css.json) | Reshaped + | Reshaped
[`surf_runewords`](native/surf_runewords.json) | Reshaped + | Reshaped
[`surf_runewords2`](native/surf_runewords2.json) | Reshaped + | Reshaped
[`surf_runewords2_css`](native/surf_runewords2_css.json) | Reshaped + | Reshaped
[`surf_runewords2_lod`](native/surf_runewords2_lod.json) | — | Reshaped
[`surf_runewords2_lod_css`](native/surf_runewords2_lod_css.json) | — | Reshaped
[`surf_runewords_css`](native/surf_runewords_css.json) | Reshaped + | Reshaped
[`surf_sacrifice`](native/surf_sacrifice.json) | Reshaped + | Reshaped
[`surf_sacrifice_css`](native/surf_sacrifice_css.json) | Reshaped + | Reshaped
[`surf_santorini2`](native/surf_santorini2.json) | Reshaped + | Reshaped
[`surf_santorini2_css`](native/surf_santorini2_css.json) | Reshaped + | Reshaped
[`surf_serenity`](native/surf_serenity.json) | Reshaped + | Reshaped
[`surf_serenity2`](native/surf_serenity2.json) | — | Reshaped
[`surf_serenity2_css`](native/surf_serenity2_css.json) | — | Reshaped
[`surf_sippysip`](native/surf_sippysip.json) | Reshaped + | Box
[`surf_sippysip_css`](native/surf_sippysip_css.json) | Reshaped + | Box
[`surf_slate`](native/surf_slate.json) | — | Reshaped
[`surf_sleeper`](native/surf_sleeper.json) | Reshaped + | Reshaped
[`surf_sleeper_css`](native/surf_sleeper_css.json) | Reshaped + | Reshaped
[`surf_sluice2`](native/surf_sluice2.json) | Reshaped + | Reshaped
[`surf_sluice2_css`](native/surf_sluice2_css.json) | Reshaped + | Reshaped
[`surf_sluice_final`](native/surf_sluice_final.json) | Reshaped + | Reshaped
[`surf_stonework`](native/surf_stonework.json) | Reshaped + | Reshaped
[`surf_stonework_css`](native/surf_stonework_css.json) | Reshaped + | Reshaped
[`surf_sunday`](native/surf_sunday.json) | Box + | Box
[`surf_sunday_css`](native/surf_sunday_css.json) | Box + | Box
[`surf_synada`](native/surf_synada.json) | Box + | Box
[`surf_synada_css`](native/surf_synada_css.json) | Box + | Box
[`surf_tensor`](native/surf_tensor.json) | Reshaped + | Reshaped
[`surf_tensor_css`](native/surf_tensor_css.json) | Reshaped + | Reshaped
[`surf_tequila`](native/surf_tequila.json) | Reshaped + | Reshaped
[`surf_tequila_css`](native/surf_tequila_css.json) | Reshaped + | Reshaped
[`surf_theme_css`](native/surf_theme_css.json) | Reshaped + | Reshaped
[`surf_trapped2`](native/surf_trapped2.json) | Box + | Box
[`surf_trapped2_css`](native/surf_trapped2_css.json) | Box + | Box
[`surf_trihard`](native/surf_trihard.json) | — | Reshaped
[`surf_trihard_css`](native/surf_trihard_css.json) | — | Reshaped
[`surf_tundra`](native/surf_tundra.json) | — | Reshaped
[`surf_tundra_v2`](native/surf_tundra_v2.json) | — | Reshaped
[`surf_vestige`](native/surf_vestige.json) | Reshaped + | Reshaped
[`surf_vestige_fix`](native/surf_vestige_fix.json) | Reshaped + | Reshaped
[`surf_vitamin_e`](native/surf_vitamin_e.json) | Box + | Box
[`surf_volcanic`](native/surf_volcanic.json) | Reshaped + | Reshaped
[`surf_volcanic_css`](native/surf_volcanic_css.json) | Reshaped + | Reshaped
[`surf_whoknows2`](native/surf_whoknows2.json) | Reshaped + | Reshaped
[`surf_whoknows2_css`](native/surf_whoknows2_css.json) | Reshaped + | Reshaped
[`surf_whoknows3`](native/surf_whoknows3.json) | Reshaped + | Reshaped
[`surf_whoknows3_css`](native/surf_whoknows3_css.json) | Reshaped + | Reshaped
[`surf_yellow`](native/surf_yellow.json) | Reshaped + | Box

#### Surf · Tier 5 (122)

Map · Native JSON | Shavit-Surf-Timer | bhoptimer
---|---|---
[`surf_ab`](native/surf_ab.json) | Reshaped + | Reshaped
[`surf_ab_css`](native/surf_ab_css.json) | Reshaped + | Reshaped
[`surf_android_ksf`](native/surf_android_ksf.json) | Reshaped + | Reshaped
[`surf_angst`](native/surf_angst.json) | Reshaped + | Reshaped
[`surf_antimatter2`](native/surf_antimatter2.json) | Reshaped + | Reshaped
[`surf_antimatter2_css`](native/surf_antimatter2_css.json) | Reshaped + | Reshaped
[`surf_aphelion`](native/surf_aphelion.json) | Reshaped + | Reshaped
[`surf_aphelion_css`](native/surf_aphelion_css.json) | Reshaped + | Reshaped
[`surf_apollonian`](native/surf_apollonian.json) | Box + | Box
[`surf_assail`](native/surf_assail.json) | Reshaped + | Reshaped
[`surf_assail_css`](native/surf_assail_css.json) | Reshaped + | Reshaped
[`surf_autosave_fix`](native/surf_autosave_fix.json) | Reshaped + | Reshaped
[`surf_barbies_malibu_adventure`](native/surf_barbies_malibu_adventure.json) | Reshaped + | —
[`surf_beginner_hell`](native/surf_beginner_hell.json) | Box + | Box
[`surf_breach`](native/surf_breach.json) | Reshaped + | Reshaped
[`surf_breach_css`](native/surf_breach_css.json) | Reshaped + | Reshaped
[`surf_brutalist`](native/surf_brutalist.json) | Reshaped + | Reshaped
[`surf_cinnamon`](native/surf_cinnamon.json) | Reshaped + | Reshaped
[`surf_cinnamon_fix`](native/surf_cinnamon_fix.json) | Reshaped + | Reshaped
[`surf_clavius`](native/surf_clavius.json) | Reshaped + | Reshaped
[`surf_clavius_css`](native/surf_clavius_css.json) | Reshaped + | Reshaped
[`surf_conserve`](native/surf_conserve.json) | Reshaped + | Reshaped
[`surf_crucible`](native/surf_crucible.json) | Box + | Box
[`surf_crush`](native/surf_crush.json) | Reshaped + | Reshaped
[`surf_crush_css`](native/surf_crush_css.json) | Reshaped + | Reshaped
[`surf_damn`](native/surf_damn.json) | Reshaped + | Reshaped
[`surf_disneyland`](native/surf_disneyland.json) | Box + | Box
[`surf_disneyland_css`](native/surf_disneyland_css.json) | Box + | Box
[`surf_drift`](native/surf_drift.json) | — | Reshaped
[`surf_drift_css`](native/surf_drift_css.json) | — | Reshaped
[`surf_elysium`](native/surf_elysium.json) | Reshaped + | Reshaped
[`surf_elysium2`](native/surf_elysium2.json) | Reshaped + | Reshaped
[`surf_elysium2_css`](native/surf_elysium2_css.json) | Reshaped + | Reshaped
[`surf_elysium3`](native/surf_elysium3.json) | Reshaped + | Reshaped
[`surf_elysium3_css`](native/surf_elysium3_css.json) | Reshaped + | Reshaped
[`surf_elysium4`](native/surf_elysium4.json) | Reshaped + | Reshaped
[`surf_elysium4_css`](native/surf_elysium4_css.json) | Reshaped + | Reshaped
[`surf_elysium5_css`](native/surf_elysium5_css.json) | Reshaped + | Reshaped
[`surf_elysium_css`](native/surf_elysium_css.json) | Reshaped + | Reshaped
[`surf_enigma`](native/surf_enigma.json) | Reshaped + | Reshaped
[`surf_eon`](native/surf_eon.json) | — | Reshaped
[`surf_eon_fix`](native/surf_eon_fix.json) | — | Reshaped
[`surf_eryr2_fix`](native/surf_eryr2_fix.json) | Reshaped + | Reshaped
[`surf_excavation`](native/surf_excavation.json) | Reshaped + | Reshaped
[`surf_excavation_css`](native/surf_excavation_css.json) | Reshaped + | Reshaped
[`surf_forsaken`](native/surf_forsaken.json) | Reshaped + | Reshaped
[`surf_forsaken_css`](native/surf_forsaken_css.json) | Reshaped + | Reshaped
[`surf_gary_barlow`](native/surf_gary_barlow.json) | Reshaped + | Reshaped
[`surf_grid`](native/surf_grid.json) | Reshaped + | Reshaped
[`surf_grid_ksf`](native/surf_grid_ksf.json) | Reshaped + | Reshaped
[`surf_gurus_fix`](native/surf_gurus_fix.json) | Reshaped + | Reshaped
[`surf_hallow`](native/surf_hallow.json) | Reshaped + | Reshaped
[`surf_hedron`](native/surf_hedron.json) | Box + | Box
[`surf_hedron_css`](native/surf_hedron_css.json) | Box + | Box
[`surf_hektik`](native/surf_hektik.json) | Reshaped + | Reshaped
[`surf_helloworld`](native/surf_helloworld.json) | Box + | Box
[`surf_helloworld_css`](native/surf_helloworld_css.json) | Box + | Box
[`surf_highlands`](native/surf_highlands.json) | Reshaped + | Reshaped
[`surf_highlands_css`](native/surf_highlands_css.json) | Reshaped + | Reshaped
[`surf_insects`](native/surf_insects.json) | — | Reshaped
[`surf_insects_css`](native/surf_insects_css.json) | — | Reshaped
[`surf_interloper`](native/surf_interloper.json) | Reshaped + | Reshaped
[`surf_izded`](native/surf_izded.json) | Box + | Box
[`surf_kairo`](native/surf_kairo.json) | Reshaped + | Reshaped
[`surf_kairo_css`](native/surf_kairo_css.json) | Reshaped + | Reshaped
[`surf_kira`](native/surf_kira.json) | Reshaped + | Reshaped
[`surf_kraken`](native/surf_kraken.json) | Box + | Box
[`surf_legendary`](native/surf_legendary.json) | Reshaped + | Reshaped
[`surf_liminal`](native/surf_liminal.json) | Reshaped + | Reshaped
[`surf_liminal_css`](native/surf_liminal_css.json) | Reshaped + | Reshaped
[`surf_loentra`](native/surf_loentra.json) | Reshaped + | Reshaped
[`surf_loentra_css`](native/surf_loentra_css.json) | Reshaped + | Reshaped
[`surf_loweffort2`](native/surf_loweffort2.json) | Reshaped + | Reshaped
[`surf_loweffort2_css`](native/surf_loweffort2_css.json) | Reshaped + | Reshaped
[`surf_lowestbidder`](native/surf_lowestbidder.json) | Box + | Box
[`surf_lowestbidder_css`](native/surf_lowestbidder_css.json) | Box + | Box
[`surf_mdrn`](native/surf_mdrn.json) | Reshaped + | Reshaped
[`surf_mdrn_css`](native/surf_mdrn_css.json) | Reshaped + | Reshaped
[`surf_misc_css`](native/surf_misc_css.json) | Reshaped + | Reshaped
[`surf_monkeys2`](native/surf_monkeys2.json) | — | Reshaped
[`surf_monkeys2_css`](native/surf_monkeys2_css.json) | — | Reshaped
[`surf_muerto_css`](native/surf_muerto_css.json) | — | Reshaped
[`surf_neoteric`](native/surf_neoteric.json) | Reshaped + | Reshaped
[`surf_nesquik_css`](native/surf_nesquik_css.json) | — | Reshaped
[`surf_nightmare`](native/surf_nightmare.json) | Reshaped + | Reshaped
[`surf_nostromo_css`](native/surf_nostromo_css.json) | Reshaped + | Reshaped
[`surf_our`](native/surf_our.json) | — | Reshaped
[`surf_our_css`](native/surf_our_css.json) | — | Reshaped
[`surf_panta_rhei`](native/surf_panta_rhei.json) | Reshaped + | Reshaped
[`surf_panta_rhei_css`](native/surf_panta_rhei_css.json) | Reshaped + | Reshaped
[`surf_polytron`](native/surf_polytron.json) | Reshaped + | Reshaped
[`surf_polytron_css`](native/surf_polytron_css.json) | Reshaped + | Reshaped
[`surf_remeanian`](native/surf_remeanian.json) | Box + | Box
[`surf_salient`](native/surf_salient.json) | Reshaped + | Reshaped
[`surf_salient_css`](native/surf_salient_css.json) | Reshaped + | Reshaped
[`surf_secluded`](native/surf_secluded.json) | Reshaped + | Reshaped
[`surf_secluded_css`](native/surf_secluded_css.json) | Reshaped + | Reshaped
[`surf_selenka`](native/surf_selenka.json) | Reshaped + | Reshaped
[`surf_seraph`](native/surf_seraph.json) | Reshaped + | Reshaped
[`surf_seraph_css`](native/surf_seraph_css.json) | Reshaped + | Reshaped
[`surf_shoria`](native/surf_shoria.json) | Reshaped + | Reshaped
[`surf_shoria_css`](native/surf_shoria_css.json) | Reshaped + | Reshaped
[`surf_spacemonkeys`](native/surf_spacemonkeys.json) | — | Reshaped
[`surf_spacemonkeys_css`](native/surf_spacemonkeys_css.json) | — | Reshaped
[`surf_stonework3`](native/surf_stonework3.json) | Box + | Box
[`surf_stonework3_css`](native/surf_stonework3_css.json) | Box + | Box
[`surf_technical`](native/surf_technical.json) | Reshaped + | Reshaped
[`surf_technical_css`](native/surf_technical_css.json) | Reshaped + | Reshaped
[`surf_technique`](native/surf_technique.json) | Box + | Box
[`surf_technique_css`](native/surf_technique_css.json) | Box + | Box
[`surf_theme`](native/surf_theme.json) | Reshaped + | Reshaped
[`surf_timewarp`](native/surf_timewarp.json) | Reshaped + | Reshaped
[`surf_torrential`](native/surf_torrential.json) | Reshaped + | Reshaped
[`surf_torrential_css`](native/surf_torrential_css.json) | Reshaped + | Reshaped
[`surf_trapped`](native/surf_trapped.json) | Box + | Box
[`surf_trapped_css`](native/surf_trapped_css.json) | Box + | Box
[`surf_treefort`](native/surf_treefort.json) | Reshaped + | Reshaped
[`surf_treefort_css`](native/surf_treefort_css.json) | Reshaped + | Reshaped
[`surf_tronic`](native/surf_tronic.json) | Reshaped + | Reshaped
[`surf_tronic_njv`](native/surf_tronic_njv.json) | Reshaped + | Reshaped
[`surf_tycho`](native/surf_tycho.json) | Reshaped + | Reshaped
[`surf_tycho_fix`](native/surf_tycho_fix.json) | Reshaped + | Reshaped

#### Surf · Tier 6 (85)

Map · Native JSON | Shavit-Surf-Timer | bhoptimer
---|---|---
[`surf_666`](native/surf_666.json) | Reshaped + | Reshaped
[`surf_666_css`](native/surf_666_css.json) | Reshaped + | Reshaped
[`surf_amaro`](native/surf_amaro.json) | Reshaped + | Reshaped
[`surf_amaro_css`](native/surf_amaro_css.json) | Reshaped + | Reshaped
[`surf_atonement`](native/surf_atonement.json) | — | Reshaped
[`surf_atonement_css`](native/surf_atonement_css.json) | — | Reshaped
[`surf_autonomy`](native/surf_autonomy.json) | Reshaped + | Reshaped
[`surf_autonomy_css`](native/surf_autonomy_css.json) | Reshaped + | Reshaped
[`surf_autosave`](native/surf_autosave.json) | Reshaped + | Reshaped
[`surf_blink`](native/surf_blink.json) | Reshaped + | Reshaped
[`surf_bugs`](native/surf_bugs.json) | Box + | Box
[`surf_bugs_css`](native/surf_bugs_css.json) | Box + | Box
[`surf_chromatic`](native/surf_chromatic.json) | — | Reshaped
[`surf_chromatic_css`](native/surf_chromatic_css.json) | — | Reshaped
[`surf_chungus_fungus`](native/surf_chungus_fungus.json) | Reshaped + | Reshaped
[`surf_corrosion`](native/surf_corrosion.json) | Reshaped + | Reshaped
[`surf_crimson`](native/surf_crimson.json) | Reshaped + | Reshaped
[`surf_crimson_css`](native/surf_crimson_css.json) | Reshaped + | Reshaped
[`surf_crush2`](native/surf_crush2.json) | Reshaped + | Reshaped
[`surf_crush2_css`](native/surf_crush2_css.json) | Reshaped + | Reshaped
[`surf_diet_mountain_dew`](native/surf_diet_mountain_dew.json) | Box + | Box
[`surf_disaster_css`](native/surf_disaster_css.json) | Box + | Box
[`surf_earthmover_css`](native/surf_earthmover_css.json) | — | Reshaped
[`surf_edge_css`](native/surf_edge_css.json) | Reshaped + | Reshaped
[`surf_elysium5`](native/surf_elysium5.json) | Reshaped + | Reshaped
[`surf_embrace`](native/surf_embrace.json) | Reshaped + | Reshaped
[`surf_embrace_css`](native/surf_embrace_css.json) | Reshaped + | Reshaped
[`surf_epiphany`](native/surf_epiphany.json) | — | Reshaped
[`surf_epiphany_css`](native/surf_epiphany_css.json) | — | Reshaped
[`surf_eryr2`](native/surf_eryr2.json) | Reshaped + | Reshaped
[`surf_exile`](native/surf_exile.json) | Reshaped + | Reshaped
[`surf_feudal`](native/surf_feudal.json) | Reshaped + | Reshaped
[`surf_garden_h`](native/surf_garden_h.json) | Box + | Box
[`surf_garden_h_css`](native/surf_garden_h_css.json) | Box + | Box
[`surf_gloomy`](native/surf_gloomy.json) | Reshaped + | Reshaped
[`surf_gloomy_css`](native/surf_gloomy_css.json) | Reshaped + | Reshaped
[`surf_hades`](native/surf_hades.json) | Reshaped + | Reshaped
[`surf_hades_css`](native/surf_hades_css.json) | Reshaped + | Reshaped
[`surf_haze`](native/surf_haze.json) | Reshaped + | Reshaped
[`surf_innokia`](native/surf_innokia.json) | Box + | Box
[`surf_innokia_css`](native/surf_innokia_css.json) | Box + | Box
[`surf_insomnia`](native/surf_insomnia.json) | Reshaped + | Reshaped
[`surf_jitterbug`](native/surf_jitterbug.json) | Reshaped + | Reshaped
[`surf_jitterbug_css`](native/surf_jitterbug_css.json) | Reshaped + | Reshaped
[`surf_jumble`](native/surf_jumble.json) | — | Reshaped
[`surf_jumble_css`](native/surf_jumble_css.json) | — | Reshaped
[`surf_kartune`](native/surf_kartune.json) | Box + | Box
[`surf_kultur_css`](native/surf_kultur_css.json) | Reshaped + | Reshaped
[`surf_lt_omnific`](native/surf_lt_omnific.json) | Reshaped + | Reshaped
[`surf_lt_omnific_css`](native/surf_lt_omnific_css.json) | Reshaped + | Reshaped
[`surf_monkeys`](native/surf_monkeys.json) | — | Reshaped
[`surf_monkeys_css`](native/surf_monkeys_css.json) | — | Reshaped
[`surf_nesquik`](native/surf_nesquik.json) | — | Reshaped
[`surf_north`](native/surf_north.json) | Reshaped + | Reshaped
[`surf_north_css`](native/surf_north_css.json) | Reshaped + | Reshaped
[`surf_nostromo`](native/surf_nostromo.json) | Reshaped + | Reshaped
[`surf_perihelion`](native/surf_perihelion.json) | Reshaped + | Reshaped
[`surf_perihelion_css`](native/surf_perihelion_css.json) | Reshaped + | Reshaped
[`surf_quake`](native/surf_quake.json) | Reshaped + | —
[`surf_quake_css`](native/surf_quake_css.json) | Reshaped + | —
[`surf_replicant_css`](native/surf_replicant_css.json) | Reshaped + | Reshaped
[`surf_royal`](native/surf_royal.json) | Box + | Box
[`surf_royal_fix`](native/surf_royal_fix.json) | Box + | Box
[`surf_santorini3`](native/surf_santorini3.json) | Reshaped + | Reshaped
[`surf_santorini3_css`](native/surf_santorini3_css.json) | Reshaped + | Reshaped
[`surf_sidelines`](native/surf_sidelines.json) | Box + | Box
[`surf_sinister2_css`](native/surf_sinister2_css.json) | — | Box
[`surf_sinister_evil`](native/surf_sinister_evil.json) | Box + | Box
[`surf_sinsane`](native/surf_sinsane.json) | — | Reshaped
[`surf_sinsane_ksf`](native/surf_sinsane_ksf.json) | — | Reshaped
[`surf_solace`](native/surf_solace.json) | Reshaped + | Reshaped
[`surf_solace_css`](native/surf_solace_css.json) | Reshaped + | Reshaped
[`surf_stonework4`](native/surf_stonework4.json) | Reshaped + | Reshaped
[`surf_stonework4_css`](native/surf_stonework4_css.json) | Reshaped + | Reshaped
[`surf_thesteve`](native/surf_thesteve.json) | Reshaped + | Reshaped
[`surf_thesteve_css`](native/surf_thesteve_css.json) | Reshaped + | Reshaped
[`surf_tormentor`](native/surf_tormentor.json) | Reshaped + | —
[`surf_tormentor_css`](native/surf_tormentor_css.json) | Reshaped + | —
[`surf_treespam`](native/surf_treespam.json) | Reshaped + | Reshaped
[`surf_valpect`](native/surf_valpect.json) | Reshaped + | Reshaped
[`surf_weirdcore`](native/surf_weirdcore.json) | Box + | Box
[`surf_whynot`](native/surf_whynot.json) | Reshaped + | Reshaped
[`surf_whynot_css`](native/surf_whynot_css.json) | Reshaped + | Reshaped
[`surf_zen`](native/surf_zen.json) | Box + | Box
[`surf_zen_css`](native/surf_zen_css.json) | Box + | Box

#### Surf · Tier 7 (56)

Map · Native JSON | Shavit-Surf-Timer | bhoptimer
---|---|---
[`surf_antagonist`](native/surf_antagonist.json) | Reshaped + | Reshaped
[`surf_antagonist_css`](native/surf_antagonist_css.json) | Reshaped + | Reshaped
[`surf_blackheart`](native/surf_blackheart.json) | Reshaped + | Reshaped
[`surf_blackheart_css`](native/surf_blackheart_css.json) | Reshaped + | Reshaped
[`surf_devil`](native/surf_devil.json) | Reshaped + | Reshaped
[`surf_devil_css`](native/surf_devil_css.json) | Reshaped + | Reshaped
[`surf_disaster`](native/surf_disaster.json) | Box + | Box
[`surf_dune_css`](native/surf_dune_css.json) | Reshaped + | —
[`surf_earthmover`](native/surf_earthmover.json) | — | Reshaped
[`surf_edge`](native/surf_edge.json) | Reshaped + | Reshaped
[`surf_exonic_css`](native/surf_exonic_css.json) | — | Reshaped
[`surf_gigapede`](native/surf_gigapede.json) | Reshaped + | Reshaped
[`surf_gigapede_css`](native/surf_gigapede_css.json) | Reshaped + | Reshaped
[`surf_goliath`](native/surf_goliath.json) | Reshaped + | Reshaped
[`surf_goliath_css`](native/surf_goliath_css.json) | Reshaped + | Reshaped
[`surf_hades2`](native/surf_hades2.json) | Box + | Box
[`surf_hades2_css`](native/surf_hades2_css.json) | Box + | Box
[`surf_hardline`](native/surf_hardline.json) | Reshaped + | Reshaped
[`surf_helljumper`](native/surf_helljumper.json) | Reshaped + | Reshaped
[`surf_kultur`](native/surf_kultur.json) | Reshaped + | Reshaped
[`surf_nsz_fix`](native/surf_nsz_fix.json) | Reshaped + | Reshaped
[`surf_offskill`](native/surf_offskill.json) | — | Box
[`surf_offskill_css`](native/surf_offskill_css.json) | — | Box
[`surf_olivia`](native/surf_olivia.json) | Box + | Box
[`surf_original`](native/surf_original.json) | Box + | Box
[`surf_pls`](native/surf_pls.json) | Reshaped + | —
[`surf_pls_css`](native/surf_pls_css.json) | Reshaped + | —
[`surf_prosurf_css`](native/surf_prosurf_css.json) | Reshaped + | Reshaped
[`surf_replicant`](native/surf_replicant.json) | Reshaped + | Reshaped
[`surf_ruse_css`](native/surf_ruse_css.json) | — | —
[`surf_shade`](native/surf_shade.json) | Reshaped + | Reshaped
[`surf_shade_css`](native/surf_shade_css.json) | Reshaped + | Reshaped
[`surf_shibboleth`](native/surf_shibboleth.json) | Reshaped + | —
[`surf_shibboleth_css`](native/surf_shibboleth_css.json) | Reshaped + | —
[`surf_shodan`](native/surf_shodan.json) | Reshaped + | —
[`surf_shodan_css`](native/surf_shodan_css.json) | Reshaped + | —
[`surf_sidistic`](native/surf_sidistic.json) | Reshaped + | Box
[`surf_silent`](native/surf_silent.json) | Reshaped + | Reshaped
[`surf_silent_css`](native/surf_silent_css.json) | Reshaped + | Reshaped
[`surf_sinister2`](native/surf_sinister2.json) | — | Box
[`surf_spectra`](native/surf_spectra.json) | Reshaped + | Box
[`surf_spectra_css`](native/surf_spectra_css.json) | Reshaped + | Box
[`surf_starvald`](native/surf_starvald.json) | Reshaped + | Reshaped
[`surf_techslop`](native/surf_techslop.json) | — | Reshaped
[`surf_techslop_css`](native/surf_techslop_css.json) | — | Reshaped
[`surf_topology`](native/surf_topology.json) | Reshaped + | Box
[`surf_twist`](native/surf_twist.json) | — | Reshaped
[`surf_twist_css`](native/surf_twist_css.json) | — | Reshaped
[`surf_vacant`](native/surf_vacant.json) | Reshaped + | Reshaped
[`surf_vacant_css`](native/surf_vacant_css.json) | Reshaped + | Reshaped
[`surf_vast`](native/surf_vast.json) | Reshaped + | Reshaped
[`surf_vast_css`](native/surf_vast_css.json) | Reshaped + | Reshaped
[`surf_whynot2`](native/surf_whynot2.json) | Box + | Box
[`surf_whynot2_css`](native/surf_whynot2_css.json) | Reshaped + | Reshaped
[`surf_zen2`](native/surf_zen2.json) | Reshaped + | Reshaped
[`surf_zen2_css`](native/surf_zen2_css.json) | Reshaped + | Reshaped

#### Surf · Tier 8 (19)

Map · Native JSON | Shavit-Surf-Timer | bhoptimer
---|---|---
[`surf_antagonist2`](native/surf_antagonist2.json) | Reshaped + | Reshaped
[`surf_anubis`](native/surf_anubis.json) | — | —
[`surf_anubis_ksf`](native/surf_anubis_ksf.json) | — | —
[`surf_corruption`](native/surf_corruption.json) | Reshaped + | Reshaped
[`surf_corruption_css`](native/surf_corruption_css.json) | Reshaped + | Reshaped
[`surf_deity_ksf`](native/surf_deity_ksf.json) | Reshaped + | Reshaped
[`surf_doomsday_css`](native/surf_doomsday_css.json) | Box + | Box
[`surf_dune`](native/surf_dune.json) | Reshaped + | —
[`surf_exonic`](native/surf_exonic.json) | — | Reshaped
[`surf_hunty`](native/surf_hunty.json) | Box + | Box
[`surf_joutsenlaulu`](native/surf_joutsenlaulu.json) | Reshaped + | Reshaped
[`surf_not_so_funhouse`](native/surf_not_so_funhouse.json) | Box + | Box
[`surf_null`](native/surf_null.json) | Reshaped + | Reshaped
[`surf_prosurf`](native/surf_prosurf.json) | Reshaped + | Reshaped
[`surf_ruse`](native/surf_ruse.json) | — | —
[`surf_sinsane2`](native/surf_sinsane2.json) | Reshaped + | Reshaped
[`surf_sirena`](native/surf_sirena.json) | Reshaped + | Reshaped
[`surf_tensor2`](native/surf_tensor2.json) | Reshaped + | Reshaped
[`surf_tensor2_css`](native/surf_tensor2_css.json) | Reshaped + | Reshaped

#### Surf · Tier 9 (1)

Map · Native JSON | Shavit-Surf-Timer | bhoptimer
---|---|---
[`surf_doomsday`](native/surf_doomsday.json) | Box + | Box

#### Surf · Unrated (65)

Map · Native JSON | Shavit-Surf-Timer | bhoptimer
---|---|---
[`ph_slide_ramp`](native/ph_slide_ramp.json) | Box + | Box
[`slide_kzbr_hasty2`](native/slide_kzbr_hasty2.json) | Box + | Box
[`surf_1969`](native/surf_1969.json) | Reshaped + | Box
[`surf_2525`](native/surf_2525.json) | Reshaped + | Box
[`surf_420`](native/surf_420.json) | Box + | Box
[`surf_and_subscribe`](native/surf_and_subscribe.json) | Box + | Box
[`surf_antichamber`](native/surf_antichamber.json) | Reshaped + | Reshaped
[`surf_at_the_limit`](native/surf_at_the_limit.json) | Reshaped + | Reshaped
[`surf_axiom2`](native/surf_axiom2.json) | Reshaped + | Reshaped
[`surf_ballzilla`](native/surf_ballzilla.json) | Reshaped + | Reshaped
[`surf_binx`](native/surf_binx.json) | Box + | Box
[`surf_blastpit`](native/surf_blastpit.json) | — | Box
[`surf_bluewall`](native/surf_bluewall.json) | Box + | Box
[`surf_board_this`](native/surf_board_this.json) | Reshaped + | —
[`surf_bonus`](native/surf_bonus.json) | Reshaped + | Reshaped
[`surf_classics3`](native/surf_classics3.json) | — | —
[`surf_colours`](native/surf_colours.json) | Box + | Box
[`surf_escape`](native/surf_escape.json) | Box + | Box
[`surf_glamour`](native/surf_glamour.json) | Reshaped + | Box
[`surf_glass5`](native/surf_glass5.json) | — | Box
[`surf_goat`](native/surf_goat.json) | Box + | Box
[`surf_greenbrick`](native/surf_greenbrick.json) | Box + | Box
[`surf_horizon`](native/surf_horizon.json) | Reshaped + | Reshaped
[`surf_huecomundo`](native/surf_huecomundo.json) | Box + | Box
[`surf_intbonus`](native/surf_intbonus.json) | Box + | Box
[`surf_ispy`](native/surf_ispy.json) | Reshaped + | Reshaped
[`surf_jail`](native/surf_jail.json) | Reshaped + | Box
[`surf_jusched`](native/surf_jusched.json) | Reshaped + | Reshaped
[`surf_kitsune_mom`](native/surf_kitsune_mom.json) | — | Reshaped
[`surf_kz_protraining_smooth`](native/surf_kz_protraining_smooth.json) | — | Box
[`surf_leet_xl_beta7z_swg`](native/surf_leet_xl_beta7z_swg.json) | Box + | Box
[`surf_lightrust`](native/surf_lightrust.json) | Reshaped + | Reshaped
[`surf_liopleurodon2`](native/surf_liopleurodon2.json) | Box + | Box
[`surf_lo_tek`](native/surf_lo_tek.json) | — | Box
[`surf_luminaris`](native/surf_luminaris.json) | Reshaped + | Reshaped
[`surf_mackful`](native/surf_mackful.json) | Reshaped + | Reshaped
[`surf_nibiru_2`](native/surf_nibiru_2.json) | Reshaped + | Reshaped
[`surf_not_so_neb`](native/surf_not_so_neb.json) | Box + | Box
[`surf_not_so_unitflex`](native/surf_not_so_unitflex.json) | Reshaped + | Reshaped
[`surf_not_so_zen`](native/surf_not_so_zen.json) | Reshaped + | Reshaped
[`surf_pique`](native/surf_pique.json) | — | Reshaped
[`surf_pyzire_fix`](native/surf_pyzire_fix.json) | Reshaped + | Box
[`surf_rainbow`](native/surf_rainbow.json) | Reshaped + | Reshaped
[`surf_roomservice`](native/surf_roomservice.json) | Reshaped + | Reshaped
[`surf_roomservice_2`](native/surf_roomservice_2.json) | Box + | Box
[`surf_seeding`](native/surf_seeding.json) | Box + | Box
[`surf_sewertunnel`](native/surf_sewertunnel.json) | Reshaped + | Reshaped
[`surf_sheepy`](native/surf_sheepy.json) | Reshaped + | Reshaped
[`surf_shrug1`](native/surf_shrug1.json) | Box + | Box
[`surf_simple_v1`](native/surf_simple_v1.json) | Box + | Box
[`surf_simple_v3`](native/surf_simple_v3.json) | Box + | Box
[`surf_simple_v5`](native/surf_simple_v5.json) | Box + | Box
[`surf_singletons`](native/surf_singletons.json) | Reshaped + | Reshaped
[`surf_skatelife`](native/surf_skatelife.json) | — | Box
[`surf_strafethis`](native/surf_strafethis.json) | Box + | Box
[`surf_sync_h`](native/surf_sync_h.json) | Reshaped + | Reshaped
[`surf_sync_njv`](native/surf_sync_njv.json) | Box + | Box
[`surf_tibet`](native/surf_tibet.json) | — | Reshaped
[`surf_tripportals`](native/surf_tripportals.json) | — | Reshaped
[`surf_tropic2`](native/surf_tropic2.json) | — | Reshaped
[`surf_underground`](native/surf_underground.json) | Box + | Box
[`surf_vertigo`](native/surf_vertigo.json) | Box + | Box
[`surf_wahey`](native/surf_wahey.json) | Reshaped + | Box
[`surf_water-run`](native/surf_water-run.json) | Reshaped + | Reshaped
[`surf_watertemple_alpha`](native/surf_watertemple_alpha.json) | Reshaped + | Reshaped

### Bhop (573)

[Download table: Bhop JSON by timer](BHOP.md)


#### Bhop · Tier 1 (96)

Map · Native JSON | Shavit-Surf-Timer | bhoptimer
---|---|---
[`ahop_follow_freeman`](native/ahop_follow_freeman.json) | — | Reshaped
[`bhop_1n5an3`](native/bhop_1n5an3.json) | Box | Box
[`bhop_2006isback`](native/bhop_2006isback.json) | Box | Box
[`bhop_2hrs`](native/bhop_2hrs.json) | Box | Box
[`bhop_98sync`](native/bhop_98sync.json) | Box | Box
[`bhop_adrino`](native/bhop_adrino.json) | Box | Box
[`bhop_adventure`](native/bhop_adventure.json) | Reshaped | Reshaped
[`bhop_alt_jestas`](native/bhop_alt_jestas.json) | Reshaped | Reshaped
[`bhop_alt_kuutio`](native/bhop_alt_kuutio.json) | Box | Box
[`bhop_alt_olohuone`](native/bhop_alt_olohuone.json) | Box | Box
[`bhop_alt_paskin`](native/bhop_alt_paskin.json) | Box | Box
[`bhop_alt_saimaa`](native/bhop_alt_saimaa.json) | Reshaped | Reshaped
[`bhop_alt_salmari`](native/bhop_alt_salmari.json) | Box | Box
[`bhop_alt_tammikuu`](native/bhop_alt_tammikuu.json) | Reshaped | Reshaped
[`bhop_alt_terassi`](native/bhop_alt_terassi.json) | Box | Box
[`bhop_alt_vaahtera`](native/bhop_alt_vaahtera.json) | Box | Box
[`bhop_alwaystranslucent`](native/bhop_alwaystranslucent.json) | Box | Box
[`bhop_ambience`](native/bhop_ambience.json) | Box | Box
[`bhop_autumnal`](native/bhop_autumnal.json) | Box | Box
[`bhop_back_and_forth`](native/bhop_back_and_forth.json) | Reshaped | Reshaped
[`bhop_behomeby10`](native/bhop_behomeby10.json) | Box | Box
[`bhop_blossom`](native/bhop_blossom.json) | Box | Box
[`bhop_bobop`](native/bhop_bobop.json) | Reshaped | Reshaped
[`bhop_bri_ish`](native/bhop_bri_ish.json) | Box | Box
[`bhop_bunnyrace`](native/bhop_bunnyrace.json) | Box | Box
[`bhop_canals`](native/bhop_canals.json) | Box | Box
[`bhop_chaser`](native/bhop_chaser.json) | Box | Box
[`bhop_cks_concrete_strafe`](native/bhop_cks_concrete_strafe.json) | Box | Box
[`bhop_cks_dev2`](native/bhop_cks_dev2.json) | Reshaped | Reshaped
[`bhop_cks_easy`](native/bhop_cks_easy.json) | Box | Box
[`bhop_cks_easy3`](native/bhop_cks_easy3.json) | Box | Box
[`bhop_cks_easy4`](native/bhop_cks_easy4.json) | Reshaped | Box
[`bhop_cks_maze`](native/bhop_cks_maze.json) | Box | Box
[`bhop_cks_summer`](native/bhop_cks_summer.json) | Box | Box
[`bhop_cks_winter`](native/bhop_cks_winter.json) | Box | Box
[`bhop_cobblestone`](native/bhop_cobblestone.json) | Reshaped | Reshaped
[`bhop_concrete_strafe2`](native/bhop_concrete_strafe2.json) | Box | Box
[`bhop_cooksassistant`](native/bhop_cooksassistant.json) | Reshaped | Reshaped
[`bhop_cotton_candy`](native/bhop_cotton_candy.json) | Box | Box
[`bhop_cubefield`](native/bhop_cubefield.json) | Box | Box
[`bhop_dom`](native/bhop_dom.json) | Box | Box
[`bhop_duality`](native/bhop_duality.json) | Reshaped | Reshaped
[`bhop_eazy`](native/bhop_eazy.json) | Box | Box
[`bhop_egyptian_pickle`](native/bhop_egyptian_pickle.json) | Box | Box
[`bhop_emevaelx3`](native/bhop_emevaelx3.json) | Box | Box
[`bhop_ephemeral_speedrun`](native/bhop_ephemeral_speedrun.json) | Box | Box
[`bhop_everfast`](native/bhop_everfast.json) | — | Box
[`bhop_frankerz_999xl_extreme`](native/bhop_frankerz_999xl_extreme.json) | — | —
[`bhop_fuckdream`](native/bhop_fuckdream.json) | Box | Box
[`bhop_g3`](native/bhop_g3.json) | Box | Box
[`bhop_go_boom`](native/bhop_go_boom.json) | Reshaped | Reshaped
[`bhop_goldsrc2`](native/bhop_goldsrc2.json) | Box | Box
[`bhop_grigio`](native/bhop_grigio.json) | Reshaped | Reshaped
[`bhop_hexag0n_cool`](native/bhop_hexag0n_cool.json) | Reshaped | Reshaped
[`bhop_horseshit_1`](native/bhop_horseshit_1.json) | Box | Box
[`bhop_icetrap`](native/bhop_icetrap.json) | Reshaped | Reshaped
[`bhop_intimate`](native/bhop_intimate.json) | Reshaped | Reshaped
[`bhop_japan`](native/bhop_japan.json) | Reshaped | Reshaped
[`bhop_kiitovittu`](native/bhop_kiitovittu.json) | Reshaped | Reshaped
[`bhop_kitum`](native/bhop_kitum.json) | Box | Box
[`bhop_kiwi`](native/bhop_kiwi.json) | Box | Box
[`bhop_kore`](native/bhop_kore.json) | Reshaped | Reshaped
[`bhop_landmark`](native/bhop_landmark.json) | Box | Box
[`bhop_metric`](native/bhop_metric.json) | Reshaped | Reshaped
[`bhop_nevertranslucent`](native/bhop_nevertranslucent.json) | Box | Box
[`bhop_noninscripsit`](native/bhop_noninscripsit.json) | Reshaped | Reshaped
[`bhop_nukkumaanmenoaika`](native/bhop_nukkumaanmenoaika.json) | Box | Box
[`bhop_nxt5_teal_strafes`](native/bhop_nxt5_teal_strafes.json) | Box | Box
[`bhop_omnitopia`](native/bhop_omnitopia.json) | Reshaped | Reshaped
[`bhop_orgrimmar`](native/bhop_orgrimmar.json) | Box | Box
[`bhop_overline`](native/bhop_overline.json) | Box | Box
[`bhop_quiet`](native/bhop_quiet.json) | Box | Box
[`bhop_sense8`](native/bhop_sense8.json) | Box | Box
[`bhop_serv`](native/bhop_serv.json) | Box | Box
[`bhop_somp_island`](native/bhop_somp_island.json) | Reshaped | Reshaped
[`bhop_somp_mountain`](native/bhop_somp_mountain.json) | Box | Box
[`bhop_somp_strife`](native/bhop_somp_strife.json) | Box | Box
[`bhop_spaceship`](native/bhop_spaceship.json) | Reshaped | Reshaped
[`bhop_speedrun_sewer`](native/bhop_speedrun_sewer.json) | Box | Box
[`bhop_sr_sc_nutri`](native/bhop_sr_sc_nutri.json) | Box | Box
[`bhop_stref_amazon`](native/bhop_stref_amazon.json) | Box | Box
[`bhop_stref_cairo`](native/bhop_stref_cairo.json) | Reshaped | Reshaped
[`bhop_stref_shanghai`](native/bhop_stref_shanghai.json) | Box | Box
[`bhop_suicide`](native/bhop_suicide.json) | Reshaped | Reshaped
[`bhop_torrens_igneus`](native/bhop_torrens_igneus.json) | Box | Box
[`bhop_tran`](native/bhop_tran.json) | Box | Box
[`bhop_tranquil_garden2`](native/bhop_tranquil_garden2.json) | Box | Box
[`bhop_vardelos`](native/bhop_vardelos.json) | Box | Box
[`bhop_wooden_temple`](native/bhop_wooden_temple.json) | Reshaped | Reshaped
[`bhop_woodenxd`](native/bhop_woodenxd.json) | Reshaped | Reshaped
[`bhop_xof`](native/bhop_xof.json) | Box | Box
[`bhop_zegypt`](native/bhop_zegypt.json) | Box | Box
[`bhop_zentic`](native/bhop_zentic.json) | Box | Box
[`bhop_zunron`](native/bhop_zunron.json) | Box | Box
[`bhop_zygos`](native/bhop_zygos.json) | Reshaped | Reshaped
[`bhop_zypie`](native/bhop_zypie.json) | Box | Box

#### Bhop · Tier 2 (112)

Map · Native JSON | Shavit-Surf-Timer | bhoptimer
---|---|---
[`bhop_abarcy_bhwc`](native/bhop_abarcy_bhwc.json) | Reshaped | Reshaped
[`bhop_abstract_winter`](native/bhop_abstract_winter.json) | Box | Box
[`bhop_accelerate`](native/bhop_accelerate.json) | Box | Box
[`bhop_addict`](native/bhop_addict.json) | — | Reshaped
[`bhop_affliction`](native/bhop_affliction.json) | Box | Box
[`bhop_ahi`](native/bhop_ahi.json) | — | Reshaped
[`bhop_aks`](native/bhop_aks.json) | Box | Box
[`bhop_alien_ruins`](native/bhop_alien_ruins.json) | Box | Box
[`bhop_alt_joutsen`](native/bhop_alt_joutsen.json) | Box | Box
[`bhop_alt_kirves`](native/bhop_alt_kirves.json) | Box | Box
[`bhop_alt_univaje`](native/bhop_alt_univaje.json) | Box | Box
[`bhop_ametisti`](native/bhop_ametisti.json) | Box | Box
[`bhop_appaisaniceman`](native/bhop_appaisaniceman.json) | Box | Box
[`bhop_appaisaniceman2`](native/bhop_appaisaniceman2.json) | Box | Box
[`bhop_appaisaniceman3`](native/bhop_appaisaniceman3.json) | Box | Box
[`bhop_asko`](native/bhop_asko.json) | Reshaped | Reshaped
[`bhop_behomeby11`](native/bhop_behomeby11.json) | Box | Box
[`bhop_believe`](native/bhop_believe.json) | Box | Box
[`bhop_blackglow`](native/bhop_blackglow.json) | Reshaped | Reshaped
[`bhop_blackrockshooter`](native/bhop_blackrockshooter.json) | Reshaped | Reshaped
[`bhop_blue_shade`](native/bhop_blue_shade.json) | Box | Box
[`bhop_bluebox`](native/bhop_bluebox.json) | Box | Box
[`bhop_blueglow`](native/bhop_blueglow.json) | Reshaped | Reshaped
[`bhop_bubblegum`](native/bhop_bubblegum.json) | Box | Box
[`bhop_cheesemania`](native/bhop_cheesemania.json) | Box | Box
[`bhop_cherry`](native/bhop_cherry.json) | Box | Box
[`bhop_cks_dev`](native/bhop_cks_dev.json) | Box | Box
[`bhop_cks_dev3`](native/bhop_cks_dev3.json) | Box | Box
[`bhop_cks_graa`](native/bhop_cks_graa.json) | Box | Box
[`bhop_cks_skruf`](native/bhop_cks_skruf.json) | Box | Box
[`bhop_cloudburst`](native/bhop_cloudburst.json) | Reshaped | Reshaped
[`bhop_clrs`](native/bhop_clrs.json) | Box | Box
[`bhop_colorshit`](native/bhop_colorshit.json) | Reshaped | Reshaped
[`bhop_crash_egypt`](native/bhop_crash_egypt.json) | Box | Box
[`bhop_cyon`](native/bhop_cyon.json) | Box | Box
[`bhop_danmark`](native/bhop_danmark.json) | Reshaped | Reshaped
[`bhop_desolation2`](native/bhop_desolation2.json) | Box | Box
[`bhop_dimensional`](native/bhop_dimensional.json) | Reshaped | Reshaped
[`bhop_easy_questionmark`](native/bhop_easy_questionmark.json) | Box | Box
[`bhop_egyptian_balls`](native/bhop_egyptian_balls.json) | Box | Box
[`bhop_egyptian_ruins`](native/bhop_egyptian_ruins.json) | Box | Box
[`bhop_enoe_hard`](native/bhop_enoe_hard.json) | Box | Box
[`bhop_eternity`](native/bhop_eternity.json) | Reshaped | Reshaped
[`bhop_flatzone`](native/bhop_flatzone.json) | Box | Box
[`bhop_forevertranslucent`](native/bhop_forevertranslucent.json) | Box | Box
[`bhop_glacial`](native/bhop_glacial.json) | Box | Box
[`bhop_greenbox`](native/bhop_greenbox.json) | — | Reshaped
[`bhop_greenglow`](native/bhop_greenglow.json) | Box | Box
[`bhop_greybox`](native/bhop_greybox.json) | Box | Box
[`bhop_grid2`](native/bhop_grid2.json) | Box | Box
[`bhop_hextra`](native/bhop_hextra.json) | Box | Box
[`bhop_hima`](native/bhop_hima.json) | Reshaped | Reshaped
[`bhop_icebase`](native/bhop_icebase.json) | Reshaped | Reshaped
[`bhop_iconic`](native/bhop_iconic.json) | Reshaped | Box
[`bhop_icosa`](native/bhop_icosa.json) | Box | Box
[`bhop_idfk`](native/bhop_idfk.json) | Box | Box
[`bhop_ihanvitunpaskamappi`](native/bhop_ihanvitunpaskamappi.json) | Reshaped | Reshaped
[`bhop_indev2`](native/bhop_indev2.json) | Box | Box
[`bhop_jago`](native/bhop_jago.json) | Box | Box
[`bhop_kalimba`](native/bhop_kalimba.json) | Box | Box
[`bhop_kotodama`](native/bhop_kotodama.json) | Box | Box
[`bhop_kvo`](native/bhop_kvo.json) | Box | Box
[`bhop_kz_concrete_jungle`](native/bhop_kz_concrete_jungle.json) | Box | Box
[`bhop_landmark2`](native/bhop_landmark2.json) | Reshaped | Reshaped
[`bhop_legoflix`](native/bhop_legoflix.json) | Reshaped | Reshaped
[`bhop_lumin`](native/bhop_lumin.json) | Box | Box
[`bhop_lunti`](native/bhop_lunti.json) | Box | Box
[`bhop_metra`](native/bhop_metra.json) | Reshaped | Box
[`bhop_monotonous`](native/bhop_monotonous.json) | Reshaped | Reshaped
[`bhop_monumentalism`](native/bhop_monumentalism.json) | Box | Box
[`bhop_muchfast`](native/bhop_muchfast.json) | Box | Box
[`bhop_novus`](native/bhop_novus.json) | Reshaped | Box
[`bhop_nubia`](native/bhop_nubia.json) | Box | Box
[`bhop_nxt5_obscura`](native/bhop_nxt5_obscura.json) | Box | Box
[`bhop_obscura2`](native/bhop_obscura2.json) | Box | Box
[`bhop_parallel`](native/bhop_parallel.json) | Box | Box
[`bhop_peachrace`](native/bhop_peachrace.json) | Reshaped | Reshaped
[`bhop_perspective`](native/bhop_perspective.json) | Reshaped | Reshaped
[`bhop_pinkglow`](native/bhop_pinkglow.json) | Box | Box
[`bhop_pit`](native/bhop_pit.json) | Reshaped | Reshaped
[`bhop_q3`](native/bhop_q3.json) | Box | Box
[`bhop_quack`](native/bhop_quack.json) | Reshaped | Reshaped
[`bhop_recharge`](native/bhop_recharge.json) | — | Box
[`bhop_redbox`](native/bhop_redbox.json) | Box | Box
[`bhop_ripdream`](native/bhop_ripdream.json) | Reshaped | Reshaped
[`bhop_rippcpie`](native/bhop_rippcpie.json) | Reshaped | Box
[`bhop_rose`](native/bhop_rose.json) | Box | Box
[`bhop_ruska`](native/bhop_ruska.json) | Reshaped | Reshaped
[`bhop_sandflow`](native/bhop_sandflow.json) | Reshaped | Reshaped
[`bhop_sandtrap`](native/bhop_sandtrap.json) | — | Reshaped
[`bhop_sandtrap2`](native/bhop_sandtrap2.json) | — | Box
[`bhop_sativa`](native/bhop_sativa.json) | Box | Box
[`bhop_sauvakavely`](native/bhop_sauvakavely.json) | Reshaped | Reshaped
[`bhop_slack`](native/bhop_slack.json) | Box | Box
[`bhop_space`](native/bhop_space.json) | — | Reshaped
[`bhop_strafing_in_minecraft`](native/bhop_strafing_in_minecraft.json) | Box | Box
[`bhop_strafing_in_sane`](native/bhop_strafing_in_sane.json) | Reshaped | Reshaped
[`bhop_supernova`](native/bhop_supernova.json) | Reshaped | Reshaped
[`bhop_taharqa`](native/bhop_taharqa.json) | Box | Box
[`bhop_tranquil_garden`](native/bhop_tranquil_garden.json) | Box | Box
[`bhop_tripportals`](native/bhop_tripportals.json) | Reshaped | Box
[`bhop_upupandaway`](native/bhop_upupandaway.json) | Box | Box
[`bhop_verbena`](native/bhop_verbena.json) | — | Box
[`bhop_voxel`](native/bhop_voxel.json) | Reshaped | Reshaped
[`bhop_vulcan`](native/bhop_vulcan.json) | Box | Box
[`bhop_waterworks`](native/bhop_waterworks.json) | Box | Box
[`bhop_whitebox`](native/bhop_whitebox.json) | Reshaped | Reshaped
[`bhop_whiteglow`](native/bhop_whiteglow.json) | Reshaped | Reshaped
[`bhop_x`](native/bhop_x.json) | Box | Box
[`bhop_y`](native/bhop_y.json) | Reshaped | Reshaped
[`bhop_z`](native/bhop_z.json) | Reshaped | Reshaped
[`bhop_zyper`](native/bhop_zyper.json) | Box | Box

#### Bhop · Tier 3 (79)

Map · Native JSON | Shavit-Surf-Timer | bhoptimer
---|---|---
[`bhop_24`](native/bhop_24.json) | Box | Box
[`bhop_25`](native/bhop_25.json) | Reshaped | Reshaped
[`bhop_4appa`](native/bhop_4appa.json) | Box | Box
[`bhop_4colors`](native/bhop_4colors.json) | Box | Box
[`bhop_4juked`](native/bhop_4juked.json) | Box | Box
[`bhop_alien_sewers`](native/bhop_alien_sewers.json) | Box | Box
[`bhop_altissia`](native/bhop_altissia.json) | Box | Box
[`bhop_amaranthglow`](native/bhop_amaranthglow.json) | Reshaped | Reshaped
[`bhop_appaisaniceman4`](native/bhop_appaisaniceman4.json) | Box | Box
[`bhop_appaisaniceman_extended`](native/bhop_appaisaniceman_extended.json) | Box | Box
[`bhop_arcane`](native/bhop_arcane.json) | Box | Box
[`bhop_aurum2`](native/bhop_aurum2.json) | Reshaped | Reshaped
[`bhop_backrooms`](native/bhop_backrooms.json) | Box | Box
[`bhop_benchpressed`](native/bhop_benchpressed.json) | Reshaped | Reshaped
[`bhop_blossom2`](native/bhop_blossom2.json) | Box | Box
[`bhop_clrs2`](native/bhop_clrs2.json) | Box | Box
[`bhop_conquest`](native/bhop_conquest.json) | Box | Box
[`bhop_contamination`](native/bhop_contamination.json) | Reshaped | Reshaped
[`bhop_culture`](native/bhop_culture.json) | Reshaped | Reshaped
[`bhop_cyanglow`](native/bhop_cyanglow.json) | Box | Box
[`bhop_dirtsider_bhwc`](native/bhop_dirtsider_bhwc.json) | Box | Box
[`bhop_disarray`](native/bhop_disarray.json) | Box | Box
[`bhop_dunes`](native/bhop_dunes.json) | Reshaped | Reshaped
[`bhop_epiphany`](native/bhop_epiphany.json) | Box | Box
[`bhop_flatzone2`](native/bhop_flatzone2.json) | Reshaped | Reshaped
[`bhop_floodwaters`](native/bhop_floodwaters.json) | Reshaped | Reshaped
[`bhop_fly_syzygy`](native/bhop_fly_syzygy.json) | Box | Box
[`bhop_fps_max`](native/bhop_fps_max.json) | Box | Box
[`bhop_fur`](native/bhop_fur.json) | Box | Box
[`bhop_furret`](native/bhop_furret.json) | Box | Box
[`bhop_getgo`](native/bhop_getgo.json) | Reshaped | Reshaped
[`bhop_grid_tf2`](native/bhop_grid_tf2.json) | Box | Box
[`bhop_hades`](native/bhop_hades.json) | Box | Box
[`bhop_hellish_dream`](native/bhop_hellish_dream.json) | Box | Box
[`bhop_imaginarium`](native/bhop_imaginarium.json) | Box | Box
[`bhop_innovation`](native/bhop_innovation.json) | — | Box
[`bhop_lade2`](native/bhop_lade2.json) | Box | Box
[`bhop_legoverse`](native/bhop_legoverse.json) | Reshaped | Reshaped
[`bhop_manytwinkconcubines`](native/bhop_manytwinkconcubines.json) | Reshaped | Reshaped
[`bhop_mine`](native/bhop_mine.json) | Reshaped | Reshaped
[`bhop_monority`](native/bhop_monority.json) | Box | Box
[`bhop_monumentalism3`](native/bhop_monumentalism3.json) | Box | Box
[`bhop_museum`](native/bhop_museum.json) | — | Box
[`bhop_museum2`](native/bhop_museum2.json) | Box | Box
[`bhop_nakolesike`](native/bhop_nakolesike.json) | Box | Box
[`bhop_nature`](native/bhop_nature.json) | Reshaped | Reshaped
[`bhop_oldhoppers2`](native/bhop_oldhoppers2.json) | Reshaped | Reshaped
[`bhop_oldschool`](native/bhop_oldschool.json) | Box | Box
[`bhop_pandora`](native/bhop_pandora.json) | Reshaped | Reshaped
[`bhop_pop`](native/bhop_pop.json) | Box | Box
[`bhop_pure`](native/bhop_pure.json) | Box | Box
[`bhop_purplebox`](native/bhop_purplebox.json) | Box | Box
[`bhop_purpleglow`](native/bhop_purpleglow.json) | Reshaped | Reshaped
[`bhop_pyle`](native/bhop_pyle.json) | — | Box
[`bhop_pym`](native/bhop_pym.json) | Box | Box
[`bhop_quiet2`](native/bhop_quiet2.json) | Box | Box
[`bhop_rainbowroad`](native/bhop_rainbowroad.json) | Box | Box
[`bhop_redglow`](native/bhop_redglow.json) | Box | Box
[`bhop_relentless`](native/bhop_relentless.json) | Box | Box
[`bhop_relinquished`](native/bhop_relinquished.json) | Reshaped | Reshaped
[`bhop_restricted`](native/bhop_restricted.json) | Reshaped | Reshaped
[`bhop_rgbglow_sr`](native/bhop_rgbglow_sr.json) | Reshaped | Reshaped
[`bhop_ruins`](native/bhop_ruins.json) | Reshaped | Reshaped
[`bhop_sandtrap3`](native/bhop_sandtrap3.json) | — | Reshaped
[`bhop_skylite`](native/bhop_skylite.json) | Box | Box
[`bhop_speedcontrol`](native/bhop_speedcontrol.json) | Box | Box
[`bhop_speedrun_minecraft`](native/bhop_speedrun_minecraft.json) | Box | Box
[`bhop_terrapin`](native/bhop_terrapin.json) | Box | Box
[`bhop_teti`](native/bhop_teti.json) | Reshaped | Reshaped
[`bhop_treehouse`](native/bhop_treehouse.json) | Box | Box
[`bhop_treehouse2`](native/bhop_treehouse2.json) | Reshaped | Reshaped
[`bhop_treehouse3`](native/bhop_treehouse3.json) | Reshaped | Reshaped
[`bhop_turhapaska`](native/bhop_turhapaska.json) | Box | Box
[`bhop_umbra`](native/bhop_umbra.json) | Reshaped | Reshaped
[`bhop_unreal_space`](native/bhop_unreal_space.json) | Box | Box
[`bhop_voyage`](native/bhop_voyage.json) | Box | Box
[`bhop_warmzsteon`](native/bhop_warmzsteon.json) | Box | Box
[`bhop_xyz_v2`](native/bhop_xyz_v2.json) | Box | Box
[`bhop_zeus`](native/bhop_zeus.json) | — | Box

#### Bhop · Tier 4 (39)

Map · Native JSON | Shavit-Surf-Timer | bhoptimer
---|---|---
[`bhop_4pilfkcab`](native/bhop_4pilfkcab.json) | Box | Box
[`bhop_angst`](native/bhop_angst.json) | Reshaped | Reshaped
[`bhop_arcturus`](native/bhop_arcturus.json) | Reshaped | Reshaped
[`bhop_badges_mini`](native/bhop_badges_mini.json) | Box | Box
[`bhop_blacktop`](native/bhop_blacktop.json) | Reshaped | Reshaped
[`bhop_caramelldansen`](native/bhop_caramelldansen.json) | Box | Box
[`bhop_dcm2`](native/bhop_dcm2.json) | Reshaped | Reshaped
[`bhop_dimensions`](native/bhop_dimensions.json) | Reshaped | Reshaped
[`bhop_dungeon`](native/bhop_dungeon.json) | Reshaped | Reshaped
[`bhop_enlightened`](native/bhop_enlightened.json) | — | Reshaped
[`bhop_epiphany2`](native/bhop_epiphany2.json) | Box | Box
[`bhop_fly_lovers`](native/bhop_fly_lovers.json) | Box | Box
[`bhop_fly_ninja`](native/bhop_fly_ninja.json) | Box | Box
[`bhop_forget`](native/bhop_forget.json) | Box | Box
[`bhop_friendsjump`](native/bhop_friendsjump.json) | Reshaped | Reshaped
[`bhop_fsog_v2`](native/bhop_fsog_v2.json) | Reshaped | Box
[`bhop_future_city`](native/bhop_future_city.json) | Reshaped | Reshaped
[`bhop_hyable`](native/bhop_hyable.json) | Box | Box
[`bhop_intra`](native/bhop_intra.json) | Box | Box
[`bhop_jegg2`](native/bhop_jegg2.json) | Box | Box
[`bhop_lost_world_v2`](native/bhop_lost_world_v2.json) | Reshaped | Reshaped
[`bhop_monumentalism2`](native/bhop_monumentalism2.json) | Reshaped | Reshaped
[`bhop_null`](native/bhop_null.json) | Reshaped | Reshaped
[`bhop_offstyles`](native/bhop_offstyles.json) | Box | Box
[`bhop_overthinker`](native/bhop_overthinker.json) | Reshaped | Reshaped
[`bhop_pharma`](native/bhop_pharma.json) | Reshaped | Reshaped
[`bhop_polyworld`](native/bhop_polyworld.json) | Box | Box
[`bhop_retrowave`](native/bhop_retrowave.json) | Reshaped | Box
[`bhop_rockthevote3`](native/bhop_rockthevote3.json) | Reshaped | Reshaped
[`bhop_rockthevote4`](native/bhop_rockthevote4.json) | Box | Box
[`bhop_shutdown`](native/bhop_shutdown.json) | Box | Box
[`bhop_sonder`](native/bhop_sonder.json) | Reshaped | Reshaped
[`bhop_superdooperhard`](native/bhop_superdooperhard.json) | Box | Box
[`bhop_tealbox`](native/bhop_tealbox.json) | Box | Box
[`bhop_tranquility`](native/bhop_tranquility.json) | Reshaped | Reshaped
[`bhop_treehouse4`](native/bhop_treehouse4.json) | Box | Box
[`bhop_unreality`](native/bhop_unreality.json) | Reshaped | Reshaped
[`bhop_verisimilitude`](native/bhop_verisimilitude.json) | — | Reshaped
[`bhop_yesyes`](native/bhop_yesyes.json) | Box | Box

#### Bhop · Tier 5 (27)

Map · Native JSON | Shavit-Surf-Timer | bhoptimer
---|---|---
[`bhop_atmosphere`](native/bhop_atmosphere.json) | Reshaped | Reshaped
[`bhop_badges`](native/bhop_badges.json) | Reshaped | Reshaped
[`bhop_clover`](native/bhop_clover.json) | — | Reshaped
[`bhop_cutekittenz`](native/bhop_cutekittenz.json) | Box | Box
[`bhop_dragon`](native/bhop_dragon.json) | Box | Box
[`bhop_dull`](native/bhop_dull.json) | Reshaped | Reshaped
[`bhop_eman_on`](native/bhop_eman_on.json) | Reshaped | Box
[`bhop_exceptional`](native/bhop_exceptional.json) | Reshaped | Reshaped
[`bhop_fury_2`](native/bhop_fury_2.json) | Box | Box
[`bhop_gopro`](native/bhop_gopro.json) | Reshaped | Reshaped
[`bhop_p06`](native/bhop_p06.json) | Reshaped | Reshaped
[`bhop_ragequit`](native/bhop_ragequit.json) | Reshaped | Reshaped
[`bhop_rockthevote`](native/bhop_rockthevote.json) | Box | Box
[`bhop_rockthevote2`](native/bhop_rockthevote2.json) | Reshaped | Reshaped
[`bhop_rockthevote_final`](native/bhop_rockthevote_final.json) | Reshaped | Reshaped
[`bhop_rotebal2`](native/bhop_rotebal2.json) | Reshaped | Reshaped
[`bhop_rpg`](native/bhop_rpg.json) | Box | Box
[`bhop_sina`](native/bhop_sina.json) | Reshaped | Reshaped
[`bhop_smoked_dev`](native/bhop_smoked_dev.json) | Reshaped | Reshaped
[`bhop_smokedfinal`](native/bhop_smokedfinal.json) | Reshaped | Reshaped
[`bhop_sqee`](native/bhop_sqee.json) | Box | Box
[`bhop_strafe`](native/bhop_strafe.json) | Box | Box
[`bhop_surf_apex`](native/bhop_surf_apex.json) | Reshaped | Reshaped
[`bhop_the_distance`](native/bhop_the_distance.json) | Reshaped | Reshaped
[`bhop_together`](native/bhop_together.json) | Box | Box
[`bhop_trampislow`](native/bhop_trampislow.json) | Box | Box
[`bhop_unreality2`](native/bhop_unreality2.json) | Box | Box

#### Bhop · Tier 6 (13)

Map · Native JSON | Shavit-Surf-Timer | bhoptimer
---|---|---
[`bhop_5rooms`](native/bhop_5rooms.json) | Box | Box
[`bhop_alvo`](native/bhop_alvo.json) | Reshaped | Reshaped
[`bhop_alvo2`](native/bhop_alvo2.json) | Reshaped | Reshaped
[`bhop_crutle2`](native/bhop_crutle2.json) | Box | Box
[`bhop_decimus`](native/bhop_decimus.json) | Reshaped | Box
[`bhop_enlightened2`](native/bhop_enlightened2.json) | Reshaped | Reshaped
[`bhop_gigaheish`](native/bhop_gigaheish.json) | Box | Box
[`bhop_hyperion`](native/bhop_hyperion.json) | — | Box
[`bhop_inmomentum`](native/bhop_inmomentum.json) | Box | Box
[`bhop_miansai`](native/bhop_miansai.json) | Reshaped | Reshaped
[`bhop_synthetic`](native/bhop_synthetic.json) | Box | Box
[`bhop_the_journey_lyned`](native/bhop_the_journey_lyned.json) | Box | Box
[`bhop_union`](native/bhop_union.json) | Box | Box

#### Bhop · Tier 7 (8)

Map · Native JSON | Shavit-Surf-Timer | bhoptimer
---|---|---
[`bhop_3muddz`](native/bhop_3muddz.json) | Box | Box
[`bhop_cetz`](native/bhop_cetz.json) | — | —
[`bhop_crutle`](native/bhop_crutle.json) | Reshaped | Reshaped
[`bhop_fly_pizdec`](native/bhop_fly_pizdec.json) | Reshaped | Reshaped
[`bhop_futile`](native/bhop_futile.json) | — | Box
[`bhop_meaningless`](native/bhop_meaningless.json) | Box | Box
[`bhop_puta`](native/bhop_puta.json) | Box | Box
[`bhop_xupit`](native/bhop_xupit.json) | Reshaped | Reshaped

#### Bhop · Tier 8 (5)

Map · Native JSON | Shavit-Surf-Timer | bhoptimer
---|---|---
[`bhop_cetz_hard`](native/bhop_cetz_hard.json) | — | —
[`bhop_kirous`](native/bhop_kirous.json) | Reshaped | Box
[`bhop_pj_sibal`](native/bhop_pj_sibal.json) | Box | Box
[`bhop_plars_hell`](native/bhop_plars_hell.json) | Reshaped | Reshaped
[`bhop_priexaliblyat`](native/bhop_priexaliblyat.json) | Box | Box

#### Bhop · Tier 9 (4)

Map · Native JSON | Shavit-Surf-Timer | bhoptimer
---|---|---
[`bhop_4loshadka`](native/bhop_4loshadka.json) | Box | Box
[`bhop_4muddz`](native/bhop_4muddz.json) | Box | Box
[`bhop_dyrka`](native/bhop_dyrka.json) | Reshaped | Reshaped
[`bhop_triumph`](native/bhop_triumph.json) | Reshaped | Reshaped

#### Bhop · Tier 10 (2)

Map · Native JSON | Shavit-Surf-Timer | bhoptimer
---|---|---
[`bhop_4matan`](native/bhop_4matan.json) | — | Box
[`bhop_4tele`](native/bhop_4tele.json) | Reshaped | Reshaped

#### Bhop · Unrated (188)

Map · Native JSON | Shavit-Surf-Timer | bhoptimer
---|---|---
[`ab_baume`](native/ab_baume.json) | Reshaped | Reshaped
[`ahop_coast`](native/ahop_coast.json) | Reshaped | Reshaped
[`ahop_rainbow`](native/ahop_rainbow.json) | Reshaped | Reshaped
[`bhop_101xp`](native/bhop_101xp.json) | Reshaped | Reshaped
[`bhop_1derland`](native/bhop_1derland.json) | Box | Box
[`bhop_2020_aux`](native/bhop_2020_aux.json) | Box | Box
[`bhop_2flocci2furious`](native/bhop_2flocci2furious.json) | Reshaped | Reshaped
[`bhop_2shiny2shuckle`](native/bhop_2shiny2shuckle.json) | Box | Box
[`bhop_3d`](native/bhop_3d.json) | Box | Box
[`bhop_aberrant`](native/bhop_aberrant.json) | Box | Box
[`bhop_abivii`](native/bhop_abivii.json) | Box | Box
[`bhop_alt_spacement`](native/bhop_alt_spacement.json) | Box | Box
[`bhop_ametisti2`](native/bhop_ametisti2.json) | Box | Box
[`bhop_anasasis`](native/bhop_anasasis.json) | Reshaped | Reshaped
[`bhop_ancientcanals`](native/bhop_ancientcanals.json) | Reshaped | Reshaped
[`bhop_anomalous`](native/bhop_anomalous.json) | Reshaped | Reshaped
[`bhop_aperture_kinetic_lab`](native/bhop_aperture_kinetic_lab.json) | — | Reshaped
[`bhop_api_speculum`](native/bhop_api_speculum.json) | Reshaped | Reshaped
[`bhop_arcane_v1`](native/bhop_arcane_v1.json) | Box | Box
[`bhop_astra`](native/bhop_astra.json) | Box | Box
[`bhop_aux`](native/bhop_aux.json) | Box | Box
[`bhop_aux_mini`](native/bhop_aux_mini.json) | Box | Box
[`bhop_avantura`](native/bhop_avantura.json) | Reshaped | Reshaped
[`bhop_badges2`](native/bhop_badges2.json) | Reshaped | Reshaped
[`bhop_badwater`](native/bhop_badwater.json) | — | Reshaped
[`bhop_bowling`](native/bhop_bowling.json) | — | Box
[`bhop_ceaseless`](native/bhop_ceaseless.json) | Reshaped | Box
[`bhop_challenjour`](native/bhop_challenjour.json) | Reshaped | Reshaped
[`bhop_challenjour_fix`](native/bhop_challenjour_fix.json) | Reshaped | Reshaped
[`bhop_cityscape`](native/bhop_cityscape.json) | Reshaped | Reshaped
[`bhop_cobkz_dust`](native/bhop_cobkz_dust.json) | Box | Box
[`bhop_corrida`](native/bhop_corrida.json) | Box | Box
[`bhop_corrida2`](native/bhop_corrida2.json) | Box | Box
[`bhop_crutle3`](native/bhop_crutle3.json) | Box | Box
[`bhop_crutle4`](native/bhop_crutle4.json) | Box | Box
[`bhop_crutle5`](native/bhop_crutle5.json) | — | Box
[`bhop_curse`](native/bhop_curse.json) | Reshaped | Box
[`bhop_darkage`](native/bhop_darkage.json) | Box | Box
[`bhop_depot`](native/bhop_depot.json) | Reshaped | Reshaped
[`bhop_desert_smoke`](native/bhop_desert_smoke.json) | Reshaped | Reshaped
[`bhop_distraction`](native/bhop_distraction.json) | Box | Box
[`bhop_dream_gauntlet`](native/bhop_dream_gauntlet.json) | Reshaped | Box
[`bhop_duskfall`](native/bhop_duskfall.json) | Box | Box
[`bhop_dustbowl`](native/bhop_dustbowl.json) | — | Box
[`bhop_eazy_v2`](native/bhop_eazy_v2.json) | Reshaped | Reshaped
[`bhop_egypt_evening`](native/bhop_egypt_evening.json) | Box | Box
[`bhop_elamaa`](native/bhop_elamaa.json) | Box | Box
[`bhop_endo`](native/bhop_endo.json) | Box | Box
[`bhop_epoch`](native/bhop_epoch.json) | Box | Box
[`bhop_exodus`](native/bhop_exodus.json) | Reshaped | Reshaped
[`bhop_exodus_fix`](native/bhop_exodus_fix.json) | Reshaped | Reshaped
[`bhop_exordium`](native/bhop_exordium.json) | Reshaped | Reshaped
[`bhop_factory`](native/bhop_factory.json) | Reshaped | Reshaped
[`bhop_fast_and_sad`](native/bhop_fast_and_sad.json) | Box | Box
[`bhop_fisyx`](native/bhop_fisyx.json) | Box | Box
[`bhop_freakin`](native/bhop_freakin.json) | Box | Box
[`bhop_frigpx`](native/bhop_frigpx.json) | Box | Box
[`bhop_futile_fix`](native/bhop_futile_fix.json) | — | Box
[`bhop_haddock`](native/bhop_HaddocK.json) | Box | Box
[`bhop_halloween16`](native/bhop_halloween16.json) | Box | Box
[`bhop_harmony`](native/bhop_harmony.json) | Reshaped | Reshaped
[`bhop_hologram`](native/bhop_hologram.json) | Box | Box
[`bhop_idoneus`](native/bhop_idoneus.json) | Box | Box
[`bhop_impatience`](native/bhop_impatience.json) | Box | Box
[`bhop_impermanence`](native/bhop_impermanence.json) | Box | Box
[`bhop_infog`](native/bhop_infog.json) | Box | Box
[`bhop_interloper`](native/bhop_interloper.json) | Box | Box
[`bhop_interstellar`](native/bhop_interstellar.json) | Reshaped | Reshaped
[`bhop_ivy`](native/bhop_ivy.json) | Reshaped | Reshaped
[`bhop_kairos`](native/bhop_kairos.json) | Box | Box
[`bhop_kez_egypt`](native/bhop_kez_egypt.json) | Box | Box
[`bhop_lego2`](native/bhop_lego2.json) | — | Reshaped
[`bhop_lego3`](native/bhop_lego3.json) | Reshaped | Reshaped
[`bhop_lethargic`](native/bhop_lethargic.json) | Box | Box
[`bhop_lord_m4dara`](native/bhop_lord_m4dara.json) | Box | Box
[`bhop_lush`](native/bhop_lush.json) | Reshaped | Reshaped
[`bhop_luvinox`](native/bhop_luvinox.json) | Box | Box
[`bhop_make_your_way_home`](native/bhop_make_your_way_home.json) | Reshaped | Reshaped
[`bhop_marathon`](native/bhop_marathon.json) | Reshaped | Reshaped
[`bhop_matches`](native/bhop_matches.json) | Box | Box
[`bhop_maya`](native/bhop_maya.json) | — | Reshaped
[`bhop_minecraft_spiral`](native/bhop_minecraft_spiral.json) | Reshaped | Box
[`bhop_mirthis`](native/bhop_mirthis.json) | Box | Box
[`bhop_molimentum`](native/bhop_molimentum.json) | Box | Box
[`bhop_monster_jam`](native/bhop_monster_jam.json) | — | Reshaped
[`bhop_morninginrome`](native/bhop_morninginrome.json) | Box | Box
[`bhop_neon_space2`](native/bhop_neon_space2.json) | Reshaped | Box
[`bhop_nightmare`](native/bhop_nightmare.json) | Box | Box
[`bhop_nila`](native/bhop_nila.json) | Box | Box
[`bhop_nipple`](native/bhop_nipple.json) | Box | Box
[`bhop_nova`](native/bhop_nova.json) | Reshaped | Reshaped
[`bhop_null_fix`](native/bhop_null_fix.json) | Reshaped | Reshaped
[`bhop_odyssey`](native/bhop_odyssey.json) | — | Reshaped
[`bhop_p05`](native/bhop_p05.json) | Reshaped | Reshaped
[`bhop_paradigm`](native/bhop_paradigm.json) | Box | Box
[`bhop_paradise`](native/bhop_paradise.json) | Box | Box
[`bhop_paskutini`](native/bhop_paskutini.json) | Reshaped | Reshaped
[`bhop_pcshit`](native/bhop_pcshit.json) | Reshaped | Reshaped
[`bhop_peribox`](native/bhop_peribox.json) | Box | Box
[`bhop_playboy`](native/bhop_playboy.json) | Box | Box
[`bhop_pphanjju_mentalbreak`](native/bhop_pphanjju_mentalbreak.json) | Box | Box
[`bhop_project64`](native/bhop_project64.json) | Box | Box
[`bhop_purdytop`](native/bhop_purdytop.json) | Box | Box
[`bhop_quit`](native/bhop_quit.json) | Box | Box
[`bhop_race15`](native/bhop_race15.json) | Box | Box
[`bhop_race17`](native/bhop_race17.json) | Box | Box
[`bhop_race18`](native/bhop_race18.json) | Box | Box
[`bhop_race20`](native/bhop_race20.json) | Box | Box
[`bhop_rbs`](native/bhop_rbs.json) | Box | Box
[`bhop_rin`](native/bhop_rin.json) | Box | Box
[`bhop_ruma`](native/bhop_ruma.json) | Box | Box
[`bhop_shitper`](native/bhop_shitper.json) | Box | Box
[`bhop_shust_extension`](native/bhop_shust_extension.json) | Box | Box
[`bhop_shutdown2`](native/bhop_shutdown2.json) | Reshaped | Reshaped
[`bhop_skaebne`](native/bhop_skaebne.json) | Box | Box
[`bhop_so_lazy`](native/bhop_so_lazy.json) | Reshaped | Reshaped
[`bhop_stoitnamalchika`](native/bhop_stoitnamalchika.json) | Reshaped | Reshaped
[`bhop_strafe_comjump2`](native/bhop_strafe_comjump2.json) | Reshaped | Reshaped
[`bhop_strafearena2`](native/bhop_strafearena2.json) | — | Box
[`bhop_strafestrafestrafe`](native/bhop_strafestrafestrafe.json) | Box | Box
[`bhop_telehop_theory`](native/bhop_telehop_theory.json) | Box | Box
[`bhop_tequila`](native/bhop_tequila.json) | Reshaped | Box
[`bhop_thc_gold`](native/bhop_thc_gold.json) | Reshaped | Reshaped
[`bhop_the_journey_lyned6`](native/bhop_the_journey_lyned6.json) | Reshaped | Reshaped
[`bhop_toc`](native/bhop_toc.json) | Box | Box
[`bhop_tomb`](native/bhop_tomb.json) | Box | Box
[`bhop_torture`](native/bhop_torture.json) | Box | Box
[`bhop_torture_hard`](native/bhop_torture_hard.json) | Box | Box
[`bhop_toxic`](native/bhop_toxic.json) | Box | Box
[`bhop_treason_speedrun`](native/bhop_treason_speedrun.json) | Reshaped | Reshaped
[`bhop_tumi`](native/bhop_tumi.json) | — | Box
[`bhop_uncanny`](native/bhop_uncanny.json) | Box | Box
[`bhop_uncanny_easy`](native/bhop_uncanny_easy.json) | Reshaped | Reshaped
[`bhop_underground_crypt`](native/bhop_underground_crypt.json) | Reshaped | Reshaped
[`bhop_upward`](native/bhop_upward.json) | — | Reshaped
[`bhop_vacban`](native/bhop_vacban.json) | Reshaped | Reshaped
[`bhop_vagabond`](native/bhop_vagabond.json) | Reshaped | Reshaped
[`bhop_vanquished`](native/bhop_vanquished.json) | Reshaped | Box
[`bhop_velstand`](native/bhop_velstand.json) | Box | Box
[`bhop_viridis`](native/bhop_viridis.json) | Box | Box
[`bhop_waterfall_ez`](native/bhop_waterfall_ez.json) | Reshaped | Reshaped
[`bhop_wowslay_2`](native/bhop_wowslay_2.json) | Box | Box
[`bhop_wuyan`](native/bhop_wuyan.json) | Box | Box
[`bhop_xenon`](native/bhop_xenon.json) | Box | Box
[`bhop_ytt_cruma`](native/bhop_ytt_cruma.json) | Reshaped | Reshaped
[`bkz_azblock`](native/bkz_azblock.json) | Box | Box
[`bkz_junglebhop`](native/bkz_junglebhop.json) | Box | Box
[`deathrun_arctic`](native/deathrun_arctic.json) | — | Reshaped
[`deathrun_death`](native/deathrun_death.json) | Reshaped | Reshaped
[`deathrun_forest`](native/deathrun_forest.json) | — | Reshaped
[`deathrun_unique`](native/deathrun_unique.json) | Reshaped | Reshaped
[`hl_dev_control`](native/hl_dev_control.json) | Box | Box
[`kz_axn_croft`](native/kz_axn_croft.json) | Box | Box
[`kz_bhop_beginner`](native/kz_bhop_beginner.json) | Reshaped | Reshaped
[`kz_bhop_benchmark_preview`](native/kz_bhop_benchmark_preview.json) | Box | Box
[`kz_bhop_dementia`](native/kz_bhop_dementia.json) | — | Reshaped
[`kz_bhop_femto`](native/kz_bhop_femto.json) | Reshaped | Reshaped
[`kz_bhop_redmanschest`](native/kz_bhop_redmanschest.json) | Box | Box
[`kz_bhop_yonkoma_preview`](native/kz_bhop_yonkoma_preview.json) | Box | Box
[`kz_bhop_zigzag`](native/kz_bhop_zigzag.json) | Reshaped | Reshaped
[`kz_bkz_goldbhop_v2`](native/kz_bkz_goldbhop_v2.json) | Box | Box
[`kz_bkz_volcanobhop`](native/kz_bkz_volcanobhop.json) | Reshaped | Reshaped
[`kz_cd_bhop`](native/kz_cd_bhop.json) | Reshaped | Reshaped
[`kz_cg_venice`](native/kz_cg_venice.json) | Box | Box
[`kz_cg_wildwesthop`](native/kz_cg_wildwesthop.json) | Reshaped | Reshaped
[`kz_cnd_flasherhop`](native/kz_cnd_flasherhop.json) | Box | Box
[`kz_endo_topspeed`](native/kz_endo_topspeed.json) | Box | Box
[`kz_fu_darkhop`](native/kz_fu_darkhop.json) | Reshaped | Reshaped
[`kz_ivns_royalflush`](native/kz_ivns_royalflush.json) | Reshaped | Reshaped
[`kz_kzcn_riverhop`](native/kz_kzcn_riverhop.json) | Box | Box
[`kz_mam6ahop`](native/kz_mam6ahop.json) | Reshaped | Reshaped
[`kz_notkz_namek2`](native/kz_notkz_namek2.json) | Reshaped | Reshaped
[`kz_notkz_namek3`](native/kz_notkz_namek3.json) | Reshaped | Reshaped
[`kz_satomi`](native/kz_satomi.json) | Box | Box
[`kz_speedrun_revived_v1`](native/kz_speedrun_revived_v1.json) | Box | Box
[`kz_speedrun_simplecity`](native/kz_speedrun_simplecity.json) | Box | Box
[`kz_stk_bhopdown`](native/kz_stk_bhopdown.json) | Box | Box
[`kz_unkm_bhop_easy`](native/kz_unkm_bhop_easy.json) | — | Box
[`kz_unkm_bhop_medium`](native/kz_unkm_bhop_medium.json) | — | Box
[`kz_unkm_blackjump`](native/kz_unkm_blackjump.json) | Box | Box
[`kzls_bhop_temple`](native/kzls_bhop_temple.json) | Box | Box
[`slide_v4rious`](native/slide_v4rious.json) | Reshaped | Reshaped
[`smk_trainstation`](native/smk_trainstation.json) | Reshaped | Reshaped
[`speedrun_artakey`](native/speedrun_artakey.json) | Box | Box
[`speedrun_backrooms`](native/speedrun_backrooms.json) | Box | Box
[`speedrun_trasher2`](native/speedrun_trasher2.json) | Box | Box
[`uss_tubiega_bhop`](native/uss_tubiega_bhop.json) | Box | Box
[`ztricks`](native/ztricks.json) | Box | Box

### Other public zones (44)

[Download table: Other public zones JSON by timer](OTHER.md)


#### Other public zones · Unrated (44)

Map · Native JSON | Shavit-Surf-Timer | bhoptimer
---|---|---
[`agtricks`](native/agtricks.json) | — | —
[`df_bug-apindf`](native/df_bug-apindf.json) | — | —
[`df_cavernish`](native/df_cavernish.json) | — | —
[`df_dfwc2017-6`](native/df_dfwc2017-6.json) | — | —
[`df_f1o_m1`](native/df_f1o_m1.json) | — | —
[`df_ghost-strafe7`](native/df_ghost-strafe7.json) | — | —
[`df_hgb-nye2`](native/df_hgb-nye2.json) | — | —
[`df_hgb-tofu`](native/df_hgb-tofu.json) | — | —
[`df_kool_airflow`](native/df_kool_airflow.json) | — | —
[`df_kool_haster03`](native/df_kool_haster03.json) | — | —
[`df_kool_m2`](native/df_kool_m2.json) | — | —
[`df_kool_rs`](native/df_kool_rs.json) | — | —
[`df_kool_ub`](native/df_kool_ub.json) | — | —
[`df_molendinum`](native/df_molendinum.json) | — | —
[`df_new2defrag`](native/df_new2defrag.json) | — | —
[`df_nib-strafe3`](native/df_nib-strafe3.json) | — | —
[`df_nood-adr`](native/df_nood-adr.json) | — | —
[`df_nood-charon`](native/df_nood-charon.json) | — | —
[`df_nood-inder`](native/df_nood-inder.json) | — | —
[`df_ori-dorado`](native/df_ori-dorado.json) | — | —
[`df_parkourushi`](native/df_parkourushi.json) | — | —
[`df_rek-dire`](native/df_rek-dire.json) | — | —
[`df_sdc-uk_26`](native/df_sdc-uk_26.json) | — | —
[`df_tenuous`](native/df_tenuous.json) | — | —
[`df_yungstrafe08`](native/df_yungstrafe08.json) | — | —
[`df_zeel-exzeel`](native/df_zeel-exzeel.json) | — | —
[`df_zeel-recapture`](native/df_zeel-recapture.json) | — | —
[`hl_ag_bhop_master`](native/hl_ag_bhop_master.json) | — | —
[`hl_destructo_hops`](native/hl_destructo_hops.json) | — | —
[`hl_fdc_dopjump`](native/hl_fdc_dopjump.json) | — | —
[`ispy`](native/ispy.json) | — | —
[`kz_8b1_hellinashop`](native/kz_8b1_hellinashop.json) | — | —
[`kz_anubis`](native/kz_anubis.json) | — | —
[`kz_bhop_avantura`](native/kz_bhop_avantura.json) | — | —
[`kz_bhop_goldhop`](native/kz_bhop_goldhop.json) | — | —
[`kz_cellblock`](native/kz_cellblock.json) | — | —
[`kz_christmas`](native/kz_christmas.json) | — | —
[`kz_iripino`](native/kz_iripino.json) | — | —
[`kz_secret_temple`](native/kz_secret_temple.json) | — | —
[`kz_slidebober`](native/kz_slidebober.json) | — | —
[`kz_swords2`](native/kz_swords2.json) | — | —
[`rj_bolt`](native/rj_bolt.json) | — | —
[`ts_rookie`](native/ts_rookie.json) | — | —
[`what_is_this`](native/what_is_this.json) | — | —
