riverbit_inc = include_directories('.')

riverbit_src = files(
  'main.c',
  'scenes/menu.c',
)

riverbit_c_args = []
riverbit_link_args = []
riverbit_deps = [starlight_dep]

if host_machine.system() == 'emscripten'
  web_c_args = ['-pthread', '-DAPPDIR="appdir/"']
  web_link_args = [
    '-sTOTAL_MEMORY=262144000',
    '-sALLOW_MEMORY_GROWTH=1',
    '--embed-file=' + appdir +  '@/appdir/',
    '--shell-file=' + appdir + '/index.html',
  ]

  riverbit_exe = executable('riverbit', riverbit_src, include_directories: riverbit_inc, c_args: riverbit_c_args + web_c_args, link_args: riverbit_link_args + web_link_args, dependencies: riverbit_deps, name_suffix: 'html')

else
  desktop_c_args = ['-DAPPDIR="appdir/"']
  desktop_link_args = []

  riverbit_exe = executable('riverbit', riverbit_src, include_directories: riverbit_inc, c_args: riverbit_c_args + desktop_c_args, link_args: riverbit_link_args + desktop_link_args, dependencies: riverbit_deps)
endif
