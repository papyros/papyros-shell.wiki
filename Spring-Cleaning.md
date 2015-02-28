### Restructure repository

	data/
		wayland-sessions/
			papyros.desktop.in
			CMakeLists.txt
		CMakeLists.txt
	shell/
		stages/
			desktop/
			desktop_classic/
			mobile/
			presentation/
			media_center/
		components/
		Shell.qml
		Compositor.qml
		...

### Investigate using GreenIsland or parts of Hawaii shell

 * GreenIsland would let us write a plugin for the shell
 * Hawaii has QML plugins we may be able to reuse

### Use KDE frameworks wherever possible

 * See the [KFrameworks](https://github.com/papyros/papyros/wiki/KFrameworks) wiki page for Papyros.