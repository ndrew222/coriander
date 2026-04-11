# TODO: GTK3 Port of Coriander

This document provides a granular, step-by-step breakdown of the work required to port Coriander from GNOME 2 / GTK2 to GTK3. Tasks are ordered so that each phase produces a buildable (or at least partially compilable) result before the next phase begins.

See also:
- `PORT_ASSESSMENT.MD` — background on why GTK3 was chosen
- `REF.MD` — reference links for every topic below
- `SKILLS.MD` — learning guide for developers new to these technologies

---

## Phase 0 — Environment Setup

Before touching any code, set up a development environment where you can build Coriander and see compiler output.

- [ ] **0.1** Install a modern Linux distribution (Ubuntu 22.04 LTS or Fedora 39+ recommended).
- [ ] **0.2** Install build tools:
  ```
  sudo apt install build-essential autoconf automake libtool pkg-config
  ```
- [ ] **0.3** Install GTK3 development headers:
  ```
  sudo apt install libgtk-3-dev
  ```
- [ ] **0.4** Install remaining Coriander dependencies:
  ```
  sudo apt install libraw1394-dev libdc1394-dev libsdl2-dev libxv-dev libftplib-dev
  ```
- [ ] **0.5** Clone (or use the existing copy of) the repository and confirm it is in a known state:
  ```
  git status
  ```
- [ ] **0.6** Attempt `./autogen.sh && ./configure` and record every error. This baseline output will tell you exactly which libraries are missing.
- [ ] **0.7** Install Glade 3 (the UI designer):
  ```
  sudo apt install glade
  ```

---

## Phase 1 — Update the Build System

The build system (`configure.in`, `Makefile.am`) currently looks for `libgnomeui-2.0`. All references to GNOME 2 must be replaced with GTK3.

**Files:** `configure.in`, `src/Makefile.am`

- [ ] **1.1** In `configure.in`, find the line:
  ```
  pkg_modules="libgnomeui-2.0"
  ```
  Replace it with:
  ```
  pkg_modules="gtk+-3.0"
  ```
- [ ] **1.2** In `configure.in`, remove or replace the `AM_GLIB_GNU_GETTEXT` macro. Use `IT_PROG_INTLTOOL` or plain `gettext` instead, or remove i18n support temporarily if it blocks progress.
- [ ] **1.3** In `src/Makefile.am`, confirm that `@PACKAGE_CFLAGS@` and `@PACKAGE_LIBS@` are still referenced in `INCLUDES` and `coriander_LDADD`. These will now pick up GTK3 flags automatically.
- [ ] **1.4** Remove the `-lgthread-2.0` link flag from `coriander_LDADD` — this is a GNOME 2 / old GLib artifact. Thread support is built into GLib 2.32+.
- [ ] **1.5** Run `./autogen.sh && ./configure` and confirm `configure` now finds `gtk+-3.0` without error.
- [ ] **1.6** Run `make` and collect the full list of compiler errors. These are the roadmap for Phases 2–6.

---

## Phase 2 — Remove GNOME 2 Initialisation

The `main()` function starts the application using GNOME 2 APIs. These must be replaced with plain GTK3 equivalents.

**File:** `src/main.c`

- [ ] **2.1** In `src/coriander.h`, replace:
  ```c
  #include <gnome.h>
  ```
  with:
  ```c
  #include <gtk/gtk.h>
  #include <glib.h>
  ```
- [ ] **2.2** In `src/main.c`, replace the call:
  ```c
  gnome_program_init (PACKAGE, VERSION, LIBGNOMEUI_MODULE,
                      argc, argv,
                      GNOME_PARAM_APP_DATADIR, PACKAGE_DATA_DIR,
                      NULL);
  ```
  with:
  ```c
  gtk_init (&argc, &argv);
  ```
- [ ] **2.3** The `PACKAGE_DATA_DIR` macro was provided by GNOME 2's build machinery. Check if `coriander` uses it elsewhere (pixmap loading in `src/support.c`). If so, define it yourself in `configure.in`:
  ```
  AC_DEFINE_UNQUOTED(PACKAGE_DATA_DIR, "${datadir}", [Data directory])
  ```
- [ ] **2.4** Remove `#include <libgnomeui/libgnomeui.h>` or any `<gnome.h>` includes from all other source files that have them.
- [ ] **2.5** Rebuild and confirm `main.c` compiles cleanly.

---

## Phase 3 — Replace GNOME 2 Config System with GKeyFile

