project('singularity-demo', 'c',
  version: '0.1.0',
  meson_version: '>= 0.59.0'
)

i18n = import('i18n')
add_project_arguments('-DGETTEXT_PACKAGE="singularity-demo"', language: 'c')
subdir('po')

foundation_binary = get_option('foundation_binary')

if get_option('legacy_vala')
  add_languages('vala', native: false)

  gnome = import('gnome')

  gtk_dep    = dependency('sit-1')

  gee_dep    = dependency('gee-0.8')

  secret_dep = dependency('libsecret-1')

  libsingularity_dep = dependency('singularity-1.0',
    fallback: ['libsingularity', 'libsingularity_dep']
  )

  if not meson.is_subproject() and libsingularity_dep.type_name() == 'internal'
    libsingularity_vapi_dir = join_paths(meson.project_build_root(), 'subprojects', 'libsingularity')
    add_project_arguments(['--vapidir=' + libsingularity_vapi_dir], language: 'vala')
  endif

  subdir('ui')

  resources = gnome.compile_resources(
    'singularity-demo-resources',
    'resources/dev.sinty.demo.gresource.xml',
    source_dir: [meson.current_source_dir(), meson.current_build_dir()],
    dependencies: [main_ui, pages_ui]
  )

  sources = files(
    'legacy/src/main.vala',
    'legacy/src/window.vala',
    'legacy/src/app.vala',
  )

  executable('singularity-demo',
    sources + [resources],
    dependencies: [gtk_dep, gee_dep, secret_dep, libsingularity_dep],
    install: true
  )
elif foundation_binary == ''
  foundationc = find_program('foundationc')
  run_command('foundation', 'package', 'prepare', meson.current_source_dir() / 'singularity-demo', check: true)
  custom_target('singularity-demo',
    output: 'singularity-demo',
    command: [foundationc, 'build', meson.current_source_dir() / 'singularity-demo',
              '--backend', 'llvm', '-o', '@OUTPUT@'],
    build_always_stale: true,
    build_by_default: true,
    install: true,
    install_dir: get_option('bindir')
  )
else
  install_data(foundation_binary,
    rename: 'singularity-demo',
    install_mode: 'rwxr-xr-x',
    install_dir: get_option('bindir')
  )
endif

install_data('data/dev.sinty.demo.desktop',
  install_dir: get_option('datadir') / 'applications'
)

install_data('data/icons/hicolor/scalable/apps/dev.sinty.demo.svg',
  install_dir: get_option('datadir') / 'icons' / 'hicolor' / 'scalable' / 'apps'
)

iride = find_program('iride', required: get_option('iride'))
if iride.found()
  custom_target('iride-icon',
    input: 'data/icons/iride/iride.json',
    output: 'dev.sinty.demo.iride',
    depend_files: files(
      'data/icons/iride/layers/000.svg',
      'data/icons/iride/layers/001.svg',
      'data/icons/iride/layers/002.svg',
    ),
    command: [iride, 'build', meson.current_source_dir() / 'data' / 'icons' / 'iride', '@OUTPUT@'],
    install: true,
    install_dir: get_option('datadir') / 'icons' / 'hicolor' / 'scalable' / 'apps'
  )
endif

install_subdir('guide/C',
  install_dir: get_option('datadir') / 'singularity' / 'help'
)
