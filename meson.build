project('vortex-protocols', version: '0.6.0', meson_version: '>=1.1')

vortex_protocols = {}
foreach name : ['vt-background-v1', 'vt-keybinds-v1', 'vt-shell-v1', 'vt-window-list-v1', 'vt-surface-v1']
  vortex_protocols += {name: files('protocols/' + name + '.xml')}
endforeach
