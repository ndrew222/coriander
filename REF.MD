# References: GTK3 Port of Coriander

Essential links for every topic covered in `TODO.MD`. Links are grouped by topic.

---

## GTK3 Core Documentation

| Resource | URL |
|---|---|
| GTK3 API Reference (online) | https://docs.gtk.org/gtk3/ |
| GTK3 Widget Gallery (what widgets look like) | https://docs.gtk.org/gtk3/visual_index.html |
| GTK3 Tutorial (C, beginner-friendly) | https://docs.gtk.org/gtk3/getting_started.html |
| GTK2 → GTK3 Migration Guide (official) | https://docs.gtk.org/gtk3/migrating-2to3.html |
| GTK Inspector (run-time UI debugger) | https://wiki.gnome.org/Projects/GTK/Inspector |

---

## GLib Core Documentation

| Resource | URL |
|---|---|
| GLib API Reference | https://docs.gtk.org/glib/ |
| GObject system overview | https://docs.gtk.org/gobject/ |
| GKeyFile (INI-style config files) | https://docs.gtk.org/glib/struct.KeyFile.html |
| g_timeout_add (replaces gtk_timeout_add) | https://docs.gtk.org/glib/func.timeout_add.html |
| GDestroyNotify (replaces GtkDestroyNotify) | https://docs.gtk.org/glib/callback.DestroyNotify.html |

---

## Specific Widget Migrations

| Old widget (GTK2 / GNOME 2) | New widget (GTK3) | Reference |
|---|---|---|
| `GtkOptionMenu` | `GtkComboBoxText` | https://docs.gtk.org/gtk3/class.ComboBoxText.html |
| `GtkHScale` / `GtkVScale` | `GtkScale` | https://docs.gtk.org/gtk3/class.Scale.html |
| `GnomeColorPicker` | `GtkColorButton` | https://docs.gtk.org/gtk3/class.ColorButton.html |
| `GnomeFileEntry` | `GtkFileChooserButton` | https://docs.gtk.org/gtk3/class.FileChooserButton.html |
| `GtkObject` | `GObject` | https://docs.gtk.org/gobject/class.Object.html |
| `gtk_widget_ref/unref` | `g_object_ref/unref` | https://docs.gtk.org/gobject/method.Object.ref.html |

---

## GtkBuilder / UI Files

| Resource | URL |
|---|---|
| GtkBuilder overview | https://docs.gtk.org/gtk3/class.Builder.html |
| GtkBuilder XML format reference | https://docs.gtk.org/gtk3/class.Builder.html#gtkbuilder-ui-definitions |
| Glade 3 UI designer | https://glade.gnome.org/ |
| Glade 3 documentation | https://glade.gnome.org/documentation.html |
| Tutorial: Using Glade 3 with GTK3 (C) | https://www.geany.org/manual/gtk/gtk-tut/x2990.html |

---

## Cairo Drawing (replaces GDK2 drawing API)

| Resource | URL |
|---|---|
| Cairo API Reference | https://www.cairographics.org/documentation/ |
| Cairo tutorial (beginner) | https://www.cairographics.org/tutorial/ |
| GTK3 drawing with Cairo (official) | https://docs.gtk.org/gtk3/migrating-2to3.html#change-use-cairo-for-custom-drawing |
| gdk_cairo_set_source_pixbuf | https://docs.gtk.org/gdk3/func.cairo_set_source_pixbuf.html |
| Using GdkPixbuf with Cairo | https://docs.gtk.org/gdk-pixbuf/class.Pixbuf.html |

---

## Build System (Autotools)

| Resource | URL |
|---|---|
| Autoconf manual | https://www.gnu.org/software/autoconf/manual/autoconf.html |
| Automake manual | https://www.gnu.org/software/automake/manual/automake.html |
| pkg-config manual | https://people.freedesktop.org/~dbn/pkg-config-guide.html |
| PKG_CHECK_MODULES macro | https://autoconf-archive.gnu.org/ax_pkg_config.html |
| Using Autotools (practical intro) | https://www.gnu.org/software/automake/manual/html_node/index.html |

---

## Existing Coriander Dependencies

| Library | Homepage / Docs | Notes |
|---|---|---|
| libdc1394 v2 | https://libdc1394.sourceforge.net/ | IEEE-1394 camera control |
| libraw1394 | https://sourceforge.net/projects/libraw1394/ | FireWire hardware layer |
| SDL2 | https://wiki.libsdl.org/SDL2/FrontPage | Live preview display |
| libXv | https://www.x.org/archive/X11R6.9.0/doc/Xv/ | X video overlay |
| GdkPixbuf | https://docs.gtk.org/gdk-pixbuf/ | Image loading (part of GTK stack) |

---

## POSIX Threads (pthreads)

Coriander uses POSIX threads for capture, display, save, and FTP. The port does not change thread usage significantly, but this reference is useful for debugging.

| Resource | URL |
|---|---|
| pthreads manual pages (Linux) | https://man7.org/linux/man-pages/man7/pthreads.7.html |
| POSIX Threads Programming (tutorial) | https://hpc-tutorials.llnl.gov/posix/ |

---

## Developer Tools

| Tool | Purpose | URL |
|---|---|---|
| Valgrind memcheck | Memory error detection | https://valgrind.org/docs/manual/mc-manual.html |
| GDB | C debugger | https://sourceware.org/gdb/documentation/ |
| GTK Inspector | Live widget inspector (activate with Ctrl+Shift+I in-app) | https://wiki.gnome.org/Projects/GTK/Inspector |
| `gtk-query-immodules-3.0` | Verify GTK3 input module installation | ships with `libgtk-3-dev` |
| `pkg-config --list-all | grep gtk` | Verify GTK packages visible to build system | CLI |
