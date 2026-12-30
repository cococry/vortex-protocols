project('vortex-protocols', version: '1.0.0', meson_version: '>=1.1')

vortex_protocols = {}
foreach name : ['vt-background-v2', 'vt-keybinds-v2', 'vt-shell-v2', 'vt-window-list-v2', 'vt-surface-v2']
  vortex_protocols += {name: files('protocols/' + name + '.xml')}
endforeach
