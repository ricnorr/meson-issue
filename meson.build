project('my-project', 'cpp',
  version : '1.0.0',
  default_options : [
    'cpp_std=c++23',
    'warning_level=3'
  ]
)

cmake = import('cmake')

external_lib_opts = cmake.subproject_options()
external_lib_opts.add_cmake_defines({
  'TWIST_FAULTY': true,
  'TWIST_SIM': true,
  'TWIST_SIM_ISOLATION': true,
  'TWIST_EXAMPLES': true,
  'CMAKE_EXPORT_COMPILE_COMMANDS': true,
  'CMAKE_CXX_STANDARD': 23,
})

external_lib = cmake.subproject('external-cmake-lib',
  options: external_lib_opts
)

external_dep = external_lib.dependency('external-cmake-lib')

executable('myapp',
  'main.cpp',
  dependencies: [external_dep],
  cpp_args: ['-std=c++23']
)