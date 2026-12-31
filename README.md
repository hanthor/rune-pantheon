# rune-pantheon

Pantheon for Rune: part of the toolkits for the [Rune](https://github.com/anomalyco/rune) UI framework.

elementary's look and Granite 7's widgets. The icons are the installed elementary icon theme's.

## An app

```rust
use rune_pantheon::rune::{El, col};
use rune_pantheon::{App, Build, Button, HeaderLabel, window};

struct Hello(u32);

impl App for Hello {
    fn view(&self, b: &mut Build<'_, Self>) -> El {
        let greet = Button::new("greet", format!("Greeted {} times", self.0));
        let page = col().px(12.0).py(12.0).gap(12.0).items_start();
        let page = page.child(HeaderLabel::title("Hello").build(b));
        let page = page.child(greet.on_press(|app: &mut Self, _| app.0 += 1).build(b));
        window(b, "Hello", page)
    }
}

rune_pantheon::application("io.example.Hello", "Hello").run(|_| Hello(0));
```

`cargo run --example pantheon-gallery` shows the widgets.

## Use it

Rune has no releases yet, so this isn't on crates.io. Depend on it by git revision, and take the same
Rune revision as `Cargo.toml` here. It needs Rust 1.99.

## The other toolkits

| Desktop | Toolkit |
|---|---|
| GNOME | [rune-adwaita](https://github.com/hanthor/rune-adwaita) |
| KDE Plasma | [rune-plasma](https://github.com/hanthor/rune-plasma) |
| COSMIC | [rune-libcosmic](https://github.com/hanthor/rune-libcosmic) |
| Niri | [rune-dux](https://github.com/hanthor/rune-dux) |
| Xfce | [rune-xfce](https://github.com/hanthor/rune-xfce) |
| Pantheon | this one |
| Shared by all | [rune-desktop](https://github.com/hanthor/rune-desktop) |

This was `crates/rune-pantheon` in rune-adwaita, and its history came along.