All preferences are read and written through `gnome_config_get_*` and `gnome_config_set_*`. These must be replaced with GLib's `GKeyFile` API, which stores data in standard INI-format files.

**Files:** `src/preferences.c`, `src/callbacks.c`, `src/build_menus.c`

- [ ] **3.1** Learn the `GKeyFile` API (see `REF.MD` → GLib GKeyFile). Key functions:
  - `g_key_file_new()` / `g_key_file_free()`
  - `g_key_file_load_from_file()` / `g_key_file_save_to_file()`
  - `g_key_file_get_integer()` / `g_key_file_set_integer()`
  - `g_key_file_get_double()` / `g_key_file_set_double()`
  - `g_key_file_get_string()` / `g_key_file_set_string()`
- [ ] **3.2** In `src/preferences.c`, rewrite `LoadConfigFile()`:
  - Create a `GKeyFile *kf`.
  - Load from `g_build_filename(g_get_user_config_dir(), "coriander", "config.ini", NULL)`.
  - Replace each `gnome_config_get_int("coriander/section/key=default")` with `g_key_file_get_integer(kf, "section", "key", NULL)` and supply a fallback for missing keys via `GError`.
  - There are approximately 30 `gnome_config_get_*` calls in `preferences.c` — replace them all.
- [ ] **3.3** In `src/preferences.c`, add a `SaveConfigFile()` function that writes all preferences back to the same file using `g_key_file_set_*` and `g_key_file_save_to_file()`.
- [ ] **3.4** In `src/callbacks.c`, replace every pair of:
  ```c
  gnome_config_set_*(key, value);
  gnome_config_sync();
  ```
  with a call to `SaveConfigFile()` (written in step 3.3). There are approximately 25 such pairs.
- [ ] **3.5** In `src/build_menus.c`, replace the two remaining `gnome_config_set_int` / `gnome_config_sync` calls similarly.
- [ ] **3.6** Rebuild and confirm that all `gnome_config_*` errors are resolved.

---

## Phase 4 — Replace Deprecated GTK2 Object / Memory API

GTK3 removed the old `GtkObject` base class, `gtk_object_set_data_full`, and the `GtkDestroyNotify` typedef. These must be replaced with their GObject equivalents.

**Files:** `src/build_frames.c`, `src/build_menus.c`, `src/build_ranges.c`, `src/build_windows.c`, `src/interface.c`

- [ ] **4.1** Replace every occurrence of:
  ```c
  gtk_object_set_data_full (GTK_OBJECT (widget), key, data, (GtkDestroyNotify) gtk_widget_unref);
  ```
  with:
  ```c
  g_object_set_data_full (G_OBJECT (widget), key, data, (GDestroyNotify) g_object_unref);
  ```
  There are approximately 94 such occurrences across the files listed above.
- [ ] **4.2** Replace every occurrence of `gtk_widget_ref (widget)` with `g_object_ref (widget)`.
- [ ] **4.3** Replace every occurrence of `gtk_widget_unref (widget)` with `g_object_unref (widget)`.
- [ ] **4.4** Replace the typedef `GtkDestroyNotify` with `GDestroyNotify` wherever it appears explicitly.
- [ ] **4.5** Rebuild and confirm that all `GtkObject` / `gtk_object_*` errors are gone.

---

## Phase 5 — Replace Removed GTK2 Widgets

Several widget types were removed entirely in GTK3. Each must be replaced with a supported equivalent.

### 5A — GtkOptionMenu → GtkComboBoxText

`GtkOptionMenu` was removed in GTK3. The simplest replacement is `GtkComboBoxText`.

**Files:** `src/build_menus.c` (59 occurrences), `src/build_ranges.c` (2), `src/update_frames.c` (3), `src/update_ranges.c` (1), `src/interface.c` (40)

- [ ] **5A.1** Understand the pattern:
  - Old: `gtk_option_menu_new()` → `gtk_menu_new()` → `gtk_menu_item_new_with_label()` → `gtk_menu_shell_append()` → `gtk_option_menu_set_menu()` → `gtk_option_menu_set_history()`
  - New: `gtk_combo_box_text_new()` → `gtk_combo_box_text_append_text()` → `gtk_combo_box_set_active()`
