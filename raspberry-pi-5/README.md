# Raspberry Pi 5

Run [Todos](https://github.com/geastack/examples/tree/main/apps/todo-jsx) on a Raspberry Pi OS desktop. Use the Pi's own terminal in a graphical session. The build produces a native Linux executable and leaves the operating system in place.

## Prepare the desktop

Use Raspberry Pi OS Bookworm or later with Git, Node.js 24 and npm. Check the installed Node.js version before continuing. Install the compiler, SDL2, curl and FreeType development packages.

```sh
node --version
sudo apt update
sudo apt install build-essential pkg-config libsdl2-dev libcurl4-openssl-dev libfreetype-dev git
npm i -g @geastack/cli
```

## Build and run

The example includes the Linux package. Enable the Raspberry Pi OS target in the generated project, then build it on the Pi.

```sh
gea create todo-jsx --example todo-jsx --yes
cd todo-jsx
npm pkg set gea.targets.raspberry-pi-os=true --json
gea build --target raspberry-pi-os --app todo-jsx
./dist/raspberry-pi-os/todo-jsx/todo-jsx
```

Add a task with the keyboard and click its checkbox. Press F11 to toggle fullscreen. If the build cannot find SDL2 or FreeType, check `sdl2-config --version` and `pkg-config --modversion freetype2`.

## More projects

- [Counter](https://github.com/geastack/examples/tree/main/apps/counter-jsx) — Test pointer input with a single control. Use `counter-jsx` in place of `todo-jsx` throughout the commands above.
- [Linux renderer](https://github.com/geastack/linux/tree/main/targets/raspberry-pi-os) — Change the logical window size or capture frames without a desktop session.
- [GeaStack Demos](https://github.com/geastack/demos) — Explore the canvas examples for porting ideas. Check the manifest for Linux support before building.

[All Raspberry Pi boards](../)
