This is a list of features and related crates outside [the scope of winit](https://github.com/rust-windowing/winit/blob/master/FEATURES.md) – features that newcomers to winit might expect to be provided by winit itself, and crates that fit well together with winit.

Also see the [list of crates depending on winit at crates.io](https://crates.io/crates/winit/reverse_dependencies).

For examples of applications using winit, see the [list of software that uses winit](https://github.com/rust-windowing/winit/wiki/Software-that-uses-winit).

[GUI programming](#gui-programming) \
[winit + WebGPU](#winit--webgpu) \
[winit + OpenGL](#winit--opengl) \
[winit + Vulkan](#winit--vulkan) \
[winit++](#winit) \
[(WIP) Features omitted from winit 1.0](#wip-features-omitted-from-winit-10) \
[Resources related to Rust GUI programming](#resources-related-to-rust-gui-programming)


# GUI programming

### conrod · <sub>[![crates.io](https://img.shields.io/crates/v/conrod.svg)](https://crates.io/crates/conrod) [![docs.rs](https://docs.rs/conrod/badge.svg)](https://docs.rs/conrod) [![License](https://img.shields.io/crates/l/conrod.svg)](https://github.com/PistonDevelopers/conrod)</sub>

2D GUI library from the [Piston](https://www.piston.rs/) game engine project.

### conrod_winit · <sub>[![crates.io](https://img.shields.io/crates/v/conrod_winit.svg)](https://crates.io/crates/conrod_winit) [![docs.rs](https://docs.rs/conrod_winit/badge.svg)](https://docs.rs/conrod_winit) [![License](https://img.shields.io/crates/l/conrod_winit.svg)](https://github.com/PistonDevelopers/conrod/tree/master/backends/conrod_winit)</sub>

winit support code for conrod.

### imgui · <sub>[![crates.io](https://img.shields.io/crates/v/imgui.svg)](https://crates.io/crates/imgui) [![docs.rs](https://docs.rs/imgui/badge.svg)](https://docs.rs/imgui) [![License](https://img.shields.io/crates/l/imgui.svg)](https://github.com/Gekkio/imgui-rs)</sub>

Bindings for [dear imgui](https://github.com/ocornut/imgui).

### imgui-winit-support · <sub>[![crates.io](https://img.shields.io/crates/v/imgui-winit-support.svg)](https://crates.io/crates/imgui-winit-support) [![docs.rs](https://docs.rs/imgui-winit-support/badge.svg)](https://docs.rs/imgui-winit-support) [![License](https://img.shields.io/crates/l/imgui-winit-support.svg)](https://github.com/Gekkio/imgui-rs/tree/master/imgui-winit-support)</sub>

winit support code for imgui.


## (non-winit) [GTK](https://www.gtk.org/) based libraries

These do _not_ use winit, as GTK provides its own windowing facilities. GTK itself is licensed under the [GNU LGPL 2.1+](https://gitlab.gnome.org/GNOME/gtk#licensing-terms) (see [COPYING](https://gitlab.gnome.org/GNOME/gtk/blob/master/COPYING)).


### [gtk](https://gtk-rs.org/) · <sub>[![crates.io](https://img.shields.io/crates/v/gtk.svg)](https://crates.io/crates/gtk) [![docs.rs](https://docs.rs/gtk/badge.svg)](https://docs.rs/gtk) [![License](https://img.shields.io/crates/l/gtk.svg)](https://github.com/gtk-rs/gtk)</sub>

Bindings for GTK.


### relm · <sub>[![crates.io](https://img.shields.io/crates/v/relm.svg)](https://crates.io/crates/relm) [![docs.rs](https://docs.rs/relm/badge.svg)](https://docs.rs/relm) [![License](https://img.shields.io/crates/l/relm.svg)](https://github.com/antoyo/relm)</sub>

GTK-based GUI library inspired by Elm.


## (non-winit) [Qt](https://www.qt.io/) based libraries

Qt provides its own windowing facilities. Crates based on Qt therefore do _not_ use winit. For details on Qt licensing, see https://www.qt.io/licensing/.

As of April 2019, no Qt crate seems to be widely used. You might find the following searches useful:

-   DuckDuckGo: [rust lang qt](https://duckduckgo.com/?q=rust+lang+qt)
-   crates.io: [qt](https://crates.io/search?q=qt)
-   lib.rs: [qt](https://lib.rs/search?q=qt)

# winit + WebGPU

### wgpu · <sub>[![crates.io](https://img.shields.io/crates/v/wgpu.svg)](https://crates.io/crates/wgpu) [![docs.rs](https://docs.rs/wgpu/badge.svg)](https://docs.rs/wgpu) [![License](https://img.shields.io/crates/l/wgpu.svg)](https://github.com/gfx-rs/wgpu)</sub>

While `wgpu` doesn't provide explicit `winit` support, the two can be linked via their shared dependency, `raw-window-handle`.


# winit + OpenGL

### glutin · <sub>[![crates.io](https://img.shields.io/crates/v/glutin.svg)](https://crates.io/crates/glutin) [![docs.rs](https://docs.rs/glutin/badge.svg)](https://docs.rs/glutin) [![License](https://img.shields.io/crates/l/glutin.svg)](https://github.com/rust-windowing/glutin)</sub>

OpenGL context creation library.


# winit + Vulkan

### [vulkano](https://vulkano.rs/) · <sub>[![crates.io](https://img.shields.io/crates/v/vulkano.svg)](https://crates.io/crates/vulkano) [![docs.rs](https://docs.rs/vulkano/badge.svg)](https://docs.rs/vulkano) [![License](https://img.shields.io/crates/l/vulkano.svg)](https://github.com/vulkano-rs/vulkano)</sub>

Safe wrapper around the Vulkan API.

### vulkano-win · <sub>[![crates.io](https://img.shields.io/crates/v/vulkano-win.svg)](https://crates.io/crates/vulkano-win) [![docs.rs](https://docs.rs/vulkano-win/badge.svg)](https://docs.rs/vulkano-win) [![License](https://img.shields.io/crates/l/vulkano-win.svg)](https://github.com/vulkano-rs/vulkano/tree/master/vulkano-win)</sub>

Link between vulkano and winit.

### gfx-hal · <sub>[![crates.io](https://img.shields.io/crates/v/gfx-hal.svg)](https://crates.io/crates/gfx-hal) [![docs.rs](https://docs.rs/gfx-hal/badge.svg)](https://docs.rs/gfx-hal) [![License](https://img.shields.io/crates/l/gfx-hal.svg)](https://github.com/gfx-rs/gfx)</sub>

Main crate of gfx-rs · High-performance, bindless graphics API.

### gfx-backend-vulkan · <sub>[![crates.io](https://img.shields.io/crates/v/gfx-backend-vulkan.svg)](https://crates.io/crates/gfx-backend-vulkan) [![docs.rs](https://docs.rs/gfx-backend-vulkan/badge.svg)](https://docs.rs/gfx-backend-vulkan) [![License](https://img.shields.io/crates/l/gfx-backend-vulkan.svg)](https://github.com/gfx-rs/gfx/tree/master/src/backend/vulkan)</sub>

Vulkan backend for gfx-hal.


# winit++

### tinyfiledialogs · <sub>[![crates.io](https://img.shields.io/crates/v/tinyfiledialogs.svg)](https://crates.io/crates/tinyfiledialogs) [![docs.rs](https://docs.rs/tinyfiledialogs/badge.svg)](https://docs.rs/tinyfiledialogs) [![License](https://img.shields.io/crates/l/tinyfiledialogs.svg)](https://github.com/jdm/tinyfiledialogs-rs)</sub>

Bindings for the [tinyfiledialogs](https://sourceforge.net/projects/tinyfiledialogs/) library.

tinyfiledialogs also provides platform-native dialogs unrelated to files, such as (password) input and color chooser.


# (WIP) Features omitted from winit 1.0

... that might make candidates for inclusion in later releases, e.g. system tray / notification area / notifications – ??? (something like a winit-contrib or winit-extras crate - or there might already exist crates for that).


# Resources related to Rust GUI programming

-   [A Guide to Rust Graphics Libraries (May 2019)](https://wiki.alopex.li/AGuideToRustGraphicsLibraries2019)
-   Crates in category "GUI" on [crates.io](https://crates.io/categories/gui) and [lib.rs](https://lib.rs/gui).
-   Crates using keyword "GUI" on [crates.io](https://crates.io/keywords/gui) and [lib.rs](https://lib.rs/keywords/gui).
-   https://github.com/rust-unofficial/awesome-rust/blob/master/README.md#gui.
-   https://readrust.net/games-and-graphics/
-   https://areweguiyet.com/ – does not list winit and glutin yet.
-   https://rust-lang-nursery.github.io/rust-cookbook/  – has no GUI programming section yet.
-   https://www.reddit.com/r/rust/comments/bhrp4z/rust_gui_comparison/

(TODO: Maybe add links to some recent and interesting discussions on the Rust forums and Reddit.)