- [ ] **5A.2** In `src/build_menus.c`, replace each menu-building function that creates an option menu. Start with `BuildTriggerModeMenu()` as a template, then apply the same pattern to the remaining ~15 menu-builder functions.
- [ ] **5A.3** Update all signal handlers that were connected with `"activate"` on `GtkMenuItem`. The `GtkComboBoxText` equivalent signal is `"changed"` on the combo box itself. Update the signal connections in `src/callbacks.c` accordingly.
- [ ] **5A.4** Update all `gtk_option_menu_get_history()` calls to `gtk_combo_box_get_active()`.
- [ ] **5A.5** Replace the remaining occurrences in `src/build_ranges.c`, `src/update_frames.c`, and `src/update_ranges.c`.
- [ ] **5A.6** Address the 40 occurrences in `src/interface.c` (see Phase 7 for how `interface.c` is handled).

### 5B — GtkHScale / GtkVScale → GtkScale

- [ ] **5B.1** Replace `gtk_hscale_new(adjustment)` with `gtk_scale_new(GTK_ORIENTATION_HORIZONTAL, adjustment)`.
- [ ] **5B.2** Replace `gtk_vscale_new(adjustment)` with `gtk_scale_new(GTK_ORIENTATION_VERTICAL, adjustment)`.
- [ ] **5B.3** Replace `gtk_hscale_new_with_range(min, max, step)` with `gtk_scale_new_with_range(GTK_ORIENTATION_HORIZONTAL, min, max, step)`.

### 5C — GtkNotebook homogeneous tabs

- [ ] **5C.1** Remove the two calls to `gtk_notebook_set_homogeneous_tabs()` in `src/main.c`. This property no longer exists in GTK3; use CSS to achieve uniform tab sizing if needed (see `REF.MD` → GTK3 CSS).

### 5D — GnomeColorPicker → GtkColorButton

**File:** `src/build_frames.c`

- [ ] **5D.1** Replace `gnome_color_picker_set_i8(picker, r, g, b, a)` with `gtk_color_chooser_set_rgba(GTK_COLOR_CHOOSER(picker), &rgba)` where `rgba` is a `GdkRGBA` struct.
- [ ] **5D.2** In the UI file / `interface.c`, replace the `GnomeColorPicker` widget type with `GtkColorButton`.

### 5E — GnomeFileEntry → GtkFileChooserButton

**File:** `src/build_frames.c`

- [ ] **5E.1** Replace `gnome_file_entry_gtk_entry(GNOME_FILE_ENTRY(widget))` with `gtk_file_chooser_get_filename(GTK_FILE_CHOOSER(widget))`.
- [ ] **5E.2** In the UI file / `interface.c`, replace the `GnomeFileEntry` widget with `GtkFileChooserButton`.

---

## Phase 6 — Replace Deprecated GLib / GTK Utilities

### 6A — gtk_timeout_add → g_timeout_add

**File:** `src/main.c`

- [ ] **6A.1** Replace `gtk_timeout_add(interval, function, data)` with `g_timeout_add(interval, function, data)`.
- [ ] **6A.2** Replace `gtk_timeout_remove(id)` with `g_source_remove(id)`.

### 6B — gtk_widget_ref/unref (catch-all)

These were addressed in Phase 4, but a final scan is recommended.

- [ ] **6B.1** Run `grep -rn 'gtk_widget_ref\|gtk_widget_unref' src/` and confirm zero remaining occurrences.

---

## Phase 7 — Regenerate the UI (interface.c / coriander.glade)

The 4,932-line `src/interface.c` was automatically generated by Glade 2. It contains the full widget tree built in C code. GTK3 supports defining UI in XML (GtkBuilder format) and loading it at runtime, which replaces this generated file entirely.

- [ ] **7.1** Open `coriander.glade` in Glade 3 and attempt to import it. Glade will likely report many unsupported or unknown widgets (GNOME 2 widgets, deprecated GTK2 widgets). Note all warnings.
- [ ] **7.2** For each unsupported widget type in Glade, replace it with the GTK3 equivalent (same replacements as Phases 4–5 but applied in the Glade UI designer):
  - `GnomeColorPicker` → `GtkColorButton`
  - `GnomeFileEntry` → `GtkFileChooserButton`
  - `GtkOptionMenu` → `GtkComboBoxText`
  - `GtkHScale` / `GtkVScale` → `GtkScale`
- [ ] **7.3** Save the redesigned UI as a GtkBuilder XML file (e.g., `coriander.ui`).
- [ ] **7.4** In `src/main.c` (and wherever `create_*_window()` functions are called), replace the calls to generated `create_*()` functions with GtkBuilder loading:
  ```c
  GtkBuilder *builder = gtk_builder_new_from_file(PACKAGE_DATA_DIR "/coriander/coriander.ui");
  main_window = GTK_WIDGET(gtk_builder_get_object(builder, "main_window"));
  gtk_builder_connect_signals(builder, NULL);
  g_object_unref(builder);
  ```
