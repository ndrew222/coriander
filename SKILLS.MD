# Skills Guide: What a Developer Needs to Know

This guide is written for a developer who wants to carry out the GTK3 port described in `TODO.MD` but has **no prior experience** with GTK, GNOME, or Linux GUI development. It lists the skills required and provides a learning path for each.

---

## Skill 1 — C Programming

Most of the work is editing existing C source code. You do not need to write algorithms from scratch, but you must be able to read and modify C confidently.

**What you need to know:**
- Basic syntax: pointers, structs, function pointers, typecasts
- How to read and modify function calls
- How `#include` and header files work
- How to interpret compiler error messages

**Learning resources:**
- *The C Programming Language* (K&R) — the definitive text, short and practical
- https://beej.us/guide/bgc/ — free, modern, beginner-friendly C guide
- https://en.cppreference.com/w/c — reference for the C standard library

**Time to basic competency:** 2–4 weeks of study + practice

---

## Skill 2 — Linux Command Line

All building, testing, and package management is done at the command line.

**What you need to know:**
- Navigating directories (`cd`, `ls`, `pwd`)
- Viewing and editing files (`cat`, `less`, `nano` or `vim`)
- Running commands and reading their output
- Installing packages (`apt`, `dnf`)
- Using `grep` to search files for text

**Learning resources:**
- https://linuxcommand.org/lc3_learning_the_shell.php — free, beginner tutorial
- https://ubuntu.com/tutorials/command-line-for-beginners — Ubuntu-specific intro
- `man <command>` at the terminal — built-in reference for any command

**Time to basic competency:** A few days of hands-on use

---

## Skill 3 — Git Version Control

You will need to commit changes, check diffs, and understand the history of what has changed.

**What you need to know:**
- `git status`, `git diff`, `git add`, `git commit`
- `git log` to browse history
- Creating branches and checking them out
- Reverting a file to an earlier state (`git checkout <hash> -- file`)

**Learning resources:**
- https://git-scm.com/book/en/v2 — official Git book (Chapters 1–3 are sufficient)
- https://learngitbranching.js.org/ — interactive visual tutorial

**Time to basic competency:** 1–2 days

---

## Skill 4 — GTK3 Widget Toolkit

This is the core skill for this project. GTK is the library that draws windows, buttons, sliders, menus, and all other UI elements.

**What you need to know:**
- The widget hierarchy: every widget is a `GObject`; containers hold child widgets
- How to create, configure, and display widgets in C
- Signal / callback system: `g_signal_connect(widget, "signal-name", G_CALLBACK(fn), data)`
- How to look up widgets by name at runtime (`GtkBuilder` / `lookup_widget`)
- The five specific widget replacements needed for this project (see `TODO.MD` Phase 5)

**Learning path (in order):**
1. Read the official GTK3 getting-started guide: https://docs.gtk.org/gtk3/getting_started.html
2. Write a small test program: a window with a button that prints "Hello" — compile and run it.
3. Read the GTK2 → GTK3 migration guide: https://docs.gtk.org/gtk3/migrating-2to3.html
4. Browse the GTK3 widget gallery to understand what each widget looks like: https://docs.gtk.org/gtk3/visual_index.html
5. For each widget you need to replace (Phase 5 of `TODO.MD`), read its API page in `REF.MD` and write a short standalone test before modifying Coriander.

**Time to sufficient competency:** 1–2 weeks

---

## Skill 5 — GLib (GObject, GKeyFile, GError)

GLib is the utility library under GTK. You will use it for config file storage, memory management, and utility functions.

**What you need to know:**
- `GObject` reference counting: `g_object_ref` / `g_object_unref`
- `GKeyFile` for reading and writing INI-format config files (replaces GNOME config)
- `GError` pattern: many GLib functions take a `GError **` argument; always check and free errors
- Useful GLib utilities: `g_build_filename`, `g_get_user_config_dir`, `g_free`, `g_strdup`

**Learning resources:**
- https://docs.gtk.org/glib/ — API reference (use the search bar)
- https://docs.gtk.org/gobject/ — GObject system

**Time to basic competency:** A few hours of reading and experimentation

---

## Skill 6 — Autotools (autoconf + automake)

The build system uses Autotools. You will need to modify `configure.in` and `Makefile.am` to change library dependencies.

**What you need to know:**
- What `./autogen.sh`, `./configure`, and `make` do and in what order
- How to add or remove a library using `PKG_CHECK_MODULES` in `configure.in`
- How to add or remove a source file in `src/Makefile.am`

**Learning resources:**
- https://www.gnu.org/software/automake/manual/html_node/index.html — Automake manual
- https://autotools.io/ — practical Autotools guide (free, web-based)

**Time to basic competency:** 2–4 hours

---

## Skill 7 — Glade 3 (UI Designer)

Glade 3 is a drag-and-drop UI designer that produces GtkBuilder XML files (`.ui`). Using it is far faster than writing UI code by hand.

**What you need to know:**
- Opening and modifying an existing `.glade` file
- Replacing unsupported widget types with supported equivalents
- Naming widgets (the `id` attribute) so code can find them with `gtk_builder_get_object`
- Connecting signals in Glade vs. connecting them in C code

**Learning resources:**
- https://glade.gnome.org/documentation.html — official documentation
- https://wiki.gnome.org/Apps/Glade — project wiki

**Time to basic competency:** 2–4 hours of hands-on use with Glade open

---

## Skill 8 — Cairo 2D Graphics (for Phase 8)

Cairo is the drawing library used by GTK3. It is only needed if the custom display drawing code in `thread_display.c` or `tools.c` must be rewritten.

**What you need to know:**
- The `draw` signal and `cairo_t *cr` context
- Basic operations: `cairo_move_to`, `cairo_line_to`, `cairo_stroke`, `cairo_fill`
- Loading a `GdkPixbuf` into Cairo: `gdk_cairo_set_source_pixbuf(cr, pixbuf, x, y); cairo_paint(cr);`

**Learning resources:**
- https://www.cairographics.org/tutorial/ — official Cairo tutorial
- https://docs.gtk.org/gtk3/migrating-2to3.html#change-use-cairo-for-custom-drawing — GTK3 migration section specifically about Cairo

**Time to basic competency:** 2–4 hours

---

## Suggested Study Order

If you are starting from zero, tackle the skills in this sequence:

1. **Linux command line** — you need this for everything else
2. **C programming** — the entire codebase is C
3. **Git** — commit your changes safely as you go
4. **Autotools** — enough to modify `configure.in` and run `make`
5. **GLib basics** — `GKeyFile` and `GObject`
6. **GTK3** — the bulk of the work
7. **Glade 3** — for Phase 7 (UI regeneration)
8. **Cairo** — only if drawing code needs to be rewritten (Phase 8)

---

## Quick Reference: Compiler Error → Skill Needed

| Compiler error | Skill to apply |
|---|---|
| `undefined reference to gnome_config_*` | Skill 5 (GLib GKeyFile) |
| `GtkOptionMenu undeclared` | Skill 4 (GTK3 ComboBoxText) |
| `gtk_object_set_data_full undeclared` | Skill 5 (GObject) |
| `gtk_hscale_new undeclared` | Skill 4 (GtkScale) |
| `libgnomeui-2.0 not found` | Skill 6 (Autotools + pkg-config) |
| `cannot find -lgnomeui` | Skill 6 (Autotools + pkg-config) |
| `GdkGC undeclared` / `gdk_gc_*` | Skill 8 (Cairo) |
