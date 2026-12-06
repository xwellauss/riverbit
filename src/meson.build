starlight_example_inc = include_directories('.')

starlight_example_src = files(
  'main.c',
  'main_scene.c',
)

starlight_example_c_args = []
starlight_example_link_args = []
starlight_example_deps = [starlight_dep]

if host_machine.system() == 'emscripten'
  web_c_args = ['-pthread', '-DAPPDIR="appdir/"']
  web_link_args = [
    '-sTOTAL_MEMORY=262144000',
    '-sALLOW_MEMORY_GROWTH=1',
    '--embed-file=' + appdir +  '@/appdir/',
    '--shell-file=' + appdir + '/index.html',
  ]

  starlight_example_exe = executable('starlight_example', starlight_example_src, include_directories: starlight_example_inc, c_args: starlight_example_c_args + web_c_args, link_args: starlight_example_link_args + web_link_args, dependencies: starlight_example_deps, name_suffix: 'html')

else
  desktop_c_args = ['-DAPPDIR="appdir/"']
  desktop_link_args = []

  starlight_example_exe = executable('starlight_example', starlight_example_src, include_directories: starlight_example_inc, c_args: starlight_example_c_args + desktop_c_args, link_args: starlight_example_link_args + desktop_link_args, dependencies: starlight_example_deps)
endif