- [ ] **7.5** Remove `src/interface.c` and `src/interface.h` from `src/Makefile.am` once they are no longer needed.
- [ ] **7.6** Add `coriander.ui` to the `data/` install target in `Makefile.am` so it is installed to `$(datadir)/coriander/`.
- [ ] **7.7** Update `src/support.c`'s `lookup_widget()` helper to use `gtk_builder_get_object()` instead of `g_object_get_data()`. The simplest approach is to make the `GtkBuilder` instance a module-level global.

---

## Phase 8 — Adapt the Display Thread (Cairo)

GTK3 removed the `GdkGC` (Graphics Context) drawing API. Drawing must now be done using Cairo inside a `draw` signal handler.

**Files:** `src/thread_display.c`, `src/tools.c`

- [ ] **8.1** In `src/tools.c`, find the one use of `GdkPixmap` (~line 874). Understand what it is doing (likely off-screen image composition). Replace with a `cairo_surface_t` or `GdkPixbuf` approach.
- [ ] **8.2** In `src/thread_display.c`, identify any remaining GDK2 drawing calls or `expose-event` signal connections.
- [ ] **8.3** If a `GtkDrawingArea` is used, connect to the `draw` signal (not the old `expose-event`) and paint using Cairo:
  ```c
  g_signal_connect(drawing_area, "draw", G_CALLBACK(on_draw), NULL);
  // in the callback:
  static gboolean on_draw(GtkWidget *w, cairo_t *cr, gpointer data) {
      gdk_cairo_set_source_pixbuf(cr, pixbuf, 0, 0);
      cairo_paint(cr);
      return FALSE;
  }
  ```
- [ ] **8.4** Confirm the SDL-based display path (`HAVE_SDLLIB`) still works independently. SDL manages its own window and does not need Cairo.

---

## Phase 9 — Build, Test, and Fix Remaining Issues

- [ ] **9.1** Run `make 2>&1 | tee build.log` and check `build.log` for any remaining errors or warnings.
- [ ] **9.2** Address any remaining deprecation warnings by searching the GTK3 migration guide for the offending symbol (see `REF.MD`).
- [ ] **9.3** Run Coriander with a FireWire (IEEE-1394) camera attached, or with the `--no-camera` flag if one exists, and verify the main window opens.
- [ ] **9.4** Exercise each UI tab (Format, Features, Advanced, Transmission, Save, FTP, Video4Linux) and confirm controls render correctly.
- [ ] **9.5** Test preference persistence: change a setting, quit, restart, confirm the setting was saved.
- [ ] **9.6** Test live preview with SDL and Xv display modes.
- [ ] **9.7** Run `valgrind --tool=memcheck ./coriander` briefly to catch obvious memory errors introduced during the port.

---

## Phase 10 — Clean Up and Package

- [ ] **10.1** Remove all leftover `#include <gnome.h>` and any `libgnomeui` references from header files.
- [ ] **10.2** Remove `GNOME2_DIR` handling from `autogen.sh` (it is no longer relevant).
- [ ] **10.3** Update `README` to reflect the new build dependencies (GTK3 instead of GNOME 2).
- [ ] **10.4** Update `configure.in` version string if appropriate.
- [ ] **10.5** Run `make distcheck` to verify the distribution tarball is self-contained and builds cleanly.
- [ ] **10.6** Test installation on a clean Ubuntu and a clean Fedora virtual machine.

---

## Summary Checklist

| Phase | Description | Est. effort |
|---|---|---|
| 0 | Environment setup | 1–2 hours |
| 1 | Update build system | 1–2 hours |
| 2 | Replace GNOME 2 init | 1 hour |
| 3 | Replace gnome_config with GKeyFile | 4–6 hours |
| 4 | Replace GtkObject/ref/unref | 2–3 hours |
| 5A | Replace GtkOptionMenu (105 sites) | 1–2 days |
| 5B–E | Replace other removed widgets | 3–4 hours |
| 6 | Replace deprecated GLib utilities | 1 hour |
| 7 | Regenerate UI (Glade → GtkBuilder) | 1–3 days |
| 8 | Adapt display thread to Cairo | 4–6 hours |
| 9 | Build, test, fix remaining issues | 1–2 days |
| 10 | Clean up and package | 2–4 hours |
| **Total** | | **~2–4 weeks** |
