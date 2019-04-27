(I'm aware this layout is not optimal – I'm on it – [@felixrabe](https://github.com/felixrabe).)

This is a list of features and related crates outside [the scope of winit](https://github.com/rust-windowing/winit/blob/master/FEATURES.md) – features that newcomers to winit might expect to be provided by winit itself, and crates that fit well together with winit.


## GUI programming

### conrod — 2D GUI library from the [Piston](https://www.piston.rs/) game engine project

[![crates.io](https://img.shields.io/crates/v/conrod.svg)](https://crates.io/crates/conrod)
[![lib.rs](https://img.shields.io/badge/lib.rs-conrod-%2384f.svg)](https://lib.rs/crates/conrod)
[![docs.rs](https://docs.rs/conrod/badge.svg)](https://docs.rs/conrod)
[![GitHub last commit](https://img.shields.io/github/last-commit/PistonDevelopers/conrod.svg?logo=github)](https://github.com/PistonDevelopers/conrod)
![License](https://img.shields.io/crates/l/conrod.svg)

### conrod_winit — winit support code for conrod

[![crates.io](https://img.shields.io/crates/v/conrod_winit.svg)](https://crates.io/crates/conrod_winit)
[![lib.rs](https://img.shields.io/badge/lib.rs-conrod_winit-%2384f.svg)](https://lib.rs/crates/conrod_winit)
[![docs.rs](https://docs.rs/conrod_winit/badge.svg)](https://docs.rs/conrod_winit)
[![GitHub last commit](https://img.shields.io/github/last-commit/PistonDevelopers/conrod.svg?logo=github)](https://github.com/PistonDevelopers/conrod/tree/master/backends/conrod_winit)
![License](https://img.shields.io/crates/l/conrod_winit.svg)

### imgui — Bindings for [dear imgui](https://github.com/ocornut/imgui)

[![crates.io](https://img.shields.io/crates/v/imgui.svg)](https://crates.io/crates/imgui)
[![lib.rs](https://img.shields.io/badge/lib.rs-imgui-%2384f.svg)](https://lib.rs/crates/imgui)
[![docs.rs](https://docs.rs/imgui/badge.svg)](https://docs.rs/imgui)
[![GitHub last commit](https://img.shields.io/github/last-commit/Gekkio/imgui-rs.svg?logo=github)](https://github.com/Gekkio/imgui-rs)
![License](https://img.shields.io/crates/l/imgui.svg)

### imgui-winit-support — winit support code for imgui

[![crates.io](https://img.shields.io/crates/v/imgui-winit-support.svg)](https://crates.io/crates/imgui-winit-support)
[![lib.rs](https://img.shields.io/badge/lib.rs-imgui--winit--support-%2384f.svg)](https://lib.rs/crates/imgui-winit-support)
[![docs.rs](https://docs.rs/imgui-winit-support/badge.svg)](https://docs.rs/imgui-winit-support)
[![GitHub last commit](https://img.shields.io/github/last-commit/Gekkio/imgui-rs.svg?logo=github)](https://github.com/Gekkio/imgui-rs/tree/master/imgui-winit-support)
![License](https://img.shields.io/crates/l/imgui-winit-support.svg)


## winit + OpenGL

### glutin — OpenGL context creation library

[![crates.io](https://img.shields.io/crates/v/glutin.svg)](https://crates.io/crates/glutin)
[![lib.rs](https://img.shields.io/badge/lib.rs-glutin-%2384f.svg)](https://lib.rs/crates/glutin)
[![docs.rs](https://docs.rs/glutin/badge.svg)](https://docs.rs/glutin)
[![GitHub last commit](https://img.shields.io/github/last-commit/rust-windowing/glutin.svg?logo=github)](https://github.com/rust-windowing/glutin)
![License](https://img.shields.io/crates/l/glutin.svg)


## winit + Vulkan

### [vulkano](https://vulkano.rs/) — Safe wrapper around the Vulkan API

[![crates.io](https://img.shields.io/crates/v/vulkano.svg)](https://crates.io/crates/vulkano)
[![lib.rs](https://img.shields.io/badge/lib.rs-vulkano-%2384f.svg)](https://lib.rs/crates/vulkano)
[![docs.rs](https://docs.rs/vulkano/badge.svg)](https://docs.rs/vulkano)
[![GitHub last commit](https://img.shields.io/github/last-commit/vulkano-rs/vulkano.svg?logo=github)](https://github.com/vulkano-rs/vulkano)
![License](https://img.shields.io/crates/l/vulkano.svg)

### vulkano-win — Link between vulkano and winit

[![crates.io](https://img.shields.io/crates/v/vulkano-win.svg)](https://crates.io/crates/vulkano-win)
[![lib.rs](https://img.shields.io/badge/lib.rs-vulkano--win-%2384f.svg)](https://lib.rs/crates/vulkano-win)
[![docs.rs](https://docs.rs/vulkano-win/badge.svg)](https://docs.rs/vulkano-win)
[![GitHub last commit](https://img.shields.io/github/last-commit/vulkano-rs/vulkano.svg?logo=github)](https://github.com/vulkano-rs/vulkano/tree/master/vulkano-win)
![License](https://img.shields.io/crates/l/vulkano-win.svg)

### gfx-hal — Main crate of gfx-rs — High-performance, bindless graphics API

[![crates.io](https://img.shields.io/crates/v/gfx-hal.svg)](https://crates.io/crates/gfx-hal)
[![lib.rs](https://img.shields.io/badge/lib.rs-gfx--hal-%2384f.svg)](https://lib.rs/crates/gfx-hal)
[![docs.rs](https://docs.rs/gfx-hal/badge.svg)](https://docs.rs/gfx-hal)
[![GitHub last commit](https://img.shields.io/github/last-commit/gfx-rs/gfx.svg?logo=github)](https://github.com/gfx-rs/gfx)
![License](https://img.shields.io/crates/l/gfx-hal.svg)

### gfx-backend-vulkan — Vulkan backend for gfx-hal

[![crates.io](https://img.shields.io/crates/v/gfx-backend-vulkan.svg)](https://crates.io/crates/gfx-backend-vulkan)
[![lib.rs](https://img.shields.io/badge/lib.rs-gfx--backend--vulkan-%2384f.svg)](https://lib.rs/crates/gfx-backend-vulkan)
[![docs.rs](https://docs.rs/gfx-backend-vulkan/badge.svg)](https://docs.rs/gfx-backend-vulkan)
[![GitHub last commit](https://img.shields.io/github/last-commit/gfx-rs/gfx.svg?logo=github)](https://github.com/gfx-rs/gfx/tree/master/src/backend/vulkan)
![License](https://img.shields.io/crates/l/gfx-backend-vulkan.svg)


## winit++

### tinyfiledialogs — Bindings for the [tinyfiledialogs](https://sourceforge.net/projects/tinyfiledialogs/) library

[![crates.io](https://img.shields.io/crates/v/tinyfiledialogs.svg)](https://crates.io/crates/tinyfiledialogs)
[![lib.rs](https://img.shields.io/badge/lib.rs-tinyfiledialogs-%2384f.svg)](https://lib.rs/crates/tinyfiledialogs)
[![docs.rs](https://docs.rs/tinyfiledialogs/badge.svg)](https://docs.rs/tinyfiledialogs)
[![GitHub last commit](https://img.shields.io/github/last-commit/jdm/tinyfiledialogs-rs.svg?logo=github)](https://github.com/jdm/tinyfiledialogs-rs)
![License](https://img.shields.io/crates/l/tinyfiledialogs.svg)

tinyfiledialogs also provides platform-native dialogs unrelated to files, such as (password) input and color chooser.


## Related libraries that do not (!) use winit

### [gtk](https://gtk-rs.org/) — Bindings for [GTK+](https://www.gtk.org/)

[![crates.io](https://img.shields.io/crates/v/gtk.svg)](https://crates.io/crates/gtk)
[![lib.rs](https://img.shields.io/badge/lib.rs-gtk-%2384f.svg)](https://lib.rs/crates/gtk)
[![docs.rs](https://docs.rs/gtk/badge.svg)](https://docs.rs/gtk)
[![GitHub last commit](https://img.shields.io/github/last-commit/gtk-rs/gtk.svg?logo=github)](https://github.com/gtk-rs/gtk)
![License](https://img.shields.io/crates/l/gtk.svg)

GTK+ provides its own windowing facilities.

### relm — GTK+-based GUI library inspired by Elm

[![crates.io](https://img.shields.io/crates/v/relm.svg)](https://crates.io/crates/relm)
[![lib.rs](https://img.shields.io/badge/lib.rs-relm-%2384f.svg)](https://lib.rs/crates/relm)
[![docs.rs](https://docs.rs/relm/badge.svg)](https://docs.rs/relm)
[![GitHub last commit](https://img.shields.io/github/last-commit/antoyo/relm.svg?logo=github)](https://github.com/antoyo/relm)
![License](https://img.shields.io/crates/l/relm.svg)

GTK+ provides its own windowing facilities.


## (WIP) Features omitted from winit 1.0

... that might make candidates for inclusion in later releases, e.g. system tray / notification area / notifications – ??? (something like a winit-contrib or winit-extras crate - or there might already exist crates for that).


## Resources related to Rust GUI programming

-   Crates in category "GUI" on [crates.io](https://crates.io/categories/gui) and [lib.rs](https://lib.rs/gui).
-   Crates using keyword "GUI" on [crates.io](https://crates.io/keywords/gui) and [lib.rs](https://lib.rs/keywords/gui).
-   https://github.com/rust-unofficial/awesome-rust/blob/master/README.md#gui.
-   https://areweguiyet.com/ – does not list winit and glutin yet.
-   https://rust-lang-nursery.github.io/rust-cookbook/  – has no GUI programming section yet.
-   https://www.reddit.com/r/rust/comments/bhrp4z/rust_gui_comparison/

(TODO: Maybe add links to some recent and interesting discussions on the Rust forums and Reddit.)