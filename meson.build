project('meson_bad_wrap_example', 'cpp',
  version : '0.1',
  default_options : ['cpp_std=c++17']
)

# Используем subproject с fallback на систему (но fmt обычно нет)
fmt_proj = subproject('fmt', required: true)
fmt_dep = fmt_proj.get_variable('fmt_dep')

executable('test_fmt',
  'src/main.cpp',
  dependencies : fmt_dep,
  install : false
)
