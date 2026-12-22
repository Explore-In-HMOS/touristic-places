# Touristic Places Application

UI-only travel demo for the watch. An animated splash (earth and plane) leads to a home menu with "Places to visit", "Notes" and "Favorites". Places and Favorites are searchable card lists of dummy places (Efes, Pamukkale, Li River and others); Notes shows two sample notes with swipe edit/delete actions and an add page. Except search, the buttons have no logic: nothing is saved and the heart icons only toggle. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

|  |  |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with `routerMap` (`profile/route_map.json`) |
| SDK | HarmonyOS 5.0.2(14), compatible (`build-profile.json5`); hvigor model 5.0.2 |
| Kits | ArkUI only |
| Permissions | None |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| entry/src/main/ets/pages/SplashPage.ets | Entry page (loaded by `EntryAbility`): animation, `@Provide('mainStack')` `Navigation`, pushes `HomePage` after 5 s |
| entry/src/main/ets/pages/HomePage.ets, PlacesPage.ets, FavoritesPage.ets, NotesPage.ets, AddNotePage.ets | `NavDestination` pages registered in `route_map.json` |
| entry/src/main/ets/model/, viewmodel/ | Dummy places, favorites and notes; name/city search filter |
| entry/src/main/ets/components/ | `AnimatedText`, `PlacesCardComponent`, `FavoriteCard`, `NotesListComponent`, `SearchBar` |
| entry/src/main/ets/ui/, core/ | Second, unreachable "Around Me" menu (Museums, Restaurants with `ArcList`); no page or route opens it |
| entry/src/main/resources/base/media/, rawfile/ | Place photos and icons |

## Gotchas

- `FavoriteCard` toggles between `/icons/fav.png` and `/icons/full_fav.png`, paths that do not exist; `PlacesCardComponent` uses `$r('app.media.fav')` correctly.
- In `ui/`, `SingleMenuItem` pushes routes like `ui/pages/MuseumDetailPage`, which the `PagesMap` builder in `ui/pages/Index.ets` does not handle.

## Build and run

1. Open the repository root in DevEco Studio 5.0 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a Huawei watch or the wearable emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
